# DealPilot

**Demonstration Project · Local CRM for a fictional creative studio**

Which deals need follow-up, and what is the current pipeline worth? DealPilot connects contacts, deals and tasks so a reviewer can trace a dashboard number back to the records behind it.

[Kanban board](docs/screenshots/02-kanban-desktop.png) · [Mobile board](docs/screenshots/03-kanban-mobile.png) · [Інструкція українською](README.uk.md)

<a href="docs/screenshots/01-overview-desktop.png"><img src="docs/screenshots/01-overview-desktop.png" width="640" alt="Sales dashboard with pipeline stages, active deals, tasks and a revenue chart"></a>

## Run and review

Use Node.js 24 and npm from the repository root.

```bash
npm ci
npm run dev -- --port 5173 --strictPort
```

Open [DealPilot locally](http://127.0.0.1:5173/). The interface is in Ukrainian.

1. Choose **Завантажити демодані** to load 12 fictional contacts, 20 deals and nine tasks.
2. Move a deal on the board and check the overview. The weighted forecast sums open deal amounts multiplied by their probabilities.
3. Filter by currency or owner and inspect the underlying deals. Export a CSV for review or save a JSON backup for later restoration.

## Implementation and QA

React and TypeScript handle the interface. The [domain layer](src/domain.ts) contains validation, migrations, calculations and CSV logic. The [feature list](FEATURES.md) explains the scope.

Run `npm test`, `npm run lint` and `npm run build`. The [Playwright configuration](playwright.config.ts) controls the browser for `npm run test:e2e`. See the [QA report](QA_REPORT.md).

Data stays in localStorage for one browser origin. UAH, USD and EUR are reported separately without exchange-rate conversion. The local demo has no shared multi-user database.
