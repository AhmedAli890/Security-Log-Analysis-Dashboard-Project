# Work Breakdown Structure

The workstreams below can progress in parallel after agreeing on shared interfaces and dependencies. Individual owners are intentionally unassigned until the team roster is confirmed.

| Workstream | Responsibilities | Main outputs |
|---|---|---|
| Project management and research | Scope, literature review, requirements, coordination, progress tracking | Research report, requirements, status updates |
| Wazuh integration | Study Wazuh APIs/alert formats, test connectivity, ingestion and normalization design | Integration specification, sample sanitized events |
| Backend development | FastAPI structure, API contracts, validation, database integration | Backend services and API documentation |
| Data analytics | Alert metrics, classification criteria, prioritization logic, evaluation measures | Analytics definitions, metrics and reports |
| AI integration | Safe prompt/input design, local model evaluation, summaries and explanations | AI service, evaluation results, limitations |
| Frontend development | User flows, dashboard layout, alert views, filtering and visualization | React interface |
| Testing and documentation | Test strategy, test cases, integration testing, user and technical guides | Test report and documentation |

## Coordination rules
- Each workstream should create Issues for concrete deliverables.
- Agree on API schemas and data contracts before parallel implementation.
- Hold a recurring progress review.
- Set a shared integration/review session around the team's available university schedule.
- Record decisions and blockers in Issues or project documentation.
