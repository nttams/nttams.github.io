# More Threads Can Harm Your Performance

**TL;DR:** By reducing the number of worker threads and unblocking our main event loop in a C++ Reactor-pattern system, we improved overall performance and downgraded our compute node from 36 cores to 16 cores. Across a deployment of 50 instances, this reduced our cluster from 1800 cores down to just 800 cores.

## Introduction
In RTB (real time bidding) DSP (demand side platform) system, things move fast, usually the server must respond in 100ms. If it takes too long, it loses the auction.

I used to work on a RTB DSP system built with [RTBKit](https://github.com/rtbkit/rtbkit), a fast C++ bidding engine. RTBKit is very powerful, but it has some tricky parts. Once, to handle more traffic, I simply added more worker threads. I thought using more CPU cores would mean more speed. But the opposite happened: our system became much slower.

This post explains why spinning up too many threads in a Reactor-pattern system can be bad, and how fixing it allowed us to improve performance significantly.

## RTBKit Architecture
RTBKit uses a mix of thread pools and an event loop to process requests. The Event Loop sits in the center and routes messages between the different components. Here is a simple view of the system.

The two diagrams below contrast both setups: 36 worker threads overwhelming the single event loop (top) versus 16 worker threads feeding a clean, route-only event loop (bottom).

<div class="fc-stack">
  <div class="fc-box">
    <div class="fc-head">
      <div class="fc-title">1. Before: 36 Worker Threads + Logging in Event Loop</div>
      <span class="fc-badge miss">1,800 cores total &rarr; 100% Event Loop CPU &amp; timeouts</span>
    </div>
    <svg class="fc-svg" viewBox="0 0 720 176">
      <defs>
        <marker id="mt1-arr-miss" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-miss)"/></marker>
        <marker id="mt1-arr-mut" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-node-b)"/></marker>
      </defs>
      <rect x="8" y="54" width="94" height="48" rx="6" fill="var(--fc-node)" stroke="var(--fc-node-b)" stroke-width="1.5"/>
      <text x="55" y="75" class="st-t">Ad Exchange</text>
      <text x="55" y="90" class="st-s">bid requests</text>
      <line x1="102" y1="78" x2="130" y2="78" stroke="var(--fc-node-b)" stroke-width="1.6" marker-end="url(#mt1-arr-mut)"/>
      <rect x="138" y="42" width="136" height="72" rx="6" fill="var(--fc-miss-bg)" stroke="var(--fc-miss)" stroke-width="1.6"/>
      <text x="206" y="65" class="st-t">Exchange Workers</text>
      <text x="206" y="81" class="st-s" style="fill:var(--fc-miss);font-weight:700;">36 threads (flood)</text>
      <text x="206" y="96" class="st-s">parse + match</text>
      <line x1="274" y1="78" x2="324" y2="78" stroke="var(--fc-miss)" stroke-width="2.6" marker-end="url(#mt1-arr-miss)"/>
      <text x="299" y="70" class="st-lbl" text-anchor="middle" style="fill:var(--fc-miss);">flood</text>
      <rect x="332" y="40" width="144" height="76" rx="6" fill="var(--fc-dec)" stroke="var(--fc-miss)" stroke-width="2.2"/>
      <text x="404" y="63" class="st-t">Single Event Loop</text>
      <text x="404" y="79" class="st-s" style="fill:var(--fc-miss);font-weight:700;">100% CPU (saturated)</text>
      <text x="404" y="95" class="st-s">+ logging / formatting</text>
      <rect x="342" y="130" width="124" height="10" rx="4" fill="var(--fc-node)" stroke="var(--fc-line)"/>
      <rect x="343" y="131" width="112" height="8" rx="3" fill="var(--fc-miss)"/>
      <text x="404" y="156" class="st-s" style="fill:var(--fc-miss);">inbox queue: backed up</text>
      <line x1="476" y1="64" x2="514" y2="44" stroke="var(--fc-node-b)" stroke-width="1.5" marker-end="url(#mt1-arr-mut)"/>
      <line x1="514" y1="54" x2="476" y2="74" stroke="var(--fc-node-b)" stroke-width="1.4" stroke-dasharray="3 3" marker-end="url(#mt1-arr-mut)"/>
      <line x1="476" y1="90" x2="514" y2="110" stroke="var(--fc-node-b)" stroke-width="1.5" marker-end="url(#mt1-arr-mut)"/>
      <line x1="514" y1="100" x2="476" y2="82" stroke="var(--fc-node-b)" stroke-width="1.4" stroke-dasharray="3 3" marker-end="url(#mt1-arr-mut)"/>
      <rect x="522" y="22" width="102" height="42" rx="6" fill="var(--fc-node)" stroke="var(--fc-node-b)" stroke-width="1.5"/>
      <text x="573" y="40" class="st-t">Augmenters</text>
      <text x="573" y="54" class="st-s">enrich (I/O)</text>
      <rect x="522" y="92" width="102" height="42" rx="6" fill="var(--fc-node)" stroke="var(--fc-node-b)" stroke-width="1.5"/>
      <text x="573" y="110" class="st-t">Bidders</text>
      <text x="573" y="124" class="st-s">score &amp; bid</text>
      <line x1="624" y1="113" x2="646" y2="88" stroke="var(--fc-miss)" stroke-width="1.6" marker-end="url(#mt1-arr-miss)"/>
      <rect x="652" y="54" width="60" height="48" rx="6" fill="var(--fc-miss-bg)" stroke="var(--fc-miss)" stroke-width="1.6"/>
      <text x="682" y="75" class="st-t">Result</text>
      <text x="682" y="90" class="st-s" style="fill:var(--fc-miss);font-weight:700;">timeout</text>
    </svg>
  </div>
  <div class="fc-box">
    <div class="fc-head">
      <div class="fc-title">2. After: 16 Worker Threads + Route-Only Event Loop</div>
      <span class="fc-badge hit">800 cores total &rarr; ~55% Event Loop CPU &amp; &lt;100ms</span>
    </div>
    <svg class="fc-svg" viewBox="0 0 720 176">
      <defs>
        <marker id="mt2-arr-hit" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-hit)"/></marker>
        <marker id="mt2-arr-mut" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,1 L9,5 L0,9 z" fill="var(--fc-node-b)"/></marker>
      </defs>
      <rect x="8" y="54" width="94" height="48" rx="6" fill="var(--fc-node)" stroke="var(--fc-node-b)" stroke-width="1.5"/>
      <text x="55" y="75" class="st-t">Ad Exchange</text>
      <text x="55" y="90" class="st-s">bid requests</text>
      <line x1="102" y1="78" x2="130" y2="78" stroke="var(--fc-node-b)" stroke-width="1.6" marker-end="url(#mt2-arr-mut)"/>
      <rect x="138" y="42" width="136" height="72" rx="6" fill="var(--fc-acc-bg)" stroke="var(--fc-acc)" stroke-width="1.6"/>
      <text x="206" y="65" class="st-t">Exchange Workers</text>
      <text x="206" y="81" class="st-s" style="fill:var(--fc-acc);font-weight:700;">16 threads (balanced)</text>
      <text x="206" y="96" class="st-s">parse + match + log</text>
      <line x1="274" y1="78" x2="324" y2="78" stroke="var(--fc-hit)" stroke-width="2" marker-end="url(#mt2-arr-hit)"/>
      <text x="299" y="70" class="st-lbl" text-anchor="middle" style="fill:var(--fc-hit);">steady</text>
      <rect x="332" y="40" width="144" height="76" rx="6" fill="var(--fc-dec)" stroke="var(--fc-hit)" stroke-width="2.2"/>
      <text x="404" y="63" class="st-t">Single Event Loop</text>
      <text x="404" y="79" class="st-s" style="fill:var(--fc-hit);font-weight:700;">~55% CPU (healthy)</text>
      <text x="404" y="95" class="st-s">route messages only</text>
      <rect x="342" y="130" width="124" height="10" rx="4" fill="var(--fc-node)" stroke="var(--fc-line)"/>
      <rect x="343" y="131" width="20" height="8" rx="3" fill="var(--fc-hit)"/>
      <text x="404" y="156" class="st-s" style="fill:var(--fc-hit);">inbox queue: near empty</text>
      <line x1="476" y1="64" x2="514" y2="44" stroke="var(--fc-node-b)" stroke-width="1.5" marker-end="url(#mt2-arr-mut)"/>
      <line x1="514" y1="54" x2="476" y2="74" stroke="var(--fc-node-b)" stroke-width="1.4" stroke-dasharray="3 3" marker-end="url(#mt2-arr-mut)"/>
      <line x1="476" y1="90" x2="514" y2="110" stroke="var(--fc-node-b)" stroke-width="1.5" marker-end="url(#mt2-arr-mut)"/>
      <line x1="514" y1="100" x2="476" y2="82" stroke="var(--fc-node-b)" stroke-width="1.4" stroke-dasharray="3 3" marker-end="url(#mt2-arr-mut)"/>
      <rect x="522" y="22" width="102" height="42" rx="6" fill="var(--fc-node)" stroke="var(--fc-node-b)" stroke-width="1.5"/>
      <text x="573" y="40" class="st-t">Augmenters</text>
      <text x="573" y="54" class="st-s">enrich (I/O)</text>
      <rect x="522" y="92" width="102" height="42" rx="6" fill="var(--fc-node)" stroke="var(--fc-node-b)" stroke-width="1.5"/>
      <text x="573" y="110" class="st-t">Bidders</text>
      <text x="573" y="124" class="st-s">score &amp; bid</text>
      <line x1="624" y1="113" x2="646" y2="88" stroke="var(--fc-hit)" stroke-width="1.8" marker-end="url(#mt2-arr-hit)"/>
      <rect x="652" y="54" width="60" height="48" rx="6" fill="var(--fc-hit-bg)" stroke="var(--fc-hit)" stroke-width="1.6"/>
      <text x="682" y="75" class="st-t">Result</text>
      <text x="682" y="90" class="st-s" style="fill:var(--fc-hit);font-weight:700;">&lt;100ms</text>
    </svg>
  </div>
