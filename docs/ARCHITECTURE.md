# Agrova — Target Architecture

## Product boundary
Agrova is a Maharashtra agricultural market-linkage platform. The initial production pilot should focus on Nashik district and a small set of verified APMCs before expanding statewide.

## Recommended stack
- Web client: React + Vite (retain the existing stack).
- Mobile: Capacitor Android wrapper around the web client.
- API: Python + FastAPI for market data, user workflows and forecasting integration.
- Database: PostgreSQL with PostGIS when geographic queries are introduced.
- Background jobs: a worker/queue for scheduled mandi-data ingestion and forecast refreshes.
- ML: isolated Python package and versioned model artifacts; do not train models in the browser.
- Deployment: static frontend plus a separately deployed API and worker. Store secrets only in server-side environment variables.

## Suggested repository layout
```text
agrova/
├── apps/
│   ├── web/                 # React/Vite client (gradual migration)
│   └── mobile/              # Capacitor configuration/native project
├── backend/
│   ├── app/
│   │   ├── api/             # HTTP routes and request schemas
│   │   ├── core/            # Settings, auth, logging
│   │   ├── db/              # Database models and repositories
│   │   ├── services/        # Mandi, listings, logistics, payments
│   │   └── main.py
│   └── tests/
├── ml/
│   ├── data/                # Ignore raw/private datasets
│   ├── src/                 # Ingestion, validation, features, training
│   ├── models/              # Versioned model metadata/artifacts
│   └── tests/
├── docs/
├── infra/
├── .env.example
├── .gitignore
└── README.md
```

This is the target layout, not a destructive move of the current app. Migrate one feature at a time after the current build is reproducible.

## Core domain modules
1. Identity and access: farmer, buyer, service provider; real authentication and role-based authorization.
2. Market intelligence: commodity, APMC, district, arrivals, min/modal/max price, unit, source, observation timestamp.
3. Listings and procurement: farmer listing, buyer enquiry/bid, status and audit history.
4. Quality: grade, inspection evidence, inspector and timestamp.
5. Storage: facility, capacity, availability timestamp, rates and verification status.
6. Logistics: vehicle, route, quote, booking and status.
7. Ledger: invoices and payment records; integrate a compliant payment provider rather than storing card/bank credentials.
8. Forecasting: model version, forecast horizon, prediction interval, training window and evaluation metrics.

## Data rules
- Every market observation must retain its source, fetched_at, observed_at, market, commodity and unit.
- Never label hard-coded/sample values as live, verified or authenticated.
- Separate observed prices from model forecasts.
- Display stale-data timestamps and uncertainty.
- Use server-side validation and database constraints for all important workflows.
- Store phone numbers and personal information only when needed; protect them with access controls.

## Rollout
1. Make the existing web app build reproducibly and document demo-only behavior.
2. Replace mock authentication and simulated market streams.
3. Introduce the API and database for one vertical slice: mandi rates.
4. Add listings and buyer enquiries.
5. Add quality, storage and logistics modules.
6. Connect the ML forecast service using a time-based evaluation protocol.
7. Expand from Nashik to additional Maharashtra districts after data-source and operational validation.
