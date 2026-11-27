# AdTech

Notes and architecture deep dives from building low-latency Real-Time Bidding (RTB) and AdTech systems:

- [Real-time Weather Augmentation](./weather-augmentation.md): using Uber H3, hit/miss Redis caching, and a background refresher to enrich requests in under 3ms.
- [Custom Routing](./custom-routing.md): replacing blind round-robin with a Go reverse proxy, Redis routing map, and readiness checks.
- [Matrix-Based Filtering](./matrix-based-filtering.md): matching bid requests against thousands of campaigns in parallel using bitsets.
- [Cookie Syncing Between DSP and SSP](./cookie-syncing.md): bridging Same-Origin Policy via the browser to build a user match table.
