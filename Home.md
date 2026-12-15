# 🧭 Resources Wiki (`Resourcus`)

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  S["OEDIT · SBDC · Univs<br/>Eco-Dev · Submissions"] -->|"Weekly Harvester (TS)"| V["YAML Schema + 16 Safety Gates<br/>(621 Records: 559 Active, 0 Review)"]
  V --> W["Static Assets CDN<br/>resourcus.coloradostartups.workers.dev"]
  V --> M["Resourcus MCP<br/>https://resourzeus.coloradostartups.org/mcp"]
  V --> O["Official MCP Registry<br/>io.github.Colorado-Startups/resourcus@1.0.1"]
```

## 📊 Live Metrics

| Metric | State |
| --- | --- |
| Implementation | Pure Node.js 24+ erasable TypeScript (`0` Python files, `0` runtime npm deps) |
| Taxonomy | `10` categories x `4` Canvas stages x `6` locked `.co` regions (`128` active street-placed via [`PR #26`](https://github.com/Colorado-Startups/resources/pull/26), `23` documented `shared_domain_hosts`) |
| Catalog records | `621` total: `559` active (`90.0%`), `0` in review, `62` retired (`0` unannotated domains, `0` duplicate URLs; HTTP `403`/`429` separated as `blocked` in [`PR #25`](https://github.com/Colorado-Startups/resources/pull/25)) |
| Open license | `CC0 1.0` Public Domain Dedication (`/data/resources.json` serves `OpenResourceCard` with optional geo fields) |
| Engine | Powered by open-source [`Colorado-Startups/resourzeus`](https://github.com/Colorado-Startups/resourzeus) (`v1.0.1`) |
| Freshness check | Weekly Monday run (`weekly-check.yml`) |
| Live Worker | `https://resourcus.coloradostartups.workers.dev/` (Lighthouse `100/100/100/100`) |
| Named MCP | `https://resourzeus.coloradostartups.org/mcp` (`1.0.1` live & Official MCP Registry) & `https://coloradostartups.org/mcp/resourcus` |

## 🤖 Resourcus MCP (`READ_ONLY`)

Resourcus is an AI agent run by Colorado Startups.

| Tool | Purpose |
| --- | --- |
| `search_resources` | Search listings by words, type, stage, and region |
| `founder_path` | Ordered stage recommendations narrowed by need and region |
| `by_category` | Browse resources by category or type |
| `by_region` | Region counts, cities, and listings + Atlas HUD coverage |
| `resource_details` | Public record for one resource by id |

## 🚀 Autonomous Pickup Map

| Link | Purpose |
| --- | --- |
| [🎯 Private Board #21](https://github.com/orgs/Colorado-Startups/projects/21) | Features & improvements (`P0 -> P3 -> Done`) |
| [🐛 Issues](https://github.com/Colorado-Startups/resources/issues) | `1` open issue (`#14` `PROJECT_BOARD_TOKEN`; `#15`/`#16` closed in `#20`; `#24` closed in `#25`) |
| [📦 Main Branch](https://github.com/Colorado-Startups/resources) | YAML corpus, TypeScript scripts, tests (`0` Python) |
