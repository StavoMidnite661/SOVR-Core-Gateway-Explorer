# MASTER CONNECTIVITY / ENDPOINT / EVENT / LINK MAP
Every endpoint, link, event, card, form, connection documented.

## API ENDPOINTS
- GET /api/state (full state)
- POST /api/transactions (post transaction with validation)
- GET /api/observability (app/site health, geo, routes, agents, audit)
- POST /api/apps/register (validated app registration)
- PUT /api/apps/:id (update app — NEW)
- DELETE /api/apps/:id (revoke/disconnect — NEW)
- POST /api/anomalies/trigger
- POST /api/anomalies/dismiss
- POST /api/chain/seal

## FORMS / CARDS
- RegisterIntegrationForm (register card)
- ManualTransactionForm (transaction card)
- AccountsList
- ConnectedAppsList (observation + pause)
- CommandCenterView
- ComplianceHub
- MobileTerminalView
- SovereignLanding

## LINKS / ASSETS
- /src/assets/images/sovr_background_map_1781167617436.png
- /command_view_verification.png
- README badges (4 links verified)
- metadata.json reference

## EVENTS / OBSERVABILITY
- setInterval loops: 1400ms (transactions, volume, apps, notifications, health)
- setInterval loops: 3500ms (pulse, seal, ingestion, timeline)
- Audit middleware logs every request
- Notification events auto-generated
- Timeline events from transactions
