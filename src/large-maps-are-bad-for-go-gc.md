# Large Maps Are Bad for Go GC

## How Go GC Works

Go uses a concurrent mark-and-sweep garbage collector. During every GC cycle, the runtime has to figure out which objects in memory are still being used (live) and which can be safely thrown away. It does this in two main phases:

1. **Mark phase**: The GC starts from "roots" (like global variables and stack variables) and traces every pointer it can find. If it finds a pointer to an object, it marks that object as "alive". It keeps following pointers from object to object until everything reachable is marked.
2. **Sweep phase**: The GC goes through memory and reclaims any space occupied by objects that were not marked as alive.

The critical thing to understand here is that **the cost of the mark phase scales with the number of pointers it has to scan, not the raw number of bytes in memory**. 

If you have a 1 Gigabyte array of pure bytes (`[]byte`), the GC looks at it, sees there are zero pointers inside, and moves on immediately. It takes almost zero time. 
But if you allocate 1 Gigabyte of small objects linked together by millions of pointers, the GC has to chase down every single one of those pointers. That takes a lot of CPU cycles and pauses your application.

This is a well-known issue in the Go community: [runtime: Large maps cause significant GC pauses](https://github.com/golang/go/issues/9477)


## Large Map in Go

Let's look at `map[string]string`. When you create a map with millions of entries, you might think you are just storing keys and values. But under the hood, a Go map is a complex hash table.

A `map[string]string` contains:
- A pointer to the internal `hmap` struct (the header).
- Pointers to an array of buckets. Each bucket holds up to 8 key-value pairs.
- Overflow buckets, which are linked lists of extra buckets if there are collisions. 
- For each entry in the map, there is a key and a value.

A `string` in Go is not just a blob of text. Under the hood, a `string` is a struct containing two things: a pointer to the actual underlying byte array, and an integer for the length.

So, if you have a `map[string]string` with 10 million entries, you do not just have 10 million items. You have:
- Millions of internal bucket pointers.
- 10 million pointers for the keys (the string headers).
- 10 million pointers for the values.

That is over 20 million individual pointers! During every single GC cycle, the Go standard garbage collector must scan all of them.


Even if you never modify the map, the GC does not know that. It has to scan the whole thing every time to make sure memory is still reachable

## The case: The high-traffic HTTP reverse proxy

I once worked on an HTTP reverse proxy service written in Go. Its job was to apply custom routing logic, mapping incoming requests to correct upstream services. I describe the routing system in detail in [Custom Routing](./custom-routing.md). This GC issue is one of the things I ran into while building it:
- We ran 10 nodes, each with 4 CPU cores.
- Each processes ~4,000 queries per second (QPS), payload is ~3KB JSON

To make routing fast, we decided to load all the routing rules into a `map[string]string` when the process started. It worked beautifully at first. But over time as the routing rule set grew, and things got weird. We noticed periodic CPU spikes across the nodes. At first, the Prometheus monitoring charts looked okay because metrics were averaged over a 5-minute interval, which smoothed out the spikes

Then I used `pprof` to see where the CPU time was going. I expected to see JSON parsing taking up the time. Instead, I saw `runtime.gcDrainMarkWorker` and `runtime.gcDrainMarkWorkerIdle` dominating the CPU profile. The GC was working overtime just to check a large map what would never run out of scope

The two diagrams below contrast both designs: Go's GC mark scanner stalling requests while scanning 20M+ pointers in an in-memory map (top) versus moving the routing rules out of Go's heap into Redis (bottom).

<div class="fc-stack">
  <div class="fc-box">
    <div class="fc-head">
      <div class="fc-title">1. Before: In-Memory map[string]string on Go Heap</div>
      <span class="fc-badge miss">20M+ pointers &rarr; GC mark spikes &gt;300ms</span>
    </div>
    <div class="fc-flow">
      <div class="fc-node">
        <div class="fc-t">Incoming HTTP</div>
        <div class="fc-s">4,000 QPS / node</div>
      </div>
      <div class="fc-arrow">
        <svg width="40" height="14" viewBox="0 0 40 14"><line x1="0" y1="7" x2="31" y2="7" stroke="var(--fc-miss)" stroke-width="1.8"/><polygon points="40,7 30,2 30,12" fill="var(--fc-miss)"/></svg>
      </div>
      <div class="fc-node miss">
        <div class="fc-t">Go Proxy Process</div>
        <div class="fc-s"><span class="fc-bad">STALLED during GC mark</span></div>
      </div>
      <div class="fc-arrow">
        <div class="fc-albl">scans heap</div>
        <svg width="46" height="14" viewBox="0 0 46 14"><line x1="0" y1="7" x2="37" y2="7" stroke="var(--fc-fly)" stroke-width="1.8" stroke-dasharray="4 3"/><polygon points="46,7 36,2 36,12" fill="var(--fc-fly)"/></svg>
      </div>
      <div class="fc-node dec fly">
        <div class="fc-t">Go Heap Map</div>
        <div class="fc-s"><span class="fc-fly">10M entries = 20M+ ptrs</span></div>
      </div>
      <div class="fc-arrow">
        <svg width="40" height="14" viewBox="0 0 40 14"><line x1="0" y1="7" x2="31" y2="7" stroke="var(--fc-miss)" stroke-width="1.8"/><polygon points="40,7 30,2 30,12" fill="var(--fc-miss)"/></svg>
      </div>
      <div class="fc-node miss">
        <div class="fc-t">Upstream</div>
        <div class="fc-s"><span class="fc-bad">latency spikes &gt;300ms</span></div>
      </div>
    </div>
    <div class="fc-note"><b>Why it stalls:</b> Every GC cycle must chase all bucket, key, and value pointers inside <code>map[string]string</code> across all 10 Go nodes, even when the rules never change.</div>
  </div>
  <div class="fc-box">
    <div class="fc-head">
      <div class="fc-title">2. After: Routing Rules Moved Off-Heap to Shared Redis</div>
      <span class="fc-badge hit">Tiny Go heap &rarr; steady &lt;10ms</span>
    </div>
    <div class="fc-flow">
      <div class="fc-node">
        <div class="fc-t">Incoming HTTP</div>
        <div class="fc-s">4,000 QPS / node</div>
      </div>
      <div class="fc-arrow">
        <svg width="40" height="14" viewBox="0 0 40 14"><line x1="0" y1="7" x2="31" y2="7" stroke="var(--fc-hit)" stroke-width="1.8"/><polygon points="40,7 30,2 30,12" fill="var(--fc-hit)"/></svg>
      </div>
      <div class="fc-node hit">
        <div class="fc-t">Go Proxy Process</div>
        <div class="fc-s"><span class="fc-good">tiny heap (~0 map ptrs)</span></div>
      </div>
      <div class="fc-arrow">
        <div class="fc-albl">~1-2ms</div>
        <svg width="46" height="14" viewBox="0 0 46 14"><line x1="0" y1="7" x2="37" y2="7" stroke="var(--fc-acc)" stroke-width="1.8" stroke-dasharray="4 3"/><polygon points="46,7 36,2 36,12" fill="var(--fc-acc)"/></svg>
      </div>
      <div class="fc-node dec acc">
        <div class="fc-t">Shared Redis</div>
        <div class="fc-s">1 copy for all 10 nodes</div>
      </div>
      <div class="fc-arrow">
        <svg width="40" height="14" viewBox="0 0 40 14"><line x1="0" y1="7" x2="31" y2="7" stroke="var(--fc-hit)" stroke-width="1.8"/><polygon points="40,7 30,2 30,12" fill="var(--fc-hit)"/></svg>
      </div>
      <div class="fc-node hit">
        <div class="fc-t">Upstream</div>
        <div class="fc-s"><span class="fc-good">steady &lt;10ms</span></div>
      </div>
    </div>
    <div class="fc-note"><b>Why it stays flat:</b> Removing the map from Go's heap eliminates mark-phase pauses and cuts cluster RAM from 10 duplicated copies down to 1 shared Redis dataset.</div>
  </div>
</div>


### Reproducing the Issue

To prove this was the root cause, I wrote a simple script to benchmark the GC pause time with different map sizes. 

```go
package main

import (
	"fmt"
	"runtime"
	"time"
)

func run(n int) {
	// Pre-allocate the map to avoid resizing cost during setup
	routes := make(map[string]string, n)

	// Populate the map with n items
	for i := range n {
		routes[fmt.Sprintf("key-%d", i)] = fmt.Sprintf("value-%d", i)
	}

	const runs = 10
	var totalPause time.Duration
	
	// Trigger GC manually and measure how long it takes
	for range runs {
		start := time.Now()
		runtime.GC()
		pause := time.Since(start)
		totalPause += pause
	}

	avgMs := float64(totalPause.Milliseconds()) / float64(runs)
	fmt.Printf("n=%d | avg GC pause=%.3fms\n", n, avgMs)

	// Prevent the map from being garbage collected by compiler optimization
	_ = routes["key-0"] 
}

func main() {
	run(1_000_000)
	run(10_000_000)
	run(20_000_000)
}
```

Running this script gave very clear results:

```text
% go run ./...
n=1000000 | avg GC pause=10.200ms
n=10000000 | avg GC pause=103.300ms
n=20000000 | avg GC pause=342.600ms
```

As you can see, the GC pause time grows linearly with the number of items in the map. A 342ms pause in a system that requires sub-100ms latency is an absolute disaster.

And here's the real flame chart:
![GC CPU usage before optimization](../go_gc_before.jpeg)


## Finding a Solution

### Approach 1: Off-Heap Caching Libraries
I considered using libraries like `BigCache` or `FreeCache`. These libraries avoid GC overhead by allocating large byte arrays (which have no pointers) and managing the memory layout themselves

### Approach 2: External Store (Redis)
Instead of keeping the data in memory, why not move it out of the Go process entirely? Redis is built exactly for this use case. By moving the routing rules to Redis, we would completely remove the data from Go's memory space, freeing the GC.

## We go with Redis

Both solutions sound good, and we decided to go with Redis. Because it also reduce whole system memory. The Redis design is shown in the bottom panel of the diagram above.


![GC CPU usage after optimization](../go_gc_after.jpeg)

The results:
- GC pauses dropped significantly
- Overall RAM usage decreased: Instead of keeping duplicated data across 10 Go nodes, we kept a copy in Redis. This saved us a lot of infra cost
- Latency trade-off: Redis adds ~1-2 milliseconds, which is acceptable


## Takeaways:
- Profile early and often
- Avoid large maps with pointers
- Consider external stores
