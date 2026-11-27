# Custom Routing

> **Disclaimer:** All numbers and examples in this article describe abstract ideas. They are not exact facts about any real system.

A RTB system handles 10,000 active campaigns, is horizontally scalable, we can add more compute nodes to handle more load. But scaling campaign capacity revealed a real problem: the more we scaled, the worse our match rate got.

## The Problem: Campaigns Are Spread Thin

Matching a bid request to a campaign is CPU-heavy. For each incoming bid request, a node must check eligibility across every campaign: targeting rules, budget limits, frequency caps, and more. A single node cannot handle 10,000 campaigns at full traffic, so we distribute campaigns across nodes.

Each campaign is distributed across 3 of the 10 nodes (to increase visibility). That means each node holds about 3,000 campaigns:

```text
Total campaigns: 10,000
Nodes: 10
Replicas per campaign: 3
Campaigns per node: 10,000 × 3 / 10 = 3,000
```

Incoming bid requests are routed to one node. That node only "sees" its 3,000 campaigns. If the right campaign for this request lives on one of the other 7 nodes, we waste that request

As we added more nodes to scale capacity, campaigns were spread even thinner across them. The match rate got worse. This is a fundamental issue with round-robin routing. The load balancer distributes requests evenly across nodes with no awareness of which campaigns each node holds, so no node has visibility of all campaigns




The diagrams below compare round-robin routing (top) against the custom Go reverse proxy with Redis candidate lookups and readiness checks (bottom).

