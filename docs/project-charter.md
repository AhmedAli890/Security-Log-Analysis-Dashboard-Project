# Project Charter

## Project title
Security Log Analysis Dashboard Project

## Expanded title
An AI-Assisted Security Log Analysis and Threat Detection Platform Using Wazuh SIEM

## Problem statement
Security operations teams need a practical way to review, understand, and prioritize large volumes of security alerts. This project proposes a dashboard that uses Wazuh as its primary alert source and adds investigation-oriented analytics and AI-assisted explanations.

## Aim
Design, implement, and evaluate a prototype that supports security alert monitoring and investigation.

## Objectives
- Connect to a Wazuh alert source using a documented and secure integration method.
- Normalize and present alert information.
- Enable filtering and investigation of alerts.
- Define explainable classification and prioritization criteria.
- Provide AI-assisted summaries and suggested investigation steps.
- Evaluate the platform using documented test cases and safe datasets.

## Scope
In scope: Wazuh alert ingestion, backend services, database persistence where needed, dashboard visualizations, AI-assisted explanation, testing, and documentation.

Out of scope unless formally approved: autonomous remediation, production SOC deployment, unsupported data-source integrations, and claims that AI output alone confirms an incident.

## Expected deliverables
- Research and requirements document.
- Architecture and data-flow design.
- Working prototype.
- Test and evaluation report.
- User and technical documentation.
- Final presentation and demonstration.

## Constraints and assumptions
- Wazuh is the planned primary alert source.
- Access to a Wazuh test environment and safe sample data must be arranged.
- AI suggestions must be reviewed by a human analyst.
- Team roles and individual owners will be agreed once the team roster is confirmed.
