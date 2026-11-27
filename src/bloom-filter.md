# Bloom Filter

## The Membership Problem

In high-throughput backend systems, we constantly ask a simple question: **is key `x` in this set?**

Examples show up everywhere:
- Checking whether a user ID belongs to a suppression list or retargeting pool before querying Redis or BigTable
- Checking whether a URL has already been crawled

A standard hash set answers this with 100% accuracy in O(1) time. The problem is memory. Storing 10 million 16-byte string keys in a standard hash map can easily take over 1 GB of RAM once you include map buckets, string headers, and alignment overhead.

If we only need to filter out definite misses cheaply before hitting a slower downstream store, we can trade a small, controlled false positive rate for a massive reduction in memory. That is what a **Bloom filter** does.

## How a Bloom Filter Works

A Bloom filter is a space-efficient probabilistic data structure made of two parts:
1. A **bit array** of `m` bits, all initialized to `0`.
2. `k` independent **hash functions**, each mapping any input key to an index in `[0, m - 1]`.

It supports two core operations:

### Insert(`x`)
Run `x` through all `k` hash functions to get `k` positions: `h1(x), h2(x), ..., hk(x)`. Set the bit at each of those positions to `1`. If a bit is already `1`, leave it as `1`.

### Query(`x`)
Run `x` through the same `k` hash functions and inspect the `k` bits:
- **If any bit is `0`:** `x` is **definitely not** in the set. If it had been inserted, all `k` of its bits would be `1`. False negatives are impossible.
- **If all `k` bits are `1`:** `x` is **probably** in the set. It might truly have been inserted, or those `k` bits might have been set individually by other inserted keys. That second case is a **false positive**.

```text
Bit array (m = 16), k = 3

Insert("user_1") -> h = [2, 7, 13]   -> set bits 2, 7, 13 to 1
Insert("user_2") -> h = [4, 7, 11]   -> set bits 4, 7, 11 to 1  (bit 7 overlaps)

Query("user_9")  -> h = [2, 9, 13]   -> bit 9 is 0  -> DEFINITELY NOT in set
Query("user_8")  -> h = [2, 4, 11]   -> all 1s!     -> FALSE POSITIVE (set by user_1 + user_2)
```

### Why You Cannot Delete

A standard Bloom filter does not support deletion. In the example above, both `user_1` and `user_2` set bit `7`. If we tried to delete `user_1` by flipping bits `2`, `7`, and `13` back to `0`, we would break lookups for `user_2` and introduce false negatives.

When deletions are required, systems use a **Counting Bloom Filter** (replacing each bit with a small counter, such as 4 bits per slot, at 4x the memory cost) or a **Cuckoo Filter**.

## Step-by-Step Walkthrough

The four static snapshots below trace the exact 16-bit Bloom filter (`m = 16, k = 3`) from the example above: inserting `user_1` and `user_2`, then querying a True Positive, a True Negative (`0` bit found), and a False Positive caused by overlapping bits.

