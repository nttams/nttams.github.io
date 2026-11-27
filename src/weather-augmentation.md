# Real-time Weather Augmentation

Our HTTP server handles global traffic and must respond in under **100ms** end-to-end. A new feature request comes in: augment requests with local weather data before passing them to upstream processing. Weather context lets the upstream system make better decisions. A campaign for rain gear should bid higher when it is actually raining. The catch is that not all requests need this. Only requests from configurable target regions do, for example the US and EU.

The requirements are:
- **Input:** Each request has geographic coordinates (latitude and longitude)
- **External API:** Weather data comes from a third-party provider. It can take seconds to respond.
- **Latency:** Augmentation must finish in under **3ms**
- **Targeting:** Only requests from targeted regions need weather data

We have two main challenges on the hot path:
- Checking whether a request needs weather data
- Fetching and attaching weather data within the latency budget

## Challenge 1: Check if a request needs weather data

This happens for every HTTP request, so it must be very fast and predictable

### The Naive Approach: Ray Casting

We can represent region boundaries as polygons and use a point-in-polygon algorithm like ray casting: cast a ray from the point to infinity and count how many edges it crosses. If the count is odd, the point is inside.

This is conceptually simple but breaks down in practice:
- **Heavy CPU load**: Country borders are complex. The US polygon alone can have thousands of edges. Checking each one on every incoming request is expensive at scale.
- **Unpredictable latency**: Computation time varies with polygon complexity and point location

### The Optimized Approach: Uber H3

The problem with ray casting is that the work happens at request time. We fix this by doing the geometry work offline, before any request arrives.

