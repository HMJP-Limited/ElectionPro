# ElectionPro

ElectionPro is an offline-first election monitoring project for Nigeria. It will let assigned observers and signed-in members of the public document what happens at polling units, then let reviewers compare verified field results with the INEC Result Viewing Portal (IReV).

## Planned capabilities

- Capture result sheets, announcements, and incidents with in-app photos and videos. Save drafts offline and resume uploads when connectivity returns.
- Review field evidence and IReV result sheets side by side. Publish coverage, source availability, and verified vote comparisons during counting and after INEC declares results.
- View reports from the polling unit through the highest applicable level of each contest. Use Model Context Protocol (MCP) interfaces for administration, source ingestion, and signed-in report access.

## Stack and hosting

The planned stack is React Native with Expo for the Android-first field app, Next.js for the staff portal and reporting dashboard, and Go with PostgreSQL for the API, MCP interfaces, and background jobs. The deployment targets a private Linux VPS or dedicated server behind Cloudflare Tunnel.

## Project plans

- [Product specification and screen walkthrough](docs/product-specification.md)
- [Implementation plan](docs/implementation-plan.md)
- [Private VPS and Cloudflare Tunnel deployment plan](docs/deployment-plan.md)

ElectionPro is in development. The screen concepts use fictional training data.

## License

[GNU Affero General Public License v3.0](LICENSE)
