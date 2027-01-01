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

## Update 2027-01-01

- **Qiniu Conatus promo ended** — the 100M tokens/day free campaign closed on
  2026-12-31 23:59 as scheduled. Bulk work rotated to the next-expiring quota
  (SCNet) instead of chasing a renewal. Lesson: sort free quotas by expiry and
  burn them in that order; anything non-expiring stays as last-resort backup.
- **Keenable (search API)** — claimed via Google sign-in, no card. Free tier is
  $400/month of credit; search is $4 per 1,000 calls, so roughly 100k searches
  a month, resetting on the 1st. Verified with a real search call right after
  claiming; quota counter in the console matched.
- **Adaption Labs** — Free plan with 1,000 credits that do not expire, no
  payment method attached. OpenAI-compatible endpoint. Keeping it as the
  fallback of last resort precisely because it never expires.
- **AWS Free Tier** — registered and claimed $120 in credits ($100 Free Tier
  plus $20 from a budget-setup task), valid to 2028-01-01. Set a $1 monthly
  budget alert before touching anything else. Gotcha: the email verification
  link only worked in the same browser session that registered; switching
  browsers/devices gave "Bad request" on login. Verify first, explore later.
- **link-vet (local tool)** — a small pure-stdlib Python checker I now run
  before installing any third-party skill/MCP server someone shares. It flags
  risky patterns fast, but it also false-positived hard on one of my own
  benign backup tools, so it is a first-pass sieve plus manual review, never
  the final word.
