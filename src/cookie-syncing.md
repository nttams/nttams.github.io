# Cookie Syncing Between DSP and SSP

## The Identity Problem in RTB

In Real-Time Bidding (RTB), a Supply-Side Platform (SSP) auctions an ad slot on a publisher page, and multiple Demand-Side Platforms (DSPs) decide within ~100ms whether to bid on that impression.

To bid intelligently, a DSP needs to recognize the user: did this person abandon a shopping cart on our advertiser's site yesterday? Have they already seen this ad 5 times today?

Here is the catch. Web browsers enforce the **Same-Origin Policy** on cookies:
- Only `ssp.com` can read cookies stored under `ssp.com`.
- Only `dsp.com` can read cookies stored under `dsp.com`.

Because neither side can read the other's cookie, the SSP and the DSP assign completely different IDs to the exact same person:

```text
Same human user in Chrome:
  ssp.com cookie -> ssp_uid = "S-901"
  dsp.com cookie -> dsp_uid = "D-442"
```

When the SSP sends a server-to-server OpenRTB bid request to the DSP, it can only pass the ID it knows: `"user": { "id": "S-901" }`. If the DSP has never mapped `"S-901"` to `"D-442"`, the DSP has no idea who this user is. It cannot look up audience segments or retargeting lists, so it either skips the bid or bids a low fallback price.

**Cookie syncing** (also called user matching) solves this by using the user's browser as a bridge to link `ssp_uid` and `dsp_uid` in a **Match Table**.

## How Cookie Syncing Works

Since servers cannot read each other's cookies directly, the SSP and DSP bounce a lightweight HTTP request (usually a hidden 1x1 pixel image or iframe) through the user's browser. Because the browser sends each domain's cookie automatically on every request to that domain, one side ends up seeing **both** IDs in the same HTTP request: one in the query string and the other in the `Cookie` header.

