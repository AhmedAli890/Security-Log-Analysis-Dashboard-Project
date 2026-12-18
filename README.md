# Security Log Analysis Dashboard Project

<p align="center">
  <img src="assets/project-overview.jpg" alt="Security Log Analysis Dashboard Project overview" width="100%">
</p>

**An AI-Assisted Security Log Analysis and Threat Detection Platform Using Wazuh SIEM**

## Project overview

This graduation project aims to develop a security operations dashboard that centralizes and helps analysts investigate security alerts collected from Wazuh SIEM. The platform will provide alert visualization, filtering, classification, prioritization, analytics, and AI-assisted explanations.

> Project status: Planning and initial system design. The application components are not implemented yet.

## Objectives

- Integrate with Wazuh to retrieve security alerts.
- Present alerts in a centralized dashboard.
- Support filtering and investigation workflows.
- Classify and prioritize alerts using transparent risk criteria.
- Provide AI-assisted alert explanations and investigation suggestions.
- Deliver security analytics and reports.

## Proposed technology stack

| Layer | Technology |
|---|---|
| SIEM / Alert source | Wazuh |
| Backend API | Python, FastAPI |
| Frontend | React, TypeScript |
| Database | PostgreSQL |
| AI integration | Local LLM through Ollama |
| Analytics | Dashboard visualizations and security metrics |

The final stack and integration approach will be validated during research and system design.

## Repository structure

```text
.
├── assets/
│   └── project-overview.jpg
├── docs/
│   ├── architecture/
│   ├── research/
│   ├── project-charter.md
│   ├── roadmap.md
│   └── work-breakdown-structure.md
├── wazuh-integration/
├── backend/
├── analytics/
├── ai-engine/
├── frontend/
├── database/
├── tests/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Project phases

### Semester 1 — Research and system design
- Study SIEM concepts and Wazuh capabilities.
- Review relevant research and existing solutions.
- Define functional and non-functional requirements.
- Design architecture, data flow, database, and user workflows.
- Define evaluation criteria and implementation plan.

### Semester 2 — Implementation and evaluation
- Implement Wazuh integration and alert ingestion.
- Build backend APIs and database layer.
- Develop analytics and dashboard interfaces.
- Integrate AI-assisted explanation features.
- Test, evaluate, document, and prepare the final demonstration.

See [the roadmap](docs/roadmap.md) for the project milestones.

## Team workflow

Work is divided into independent workstreams so team members can make progress in parallel. Each task should be tracked through GitHub Issues. Use feature branches and Pull Requests; do not push directly to `main` for shared implementation work.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before contributing.

## Security and data handling

- Never commit passwords, API keys, tokens, private keys, or production credentials.
- Do not upload real organizational logs or personally identifiable information.
- Use sanitized, synthetic, or explicitly authorized datasets for development and demonstrations.
- Treat AI output as analyst assistance, not as an authoritative incident verdict.
- Document data sources, limitations, and evaluation methodology.

## Current status

This repository currently contains the project plan, documentation structure, and contribution workflow. Source code, integrations, and the working dashboard will be added incrementally as the team completes the research and implementation tasks.
