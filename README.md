# Download Free Enterprise Web Components Templates

**50** standalone enterprise interface templates built with [Bootstrap](https://getbootstrap.com/), [Bootstrap Icons](https://icons.getbootstrap.com/), [Vite](https://vite.dev/), and [@poluru-labs/enterprise-design-system-wc](https://www.npmjs.com/package/@poluru-labs/enterprise-design-system-wc).

Every template is an independent Vite application with its own `package.json`, mock data, routes, tests, and build output. Layout chrome uses vanilla custom elements in an Open WC-style structure. Forms, tables, drawers, and toasts use `eds-*` design-system tags.

Maintained by [Poluru Labs](https://polurus.com). Source: [github.com/poluru-labs/enterprise-web-components-templates](https://github.com/poluru-labs/enterprise-web-components-templates).

## At a glance

- 50 focused workflows: core enterprise ops, industry verticals, and AI quality workspaces
- Vanilla custom elements for reusable application chrome
- Hash-based routing with a built-in search view
- Responsive Bootstrap grids with shared design-system controls
- Vitest and jsdom tests in each application
- Publishable package manifests for distributing templates independently
- Several apps share Vite port **5178** — change `server.port` if you run more than one at a time

## Templates

### Core enterprise workflows

| Product | Use case | Header | Dev | Folder |
| --- | --- | --- | --- | --- |
| Signal | Executive KPIs and scorecards | Dark scoreboard ticker | 5178 | [enterprise-kpi-dashboard](enterprise-kpi-dashboard/) |
| Lyra | Pipeline, accounts, and deals | Blue glass stage pills | 5179 | [enterprise-crm-dashboard](enterprise-crm-dashboard/) |
| Alder | People, leave, hiring, learning | Teal leave avatars + holiday chip | 5181 | [enterprise-hrms-portal](enterprise-hrms-portal/) |
| Vespera | Projects, sprints, and capacity | Wine sprint strip + burndown | 5177 | [enterprise-project-dashboard](enterprise-project-dashboard/) |
| Verdant | Invoices, AR, and subscriptions | Cream ledger ribbon | 5174 | [enterprise-billing-dashboard](enterprise-billing-dashboard/) |
| Nimbus | Stock, inbound, and warehouses | Purple stock-health rings | 5183 | [enterprise-inventory-dashboard](enterprise-inventory-dashboard/) |
| Halo | Appointments, patients, census | Clinical occupancy + next visits | 5175 | [enterprise-clinic-admin](enterprise-clinic-admin/) |
| Relay | Tickets, SLA, and queues | Navy SLA countdown + severity dots | 5180 | [enterprise-helpdesk-portal](enterprise-helpdesk-portal/) |
| Helix | Reports, quality, and insights | Crimson Ask Helix console | 5173 | [enterprise-bi-dashboard](enterprise-bi-dashboard/) |
| Helio | Orgs, seats, and uptime | Dark tenancy bar + seat meter | 5176 | [enterprise-saas-admin](enterprise-saas-admin/) |
| Atlas | Purchase requests, approvals, suppliers, contracts, spend | Orange PO pipeline + budget chip | 5184 | [enterprise-procurement-portal](enterprise-procurement-portal/) |
| Aegis | Policies, controls, audit readiness, and tasks | Copper framework meters + next-audit chip | 5185 | [enterprise-compliance-dashboard](enterprise-compliance-dashboard/) |
| Sentinel | Alerts, incidents, vulnerabilities, investigations, and response | Magenta queue strip + MTTA chip | 5186 | [enterprise-security-operations](enterprise-security-operations/) |
| Orbit | Vehicles, maintenance, drivers, fuel, and inspections | Burgundy dispatch board + fuel chip | 5187 | [enterprise-fleet-management](enterprise-fleet-management/) |
| Keystone | Job sites, budgets, schedules, RFIs, subcontractors, safety | Green build-stage rail + budget chip | 5188 | [enterprise-construction-dashboard](enterprise-construction-dashboard/) |
| Haven | Properties, leases, occupancy, maintenance, portfolio performance | Mint asset-mix rail + occupancy chip | 5189 | [enterprise-real-estate-portal](enterprise-real-estate-portal/) |
| Beacon | Claims intake, adjusters, policy verification, fraud, settlements | Wine claims-stage rail + reserve chip | 5190 | [enterprise-insurance-claims](enterprise-insurance-claims/) |
| Aurevia| Payments, accounts, exceptions, AML screening, and clearing | Navy clearing rail + gold liquidity chip | 5191 | [enterprise-banking-operations](enterprise-banking-operations/) |
| Loom | Editorial planning, approvals, localization, publishing schedules, and asset libraries | Amber week strip + next-ship chip | 5192 | [enterprise-content-operations](enterprise-content-operations/) |

Each of these headers is a distinct custom element: ticker, pipeline pills, people cluster, sprint meter, ledger blotter, warehouse rings, shift board, queue ribbon, insight console, tenancy bar, purchase pipeline, framework readiness meters, security queue strip, dispatch board, build-stage rail, asset-mix rail, claims-stage rail, clearing rail, or editorial-week strip.

### AI and quality workspaces

| Product | Use case | Dev | Folder |
| --- | --- | ---: | --- |
| Beacon | Accessibility audit workspace | 5178 | [enterprise-ai-accessibility-auditor](enterprise-ai-accessibility-auditor/) |
| Relay | Agent / workflow run observability | 5184 | [enterprise-ai-agent-observability](enterprise-ai-agent-observability/) |
| Bench | Component testing lab | 5179 | [enterprise-ai-component-testing-lab](enterprise-ai-component-testing-lab/) |
| Probe | Dataset quality inspection | 5187 | [enterprise-ai-dataset-quality-inspector](enterprise-ai-dataset-quality-inspector/) |
| Atelier | Design system workbench | 5180 | [enterprise-ai-design-system-workbench](enterprise-ai-design-system-workbench/) |
| Clarity | Document accessibility review | 5181 | [enterprise-ai-document-accessibility](enterprise-ai-document-accessibility/) |
| Panel | Human review workspace | 5188 | [enterprise-ai-human-review-workspace](enterprise-ai-human-review-workspace/) |
| Gauge | Inference benchmarking and SLOs | 5190 | [enterprise-ai-inference-benchmarking](enterprise-ai-inference-benchmarking/) |
| Gauge | Model evaluation workspace | 5182 | [enterprise-ai-model-evaluation](enterprise-ai-model-evaluation/) |
| Lexicon | Multilingual knowledge search | 5186 | [enterprise-ai-multilingual-knowledge-search](enterprise-ai-multilingual-knowledge-search/) |
| Beacon | Open source impact tracking | 5191 | [enterprise-ai-open-source-impact-tracker](enterprise-ai-open-source-impact-tracker/) |
| Seal | Prompt / input security testing | 5189 | [enterprise-ai-prompt-security-testing](enterprise-ai-prompt-security-testing/) |
| Anchor | RAG and retrieval quality | 5183 | [enterprise-ai-rag-quality-analyzer](enterprise-ai-rag-quality-analyzer/) |
| Ledger | Research reproducibility | 5185 | [enterprise-ai-research-reproducibility](enterprise-ai-research-reproducibility/) |

### Extended operations and industry

| Product | Use case | Dev | Folder |
| --- | --- | ---: | --- |
| Vista | Hospitality claims and guest ops copilot | 5178 | [enterprise-claims-copilot](enterprise-claims-copilot/) |
| Pulse | Customer success, health, renewals | 5182 | [enterprise-customer-success](enterprise-customer-success/) |
| Verity | Data catalog, lineage, governance | 5178 | [enterprise-data-governance](enterprise-data-governance/) |
| Circuit | Developer platform and deployments | 5186 | [enterprise-developer-platform](enterprise-developer-platform/) |
| CampusOne | Education administration | 5178 | [enterprise-education-admin](enterprise-education-admin/) |
| Terra | Energy production and ops | 5178 | [enterprise-energy-operations](enterprise-energy-operations/) |
| Gather | Event registrations and venues | 5185 | [enterprise-event-management](enterprise-event-management/) |
| Vista | Hospitality portfolio | 5178 | [enterprise-hospitality-management](enterprise-hospitality-management/) |
| TechStar | IT assets, incidents, change | 5188 | [enterprise-it-operations](enterprise-it-operations/) |
| Meridian | Logistics control tower | 5178 | [enterprise-logistics-control-tower](enterprise-logistics-control-tower/) |
| Sentinel | Manufacturing operations | 5178 | [enterprise-manufacturing-dashboard](enterprise-manufacturing-dashboard/) |
| Meridian | Marketing operations | 5178 | [enterprise-marketing-operations](enterprise-marketing-operations/) |
| CivicWorks | Public sector permits and cases | 5184 | [enterprise-public-sector-portal](enterprise-public-sector-portal/) |
| Covera | Revenue cycle and billing ops | 5178 | [enterprise-revenue-cycle-dashboard](enterprise-revenue-cycle-dashboard/) |
| Prism | Subscription lifecycle | 5178 | [enterprise-subscription-management](enterprise-subscription-management/) |
| Waypoint | Travel trips, approvals, itineraries | 5183 | [enterprise-travel-operations](enterprise-travel-operations/) |
| Harbor | Vendor onboarding, risk, contracts | 5178 | [enterprise-vendor-management](enterprise-vendor-management/) |

Browse any template:

`https://github.com/poluru-labs/enterprise-web-components-templates/tree/main/<folder-name>`

## Folder structure

Templates follow the same Open WC / web-components layout:

```
src/
  main.js                 # boot: tokens, design system, define elements, mount
  components/
    app-shell.js          # <product-shell>
    app-header.js         # unique header custom element + tests
    app-sidebar.js
    content-card.js       # equal-height card custom element + tests
    widgets.js
  pages/                  # one module per hash route, plus search
  data/                   # in-app mock catalogs
  lib/                    # format, search, status, router + unit tests
  styles/                 # tokens, layout, header
  test/setup.js
```

Aurevia ([enterprise-banking-operations](enterprise-banking-operations/)) also ships a top-level `mock-data/` folder of JSON files that mirror the demo catalog in `src/data/index.js`:

```
mock-data/
  product.json            # product, current user, workspace
  people.json             # desk roster
  payments.json           # payment instructions
  accounts.json           # deposit and correspondent accounts
  exceptions.json         # exception queue
  screening.json          # AML and OFAC flags
  clearing.json           # settlement windows
  clearing-stages.json    # received, posted, held, settled rail
  liquidity-trend.json    # year-to-date liquidity series
  navigation.json         # sidebar links
  inbox.json              # header notifications
  commands.json           # command palette
  channels.json           # Fedwire, ACH, RTP, SWIFT, book
  settings.json           # cutoff, density, cities, notifications
```

The running app still reads `src/data/index.js`. The JSON files are a standalone mock set.

Content cards sit in stretch grids (`align-items: stretch`) so rows share a height. Overview pages use even card counts (4, 6, or 8).

## Getting started

Requirements: Node.js 20 or newer and npm.

```bash
cd enterprise-bi-dashboard
npm install
npm run dev
```

Replace `enterprise-bi-dashboard` with any folder from the table. Run the commands below from that template's directory.

| Script | Purpose |
| --- | --- |
| `npm run dev` | Local development server |
| `npm test` | Vitest + jsdom unit tests |
| `npm run build` | Production build (`base: './'`) |
| `npm run preview` | Preview the production build |

Use `Cmd+K` on macOS or `Ctrl+K` on other platforms to jump around a template. Search from the header opens `#/search`.

## Test and build

Run the complete local check for one template:

```bash
npm test
npm run build
```

The production build uses `base: './'`, so the generated `dist/` directory can be served from a subdirectory or static hosting path.

## Publish a template

Each application has its own publishable package manifest. To publish one template, authenticate with npm, choose the application directory, and run:

```bash
cd enterprise-bi-dashboard
npm install
npm publish
```

Repeat with another template directory when you want to release it independently. Confirm the package name and version in `package.json` before publishing; npm will reject a version that has already been released.

## Shared stack

- Vanilla custom elements for shell, header, and equal-height cards
- `@poluru-labs/enterprise-design-system-wc` for `eds-*` controls
- Bootstrap 5 for responsive `row` / `col-*` grids
- Bootstrap Icons
- Vite 7, Vitest, jsdom
- Hash routing

Dependencies and build output are excluded from Git through the root [.gitignore](.gitignore). There is no root `package.json`; install and run commands are intentionally scoped to an individual template.
