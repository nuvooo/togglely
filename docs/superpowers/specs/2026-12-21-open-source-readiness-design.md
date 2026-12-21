# Togglely: preparing for external contributors

Goal: a contributor can start Togglely locally, verify changes and report problems privately. Keep MIT, existing APIs and database schema. No publication or deployment.

## Approaches

The maintainer selected full preparation with a loopback default. Keeping the current public port binding would preserve direct LAN access but expose initial setup. Documentation and CI alone would leave concurrent edits at risk.

## Design and acceptance

- Bind the local Compose frontend to loopback by default. Document explicit LAN access, trusted origins and setup token. Preserve Coolify routing. Validate both example files with disposable secrets.
- Make database cleanup of flag values, rule conditions, rules and the deleted environment atomic. Protect shared rule cleanup on brand deletion too. Avoid stale webhook writes by checking the complete observed scope. Preserve change notification ordering after commit. Cover conflicts and failure paths with regression tests.
- Run frontend tests in CI, investigate the first-use command palette timing failure, and validate both builds and test suites. Keep checks meaningful.
- Align README and contribution instructions with NestJS, MongoDB replica sets, actual tools and the separate SDK. Document confidential reporting, without claiming unverified channels are enabled.
- Report review evidence and any remaining deployment, testing and maintenance risks. Docker integration requires a running daemon.
