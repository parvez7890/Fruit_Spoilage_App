# Architecture Overview

## Goals

Build a reliable, explainable web application for monitoring fruit-storage zones and communicating early warnings. The first product scope is banana storage; the domain model must allow different validated fruit profiles per zone or batch.

## System boundaries

```text
ESP32 devices
    |
    v
Device ingestion / transport
    |
    v
FastAPI backend <----> PostgreSQL
    |
    +----> FruitSpoil AI interface
    |
    v
REST / JSON API
    |
    v
React web application
```

The diagram is conceptual. The exact device transport, deployment topology, and AI serving mechanism will be finalized during implementation.

### Frontend

- React + TypeScript + Vite.
- Tailwind CSS for styling.
- Responsive operator dashboard and detail views.
- Communicates only with the backend over documented REST endpoints.
- Uses explicit loading, empty, stale-data, offline, and error states.

### Backend

- Python + FastAPI.
- Owns authentication, authorization, validation, business rules, alert lifecycle, device ingestion, and API responses.
- Exposes OpenAPI documentation.
- Is the only application layer allowed to access the database and AI runtime.

### Data

- PostgreSQL is the planned relational store.
- Core entities: users, organizations/sites (as needed), storage locations, zones, devices, device readings, fruit profiles, batches, alerts, and model/analysis outputs.
- Every reading and analysis result should retain timestamps and source/provenance metadata.
- A device may serve multiple zones only if the actual hardware design supports that mapping; do not assume one device equals one zone.

### AI and decision support

- The AI system remains a separate component behind a backend interface.
- Preserve distinct outputs for predictive probability, anomaly score, and thermal-exposure estimate where available.
- Do not collapse different engines into one unexplained score.
- Clearly mark unavailable, experimental, or unvalidated outputs.
- Never manufacture confidence values or predictions for missing data.

### Device integration

- Device identity, zone assignment, connectivity, last-seen time, firmware version, and sensor health should be represented explicitly.
- Device readings need units, timestamps, sensor identity, and quality/validity metadata.
- Device communication protocol and ingestion contract are implementation decisions, not assumptions embedded in the UI.

## Initial navigation

1. Dashboard
2. My Storage
3. AI Insights
4. Alerts
5. History & Reports
6. Settings

Storage-zone detail and alert detail are subviews within these sections, not separate top-level navigation items.

## Security and reliability

- Hash passwords using a modern password-hashing algorithm; never store plaintext passwords.
- Enforce authorization on the backend for every protected resource.
- Keep API keys, database credentials, and signing secrets in environment variables or a secret manager.
- Validate and bound incoming device payloads.
- Use HTTPS in deployed environments.
- Record audit-relevant actions and alert state changes.
- Treat device data as untrusted input.

## Delivery sequence

1. Product definition and Google Stitch interface design.
2. Review and approve the design; establish frontend project conventions.
3. Define API contracts (OpenAPI) and shared data types.
4. Implement frontend against the agreed API contract using clearly labelled mock fixtures only where needed.
5. Implement FastAPI backend and PostgreSQL schema/migrations.
6. Integrate frontend and backend; test authentication, permissions, errors, stale data, and alert flows.
7. Integrate device ingestion and the AI interface.
8. Deploy frontend and backend; verify production configuration and observability.

## Open decisions

- Organization/site tenancy model and user roles.
- Exact device-to-zone mapping and ingestion transport.
- Alert thresholds, acknowledgement and resolution workflow.
- Authentication method and account onboarding.
- Hosting provider, region, and operational limits.
- Which AI outputs are validated enough to appear in the first release.
