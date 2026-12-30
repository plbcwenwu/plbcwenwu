# Free-tier AI APIs I actually use (2026-12)

Notes from claiming and wiring up free quotas for my AI assistant's bulk work.
All verified by real calls, not just signup pages.

## Claimed and working

- **Qiniu Conatus** — 100M tokens/day free until 2026-12-31, resets midnight Beijing.
  Gotcha: non-streaming requests return HTTP 522; must stream. Occasional 429, retry.
- **Tencent TokenHub** — newcomer pack, 1M tokens per model across ~39 models, 1-year validity.
  Gotcha: reasoning models burn a lot of tokens thinking; set generous max_tokens.
- **SCNet (超算互联网)** — 10M tokens of GLM-5.3-Flash, 30 days.
  Turn on the "free quota only" switch so overage never touches cash balance.
- **Zhipu BigModel** — GLM-4.7-Flash is permanently free, 200K context. No pack to claim, just call it.
- **SiliconFlow** — several 0-yuan models (Qwen3-8B, bge-m3, Kolors...). Real-name required.
  Gotcha: `Pro/` prefixed models with the same name are paid. Never pick those by accident.
- **Voyage AI** — first 200M tokens per embedding/rerank model free. Great for semantic search.

## Claimed but parked

- **Baidu Qianfan** — 1M tokens arrived, but calling requires enabling pay-as-you-go postpaid.
  Left it parked rather than open a billing channel for a freebie.

## Abandoned

- **Oracle Cloud** — card verification rejected my card twice; not worth more time.
- **SenseNova** — registration needs an invite code from a beta questionnaire.
- **AMD Token Factory** — Gmail not accepted for mainland registration.

Rule of thumb: free is only free if overage hard-stops. Anything that can silently
start charging gets a switch, a cap, or a pass.
