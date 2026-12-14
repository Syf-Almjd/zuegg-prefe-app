# Zuegg Prefe BI Explorer

An interactive business-intelligence dashboard for exploring where Zuegg products are sold, at what price, and across which retail chains. Built with React 19, Vite, Leaflet and Recharts, entirely client-side from two CSV datasets.

[![Live demo](https://img.shields.io/badge/live-zuegg--prefe--app.pages.dev-2ea44f)](https://zuegg-prefe-app.pages.dev/)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-map-199900?logo=leaflet&logoColor=white)
![License](https://img.shields.io/github/license/Syf-Almjd/zuegg-prefe-app)
![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/zuegg-prefe-app)

## What it does

The app loads a store list (about 1,470 stores) and a product price list (about 43,000 rows) bundled in `src/assets/`, parses them in the browser and offers three views: a store map, retail-chain analytics and a product search with price statistics. There is no backend.

## Features

- **Store map:** interactive Leaflet map of all store locations with popups. When a product is selected, only stores carrying it are shown, with markers colour-coded from green (lower price) to red (higher price).
- **Analytics:** bar charts of store counts by retail chain (`insegna`) and by parent group (`gruppo`), with tooltips and summary figures.
- **Product search:** autocomplete over all products, with average price, min-max range, number of stores carrying the product and promotion statistics.
- **Landing page and dashboard shell:** animated welcome screen (Framer Motion) leading into a responsive dashboard.

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework / build | React 19, Vite 6 |
| Map | Leaflet, React Leaflet |
| Charts | Recharts |
| UI | Ant Design (map modal, search), Radix UI / shadcn-style components, lucide-react |
| Styling / motion | Tailwind CSS 4, Framer Motion |
| Data | PapaParse dependency installed; CSVs are parsed with the custom helpers in `src/lib/dataUtils.js` |

## Architecture

```mermaid
flowchart LR
    S[("storesvisible.csv")] --> DU["lib/dataUtils.js (parse and aggregate)"]
    P[("zueggproducts.csv")] --> DU
    DU --> Ctx["AppContext (stores, products)"]
    Ctx --> Dash["Dashboard"]
    Dash --> Map["StoreMap (Leaflet)"]
    Dash --> Charts["StoreCountCharts (Recharts)"]
    Dash --> Search["ProductSearch (Ant Design)"]
    Search -->|"selected product"| Map
```

## Project structure

```
src/
  assets/            storesvisible.csv, zueggproducts.csv, logo
  components/
    landing/         WelcomePage
    dashboard/       Dashboard (navigation and views)
    map/             StoreMap
    charts/          StoreCountCharts
    search/          ProductSearch
    ui/              shadcn-style primitives
  contexts/          AppContext (shared data and state)
  lib/               dataUtils.js (CSV parsing, grouping, price stats), utils.js
  App.jsx, main.jsx
```

## Data

| File | Contents |
| --- | --- |
| `src/assets/storesvisible.csv` | store id, address (city, street, province, postal code), latitude / longitude, services, centrale, gruppo, orgcedi, insegna |
| `src/assets/zueggproducts.csv` | store id, base price and promo price (in cents), product name, brand |

The data files are inputs to the exercise and are not covered by this repository's license.

## Getting started

Prerequisites: Node.js 18+ and pnpm (see `packageManager` in `package.json`).

```bash
git clone https://github.com/Syf-Almjd/zuegg-prefe-app
cd zuegg-prefe-app
pnpm install
pnpm dev          # http://localhost:5173
```

Other scripts: `pnpm build`, `pnpm preview`, `pnpm lint`.

## Status

Completed analytics exercise (package name `prefe-bi-task`). The repository also contains a committed `dist/` build output.

## License

MIT for the source code, see [LICENSE](LICENSE).

## Author

**Saif Almajd** - [github.com/Syf-Almjd](https://github.com/Syf-Almjd)
