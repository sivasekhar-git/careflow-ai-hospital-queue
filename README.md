# CareFlow AI — Hospital Queue Intelligence

CareFlow AI is a single-page hospital queue management and forecasting dashboard. It helps hospital staff see patient flow in real time, forecast demand, simulate capacity changes, and get an AI-recommended operations plan.

Built as a self-contained HTML/CSS/JavaScript app: open one file in a browser and it runs. No build step, no backend.

## Features

- **Hospital Operations Dashboard** — live KPIs, hourly arrival forecast vs capacity, congestion and exception alerts, department load, and an AI decision snapshot with the best feasible action.
- **Patient Registration** — register patients and manage an approval queue with a registration summary and workflow view.
- **Doctors & Departments** — hospital management view with department overview and activity.
- **Appointment & Slot Management** — slot adjustment workflow with operational rules.
- **Live Patient Flow Monitor** — real-time view of patients moving through the hospital.
- **7-Day Demand Forecast** — forecast inputs, hourly risk timeline, capacity by department, and forecast model evaluation.
- **Queue & Capacity Simulator** — simulate staffing and capacity changes before applying them, with simulation insights.
- **Autonomous Operations Agent** — recommends a plan (with decision rationale), including slot redistribution, and sends plans through an approve/reject workflow.

## Tech Stack

- HTML5, CSS3, vanilla JavaScript (single file: `index.html`)
- [Chart.js](https://www.chartjs.org/) (via CDN) for charts
- No frameworks, no server, no build tools

## How to Run

1. Download or clone this repository.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox).

That's it — everything runs locally in the browser.

## Author

**Siva Sekhara Reddy Annapureddy** — [LinkedIn](https://www.linkedin.com/in/siva-sekhara-reddy-annapureddy)
