# Product Brief — FruitSpoil Web App

## Product purpose

Give fruit-storage operators a fast, trustworthy view of storage health and practical early warnings. The interface should make the answer to “Which zone needs attention, and why?” clear within a few seconds.

## Initial users

- Godown and cold-storage operators.
- Small traders and storage managers.
- Later: owners or supervisors monitoring multiple sites.

## V1 scope

### Included

- Sign in / account access.
- Dashboard with overall storage health and a concise view of zones.
- My Storage: storage locations, zones, assigned fruit/batch profile, device state, and zone detail.
- AI Insights: available predictive, anomaly, and thermal/physics outputs with explanations and provenance.
- Alerts: active alerts, severity, affected zone, reason, time, acknowledgement and resolution states.
- History & Reports: historical readings and trends, with export/report capability considered after core flows.
- Settings: user, site, device and notification settings as appropriate to the agreed permissions.

### Excluded from the first release

- Chatbot or conversational assistant.
- Community/social features, news feed, payments, and unrelated inventory/commerce modules.
- Separate top-level pages for each sensor or internal model.
- Unvalidated “remaining shelf life” promises or unsupported accuracy claims.

## Dashboard content hierarchy

1. Overall storage health and a clear summary.
2. Up to four concise summary metrics.
3. Storage-zone cards showing zone name, fruit/batch, health status, key current readings, device connectivity, and last update.
4. Short AI/decision-support summary, only when evidence is available.
5. Recent alerts preview.
6. Clear actions to open storage details or review alerts.

Keep complex charts and long histories in detail and reporting views rather than crowding the home dashboard.

## Language and status model

Use operator-friendly labels:
- **Healthy** — no current issue detected in the available valid data.
- **Check Soon** — a developing or uncertain condition deserves review.
- **Attention Needed** — a significant condition requires action.

Always distinguish a healthy status from “not enough data to assess.” Include a separate offline/stale/unknown state where appropriate.

## Data integrity rules

- Live readings must come from actual device/API data.
- Any sample or mock values must be visibly labelled **Illustrative demo data**.
- Display units and last-updated timestamps.
- Surface missing, stale, invalid, or sensor-fault data rather than hiding it.
- A fruit profile is assigned to the relevant zone or batch, not assumed globally for the whole device.
- Only validated fruit profiles and model outputs may drive operational predictions.
- Explain why an alert or insight appeared; do not show an opaque score without context.

## Visual direction

- Warm neutral background: #F3EEE3.
- Near-black text and sidebar: #111111.
- Orange primary actions: #D9541E, with restrained highlight treatment.
- Minimal, calm, spacious layout; rounded cards and soft shadows.
- Subtle glass-like surfaces only where they improve hierarchy; avoid excessive blur/transparency.
- Clear, highly legible typography and strong contrast.
- Responsive desktop and mobile layouts with large touch targets.
- Purposeful subtle motion; respect reduced-motion preferences.

## Design review checklist

- Can an operator identify the zone needing attention within 5–10 seconds?
- Are stale/offline/unknown states unmistakable?
- Are readings, estimates, and model predictions clearly distinguished?
- Does the dashboard avoid clutter and unnecessary charts?
- Are mobile controls easy to tap?
- Are all screens consistent with the navigation and visual direction?
