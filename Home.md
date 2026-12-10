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
| Taxonomy | `10` categories x `4` Canvas stages x `14` Colorado regions |
| Catalog records | `606+` verified records |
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
| `Done` | `#1` 606 catalog + Resourcus MCP · `PR #4` 6-region sync · `#5` Visual Wiki | https://github.com/Colorado-Startups/resources/issues/1 |
| `Next` | `#6` Weekly triage automation · `PR #3` Dependabot | https://github.com/Colorado-Startups/resources/issues/6 |
| `Ideas` | `#7` Enrich 3 new `.co` corridor listings | https://github.com/Colorado-Startups/resources/issues/7 |

## 🔄 2026-12-10 Master Plan Sync

| Surface | State | Trackers |
| --- | --- | --- |
| Live Hub Integration | Tab #3 (`Resources`) opens full catalog directly on `/ecosystem-canvas/` with Resourcus MCP and Open Data hub links. | [`Project #21`](https://github.com/orgs/Colorado-Startups/projects/21) · [Issues](https://github.com/Colorado-Startups/resources/issues) |
| Community Integration | Connected with open-source [`Colorado-Startups/communitas`](https://github.com/Colorado-Startups/communitas) | [`Project #30`](https://github.com/orgs/Colorado-Startups/projects/30) |