We use [Uber H3](https://h3geo.org), a grid system that divides the globe into uniform hexagonal cells. Each cell has a unique 64-bit integer ID. Converting a latitude/longitude pair to a cell ID is fast and predictable

**Offline Preprocessing:**
We map our target region polygons (e.g. US, EU) onto the H3 grid at a chosen resolution. This gives us a set of cell IDs that cover the regions. We call this the `Target Cell Set`. At server startup, we load this set into memory as a Go `map[uint64]bool`.

**Hot Path:**
When a request arrives, we convert its coordinates to an H3 cell ID. Then we check if that ID is in the Target Cell Set. The check is a single map lookup, O(1), no variance based on geographic complexity.

#### Building the Cell ID Set

We use [geodata](https://github.com/nttams/geodata), a small open-source tool that generates H3 cell IDs for every country in the world. It reads country boundary polygons from [Natural Earth](https://www.naturalearthdata.com/) GeoJSON data, fills each polygon with H3 cells at a given resolution, and writes the results to CSV files.

#### Performance Tuning: H3 Resolution

H3 resolution controls the size of each hexagonal cell. Higher resolution means smaller cells, better geographic precision, but more cells to store.

| Resolution | Avg Cell Area | Avg Edge Length | Approx. US cells |
|---|---|---|---|
| 3 | 12,393 km² | 68.98 km | ~2,000 |
| 4 | 1,770 km² | 26.07 km | ~14,000 |
| 5 | 253 km² | 9.85 km | ~97,000 |
| 6 | 36 km² | 3.73 km | ~680,000 |

We use resolution `5`. At that resolution, the US is covered by roughly 97,000 cells. Each cell ID is a `uint64` (8 bytes). A Go `map[uint64]bool` for the US at resolution 5 occupies roughly 10-15 MB including map overhead. That is cheap. We load the CSV at startup and keep it in memory for the lifetime of the process.

Weather targeting does not need street-level precision. An 10km edge length is accurate enough: weather is consistent within that radius, and the campaign targeting criteria are not that fine-grained. If requirements tighten, we can increase resolution without changing anything else in the system.

One further optimization is to use different resolutions for different regions. Dense urban areas might justify higher resolution for accuracy; sparse regions can afford lower resolution to save memory

## Challenge 2: Augmenting Requests Without Blocking

Now we know the request is in the targeted region. Now we need to attach weather data in under 3ms. But the weather API takes seconds

### Hit-Miss Cache with Background Refresher

The key insight is that weather data does not change per-request. Two requests from the same H3 cell within 15 minutes will see the same weather. We exploit this by caching weather data keyed by H3 cell ID, and refreshing it asynchronously in the background

The system has two parts: a fast hot path that reads from cache, and a background worker for the slow API calls.

#### The Hot Path Flow

When a request needs weather, we look up its H3 cell ID in Redis.

- **Cache Hit:** Attach the cached weather data. Done in a single Redis GET.
- **Cache Miss:** We cannot wait for the API. Instead, we record the missing cell ID using Redis `SADD` into a set called `cells_to_fetch`, then forward the request upstream without weather data. The next request from the same cell will hit the cache after the background worker has filled it.

Using `SADD` is deliberate. If a popular location's cache expires and thousands of requests arrive simultaneously, every one of them would write the same cell ID. Because `cells_to_fetch` is a Redis Set, duplicates are ignored automatically. The background worker will fetch that cell exactly once, not thousands of times.

#### The Background Refresher

The Refresher is a dedicated service that runs on a 10-second tick. On each tick it:

1. Pops up to 50 cell IDs from `cells_to_fetch` using Redis `SPOP`.
2. Converts each cell ID back to a representative latitude/longitude point (H3 supports this natively)
3. Calls the weather API, using batch request to reduce network roundtrip
4. Writes the results back to Redis with a TTL of 15min

After the refresher runs, subsequent requests from those cells will find their data in cache. The first request from a new location always misses. This is an acceptable trade-off

The batch size and tick interval are both configurable. Together they act as a soft rate limiter on external API calls.

## Putting It All Together

The diagrams below show the complete design: offline H3 cell precomputation at build time, followed by the per-request hot path and 10-second background refresher connected through Redis.

<div class="fc-stack">
  <div class="fc-box">
    <div class="fc-head">
      <div class="fc-title">Offline Preprocessing (Build Time)</div>
      <span class="fc-badge acc">Loaded once into RAM</span>
    </div>
    <div class="fc-flow">
      <div class="fc-node">
        <div class="fc-t">Region Polygons</div>
        <div class="fc-s">US, EU GeoJSON</div>
      </div>
      <div class="fc-arrow">
        <svg width="46" height="14" viewBox="0 0 46 14"><line x1="0" y1="7" x2="37" y2="7" stroke="var(--fc-acc)" stroke-width="1.8"/><polygon points="46,7 36,2 36,12" fill="var(--fc-acc)"/></svg>
      </div>
      <div class="fc-node">
        <div class="fc-t">Fill with Uber H3</div>
        <div class="fc-s">res 5 (~97k US cells)</div>
      </div>
      <div class="fc-arrow">
        <svg width="46" height="14" viewBox="0 0 46 14"><line x1="0" y1="7" x2="37" y2="7" stroke="var(--fc-acc)" stroke-width="1.8"/><polygon points="46,7 36,2 36,12" fill="var(--fc-acc)"/></svg>
      </div>
      <div class="fc-node dec acc">
        <div class="fc-t">Target Cell Set (RAM)</div>
        <div class="fc-s">map[uint64]bool O(1)</div>
      </div>
    </div>
  </div>
  <div class="fc-box" style="padding:10px 12px;">
    <svg class="fc-svg" viewBox="0 0 880 356">
      <defs>
        <marker id="wa-arr-mut" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-node-b)"/></marker>
        <marker id="wa-arr-acc" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-acc)"/></marker>
        <marker id="wa-arr-hit" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-hit)"/></marker>
        <marker id="wa-arr-miss" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-miss)"/></marker>
        <marker id="wa-arr-fly" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-fly)"/></marker>
      </defs>
      <rect x="10" y="10" width="860" height="166" rx="8" fill="none" stroke="var(--fc-line)" stroke-width="1.2"/>
      <text x="24" y="27" class="st-lbl strong" style="fill:var(--fc-muted);letter-spacing:0.8px;">HOT PATH, PER REQUEST, &lt;3MS</text>
      <rect x="24" y="82" width="104" height="44" rx="6" fill="var(--fc-node)" stroke="var(--fc-acc)" stroke-width="1.6"/>
      <text x="76" y="101" class="st-t">HTTP Request</text>
      <text x="76" y="116" class="st-s">(lat, lng)</text>
      <line x1="128" y1="104" x2="150" y2="104" stroke="var(--fc-acc)" stroke-width="1.6" marker-end="url(#wa-arr-acc)"/>
      <rect x="152" y="82" width="118" height="44" rx="6" fill="var(--fc-node)" stroke="var(--fc-acc)" stroke-width="1.6"/>
      <text x="211" y="101" class="st-t">lat/lng &rarr; H3 cell</text>
      <text x="211" y="116" class="st-s">O(1) arithmetic</text>
      <line x1="270" y1="104" x2="290" y2="104" stroke="var(--fc-acc)" stroke-width="1.6" marker-end="url(#wa-arr-acc)"/>
      <rect x="292" y="82" width="136" height="44" rx="6" fill="var(--fc-dec)" stroke="var(--fc-acc)" stroke-width="1.6"/>
      <text x="360" y="101" class="st-t">In Target Cell Set?</text>
      <text x="360" y="116" class="st-s">map[uint64]bool</text>
      <path d="M 360 82 L 360 36 L 806 36 L 806 80" fill="none" stroke="var(--fc-node-b)" stroke-width="1.5" marker-end="url(#wa-arr-mut)"/>
      <text x="582" y="30" class="st-lbl" text-anchor="middle">not targeted</text>
      <line x1="428" y1="104" x2="460" y2="104" stroke="var(--fc-acc)" stroke-width="1.6" marker-end="url(#wa-arr-acc)"/>
      <text x="444" y="97" class="st-lbl" text-anchor="middle">yes</text>
      <rect x="462" y="82" width="108" height="44" rx="6" fill="var(--fc-dec)" stroke="var(--fc-acc)" stroke-width="1.6"/>
      <text x="516" y="101" class="st-t">Redis GET</text>
      <text x="516" y="116" class="st-s">key = cell ID</text>
      <path d="M 516 82 L 516 66 L 604 66" fill="none" stroke="var(--fc-hit)" stroke-width="1.6" marker-end="url(#wa-arr-hit)"/>
      <text x="556" y="60" class="st-lbl strong" text-anchor="middle" style="fill:var(--fc-hit);">hit</text>
      <rect x="606" y="45" width="126" height="42" rx="6" fill="var(--fc-hit-bg)" stroke="var(--fc-hit)" stroke-width="1.6"/>
      <text x="669" y="64" class="st-t">Attach weather</text>
      <text x="669" y="78" class="st-s" style="fill:var(--fc-hit);">cache hit</text>
      <path d="M 732 66 L 806 66" fill="none" stroke="var(--fc-hit)" stroke-width="1.5"/>
      <path d="M 516 126 L 516 141 L 604 141" fill="none" stroke="var(--fc-miss)" stroke-width="1.6" marker-end="url(#wa-arr-miss)"/>
      <text x="556" y="155" class="st-lbl strong" text-anchor="middle" style="fill:var(--fc-miss);">miss</text>
      <rect x="606" y="120" width="126" height="42" rx="6" fill="var(--fc-miss-bg)" stroke="var(--fc-miss)" stroke-width="1.6"/>
      <text x="669" y="139" class="st-t">SADD cells_to_fetch</text>
      <text x="669" y="153" class="st-s" style="fill:var(--fc-miss);">cache miss</text>
      <path d="M 732 141 L 806 141 L 806 128" fill="none" stroke="var(--fc-miss)" stroke-width="1.6" marker-end="url(#wa-arr-miss)"/>
      <rect x="752" y="82" width="108" height="44" rx="6" fill="var(--fc-node)" stroke="var(--fc-acc)" stroke-width="1.6"/>
      <text x="806" y="108" class="st-t">Forward upstream</text>
      <rect x="564" y="194" width="228" height="46" rx="6" fill="var(--fc-dec)" stroke="var(--fc-acc)" stroke-width="1.8"/>
      <text x="678" y="214" class="st-t">Redis</text>
      <text x="678" y="229" class="st-s">weather cache | cells_to_fetch</text>
      <path d="M 492 126 L 492 215 L 562 215" fill="none" stroke="var(--fc-acc)" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#wa-arr-acc)"/>
      <text x="484" y="189" class="st-lbl" text-anchor="end">GET</text>
      <path d="M 669 162 L 669 192" fill="none" stroke="var(--fc-miss)" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#wa-arr-miss)"/>
      <text x="676" y="182" class="st-lbl" text-anchor="start">SADD</text>
      <path d="M 564 228 L 226 228 L 226 290" fill="none" stroke="var(--fc-node-b)" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#wa-arr-mut)"/>
      <text x="380" y="222" class="st-lbl" text-anchor="middle">SPOP</text>
      <path d="M 724 292 L 724 242" fill="none" stroke="var(--fc-hit)" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#wa-arr-hit)"/>
      <text x="732" y="274" class="st-lbl" text-anchor="start">SET</text>
      <rect x="10" y="260" width="860" height="88" rx="8" fill="none" stroke="var(--fc-line)" stroke-width="1.2"/>
      <text x="24" y="278" class="st-lbl strong" style="fill:var(--fc-muted);letter-spacing:0.8px;">BACKGROUND REFRESHER, EVERY 10S</text>
      <rect x="24" y="292" width="104" height="44" rx="6" fill="var(--fc-node)" stroke="var(--fc-node-b)" stroke-width="1.5"/>
      <text x="76" y="311" class="st-t">Ticker</text>
      <text x="76" y="326" class="st-s">every 10s</text>
      <line x1="128" y1="314" x2="150" y2="314" stroke="var(--fc-node-b)" stroke-width="1.5" marker-end="url(#wa-arr-mut)"/>
      <rect x="152" y="292" width="148" height="44" rx="6" fill="var(--fc-node)" stroke="var(--fc-node-b)" stroke-width="1.5"/>
      <text x="226" y="311" class="st-t">SPOP cells_to_fetch</text>
      <text x="226" y="326" class="st-s">up to 50 at a time</text>
      <line x1="300" y1="314" x2="322" y2="314" stroke="var(--fc-node-b)" stroke-width="1.5" marker-end="url(#wa-arr-mut)"/>
      <rect x="324" y="292" width="122" height="44" rx="6" fill="var(--fc-node)" stroke="var(--fc-node-b)" stroke-width="1.5"/>
      <text x="385" y="311" class="st-t">Cell &rarr; lat/lng</text>
      <text x="385" y="326" class="st-s">H3 cell center</text>
      <line x1="446" y1="314" x2="468" y2="314" stroke="var(--fc-node-b)" stroke-width="1.5" marker-end="url(#wa-arr-mut)"/>
      <rect x="470" y="292" width="144" height="44" rx="6" fill="var(--fc-fly-bg)" stroke="var(--fc-fly)" stroke-width="1.5"/>
      <text x="542" y="311" class="st-t">Weather API</text>
      <text x="542" y="326" class="st-s">slow, seconds, batched</text>
      <line x1="614" y1="314" x2="636" y2="314" stroke="var(--fc-node-b)" stroke-width="1.5" marker-end="url(#wa-arr-mut)"/>
      <rect x="638" y="292" width="172" height="44" rx="6" fill="var(--fc-node)" stroke="var(--fc-hit)" stroke-width="1.5"/>
      <text x="724" y="311" class="st-t">SET weather cache</text>
      <text x="724" y="326" class="st-s">key = cell ID, TTL 15 min</text>
    </svg>
  </div>
</div>

## Key Takeaways

1. **Move heavy computation offline.** Ray casting is correct but expensive and unpredictable. Precomputing the H3 cell set at build time reduces the hot path to a single integer lookup.
2. **Remove uncontrollable latency from the hot path.** Anything that calls an external system at request time will eventually blow your budget. The background refresher owns the slow work; the request handler only reads from cache.
3. **Use data structures that match the access pattern.** `SADD` into a Redis Set gives deduplication for free. `map[uint64]bool` gives O(1) lookup with no branching. Choose the right tool for each layer.