There are a few ways to initiate the sync and decide where to store the match table. The most common setup is **SSP-initiated sync where the DSP stores the match table** (walked through below). Other variants include having the **SSP store the match table** (via a `302` redirect back to the SSP, so the SSP can send `user.buyeruid` directly in the bid request) and **DSP-initiated sync** (firing a sync pixel from an advertiser's website to warm up the match table early).

### SSP-Initiated Sync (DSP Stores the Match Table)

1. User visits a publisher page. The SSP tag runs in the browser and reads its cookie: `ssp_uid=S-901`.
2. The SSP injects a hidden 1x1 pixel pointing to the DSP's sync endpoint with the SSP's ID in the URL:
   `GET https://sync.dsp.com/sync?ssp_id=ex1&ssp_uid=S-901`
3. The browser sends that request to `sync.dsp.com` and automatically attaches the `dsp.com` cookie header:
   `Cookie: dsp_uid=D-442`
4. The DSP now has both IDs in one request. It writes `(ex1, S-901) -> D-442` into its Match Table (Redis, Aerospike, or BigTable) and responds with `200 OK` (a 1x1 transparent GIF).

Later, during an RTB auction, the SSP sends `user.id = "S-901"`. The DSP looks up `S-901` in its Match Table, translates it to `D-442`, fetches the user's audience segments, and bids accurately.

## End-to-End Flow

The three diagrams below walk through the full lifecycle for this pattern: a bid request missing before sync, the browser 1x1 pixel sync linking `S-901 -> D-442`, and the next bid request hitting the match table for a targeted bid.

<div class="fc-stack">
  <div class="fc-box">
    <div class="fc-head">
      <div class="fc-title">1. Before Sync: Server-to-Server RTB Auction</div>
      <span class="fc-badge miss">Match Table: (empty) &rarr; MISS</span>
    </div>
    <div class="fc-flow">
      <div class="fc-node">
        <div class="fc-t">SSP Ad Server</div>
        <div class="fc-s">user.id = "S-901"</div>
      </div>
      <div class="fc-arrow">
        <div class="fc-albl">OpenRTB Bid Req</div>
        <svg width="64" height="14" viewBox="0 0 64 14"><line x1="0" y1="7" x2="55" y2="7" stroke="var(--fc-miss)" stroke-width="1.8"/><polygon points="64,7 54,2 54,12" fill="var(--fc-miss)"/></svg>
        <div class="fc-albl">only knows S-901</div>
      </div>
      <div class="fc-node dec miss">
        <div class="fc-t">DSP Match Table</div>
        <div class="fc-s">GET S-901 &rarr; null</div>
      </div>
      <div class="fc-arrow">
        <div class="fc-albl">unknown user</div>
        <svg width="64" height="14" viewBox="0 0 64 14"><line x1="0" y1="7" x2="55" y2="7" stroke="var(--fc-miss)" stroke-width="1.8" stroke-dasharray="4 3"/><polygon points="64,7 54,2 54,12" fill="var(--fc-miss)"/></svg>
        <div class="fc-albl">no link to D-442</div>
      </div>
      <div class="fc-node miss">
        <div class="fc-t">DSP Bidder</div>
        <div class="fc-s"><span class="fc-bad">Fallback: $0.45 CPM</span></div>
      </div>
    </div>
  </div>
  <div class="fc-box">
    <div class="fc-head">
      <div class="fc-title">2. Client-Side Cookie Sync: Browser Bridges Both Domains</div>
      <span class="fc-badge acc">Writes (ex1, S-901) &rarr; D-442</span>
    </div>
    <svg class="fc-svg" viewBox="0 0 720 278">
      <defs>
        <marker id="cs-arr-acc" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-acc)"/></marker>
        <marker id="cs-arr-mut" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-node-b)"/></marker>
      </defs>
      <rect x="16" y="6" width="186" height="44" rx="6" fill="var(--fc-dec)" stroke="var(--fc-dec-b)" stroke-width="1.5"/>
      <text x="109" y="24" class="st-t">User Browser</text>
      <text x="109" y="40" class="st-s">ssp=S-901 | dsp=D-442</text>
      <rect x="274" y="6" width="172" height="44" rx="6" fill="var(--fc-node)" stroke="var(--fc-node-b)" stroke-width="1.5"/>
      <text x="360" y="24" class="st-t">SSP Sync Tag</text>
      <text x="360" y="40" class="st-s">sync.ssp.com</text>
      <rect x="518" y="6" width="186" height="44" rx="6" fill="var(--fc-dec)" stroke="var(--fc-dec-b)" stroke-width="1.5"/>
      <text x="611" y="24" class="st-t">DSP Sync + Match Table</text>
      <text x="611" y="40" class="st-s">sync.dsp.com</text>
      <line x1="109" y1="50" x2="109" y2="268" stroke="var(--fc-line)" stroke-width="1.5" stroke-dasharray="4 4"/>
      <line x1="360" y1="50" x2="360" y2="268" stroke="var(--fc-line)" stroke-width="1.5" stroke-dasharray="4 4"/>
      <line x1="611" y1="50" x2="611" y2="268" stroke="var(--fc-line)" stroke-width="1.5" stroke-dasharray="4 4"/>
      <line x1="109" y1="84" x2="352" y2="84" stroke="var(--fc-acc)" stroke-width="1.8" marker-end="url(#cs-arr-acc)"/>
      <text x="234" y="76" class="st-lbl strong" text-anchor="middle">1. Load SSP tag (Cookie: ssp_uid=S-901)</text>
      <line x1="360" y1="126" x2="117" y2="126" stroke="var(--fc-node-b)" stroke-width="1.6" stroke-dasharray="4 3" marker-end="url(#cs-arr-mut)"/>
      <text x="234" y="118" class="st-lbl" text-anchor="middle">2. Return 1x1 pixel: sync.dsp.com?ssp_uid=S-901</text>
      <rect x="96" y="146" width="528" height="36" rx="6" fill="var(--fc-acc-bg)"/>
      <line x1="109" y1="170" x2="603" y2="170" stroke="var(--fc-acc)" stroke-width="2.2" marker-end="url(#cs-arr-acc)"/>
      <text x="360" y="162" class="st-lbl strong" text-anchor="middle">3. GET sync.dsp.com?ssp_uid=S-901 + auto Cookie: dsp_uid=D-442</text>
      <rect x="506" y="192" width="206" height="30" rx="6" fill="var(--fc-hit-bg)" stroke="var(--fc-hit)" stroke-width="1.4"/>
      <text x="609" y="211" class="st-s" style="fill:var(--fc-hit);font-weight:700;">Save: (ex1, S-901) -&gt; D-442</text>
      <line x1="611" y1="248" x2="117" y2="248" stroke="var(--fc-node-b)" stroke-width="1.6" stroke-dasharray="4 3" marker-end="url(#cs-arr-mut)"/>
      <text x="360" y="240" class="st-lbl" text-anchor="middle">4. 200 OK (1x1 transparent GIF)</text>
    </svg>
  </div>
  <div class="fc-box">
    <div class="fc-head">
      <div class="fc-title">3. After Sync: Next Server-to-Server RTB Auction</div>
      <span class="fc-badge hit">Match Table: S-901 &rarr; D-442 (HIT)</span>
    </div>
    <div class="fc-flow">
      <div class="fc-node">
        <div class="fc-t">SSP Ad Server</div>
        <div class="fc-s">user.id = "S-901"</div>
      </div>
      <div class="fc-arrow">
        <div class="fc-albl">OpenRTB Bid Req</div>
        <svg width="64" height="14" viewBox="0 0 64 14"><line x1="0" y1="7" x2="55" y2="7" stroke="var(--fc-hit)" stroke-width="1.8"/><polygon points="64,7 54,2 54,12" fill="var(--fc-hit)"/></svg>
        <div class="fc-albl">same S-901 ID</div>
      </div>
      <div class="fc-node dec hit">
        <div class="fc-t">DSP Match Table</div>
        <div class="fc-s"><span class="fc-good">S-901 &rarr; D-442</span></div>
      </div>
      <div class="fc-arrow">
        <div class="fc-albl">load segments</div>
        <svg width="64" height="14" viewBox="0 0 64 14"><line x1="0" y1="7" x2="55" y2="7" stroke="var(--fc-hit)" stroke-width="1.8"/><polygon points="64,7 54,2 54,12" fill="var(--fc-hit)"/></svg>
        <div class="fc-albl">cart_abandoner</div>
      </div>
      <div class="fc-node hit">
        <div class="fc-t">DSP Bidder</div>
        <div class="fc-s"><span class="fc-good">Targeted: $4.80 CPM</span></div>
      </div>
    </div>
  </div>
</div>

## Third-Party Cookie Deprecation and Modern Alternatives

Because sync pixels run on publisher domains (`publisher.com`) while making requests to `ssp.com` and `dsp.com`, those cookies are **third-party cookies**. Browsers such as Safari (ITP) and Firefox (ETP) already block third-party cookies by default, which causes the browser to strip the `Cookie` header during the sync request and makes traditional cookie sync fail.

To adapt, the industry is shifting toward:
- **Universal / First-Party IDs (UID2, ID5, SharedID):** deterministic or probabilistic IDs derived from authenticated first-party signals (such as hashed emails) and passed in OpenRTB `user.eids`.
- **Seller-Defined Audiences (SDA):** publishers classify users into standard taxonomy segments using their own first-party data and pass segment IDs directly in the bid request, without exposing cross-site user IDs.
- **Contextual Targeting:** bidding based on page content and signals in the bid request rather than cross-site user identity.
