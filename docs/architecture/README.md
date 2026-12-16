# Architecture

## Proposed logical components

1. **Wazuh SIEM** — primary source of security alerts.
2. **Ingestion and normalization** — retrieves alerts through an approved Wazuh interface and maps fields into a stable internal representation.
3. **FastAPI backend** — exposes validated APIs for alert search, details, analytics, and AI-assisted analysis.
4. **PostgreSQL** — stores application data and, if justified by requirements, normalized alert records.
5. **Analytics layer** — computes documented metrics and prioritization signals.
6. **AI service** — generates explanations and investigation suggestions from controlled, minimized alert context.
7. **React frontend** — displays alerts, filters, details, metrics, and AI assistance.

## Initial data flow
Wazuh → ingestion/normalization → backend services → persistence/analytics → frontend.

For AI-assisted analysis, the backend sends only the necessary sanitized alert context to the selected model service. The response is labeled as machine-generated assistance and remains subject to analyst review.

## Design decisions to validate
- Wazuh API versus indexer-based retrieval.
- Polling versus event-driven ingestion.
- Alert retention and data minimization.
- Authentication and role-based access.
- Local model selection and hardware requirements.
- Whether storing full alerts is necessary.

## Security requirements
Use least-privilege credentials, secrets outside source control, TLS where applicable, input validation, access logging, and sanitized test fixtures. Never expose live credentials or raw sensitive logs in this repository.