</div>


- **Exchange workers:** These are the main workers, they receive the HTTP bid request, parse the JSON, and match the bid request against a large number of campaigns. This is very CPU-intensive work.
- **Event Loop:** The exchange worker thread finishes and sends a message to a queue. The event loop picks it up and routes it to the augmenter threads.
- **Augmenters:** Add extra data to the request. IO-bound work.
- **Bidders:** Decide if they want to bid or not. IO-bound work.
- **Send Response:** The response routes back through the event loop to the exchange worker threads, which send it back to the ad exchange.

## The Reactor Pattern and the Event Loop
In this system, components don't call each other directly. They talk using queues. To tell another component that a message is ready, they use a single event loop. This is the Reactor Pattern. When a worker pushes a message to the queue, it wakes up the single event loop thread. The event loop reads the message and routes it to the right place.

This is a good design, but there is one weak spot: **the single event loop thread**. All messages must go through this one thread.

## The Problem: adding too many threads
Our traffic was growing and requests started to timeout. Our server had 36 CPU cores per instance, so we thought: "We should add more exchange worker threads to utilize all these cores." We increased our worker threads to match the available cores. We hoped the system would handle more requests.

**Results**: CPU usage got higher (which was expected, more cores joined the party), but request timeouts increased.

How could adding more workers make the system slower?

