# ElectionPro private VPS deployment plan

Run ElectionPro on a Linux VPS or dedicated server with only a private IP. Docker Compose runs the Go API and workers, Next.js applications, PostgreSQL, the identity provider, and `cloudflared`. Cloudflare terminates public HTTPS and forwards requests through an outbound tunnel directly to the internal service hostnames. [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)

## Network and hostnames

Give the server outbound access through a provider NAT gateway or a separate gateway on the private network. Permit `cloudflared` egress on TCP and UDP `7844` and provide the DNS and HTTPS egress needed for INEC sources, object storage, and deployment. Close Internet ingress to the origin. Keep PostgreSQL, workers, identity administration, and ingestion MCP on internal networks. [Cloudflare tunnel firewall requirements](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/configure-tunnels/tunnel-with-firewall/) · [Hetzner private-network NAT guidance](https://community.hetzner.com/tutorials/how-to-set-up-nat-for-cloud-networks/)

Use a named tunnel and explicit host and path mappings. Replace `<domain>` with the selected Cloudflare-managed domain at deployment. End the ingress configuration with a `404` catch-all and verify each mapping before publishing it. [Cloudflare tunnel configuration](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/local-management/configuration-file/)

| Cloudflare address | Internal origin | Access |
| --- | --- | --- |
| `api.<domain>` | `http://electionpro-api:8080` | Mobile sign-in and API, with application authentication for protected routes |
| `reports.<domain>` | `http://electionpro-web:3000` | Reporting dashboard, with sign-in for live reports |
| `admin.<domain>` | `http://electionpro-admin:3000` | Cloudflare Access and application staff roles |
| `mcp.<domain>/mcp/reports` | `http://electionpro-api:8080` | Application OAuth with read-only report scopes |
| `mcp-admin.<domain>/mcp/admin` | `http://electionpro-api:8080` | Application OAuth with staff MFA and scoped permissions. Route authenticated media downloads on the same hostname. |
| `auth.<domain>` | `http://electionpro-auth:8080` | Browser sign-in and OAuth discovery |

Allow only the designated application paths and required OAuth discovery routes on each hostname. Scope the mobile API host to mobile routes. Restrict original-media downloads to authorized staff paths on the admin portal and admin MCP hosts. Validate host, path, token audience and record permissions in Go, including on resumed downloads. Staff use Cloudflare Access for the browser portal. MCP clients use the application's OAuth flow with staff MFA for admin actions.

Bind ingestion MCP to a separate private listener reachable by authorized workers only. Exclude ingestion and identity administration from all tunnel routes. Add a dedicated authenticated tunnel route if an approved upstream feed requires webhooks. Test that the public API and reports hosts cannot reach staff or internal paths. [Product access model](product-specification.md#who-can-do-what)

## Media, secrets, and jobs

- Use private S3-compatible storage. Default to Hetzner Object Storage for a Hetzner deployment. Keep field originals, redacted derivatives, identity documents, and INEC source artifacts under their respective application access and retention rules. [Hetzner Object Storage](https://www.hetzner.com/storage/object-storage/)
- Post resumable evidence parts through Go in requests of up to 8 MiB. Assemble the upload in object storage and verify the final hash before completing it. Serve authorized original downloads as authenticated resumable streams. Return `Cache-Control: private, no-store` for restricted content and bypass Cloudflare caching for evidence, auth, API, and MCP responses. [Cloudflare upload limits](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/4xx-client-error/error-413/) · [Cloudflare cache settings](https://developers.cloudflare.com/cache/how-to/cache-rules/settings/)
- Run Go workers separately from the API. Use River and PostgreSQL to persist retries and job state across restarts. Monitor ingest freshness, failed imports, job age, upload completion, review queues, and tunnel health.
- Keep pending PVC images in isolated encrypted storage outside backups and version history. Revoke access on review closure, purge the image and any temporary copies, and retry failed deletions with operator alerts. Record the decision without copying card contents to logs or exports. Apply retention and legal holds to case evidence separately.
- Store tunnel credentials, database credentials, storage keys, and identity secrets in deployment-managed secrets. Use synthetic fixtures for GitHub CI. Keep production election evidence, identity documents, and secrets in runtime storage with scoped access.

## Release and recovery

1. Build and test versioned images in GitHub CI. Publish the approved images and have the VPS pull the selected digests over outbound HTTPS. Record application image digests and schema versions for each deployment.
2. Before deploying, verify health checks, database migration compatibility, and the off-host backup. Apply the approved Compose release and check the public tunnel routes and internal services. Keep a previous release available for rollback and the provider console available for tunnel recovery.
3. From outside the private network, verify HTTPS on every public hostname, the expected staff and user authentication flows, and the absence of direct origin exposure. Interrupt a video upload and the tunnel connection and verify both recover. Confirm private evidence is served only to authorized clients and is excluded from edge caching.
4. Restore encrypted database backups and protected evidence from separate off-host storage in a rehearsal environment. Verify rollout and rollback, job recovery, record-to-artifact integrity, and the restricted access checks before the live election. [Implementation plan](implementation-plan.md)