<div class="fc-stack">
  <div class="fc-box">
    <div class="fc-head">
      <div class="fc-title">1. Before: Blind Round-Robin Routing</div>
      <span class="fc-badge miss">2 of 6 nodes hold Camp A (~33% match, ~67% wasted)</span>
    </div>
    <svg class="fc-svg" viewBox="0 0 720 184">
      <defs>
        <marker id="cr-arr-mut" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-node-b)"/></marker>
        <marker id="cr-arr-miss" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-miss)"/></marker>
        <marker id="cr-arr-hit" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-hit)"/></marker>
      </defs>
      <rect x="10" y="69" width="124" height="46" rx="6" fill="var(--fc-node)" stroke="var(--fc-node-b)" stroke-width="1.5"/>
      <text x="72" y="89" class="st-t">Bid Request</text>
      <text x="72" y="104" class="st-s">for Campaign A</text>
      <line x1="134" y1="92" x2="188" y2="92" stroke="var(--fc-node-b)" stroke-width="1.6" marker-end="url(#cr-arr-mut)"/>
      <rect x="196" y="69" width="144" height="46" rx="6" fill="var(--fc-dec)" stroke="var(--fc-dec-b)" stroke-width="1.5"/>
      <text x="268" y="89" class="st-t">Load Balancer</text>
      <text x="268" y="104" class="st-s">round-robin (blind)</text>
      <line x1="340" y1="84" x2="500" y2="22" stroke="var(--fc-miss)" stroke-width="1.4" stroke-dasharray="4 3" marker-end="url(#cr-arr-miss)"/>
      <line x1="340" y1="88" x2="500" y2="50" stroke="var(--fc-hit)" stroke-width="1.8" marker-end="url(#cr-arr-hit)"/>
      <line x1="340" y1="91" x2="500" y2="78" stroke="var(--fc-miss)" stroke-width="1.4" stroke-dasharray="4 3" marker-end="url(#cr-arr-miss)"/>
      <line x1="340" y1="94" x2="500" y2="106" stroke="var(--fc-miss)" stroke-width="1.4" stroke-dasharray="4 3" marker-end="url(#cr-arr-miss)"/>
      <line x1="340" y1="98" x2="500" y2="134" stroke="var(--fc-hit)" stroke-width="1.8" marker-end="url(#cr-arr-hit)"/>
      <line x1="340" y1="102" x2="500" y2="162" stroke="var(--fc-miss)" stroke-width="1.4" stroke-dasharray="4 3" marker-end="url(#cr-arr-miss)"/>
      <rect x="508" y="11" width="202" height="22" rx="4" fill="var(--fc-node)" stroke="var(--fc-node-b)" stroke-width="1.3"/>
      <text x="609" y="25" class="st-s">Node 1 (other camps: wasted)</text>
      <rect x="508" y="39" width="202" height="22" rx="4" fill="var(--fc-hit-bg)" stroke="var(--fc-hit)" stroke-width="1.6"/>
      <text x="609" y="53" class="st-s" style="fill:var(--fc-hit);font-weight:700;">Node 2 (has Camp A: match)</text>
      <rect x="508" y="67" width="202" height="22" rx="4" fill="var(--fc-node)" stroke="var(--fc-node-b)" stroke-width="1.3"/>
      <text x="609" y="81" class="st-s">Node 3 (other camps: wasted)</text>
      <rect x="508" y="95" width="202" height="22" rx="4" fill="var(--fc-node)" stroke="var(--fc-node-b)" stroke-width="1.3"/>
      <text x="609" y="109" class="st-s">Node 4 (other camps: wasted)</text>
      <rect x="508" y="123" width="202" height="22" rx="4" fill="var(--fc-hit-bg)" stroke="var(--fc-hit)" stroke-width="1.6"/>
      <text x="609" y="137" class="st-s" style="fill:var(--fc-hit);font-weight:700;">Node 5 (has Camp A: match)</text>
      <rect x="508" y="151" width="202" height="22" rx="4" fill="var(--fc-node)" stroke="var(--fc-node-b)" stroke-width="1.3"/>
      <text x="609" y="165" class="st-s">Node 6 (other camps: wasted)</text>
    </svg>
  </div>
  <div class="fc-box">
    <div class="fc-head">
      <div class="fc-title">2. After: Custom Go Reverse Proxy + Redis + Readiness Check</div>
      <span class="fc-badge hit">Routes only to ready candidate nodes (+30% match rate)</span>
    </div>
    <svg class="fc-svg" viewBox="0 0 720 206">
      <defs>
        <marker id="cr2-arr-acc" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-acc)"/></marker>
        <marker id="cr2-arr-hit" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-hit)"/></marker>
        <marker id="cr2-arr-miss" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-miss)"/></marker>
      </defs>
      <rect x="10" y="104" width="124" height="46" rx="6" fill="var(--fc-node)" stroke="var(--fc-node-b)" stroke-width="1.5"/>
      <text x="72" y="124" class="st-t">Bid Request</text>
      <text x="72" y="139" class="st-s">for Campaign A</text>
      <line x1="134" y1="127" x2="180" y2="127" stroke="var(--fc-acc)" stroke-width="1.8" marker-end="url(#cr2-arr-acc)"/>
      <rect x="188" y="18" width="166" height="40" rx="6" fill="var(--fc-acc-bg)" stroke="var(--fc-acc)" stroke-width="1.5"/>
      <text x="271" y="35" class="st-t">Redis Routing Map</text>
      <text x="271" y="49" class="st-s">Camp A -&gt; [Node 2, Node 5]</text>
      <line x1="271" y1="100" x2="271" y2="66" stroke="var(--fc-acc)" stroke-width="1.6" stroke-dasharray="4 3" marker-end="url(#cr2-arr-acc)"/>
      <text x="280" y="86" class="st-lbl" text-anchor="start">lookup (~2ms)</text>
      <rect x="188" y="100" width="166" height="54" rx="6" fill="var(--fc-dec)" stroke="var(--fc-hit)" stroke-width="1.8"/>
      <text x="271" y="122" class="st-t">Go Reverse Proxy</text>
      <text x="271" y="138" class="st-s">pick ready candidate</text>
      <line x1="354" y1="118" x2="500" y2="54" stroke="var(--fc-hit)" stroke-width="2.2" marker-end="url(#cr2-arr-hit)"/>
      <text x="424" y="75" class="st-lbl strong" text-anchor="middle" style="fill:var(--fc-hit);">routed</text>
      <line x1="354" y1="132" x2="500" y2="144" stroke="var(--fc-miss)" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#cr2-arr-miss)"/>
      <text x="428" y="156" class="st-lbl" text-anchor="middle" style="fill:var(--fc-miss);">skipped (0 camps)</text>
      <rect x="508" y="12" width="202" height="22" rx="4" fill="var(--fc-node)" stroke="var(--fc-line)" stroke-width="1.2" opacity="0.5"/>
      <text x="609" y="26" class="st-s" opacity="0.55">Node 1 (bypassed)</text>
      <rect x="508" y="42" width="202" height="24" rx="4" fill="var(--fc-hit-bg)" stroke="var(--fc-hit)" stroke-width="1.8"/>
      <text x="609" y="57" class="st-s" style="fill:var(--fc-hit);font-weight:700;">Node 2 (ready, has Camp A)</text>
      <rect x="508" y="74" width="202" height="22" rx="4" fill="var(--fc-node)" stroke="var(--fc-line)" stroke-width="1.2" opacity="0.5"/>
      <text x="609" y="88" class="st-s" opacity="0.55">Node 3 (bypassed)</text>
      <rect x="508" y="104" width="202" height="22" rx="4" fill="var(--fc-node)" stroke="var(--fc-line)" stroke-width="1.2" opacity="0.5"/>
      <text x="609" y="118" class="st-s" opacity="0.55">Node 4 (bypassed)</text>
      <rect x="508" y="134" width="202" height="24" rx="4" fill="var(--fc-miss-bg)" stroke="var(--fc-miss)" stroke-width="1.5" stroke-dasharray="4 3"/>
      <text x="609" y="149" class="st-s" style="fill:var(--fc-miss);font-weight:700;">Node 5 (restarting: skipped)</text>
      <rect x="508" y="166" width="202" height="22" rx="4" fill="var(--fc-node)" stroke="var(--fc-line)" stroke-width="1.2" opacity="0.5"/>
      <text x="609" y="180" class="st-s" opacity="0.55">Node 6 (bypassed)</text>
    </svg>
  </div>
