# 🧭 Resources Wiki (`Resourcus`)

```mermaid
flowchart LR
  S["OEDIT · SBDC · Univs\nEco-Dev · Submissions"] -->|"Weekly Harvester"| V["YAML Schema +\nLink & Lint Gates"]
  V --> W["coloradostartups.org\n/ecosystem-canvas/ · /data/resources.json"]
  V --> M["Resourcus MCP\n/mcp/resourcus"]
  classDef src fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  classDef out fill:#ECFDF5,stroke:#059669,color:#065F46
  classDef mcp fill:#F5F3FF,stroke:#7C3AED,color:#4C1D95
  class S,V src
  class W out
  class M mcp
```

## 📊 KPIs

| Metric | State |
| --- | --- |
| Taxonomy | `10` categories x `4` Canvas stages x `14` Colorado regions (`6` locked `.co` corridors) |
| Catalog records | `616` total (`511` active; `genome-basin: 3`, `aero-plateau: 10`, `therma-mesa: 5`) |
| Open license | `CC0 1.0` Public Domain Dedication (`/data/*.json`) |
| Product blueprint | [`blueprints/resourcus.yaml`](https://github.com/Colorado-Startups/resources/blob/main/blueprints/resourcus.yaml) · [`docs/RESOURCUS_APP.md`](https://github.com/Colorado-Startups/resources/blob/main/docs/RESOURCUS_APP.md) (`$99` Resourcus App, `$0` Cloudflare Worker) |
| Freshness check | Weekly Monday run (`weekly-check.yml`) |
| Web hub | `https://coloradostartups.org/ecosystem-canvas/` |
| Named MCP | `https://coloradostartups.org/mcp/resourcus` |
| Discovery | `https://coloradostartups.org/mcp/resourcus/server-card` · `https://coloradostartups.org/.well-known/ai-catalog.json` |

## 🤖 Resourcus MCP (`READ_ONLY`)

| Tool | Purpose |
| --- | --- |
| `search_resources` | Search listings by words, type, stage, and region |
| `founder_path` | Ordered stage recommendations narrowed by need and region |
| `by_category` | Browse resources by category or type |
| `by_region` | Region counts, cities, and listings + MCP App card |
| `resource_details` | Public record for one resource by id |

## 🎯 Board & Open Trackers

| State | Item | Link |
| --- | --- | --- |
| Board `#21` | Resources Project Board | https://github.com/orgs/Colorado-Startups/projects/21 |
| `Done` | [`#9`](https://github.com/Colorado-Startups/resources/pull/9) (`85ac202`) Closed 3 corridor gaps (`#7`) + shipped Resourcus Worker & blueprint (`#8`) · `#1` · `PR #4` · `#5` | https://github.com/orgs/Colorado-Startups/projects/21 |
| `Next` | `#6` Weekly triage automation · `PR #3` Dependabot | https://github.com/Colorado-Startups/resources/issues/6 |

## 🔄 Ecosystem Sync

| Surface | State | Trackers |
| --- | --- | --- |
| Live Hub Integration | Tab #3 (`Resources`) opens full catalog directly on `/ecosystem-canvas/` with `Resourcus` MCP (`mcp/core.mjs`) and `CC0 1.0` open data feeds. | [`Project #21`](https://github.com/orgs/Colorado-Startups/projects/21) · [Issues](https://github.com/Colorado-Startups/resources/issues) |
| Community Integration | Connected with open-source [`Colorado-Startups/guildalf`](https://github.com/Colorado-Startups/guildalf) | [`Project #30`](https://github.com/orgs/Colorado-Startups/projects/30) |
