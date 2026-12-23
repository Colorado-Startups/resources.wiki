# 🧭 Resources Wiki (`Resourcus`)

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  S["OEDIT · SBDC · Univs<br/>Eco-Dev · Submissions"] -->|"Weekly Harvester (TS)"| V["YAML Schema + 16 Safety Gates<br/>(834 Records: 761 Active, 0 Review)"]
  V --> W["Static Assets CDN<br/>resourcus.coloradostartups.workers.dev"]
  V --> M["Resourcus MCP<br/>https://resourzeus.coloradostartups.org/mcp"]
  V --> O["Official MCP Registry<br/>io.github.Colorado-Startups/resourcus@1.0.1"]
```

## 📊 Live Metrics

| Metric | State |
| --- | --- |
| Implementation | Pure Node.js 24+ erasable TypeScript (`0` Python files, `0` runtime npm deps) |
| Taxonomy | `10` categories x `4` Canvas stages x `7` locked `.co` regions (`30` documented `shared_domain_hosts`, `31` `sources.yaml` entries (`28` page, `3` manual); `17` active `helios-mesa` resources) |
| Catalog records | `834` total: `761` active (`91.2%`), `0` in review, `73` retired (`0` unannotated domains, `0` duplicate URLs; [`PR #32`](https://github.com/Colorado-Startups/resources/pull/32), [`PR #35`](https://github.com/Colorado-Startups/resources/pull/35), [`PR #36`](https://github.com/Colorado-Startups/resources/pull/36), [`PR #37`](https://github.com/Colorado-Startups/resources/pull/37), [`PR #38`](https://github.com/Colorado-Startups/resources/pull/38), [`PR #39`](https://github.com/Colorado-Startups/resources/pull/39), [`PR #40`](https://github.com/Colorado-Startups/resources/pull/40), [`PR #41`](https://github.com/Colorado-Startups/resources/pull/41), [`PR #42`](https://github.com/Colorado-Startups/resources/pull/42), [`PR #43`](https://github.com/Colorado-Startups/resources/pull/43), [`PR #45`](https://github.com/Colorado-Startups/resources/pull/45) (actions bump superseding `#27`), [`PR #46`](https://github.com/Colorado-Startups/resources/pull/46) (closed `#44`: 6 geocoding/city findings + `rubicon-technology-partners.yaml` + `Olathe` taxonomy), and [`PR #47`](https://github.com/Colorado-Startups/resources/pull/47) (`d9cfaf00`, removed prose-policing copy rules) closed `#30`/`#31`/`#34`/`#44`, republished the GitHub Pages feed (`pages.yml` runs [`51233747022`](https://github.com/Colorado-Startups/resources/actions/runs/51233747022) and [`51233867552`](https://github.com/Colorado-Startups/resources/actions/runs/51233867552)), synced cleanly into [`Colorado-Startups/website#424`](https://github.com/Colorado-Startups/website/pull/424) (`6a363a49`, `0` drift on `npm run resources:check`), and passed `80/80` `sites:check` + live Chrome DevTools pin verification across `coloradostartups.org`, `genomebasin.co`, `photonmountain.co`, `spacepeak.co`, and `heliosmesa.co`) |
| Geocoding & Atlas | `493 / 617` active physical geocoded (`79.90%`; `144` statewide/online after [`PR #46`](https://github.com/Colorado-Startups/resources/pull/46) moved 4 online-only listings to `city: online` and updated 6 physical pins; `494` live geocoded pins on `coloradostartups.org/data/resources.json` across `761` active records); `76 / 140` category-by-region cells (`63%` endowed launch) |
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
| [🐛 Issues](https://github.com/Colorado-Startups/resources/issues) | `0` open issues, `0` open PRs (`#44` closed by [`#46`](https://github.com/Colorado-Startups/resources/pull/46); `#27` superseded by [`#45`](https://github.com/Colorado-Startups/resources/pull/45); `#47` merged at `d9cfaf00`; `#34` closed by [`#36`](https://github.com/Colorado-Startups/resources/pull/36); `#30` closed by `#32`/`#35`; `#31` closed by `#32`) |
| [📦 Main Branch](https://github.com/Colorado-Startups/resources) | YAML corpus, TypeScript scripts, tests (`0` Python) |
