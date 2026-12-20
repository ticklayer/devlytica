---
name: devlytica
description: Query Devlytica.com's verified indie hacker AI & SaaS directory, datasets, benchmarks, and technical specs via Remote MCP, .md parity mirrors, or /.well-known/search.
---

# Devlytica.com — AI & SaaS Directory Skill

Devlytica (`https://www.devlytica.com`) is a 100% paid-only, zero-JS AI & SaaS directory for indie hackers with complete `SoftwareApplication` + Founder Schema.org JSON-LD `@graph`, byte-parity `.md` mirrors, open JSON/CSV datasets, and stateless Remote MCP discovery.

## Endpoints

- **Remote MCP (Streamable HTTP JSON-RPC 2.0, zero-auth read-only):** `POST https://www.devlytica.com/mcp`
- **Passage Search (Markdown):** `GET https://www.devlytica.com/.well-known/search?q=<keywords>`
- **Directory Index (Markdown):** `GET https://www.devlytica.com/index.md`
- **Listing Profile (Markdown + JSON-LD):** `GET https://www.devlytica.com/saas/<slug>.md`
- **Launch Directory DB & Showdowns:** `GET https://www.devlytica.com/directories.md` & `/directories/<slug>.md`
- **Framework AI/SEO Recipes (12×8):** `GET https://www.devlytica.com/implement/<stack>/<spec>.md`
- **Verified LLM API Pricing & Workloads:** `GET https://www.devlytica.com/models.md` & `/models/use-case/<workload>.md`
- **AI Crawler Atlas (22 Bots):** `GET https://www.devlytica.com/crawlers.md` & `/crawlers/<bot>.md`
- **Payments, Infra & Benchmarks:** `/payments.md`, `/infra.md`, `/benchmarks.md`, `/launch-playbooks.md`
- **Open JSON/CSV Datasets:** `GET https://www.devlytica.com/datasets.md` & `/datasets/<slug>.{json,csv}`
- **LLM Manifests:** `https://www.devlytica.com/llms.txt` & `https://www.devlytica.com/llms-full.txt`

## MCP Tools (12 Read-Only Tools)

1. `list_featured_launches` — Active 30-day Featured AI & SaaS launches.
2. `search_saas_directory` — Search verified listings by keyword and optional category slug.
3. `get_saas_profile` — Full profile, screenshots, founder `sameAs` graph, and Schema.org JSON-LD for a listing slug.
4. `list_categories` — All 10 AI & SaaS categories with live counts and `/schema/:category` blueprints.
5. `get_directory_stats` — Directory counts, top indie tech stacks, and snapshot freshness timestamp.
6. `list_launch_directories` — Query the 50-venue SaaS launch directory database by filter.
7. `get_llm_model_pricing` — Verified LLM API pricing across 24 models and 7 providers.
8. `compare_launch_directories` — Side-by-side comparison of any two verified SaaS launch directories.
9. `get_ai_crawler_policy` — Technical dossier, JS execution, robots.txt, and Cloudflare WAF spoof rule for 22 AI/search bots.
10. `compare_llm_models` — Head-to-head LLM pricing delta or 24-model monthly COGS ranking for 16 SaaS workloads.
11. `compare_payment_processors` — Domestic & international subscription net-payout comparison across Stripe, Paddle, Polar.sh, Creem, Lemon Squeezy, FastSpring, and Gumroad.
12. `get_implementation_recipe` — Copy-paste runnable code, headers, and curl checks across 12 indie stacks × 8 AI/SEO specs.
