# Case Study: Anime Streaming Aggregator

**Personal project** · Full-stack web app · Next.js · FastAPI · PostgreSQL

---

An anime discovery and streaming platform that pulls together episode sources from multiple providers behind a single clean interface. You search for a show, pick an episode, and the backend finds working playback sources across six different streaming sites and returns the best one - without the frontend ever knowing which provider it came from.

The core challenge was building something that stays reliable when none of the underlying sources are under your control.

<img width="1862" height="955" alt="Home page" src="https://github.com/user-attachments/assets/4641e0a5-2056-43ec-95d3-03c6ce89f98f" />

---

## The Interesting Problems

**Hiding provider chaos behind a stable interface**

Each streaming provider has its own ID system, its own episode numbering, and its own API quirks. The naive approach - writing provider-specific logic into each route - falls apart fast as you add more sources, because every provider's edge cases start bleeding into everything else.

The solution was a provider adapter pattern: each of the six providers implements the same interface (search, match, episode list, source fetch), and the orchestration layer doesn't care which one it's talking to. Adding a new provider means writing one new adapter, not touching anything else. Provider-specific weirdness - custom decryption, embed extraction, hotlink bypass - stays isolated inside that provider's module.

**Episode availability vs. airing schedule**

AniList publishes airing schedules, but a show appearing on AniList's schedule doesn't mean the episode is actually watchable yet. Providers often lag by hours. Showing a phantom episode that leads nowhere is a worse experience than not showing it at all.

The fix was separating the schedule signal from the availability signal. AniList's `nextAiringEpisode` data tells the system *when to start checking aggressively*. Provider episode lists tell the system *when to actually surface the episode to users*. During a hot release window the backend polls providers frequently and updates a persistent episode cache. The UI only shows what's confirmed available.

<img width="1851" height="950" alt="Explore page" src="https://github.com/user-attachments/assets/b94c3b54-e3d2-45aa-a8d8-29b42eba058d" />

**Source aggregation and reliability scoring**

Any given episode might have sources from multiple providers, each with different quality, reliability, and latency. Some URLs are valid server-side but browser-blocked by hotlink policies. Some providers expose HLS streams behind embeds that need to be extracted and proxied before they're usable.

The backend handles all of this before anything reaches the frontend: it fetches sources concurrently from all providers (with per-provider timeouts so one slow adapter doesn't stall everything else), resolves embeds natively where possible, rewrites HLS manifests through a stream proxy for hotlink-protected hosts, and ranks sources by a health score built from historical playback success/failure reports. The frontend gets a clean, ranked list of playable URLs and doesn't need to know anything about where they came from.

**Persistent caching across an expensive pipeline**

A full source aggregation run - provider matching, episode list fetch, source extraction - is slow and hits multiple external APIs. Doing it on every page load isn't viable.

The caching strategy stores results at each stage in Postgres: provider matches, merged episode lists, episode metadata, aggregated sources, and source health scores all persist across restarts. A background warmer pre-fetches sources for likely episodes when a user loads an episode list, so by the time they click play, the sources are already cached. Reads are cache-first with background revalidation rather than blocking on fresh data every time.

---

## Outcome

A working streaming aggregator across six providers with a single canonical ID system, persistent multi-layer caching, background release detection, and a stream proxy layer that makes browser-hostile sources actually playable. The frontend is entirely decoupled from provider internals - it talks to stable API contracts regardless of what's happening underneath.

<img width="1864" height="952" alt="My List page" src="https://github.com/user-attachments/assets/bf501011-ff88-432d-a0dd-796b136b481a" />
