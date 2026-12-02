# CityShieldAI

[![React](https://img.shields.io/badge/React-UI-149ECA?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-typed%20JavaScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-mapping-7EBC6F?logo=openstreetmap&logoColor=white)](https://www.openstreetmap.org/)
[![MIT License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> AI-powered climate-aware navigation platform that helps users compare the fastest and safer routes during extreme weather conditions.

> **Project status:** The React + Vite + TypeScript frontend prototype is included and runnable in `frontend/`. It uses clearly labeled illustrative routes and sample risk layers by default. A FastAPI backend is not included yet.

## Project Overview

CityShieldAI is a climate-aware navigation prototype for comparing routes with both travel time and severe-weather exposure in mind. Its frontend presents a Kuala Lumpur walking-map experience with route alternatives and contextual map layers.

## Problem Statement

Conventional navigation prioritizes speed and distance. During extreme weather, the fastest route may pass through areas more exposed to flooding, heat, or other hazards. Travelers may have little time or context to assess these risks while planning a trip.

## Solution

The current frontend combines a Leaflet map with OpenStreetMap tiles, selectable trip locations, route comparison cards, and toggleable illustrative hazard layers. It defaults to visible demo data; a configurable API adapter is ready to call a compatible route-comparison backend when one is available.

## Features

Implemented in the frontend prototype:

- Set an origin and destination by selecting points on the map.
- Compare Fastest Route and Safer Route cards, including distance, duration, and sample risk factors.
- Toggle flood-zone, shade-area, and shelter map layers.
- View a route explanation and clear notices distinguishing sample data from verified data.

Demo routes, scores, and risk layers are illustrative and are not for emergency navigation.

## Tech Stack

Technologies present in the repository:

- **Frontend:** React, TypeScript, Vite
- **Mapping:** Leaflet, React Leaflet, OpenStreetMap tiles
- **Map overlays:** Bundled illustrative GeoJSON data

**Planned integration:** A FastAPI route-comparison API. No backend implementation or live weather-data provider is included yet.

## System Architecture

The frontend is implemented. The API service shown is an optional planned integration; without `VITE_API_BASE_URL`, the app uses its clearly labeled local demo comparison.

```mermaid
flowchart LR
    U[Traveler] --> W[React + TypeScript web app]
    W -->|optional VITE_API_BASE_URL| API[FastAPI route comparison API]
    MAP[OpenStreetMap tiles] --> W
    DEMO[Bundled sample GeoJSON layers] --> W
    API -. planned .-> ROUTE[Route and risk calculations]
    API -. planned .-> WEATHER[Weather and hazard data]
    API -. planned .-> SCORE[Route scoring and explanation]
```

## Screenshots

### CityShieldAI dashboard

![CityShieldAI dashboard showing a weather-aware route comparison and map layers in Kuala Lumpur](docs/screenshots/cityshield-dashboard.png)

## Installation

Clone the repository:

```bash
git clone https://github.com/Anvar9698/CityShieldAI.git
cd CityShieldAI
```

The frontend is in the `frontend/` directory:

```bash
cd frontend
npm ci
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`). To build and preview the production bundle, run `npm run build` and `npm run preview` from `frontend/`.

The app uses local illustrative demo data by default. To connect a compatible backend, create `frontend/.env` from `frontend/.env.example` and set `VITE_API_BASE_URL` to the API origin. The frontend calls `POST /api/v1/routes/compare`; a backend is not included in this repository yet.

## Usage

Choose origin and destination by clicking **Pick** and then selecting points on the map. Compare the Fastest Route and Safer Route cards, select a route to emphasize it on the map, and toggle Flood zones, Shade areas, or Nearby shelters in the layer controls. With no API configured, the displayed routes, scores, and layers are illustrative sample data.

## Future Enhancements

- Add and document a FastAPI service for route options and risk analysis.
- Select and integrate routing and weather data providers.
- Define transparent, testable route-scoring criteria.
- Add accessibility, mobile-responsive design, and automated tests.
- Replace illustrative GeoJSON with verified datasets and refresh workflows.
- Publish screenshots and a live demo after those features are available.

## Project Structure

Files currently included:

```text
.
├── .gitattributes
├── .gitignore
├── CONTRIBUTING.md
├── frontend/
│   ├── .env.example
│   ├── index.html
│   ├── package-lock.json
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── src/
│       ├── App.tsx
│       ├── main.tsx
│       ├── styles.css
│       ├── vite-env.d.ts
│       ├── api/
│       │   └── routes.ts
│       ├── components/
│       │   ├── CityMap.tsx
│       │   ├── DataNotice.tsx
│       │   ├── LayerControls.tsx
│       │   └── RouteCard.tsx
│       ├── data/
│       │   └── demoData.ts
│       └── types/
│           └── index.ts
├── LICENSE
├── README.md
└── docs/
    └── screenshots/
        └── cityshield-dashboard.png
```

The frontend source is under `frontend/src/`; a backend directory has not been added yet.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for details.

## Author

**Sayfullaev Anvar** — [@Anvar9698](https://github.com/Anvar9698)