</div>

## The Solution: A Custom Reverse Proxy

We built a reverse proxy that sits in front of the compute nodes. Instead of round-robin routing, it routes each bid request to the node most likely to have a matching campaign. The proxy does not run the full filtering logic, that is too CPU-heavy. Instead, it applies a small number of fast, lightweight filter, the goal is to remove clearly wrong nodes and increase the probability that a bid request lands on a node with a matching campaign


We built this in Go using the standard `net/http/httputil.ReverseProxy` package with custom routing logic, pre-computed routing data is stored in Redis. We store this data in Redis instead of Go's memory, because keeping millions of entries in a `map[string]string` inside a Go process puts heavy pressure on the garbage collector. Go's GC must scan every pointer in the map on every cycle, which causes periodic CPU spikes. Moving the data to Redis removes it from Go's heap entirely. We covered this issue in detail in [Large Maps Are Bad for Go GC](./large-maps-are-bad-for-go-gc.md), which we discovered while building this proxy.

## How the Routing Works

When a bid request arrives at the proxy:

1. Read key attributes from the request (e.g. userID)
2. Look up those attributes in Redis to retrieve the pre-computed list of candidate nodes
3. Randomly pick one node from that list and forward the request

We only apply fast filter checks, the ones with high selectivity and low compute cost. The full filtering still happens on the compute node


## Upstream Health Checks

At first, we only checked whether upstream nodes were alive. If a node stopped responding to health checks, we removed it from the routing pool. Then we found that when a node crashes and restarts, it comes back online healthy but has no active campaigns yet because it has not finished loading its campaign data. This becomes a problem when the proxy uses least request routing. An empty node responds to requests very fast because it has nothing to check, so it always appears to have the fewest in-flight requests. The proxy keeps sending it more traffic, which all result in no bid

We then exposed an API endpoint that returns its current active campaign count, the proxy checks this count. If it is zero (or below a minimum threshold), the node is skipped from the routing pool until it is ready


## Results and Trade-offs

After deploying the custom routing proxy, our match rate increased by around **30%**. The trade-off is added latency. The proxy needs to query Redis and run routing logic before forwarding. This adds around **5ms** to each request, which is acceptable in our systems


## Key Takeaways

1. **Do lightweight filtering at the proxy layer.** Running full filtering at the proxy is too expensive. A few fast checks are enough to make better routing decisions
2. **Healthy does not mean ready.** A node that just restarted can appear healthy but have no data. Check application-level readiness, not just network-level liveness
