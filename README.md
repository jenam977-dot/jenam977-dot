# Hi, I'm Manas Jena

**Developer & visual storyteller based in India.** I build practical software and craft cinematic video content — sometimes both in the same week.

## Open source

- **Flagship: [FailureLab](https://github.com/jenam977-dot/failurelab)** — 8 interactive SRE / reliability / chaos-engineering failure simulations, live at [jenam977-dot.github.io/failurelab](https://jenam977-dot.github.io/failurelab/).
- **Primary maintainer of [Tiny Arcade](https://github.com/jenam977-dot/tiny-arcade)** — 115 free original browser games, live at [arcade.manasonroads.cv](https://arcade.manasonroads.cv/), with Cloudflare Worker + D1 leaderboards and saves. MIT licensed.
- **[Manas Link AI](https://t.me/manas_link_ai_bot)** — free Telegram bot: save links, set reminders, and chat with AI, all inside Telegram. Try it: [@manas_link_ai_bot](https://t.me/manas_link_ai_bot)
- **Active contributor:** 36 merged pull requests across public projects (including version-fox/vfox, dgilland/pydash, meteor/meteor, fent/feedme.js) — bug fixes with reproduction cases and tests.
- I operate a self-hosted OmniRoute/FreeLLMAPI gateway and maintain my projects through pull requests, changelogs and issue templates.

## Developer tools

21 small, focused CLIs — MIT licensed, tested in CI, zero or minimal dependencies:

- **[Cron Chaos Lab](https://github.com/jenam977-dot/cron-chaos-lab)** — simulate a year of cron fires to catch DST spring-forward skips, fall-back doubles, self-overlap and thundering herds before production does.
- **[AI Code Review Gate](https://github.com/jenam977-dot/ai-code-review-gate)** — deterministic review gate for AI-assisted pull-request diffs: secrets, missing tests, unauthenticated routes, missing timeouts, and diff risk, with a PASS / REVIEW / BLOCK verdict. No LLM, no API key. [PyPI: `ai-code-review-gate`](https://pypi.org/project/ai-code-review-gate/) · `pip install ai-code-review-gate` · [dev.to write-up](https://dev.to/jenam977dot/i-built-two-deterministic-guardrails-for-ai-assisted-coding-ai-code-review-gate-and-mcp-guardian-jhj)
- **[MCP Guardian](https://github.com/jenam977-dot/mcp-guardian)** — deterministic, offline security scanner for MCP server configs and tool definitions: hardcoded secrets, over-broad access, tool poisoning, and rug-pull pinning, with a PASS / REVIEW / BLOCK verdict. [PyPI: `mcp-guardian-cli`](https://pypi.org/project/mcp-guardian-cli/) · `pip install mcp-guardian-cli` · [dev.to write-up](https://dev.to/jenam977dot/i-built-two-deterministic-guardrails-for-ai-assisted-coding-ai-code-review-gate-and-mcp-guardian-jhj)
- **[LLM Gateway Doctor](https://github.com/jenam977-dot/llm-gateway-doctor)** — health-check CLI for OpenAI-compatible LLM gateways (catalogue, multi-model chat checks, retries, plain-English errors, CI-friendly JSON). [PyPI: `llm-gateway-doctor`](https://pypi.org/project/llm-gateway-doctor/) · `pip install llm-gateway-doctor` · [dev.to write-up](https://dev.to/jenam977dot/is-your-llm-gateway-down-or-is-it-just-the-model-a-tiny-health-check-cli-5570)
- **[Free API Doctor](https://github.com/jenam977-dot/free-api-doctor)** — health-check CLI for free AI API providers: which keys work, which models answer, and whether a failure is your key, rate limit, or the provider. [PyPI: `free-api-doctor`](https://pypi.org/project/free-api-doctor/) · `pip install free-api-doctor`
- **[PR Radar](https://github.com/jenam977-dot/pr-radar)** — find GitHub pull requests that are actually mergeable, with evidence for each signal. [PyPI: `github-pr-radar`](https://pypi.org/project/github-pr-radar/) · `pipx install github-pr-radar`
- **[LLM Race](https://github.com/jenam977-dot/llm-race)** — race one prompt across free LLM providers and see who answers first. [PyPI: `llm-provider-race`](https://pypi.org/project/llm-provider-race/) · `pipx install llm-provider-race`
- **[PR Guard](https://github.com/jenam977-dot/pr-guard)** — check a pull request before you send it: linked issue, tests, scope, secrets, and CI config. [PyPI: `actions-pr-guard`](https://pypi.org/project/actions-pr-guard/) · `pipx install actions-pr-guard`
- **[Env Doctor](https://github.com/jenam977-dot/env-doctor)** — audit `.env` files for missing keys, duplicates, placeholders, and likely secrets, with values never printed. [PyPI: `env-file-doctor`](https://pypi.org/project/env-file-doctor/) · `pip install env-file-doctor`

- **[API Contract Guardian](https://github.com/jenam977-dot/api-contract-guardian)** — detect breaking OpenAPI contract changes from the CLI and in CI. [PyPI: `api-contract-guardian`](https://pypi.org/project/api-contract-guardian/) · `pip install api-contract-guardian`
- **[Flaky Hunter](https://github.com/jenam977-dot/flaky-hunter)** — replay GitHub Actions history to find proven-flaky jobs, duration regressions with suspect commits, and wasted re-run minutes. [PyPI: `actions-flaky-hunter`](https://pypi.org/project/actions-flaky-hunter/) · `pip install actions-flaky-hunter`
- **[Repo X-Ray](https://github.com/jenam977-dot/repo-xray)** — Git code-health CLI for hotspots, bus factor, and static analysis of any repository. [PyPI: `repo-xray-scan`](https://pypi.org/project/repo-xray-scan/) · `pip install repo-xray-scan`
- **[Dependency Time Machine](https://github.com/jenam977-dot/dependency-time-machine)** — diff two lockfiles and score supply-chain risk: tampered hashes, typosquats, install scripts, source moves, and major jumps. [PyPI: `lockfile-time-machine`](https://pypi.org/project/lockfile-time-machine/) · `pip install lockfile-time-machine`
- **[Prompt Regression Lab](https://github.com/jenam977-dot/prompt-regression-lab)** — score prompt variants against a test suite, rank them with proof, and detect drift and regressions against a baseline. [PyPI: `prompt-regression-lab`](https://pypi.org/project/prompt-regression-lab/) · `pip install prompt-regression-lab`
- **[Retry Storm Lab](https://github.com/jenam977-dot/retry-storm-lab)** — simulate retry storms, metastable failures, backoff, jitter and circuit breakers before production, with JSON/HTML reports and CI exit codes. [PyPI: `retry-storm-lab`](https://pypi.org/project/retry-storm-lab/) · `pip install retry-storm-lab`.
- **[Log Detective](https://github.com/jenam977-dot/log-detective)** — cluster log errors, score root-cause candidates, and render an incident timeline. [PyPI: `rootcause-log-detective`](https://pypi.org/project/rootcause-log-detective/) · `pip install rootcause-log-detective`
- **[Docker Slim Doctor](https://github.com/jenam977-dot/docker-slim-doctor)** — analyze a Dockerfile for image bloat, security risk, and cache waste, with a score, waste estimate, fix per finding, and HTML report; no Docker daemon needed. [PyPI: `docker-slim-doctor`](https://pypi.org/project/docker-slim-doctor/) · `pip install docker-slim-doctor`  
- **[Migration Gate](https://github.com/jenam977-dot/migration-gate)** — deterministic, offline CI gate for Postgres/MySQL migrations: destructive operations, missing rollback, lock risk, and unsafe patterns, with a PASS / REVIEW / BLOCK verdict. No LLM, no database connection. [PyPI: `migration-gate`](https://pypi.org/project/migration-gate/) · `pip install migration-gate`

- **[Restore Point Lab](https://github.com/jenam977-dot/restore-point-lab)** — deterministic, offline backup/restore analyzer: newest actually-restorable point, RPO/RTO, site-loss and ransomware scenarios, chain single points of failure, and 3-2-1-1-0 checks. [PyPI: `restore-point-lab`](https://pypi.org/project/restore-point-lab/) · `pip install restore-point-lab`
- **[Double Charge Lab](https://github.com/jenam977-dot/double-charge-lab)** — simulate your idempotency design: will a retry double-charge the customer? Duplicate-charge risk, score and fixes — offline, deterministic. [PyPI: `double-charge-lab`](https://pypi.org/project/double-charge-lab/) · `pip install double-charge-lab`
- **[Cache Stampede Lab](https://github.com/jenam977-dot/cache-stampede-lab)** — simulate cache stampedes and thundering herds across Redis, CDN and origin tiers: TTL jitter, request coalescing, stale-while-revalidate and pre-warming, with a PASS / REVIEW / BLOCK verdict. [PyPI: `cache-stampede-lab`](https://pypi.org/project/cache-stampede-lab/) · `pip install cache-stampede-lab`

## Tech I work with

**Software**
- Python · FastAPI · SQLite — backends and MVPs
- JavaScript · Cloudflare Workers · D1 — Tiny Arcade site and leaderboard API
- WhatsApp automation for local businesses (booking assistants)
- AWS — cloud fundamentals, currently exploring Bedrock & serverless

**Video & post-production**
- DaVinci Resolve Studio + Fusion — 4K editing, color, motion graphics
- Cinematic motorcycle & travel documentaries (solo productions)
- AI-assisted storytelling workflows

## Verified Google Cloud badges

| Badge | Score | Verify |
|---|---|---|
| Build an Agentic Pitch Generator | 100/100 | [Credly](https://www.credly.com/earner/earned/badge/73816539-d311-471e-a7bd-de644a6cea6f) |
| Deploy ADK agents to Agent Runtime | 100/100 | [Credly](https://www.credly.com/earner/earned/badge/f4df1433-220e-4c83-8e4b-a03fba3975a4) |

Issued 6 December 2026 by Explore Google Cloud.

## Projects
- [Tiny Arcade](https://arcade.manasonroads.cv) — 115 free browser games, leaderboards, no sign-up
- [MANASONROADS](https://jenam977-dot.github.io/manasonroads/) — cinematic motorcycle travel

## Currently building
- A WhatsApp booking SaaS for salons and local service businesses
- A cinematic motorcycle documentary series — Episode 1: Nayagarh → Balangir

## Find me
- GitHub: @jenam977-dot
