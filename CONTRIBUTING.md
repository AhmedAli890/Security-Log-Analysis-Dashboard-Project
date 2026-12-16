# Contributing

## Working agreement
1. Pick or create a GitHub Issue before starting a task.
2. Keep each task focused and independently reviewable.
3. Create a feature branch from the latest `main`.
4. Make small commits with clear messages.
5. Open a Pull Request (PR) to `main` and link the related Issue.
6. Request a teammate review before merging.

## Branch naming
- `docs/<short-description>`
- `feature/<short-description>`
- `fix/<short-description>`
- `research/<short-description>`

## Commit messages
Use concise, action-oriented messages, for example:
- `docs: add initial architecture overview`
- `feat: add Wazuh alert parser`
- `fix: handle missing alert timestamp`

## Pull Request checklist
- [ ] The change matches the linked Issue.
- [ ] Documentation is updated where needed.
- [ ] Tests or validation steps are included.
- [ ] No secrets, credentials, or sensitive production data are committed.
- [ ] The change is ready for teammate review.

## Data safety
Only use synthetic, sanitized, or explicitly authorized security data. Never commit credentials, tokens, private keys, or private organizational logs.
