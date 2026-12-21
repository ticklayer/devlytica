# Devlytica — Zero-Auth Remote MCP Server & Agent Skill

[![Website](https://img.shields.io/badge/Website-devlytica.com-10b981)](https://www.devlytica.com)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-059669)](https://www.devlytica.com/mcp)
[![llms.txt](https://img.shields.io/badge/llms.txt-Full%20Parity-2563eb)](https://www.devlytica.com/llms.txt)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-ticklayer-devlytica-7886822b/badge.svg)](https://www.tensorblock.co/mcp/servers/github-ticklayer-devlytica-7886822b)

Zero-auth Remote MCP server, Glama metadata, and Agent Skill for **[Devlytica.com](https://www.devlytica.com)** — the 100% paid-only, zero-JS AI & SaaS directory for indie hackers with complete `SoftwareApplication` + Founder Schema.org JSON-LD `@graph`, byte-parity `.md` mirrors across 609 canonical pages, open JSON/CSV datasets, and stateless edge discovery.

## Quick Connect (Streamable HTTP Remote MCP)

- **Endpoint:** `https://www.devlytica.com/mcp`
- **Transport:** Streamable HTTP (JSON-RPC 2.0)
- **Authentication:** None (stateless, read-only)

### Claude Code / Cursor / Windsurf / Antigravity

```json
{
  "mcpServers": {
    "devlytica": {
      "url": "https://www.devlytica.com/mcp"
    }
  }
}
```

### Install Agent Skill (`skills.sh`)

```bash
npx skills add ticklayer/devlytica
```

## 12 Read-Only MCP Tools

| Tool | Purpose |
| :--- | :--- |
| `list_featured_launches` | Active 30-day Featured AI & SaaS launches on Devlytica |
| `search_saas_directory` | Search verified SaaS listings by keyword and optional category |
| `get_saas_profile` | Full profile, screenshots, founder `sameAs` graph, and Schema.org JSON-LD |
| `list_categories` | All 10 AI & SaaS categories with counts and `/schema/:category` blueprints |
| `get_directory_stats` | Live directory counts, top indie tech stacks, and snapshot freshness |
| `list_launch_directories` | Query the 50-venue SaaS launch directory database by filter (`dofollow`, `free-submission`, `ai-tools`, etc.) |
| `get_llm_model_pricing` | Verified LLM API pricing across 24 models and 7 providers |
| `compare_launch_directories` | Side-by-side comparison of any two verified SaaS launch directories |
| `get_ai_crawler_policy` | Technical dossier, JS execution, `robots.txt`, and Cloudflare WAF rules for 22 AI/search bots |
| `compare_llm_models` | Head-to-head LLM pricing delta or 24-model monthly COGS ranking across 16 SaaS workloads |
| `compare_payment_processors` | Domestic & international net-payout comparison across Stripe, Paddle, Polar.sh, Creem, Lemon Squeezy, FastSpring, and Gumroad |
| `get_implementation_recipe` | Runnable code, headers, and `curl` checks across 12 indie stacks × 8 AI/SEO specs |

## Open Machine-Readable Endpoints

- **LLM Manifests:** [`/llms.txt`](https://www.devlytica.com/llms.txt) · [`/llms-full.txt`](https://www.devlytica.com/llms-full.txt)
- **Agent Skill:** [`/skill.md`](https://www.devlytica.com/skill.md)
- **Markdown Parity:** Append `.md` to any canonical URL (e.g. [`/directories.md`](https://www.devlytica.com/directories.md), [`/models.md`](https://www.devlytica.com/models.md))
- **Open Datasets (JSON & CSV):** [`/datasets`](https://www.devlytica.com/datasets)
- **Passage Search:** `GET https://www.devlytica.com/.well-known/search?q=<query>`
