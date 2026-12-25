# Network and API — www.openmusic.ai

## Requests made by the pages themselves
| Method | Status | Type | URL | Response shape |
| --- | --- | --- | --- | --- |
| GET | 200 | fetch | `https://bzrcdn.openai.com/pixel-config/v1/M1JPgsgaq6pWFzL67CUZoi.json` | automatic_advanced_matching_enabled |
| GET | 200 | fetch | `https://www.openmusic.ai/api/activities/invite/current` | code, message, data |
| GET | 200 | fetch | `https://www.openmusic.ai/common-api/v1/price?group=1` | code, message, data, data.first_time, data.monthly_first_purchase_eligible, data.plans |
| GET | 200 | fetch | `https://www.openmusic.ai/api/music/showcase-songs?musicType=song` | code, message, data, data[].id, data[].taskId, data[].workspaceId |
| GET | 200 | fetch | `https://cdn-media.openmusic.ai/openmusic/showcases/1762155954847-2vk6zj-6a5675dc8d7c689f.mp3` | — |
| GET | 200 | fetch | `https://cdn-media.openmusic.ai/openmusic/showcases/1762155966568-4f86kd-863fc6cdaa0ebae3.mp3` | — |
| POST | — | fetch | `https://bzr.openai.com/v1/sdk/events?pid=M1JPgsgaq6pWFzL67CUZoi&st=oaiq-web&sv=0.1.106&t=1798237816182&ec=2` | — |
| GET | 200 | fetch | `https://cdn-media.openmusic.ai/openmusic/showcases/1762157309629-pcpski-Dancing-on-the-Breeze.mp3` | — |
| GET | 200 | fetch | `https://cdn-media.openmusic.ai/openmusic/showcases/1762157298981-3fxo9j-Dancing-on-the-Breeze-Mastered.mp3` | — |
| GET | 200 | fetch | `https://cdn-media.openmusic.ai/openmusic/showcases/1762157308424-y6a3vb-Neon-Nights.mp3` | — |
| GET | 200 | fetch | `https://cdn-media.openmusic.ai/openmusic/showcases/1762157301622-jfu9tp-Neon-Nights-Mastered.mp3` | — |
| GET | 200 | fetch | `https://cdn-media.openmusic.ai/openmusic/showcases/1762157302349-zo5h4j-Dive-in.mp3` | — |
| GET | 200 | fetch | `https://cdn-media.openmusic.ai/openmusic/showcases/1762157305136-541fpg-Dive-in-Mastered.mp3` | — |
| GET | 200 | fetch | `https://cdn-media.openmusic.ai/openmusic/showcases/1762157303488-eelt2h-Dawn-in-LA.mp3` | — |
| GET | 200 | fetch | `https://cdn-media.openmusic.ai/openmusic/showcases/1762157306960-wnb9kn-Dawn-in-LA-Mastered.mp3` | — |
| POST | — | fetch | `https://bzr.openai.com/v1/sdk/events?pid=M1JPgsgaq6pWFzL67CUZoi&st=oaiq-web&sv=0.1.106&t=1798237817996&ec=2` | — |
| GET | 200 | fetch | `https://www.openmusic.ai/api/cover/train?isShow=1&page=1&pageSize=20` | code, message, data, data[].id, data[].name, data[].status |

## Endpoints found in client code
- `https://nextjs.org/docs/app/api-reference/functions/use-search-params#updating-searchparams` (endpoint)

## Anonymous reachability
_Nothing observed._

Credentials, cookies and signed parameters are redacted. Request bodies are not captured.