<div class="fc-stack">
  <div class="fc-box">
    <div class="fc-head">
      <div class="fc-title">1. Insert Keys: user_1 [2, 7, 13] and user_2 [4, 7, 11]</div>
      <span class="fc-badge acc">Set hashed bits to 1 (bit 7 overlaps)</span>
    </div>
    <div class="fc-bitgrid">
      <div class="fc-bit"><div class="idx">0</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">1</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit hl-acc"><div class="idx">2</div><div class="val">1</div><div class="tag">u1</div></div>
      <div class="fc-bit"><div class="idx">3</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit hl-acc"><div class="idx">4</div><div class="val">1</div><div class="tag">u2</div></div>
      <div class="fc-bit"><div class="idx">5</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">6</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit hl-acc"><div class="idx">7</div><div class="val">1</div><div class="tag">u1,u2</div></div>
      <div class="fc-bit"><div class="idx">8</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">9</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">10</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit hl-acc"><div class="idx">11</div><div class="val">1</div><div class="tag">u2</div></div>
      <div class="fc-bit"><div class="idx">12</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit hl-acc"><div class="idx">13</div><div class="val">1</div><div class="tag">u1</div></div>
      <div class="fc-bit"><div class="idx">14</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">15</div><div class="val">0</div><div class="tag"></div></div>
    </div>
  </div>
  <div class="fc-box">
    <div class="fc-head">
      <div class="fc-title">2. Query("user_1") &rarr; checks [2, 7, 13]</div>
      <span class="fc-badge hit">True Positive (all 3 bits are 1)</span>
    </div>
    <div class="fc-bitgrid">
      <div class="fc-bit"><div class="idx">0</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">1</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit hl-hit"><div class="idx">2</div><div class="val">1</div><div class="tag">hit</div></div>
      <div class="fc-bit"><div class="idx">3</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit one"><div class="idx">4</div><div class="val">1</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">5</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">6</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit hl-hit"><div class="idx">7</div><div class="val">1</div><div class="tag">hit</div></div>
      <div class="fc-bit"><div class="idx">8</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">9</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">10</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit one"><div class="idx">11</div><div class="val">1</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">12</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit hl-hit"><div class="idx">13</div><div class="val">1</div><div class="tag">hit</div></div>
      <div class="fc-bit"><div class="idx">14</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">15</div><div class="val">0</div><div class="tag"></div></div>
    </div>
  </div>
  <div class="fc-box">
    <div class="fc-head">
      <div class="fc-title">3. Query("user_9") &rarr; checks [2, 9, 13]</div>
      <span class="fc-badge miss">Definitely Not In Set (bit[9] = 0)</span>
    </div>
    <div class="fc-bitgrid">
      <div class="fc-bit"><div class="idx">0</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">1</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit hl-hit"><div class="idx">2</div><div class="val">1</div><div class="tag">1</div></div>
      <div class="fc-bit"><div class="idx">3</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit one"><div class="idx">4</div><div class="val">1</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">5</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">6</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit one"><div class="idx">7</div><div class="val">1</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">8</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit hl-miss"><div class="idx">9</div><div class="val">0</div><div class="tag">miss!</div></div>
      <div class="fc-bit"><div class="idx">10</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit one"><div class="idx">11</div><div class="val">1</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">12</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit hl-hit"><div class="idx">13</div><div class="val">1</div><div class="tag">1</div></div>
      <div class="fc-bit"><div class="idx">14</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">15</div><div class="val">0</div><div class="tag"></div></div>
    </div>
  </div>
  <div class="fc-box">
    <div class="fc-head">
      <div class="fc-title">4. Query("user_8") &rarr; checks [2, 4, 11] (never inserted)</div>
      <span class="fc-badge fly">False Positive (all 3 bits set by u1 + u2)</span>
    </div>
    <div class="fc-bitgrid">
      <div class="fc-bit"><div class="idx">0</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">1</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit hl-fly"><div class="idx">2</div><div class="val">1</div><div class="tag">u1</div></div>
      <div class="fc-bit"><div class="idx">3</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit hl-fly"><div class="idx">4</div><div class="val">1</div><div class="tag">u2</div></div>
      <div class="fc-bit"><div class="idx">5</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">6</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit one"><div class="idx">7</div><div class="val">1</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">8</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">9</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">10</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit hl-fly"><div class="idx">11</div><div class="val">1</div><div class="tag">u2</div></div>
      <div class="fc-bit"><div class="idx">12</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit one"><div class="idx">13</div><div class="val">1</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">14</div><div class="val">0</div><div class="tag"></div></div>
      <div class="fc-bit"><div class="idx">15</div><div class="val">0</div><div class="tag"></div></div>
    </div>
    <div class="fc-note"><b>Takeaway:</b> Finding any <code>0</code> bit guarantees absence (0% false negatives). All <code>1</code>s means probably present, because unrelated inserts can collide on the same slots.</div>
  </div>
</div>

## Sizing a Bloom Filter

A Bloom filter has three parameters: the bit array size (`m`), the number of hash functions (`k`), and the expected number of inserted elements (`n`).

You do not need to calculate `m` and `k` by hand. Most Bloom filter libraries and online calculators take your expected item count and target false positive rate and pick the right size and hash count automatically.

The key intuition is that **bits per key depends only on your target false positive rate, not on how long the original keys are**. Whether a key is a 16-byte UUID or a 200-byte URL, it costs the exact same number of bits in the filter:

| Target FP Rate | Bits per Key | Hash Functions (`k`) | RAM for 10M Keys |
|---|---|---|---|
| 10% | ~4.8 bits | 3 | ~5.7 MB |
| 1% | ~9.6 bits | 7 | ~11.4 MB |
| 0.1% | ~14.4 bits | 10 | ~17.1 MB |
| 0.01% | ~19.2 bits | 13 | ~22.9 MB |

At a 1% false positive rate, 10 million keys fit in **~11.4 MB** of raw bytes, compared to over 1 GB in a standard hash map.

## Real-World Use Cases and Trade-offs

### Where Bloom Filters Shine
1. **Guarding external stores on the hot path:** Before making a network call to Redis or BigTable for a sparse key space (like checking if a user is in a small suppression list), check an in-process Bloom filter first. Most misses stop locally in nanoseconds without touching the network.
2. **Deduplicating high-volume streams:** Web crawlers and event pipelines use Bloom filters to quickly skip URLs or IDs they have already processed without storing every string in memory.

### Trade-offs to Watch
- **Fixed capacity:** If you insert far more than your planned `n` items, the bit array fills up with `1`s and the false positive rate climbs rapidly toward 100%. Always size `m` for peak capacity (or rebuild/rotate filters periodically).
- **No deletion:** Standard Bloom filters are append-only. If items expire (such as users with TTLs), rotate filters on a time window (for example, keeping active hourly or daily filters) or use a Counting/Cuckoo filter.
- **False positives must be safe:** Never use a Bloom filter alone when a false positive causes an irreversible error. Always treat a positive answer as "check the source of truth" or ensure the small error rate is acceptable for the business case.

## Key Takeaways

1. **Zero false negatives, tunable false positives.** A `0` bit guarantees absence; all `1`s mean probably present.
2. **Memory scales with target error rate, not key length.** Around 9.6 bits per key gives a 1% false positive rate regardless of key size.
3. **Best used as a fast front-line guard.** Put a Bloom filter in front of expensive network lookups when most queries are misses.
