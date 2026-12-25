# Architecture — www.openmusic.ai

## Confirmed by observation
- Response status 200 OK
- Server header: cloudflare
- Powered by: Next.js
- Stack signals: Next.js, React, Cloudflare, Magento, Emotion, Radix UI, Tailwind CSS, OpenAI, Google Analytics 4, Google Tag Manager, Microsoft Clarity, Cloudinary, Rollbar
- Origins the pages call: https://bzrcdn.openai.com, https://www.openmusic.ai, https://cdn-media.openmusic.ai, https://bzr.openai.com
- Backend platforms: x-powered-by: Next.js
- Databases identified: none identified
- Source maps published: 0

## Inferred, not proven
- Next.js (medium) — `\/_next\/static`
- Magento (medium) — `mage\/`
- Emotion (medium) — `@emotion`
- Tailwind CSS (medium) — `\b(?:sm|md|lg|xl|2xl):(?:flex|grid|hidden|block|text-|bg-|p-|m-|w-)`
- OpenAI (medium) — `\bopenai\b`
- Microsoft Clarity (medium) — `clarity\.ms`
- Cloudinary (medium) — `cloudinary`
- Rollbar (medium) — `rollbar`

## Not reachable from a URL
- **Server functions behind 1 discovered API path** — The paths are known, but the code answering them runs server-side and is not downloadable.
- **Server-side source code and private environment values** — Runs on the server and never reaches a browser. Only a published source map can reveal original front-end files — no other server code can be read from a URL.
- **Anything behind a login, paywall or admin role** — The scan has no session, so those pages and their data stay closed. It records where they sit, not what they contain.
- **Database rows, schema and server logs** — Only reachable through the site's own API with valid credentials, or from inside the hosting account.
- **Private keys kept on the server** — Only keys a site ships to the browser can appear here; anything held server-side is invisible to a URL scan.
