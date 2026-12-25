# FruitSpoil

FruitSpoil is a smart fruit-storage monitoring and early-warning platform. It helps storage operators understand the condition of their storage zones, notice developing risks, and take action before losses increase.

## Product direction

- Banana-first for the initial validated deployment.
- Multi-fruit-ready data model: fruit type and validated profile belong to each storage zone or batch.
- Clear operational statuses: **Healthy**, **Check Soon**, and **Attention Needed**.
- Explainable insights: distinguish measured sensor values, rule-based/physics estimates, and validated ML predictions.
- Never present illustrative or unavailable readings as live data.

## Application architecture

- **Frontend:** React, TypeScript, Vite, Tailwind CSS.
- **Backend:** Python, FastAPI, REST/JSON.
- **Database:** PostgreSQL.
- **AI integration:** a separately maintained FruitSpoil AI component/service, accessed through the backend.
- **Device integration:** ESP32-based monitoring devices; device communication and ingestion are handled by the backend boundary.

The browser must communicate with the backend API only. It must not connect directly to the database, devices, or AI model runtime.

See [docs/architecture.md](docs/architecture.md) and [docs/product-brief.md](docs/product-brief.md).

## Current phase

**Phase 0 — Product and interface design.** The next step is to design and review the frontend in Google Stitch before implementing the UI. API contracts will be defined before backend implementation.

## Repository layout (planned)

```
docs/
  architecture.md
  product-brief.md
  api/
    openapi.yaml       # added when the first API contract is agreed
frontend/              # added after Stitch design approval
backend/               # added during backend implementation
```

## Development principles

1. Make data provenance and freshness visible.
2. Design for quick comprehension by storage operators.
3. Keep the first release focused; avoid unrelated features.
4. Validate thresholds and predictions before presenting them as operational advice.
5. Keep secrets out of source control and use environment variables for configuration.