## Debugging the Issue
We checked what the CPU was doing (with htop). Because you can set names for threads, we could see that the event loop thread was overloaded at maximum CPU. We added too many worker threads, so they were all parsing requests, matching campaigns, and sending messages to the event loop at the same time. The single event loop could not read and route messages fast enough

## How We Fixed It

### Fix 1: Remove work from the event loop

The Event Loop was running hot. In a Reactor pattern, we know the event loop should only route events, not actually do any work. So we hunted for any work inside the event loop. And we found that there were some "slightly slow" tasks, such as logging and data formatting, like this:

```cpp
void EventLoop::dispatch(Message msg) {
    std::string logMsg = formatMetric(msg); 
    logger.log(logMsg);
    targetQueue.push(msg);
}
```

These things only take a little time, but workers thread are pushing the event loop hard, so it adds up. We moved these non-critical work out of the event loop into the worker threads. After this change, performance slightly improved, which proved our point and built confidence a bit.

### Fix 2: Reduce the worker threads
Then we scaled down the thread pool based on what the event loop could handle, more threads are not always better. We must match the thread count to our system's architectural bottlenecks. We tested multiple configurations. By reducing the number of workers, the event loop had less pressure, and the system became noticeably faster. We discovered the sweet spot was using only **16 cores instead of 36 cores** per instance. Across our deployment of 50 instances, this reduced our total footprint from **1800 cores back down to 800 cores**, while maintaining better latency and higher throughput

## Takeaways

- **Thread tuning: More is not always better**. Always test and find the best configuration for your system.
- **Event loop design: Keep it fast**. The event loop is only to route events. Never put even slightly slow code inside it.
