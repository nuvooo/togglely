# Security policy

## Reporting a vulnerability

Please keep details confidential. Use **Security → Report a vulnerability**
on [GitHub](https://github.com/nuvooo/togglely/security/advisories/new) if
available. If the form is unavailable, open an issue asking only for a
private maintainer contact. Wait for a private channel before sharing details.

In the private report, include the affected version or commit, deployment
type, expected and observed behavior, impact and minimal steps to reproduce
in a test environment. Remove tokens, cookies, personal data and tenant
identifiers. Never attach a live `.env`, a production database or raw logs.

For SDK issues, use the [SDK repository](https://github.com/nuvooo/togglely-sdk/security)
and the same precautions.

## Self-hosting

- Keep the initial setup private. Set separate random `JWT_SECRET` and
  `SETUP_TOKEN` values before making a new instance reachable.
- Terminate TLS at a trusted proxy. Set `FRONTEND_URL` and `CORS_ORIGINS`
  to the intended browser origins. Keep database and cache ports private.
- Keep server keys out of browser bundles. Rotate exposed credentials and
  review audit logs if you suspect misuse.
- Back up MongoDB before upgrades and test restoring it in isolation.
