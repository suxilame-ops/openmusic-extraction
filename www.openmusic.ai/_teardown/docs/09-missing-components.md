# Missing components — www.openmusic.ai

## Never retrievable through a URL
- **Server functions behind 1 discovered API path** (server) — The paths are known, but the code answering them runs server-side and is not downloadable.
- **Server-side source code and private environment values** (server) — Runs on the server and never reaches a browser. Only a published source map can reveal original front-end files — no other server code can be read from a URL.
- **Anything behind a login, paywall or admin role** (gated) — The scan has no session, so those pages and their data stay closed. It records where they sit, not what they contain.
- **Database rows, schema and server logs** (data) — Only reachable through the site's own API with valid credentials, or from inside the hosting account.
- **Private keys kept on the server** (secret) — Only keys a site ships to the browser can appear here; anything held server-side is invisible to a URL scan.

## Referenced but not captured
_Nothing observed._

## Routes seen but not visited
The run reached its route or time limit; more internal links were queued than were opened.

## Behind a login
The crawl runs without a session, so authenticated dashboards, account pages and saved projects are outside it.
Those need an authorised session on your side, which this tool deliberately never stores.

## Routes captured
- `/`
- `/ai-music-generator`
- `/lyric-studio`
- `/ai-stem-splitter`
- `/ai-vocal-remover`
- `/ai-mastering`
- `/ai-singing-voice-generator`
- `/ai-song-cover-generator`
