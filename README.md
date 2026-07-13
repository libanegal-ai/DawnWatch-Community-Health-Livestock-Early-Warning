# DawnWatch

Community-based early warning prototype for detecting human illness and livestock disease outbreaks across the IGAD region. Built for IGAD Hackathon 2026.

## What it does

Community members report unusual illness in people or livestock. Reports are aggregated into a regional risk score and shown on a live map and dashboard, so responders can spot outbreak clusters early.

## Features

- Quick reporting for livestock or human illness, by region, symptoms, and severity
- Live risk map (Leaflet + OpenStreetMap)
- Dashboard with alert feed, stats, and 7-day trend chart
- Simple, transparent risk scoring — no black box
- Shared data across all visitors
- Designed with low-connectivity areas in mind

## Covered regions

Djibouti, Ethiopia, Kenya, Somalia, South Sudan, Sudan, Uganda, Eritrea

## Risk scoring

```
score(region) = Σ severity × type_weight   (last 72 hours)

severity:     1 (isolated) · 2 (a few cases) · 3 (many / spreading)
type_weight:  1.0 livestock · 1.3 human illness

tier:  score ≥ 7 → Alert  |  score ≥ 3 → Watch  |  score < 3 → Calm
```

## Tech stack

HTML, CSS, vanilla JavaScript, Leaflet.js, OpenStreetMap. No build step required.

## Getting started

```bash
git clone https://github.com/<your-username>/dawnwatch.git
cd dawnwatch
```

Open `index.html` in a browser, or serve it locally:

```bash
npx serve .
```

## Disclaimer

This is a hackathon prototype. Data is for demonstration only and should not be used for real epidemiological decisions.

## License

MIT
