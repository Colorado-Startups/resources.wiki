# 🧭 Resources Wiki (`Resourcus`)

```mermaid
flowchart LR
  S["OEDIT · SBDC · Univs\nEco-Dev · Submissions"] -->|"Weekly Harvester"| V["YAML Schema +\nLink & Lint Gates (TS)"]
  V --> W["Static Assets CDN\nresourcus.coloradostartups.workers.dev"]
  V --> M["Resourcus MCP\n/mcp (2026-07-28)"]
```

## 📊 KPIs

| Metric | State |
| --- | --- |
| Implementation | Pure Node.js 24+ erasable TypeScript (`0` Python files, `0` runtime npm deps) |
| Taxonomy | `10` categories x `4` Canvas stages x `14` Colorado regions (`6` locked `.co` corridors) |
| Catalog records | `616` total (`511` active, `79` review, `26` dead) |
| Open license | `CC0 1.0` Public Domain Dedication (`/data/*.json`) |
| Engine | Powered by open-source [`Colorado-Startups/resourzeus`](https://github.com/Colorado-Startups/resourzeus) |
| Freshness check | Weekly Monday run (`weekly-check.yml`) |
| Live Worker | `https://resourcus.coloradostartups.workers.dev/` (Lighthouse `100/100/100/100`) |
| Named MCP | `https://coloradostartups.org/mcp/resourcus` (Official MCP Registry `active`) |

## 🤖 Resourcus MCP (`READ_ONLY`)

Resourcus is an AI agent run by Colorado Startups.

| Tool | Purpose |
| --- | --- |
| `search_resources` | Search listings by words, type, stage, and region |
| `founder_path` | Ordered stage recommendations narrowed by need and region |
| `by_category` | Browse resources by category or type |
| `by_region` | Region counts, cities, and listings + Atlas HUD coverage |
| `resource_details` | Public record for one resource by id |

## 🎯 Board & Verification

| State | Item | Link |
| --- | --- | --- |
| Board `#21` (Private) | Resources Private Project Board | https://github.com/orgs/Colorado-Startups/projects/21 |
| `Done` | [`#10`](https://github.com/Colorado-Startups/resources/pull/10), [`#11`](https://github.com/Colorado-Startups/resources/pull/11), [`#12`](https://github.com/Colorado-Startups/resources/pull/12) Pure TS migration & Lighthouse `100s` | [`c61802a`](https://github.com/Colorado-Startups/resources/commit/c61802a64a30ccf1fae3142120297c9a5aa935a5) |
| Open Issues | Community submissions & weekly checks | [Issues](https://github.com/Colorado-Startups/resources/issues) |