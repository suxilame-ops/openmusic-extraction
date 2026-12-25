# Reconstruction blueprint — www.openmusic.ai

## 1. Pages to rebuild first
- `/lyric-studio` — AI Lyrics Studio | Best Online AI Song Writing Tool (27 controls)
- `/ai-song-cover-generator` — Free AI Song Cover Generator - Create AI Covers | OpenMusic (41 controls)

## 2. Data the interface implies
- `GET https://bzrcdn.openai.com/pixel-config/v1/M1JPgsgaq6pWFzL67CUZoi.json` → automatic_advanced_matching_enabled
- `GET https://www.openmusic.ai/api/activities/invite/current` → code, message, data
- `GET https://www.openmusic.ai/common-api/v1/price?group=1` → code, message, data, data.first_time, data.monthly_first_purchase_eligible, data.plans, data.groups, data.groups.Starter
- `GET https://www.openmusic.ai/api/music/showcase-songs?musicType=song` → code, message, data, data[].id, data[].taskId, data[].workspaceId, data[].title, data[].lyrics
- `GET https://www.openmusic.ai/api/cover/train?isShow=1&page=1&pageSize=20` → code, message, data, data[].id, data[].name, data[].status, data[].gender, data[].coverUrl

## 3. Design foundation
- Palette: #fcbb00, #1a73e8, #fc3b5b, #4285f4, #24ef73, #edb200, #00e676, #1d1d1d, #76fe7f, #661811, #e6e6e6, #e6e8ec, #dadce0, #8e918f
- Type: montserratLatin, montserratLatinExt, montserratVietnamese, montserratCyrillic, montserratSymbols, geistSans, inherit, Google Sans, montserratLatin Fallback, geistSans Fallback
- Radii: none captured
- Breakpoints: 600px

## 4. Services to re-connect
- OpenAI (ai)
- Google Analytics 4 (analytics)
- Google Tag Manager (analytics)
- Microsoft Clarity (analytics)

## 5. Files that ship with this blueprint
- `pages/` — rendered HTML per route
- `_teardown/docs/` — every document in this set
- `_teardown/report.json` — the full structured report
- the site's own CSS, JS and images at their served paths

## 6. What has to be written by hand
Server code, database schemas, model calls and job processing never reach a browser, so they are rebuilt from the
interface and the response shapes above rather than copied. See `09-missing-components.md`.
