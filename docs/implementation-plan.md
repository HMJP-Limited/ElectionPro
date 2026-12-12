# ElectionPro implementation plan

ElectionPro will help accredited observer organizations and the public document Nigerian elections at polling-unit level. The first release will prove the workflow from offline evidence capture to a reviewed comparison against INEC's Result Viewing Portal (IReV) in one pilot election. [INEC IReV](https://inecelectionresults.ng/elections/types)

The [product specification](product-specification.md) describes the screens, roles, evidence types, decision rules and pilot scenarios. Use its River School example as the common acceptance fixture for the mobile, web and MCP clients.

## Applications and data model

- Build an Android-first Expo app, a Next.js staff portal, and a Next.js reporting dashboard. Use Go with `net/http`, `pgx`, and the official Go MCP SDK. Use PostgreSQL for records, decisions, and audit history, River for durable background jobs, and private S3-compatible storage for media. Use the same Go application services to enforce authorization and validation for the web, mobile, and MCP interfaces. [Go MCP SDK](https://github.com/modelcontextprotocol/go-sdk) · [River](https://riverqueue.com/)
- Version the official polling-unit directory, boundaries, candidate and party rosters, and applicable form templates for each election. Store official polling-unit codes as strings. Model the geographic hierarchy from State or FCT through LGA or Area Council and ward or registration area to polling unit. Map each unit to the applicable constituencies and districts for each contest. [INEC election information](https://www.inecnigeria.org/elections/2027-general-elections-update)
- Identify polling-unit result records by election run, contest, and official polling-unit code. Support concurrent contests and individual reruns, with a link from each rerun to its original poll. Store timestamps in UTC and display election times in West Africa Time.
- Freeze the roster per run. For supplementary polls and reruns, apply approved replacements only to affected units in combined results. Keep the contributing run visible. Scope coverage to the contest's actual boundaries and count each eligible unit once per metric.

## Field reporting and evidence review

| Reporter | Enrolment and reporting |
| --- | --- |
| Assigned observer | An accredited organization vets the observer and assigns units. The observer downloads assignments and election checklists before going offline. |
| Public reporter | Any signed-in member of the public can capture their own Permanent Voter Card (PVC) in the app, attest that the card belongs to them, and select the unit they observed. Reports enter private intake. Staff can triage urgent incidents while the card check is pending. |

- **PVC review.** Restrict card originals to identity reviewers. Review whether the image is legible and appears to show a PVC, retain the decision and timestamp, and delete the image when the review closes. Enable public reports as result-comparison evidence after card approval and evidence verification. Confirmation of card ownership or current voter registration requires authorized INEC access. [INEC observer accreditation](https://www.inecnigeria.org/press/list-of-accredited-observers-for-the-2027-general-elections) · [Nigeria Data Protection Commission](https://ndpc.gov.ng/)
- **Observe the poll.** Record opening, staff and materials, accessibility, accreditation and BVAS, voting interruptions, closing, counting, announcement, posting, and observed transmission. Record cancelled, postponed, and no-poll outcomes with their source and reason. Allow unknown or not observed responses. [INEC election guidelines](https://www.inecnigeria.org/elections/guidelines)
- **Record results and incidents.** Photograph the applicable EC8A-series result sheet and enter party votes and applicable totals. Offer both photo and video for public announcements, polling observations, and incidents such as violence, intimidation, voter suppression, vote buying, and obstruction. Incident reports include time, unit, severity, and whether the reporter witnessed the event. Allow urgent text reports when media capture is unsafe or impractical.
- **Capture field media in the app.** The server accepts field media through the in-app camera workflow with its capture record. Keep each original and its hash and store redacted derivatives separately. Protect ballot secrecy and collect aggregate accreditation figures. Keep incident originals, witness details, and precise locations in restricted case records. Staff can triage, corroborate, refer, and close cases.
- **Sync reliably.** Encrypt local drafts and media and preserve the queue across app restarts. Use client-generated submission IDs, idempotent sync, and resumable uploads. Prioritize urgent text and show whether a report or attachment is saved locally, uploading, or received. [Deployment plan](deployment-plan.md)

### Evidence eligibility

Offer both camera modes for field observations, announcements and incidents. Exclude gallery imports and require an in-app still for sheet transcription. Remind reporters to keep phones out of voting cubicles and protect voters while voting. Keep EC8A-series sheets, EC60(E) posters, announcements and EC40G reports distinct. In the pilot, a poster or announcement alone can prompt investigation. A verified field sheet is required for a published vote comparison. [INEC 2026 guidelines, pp. 15–17](https://www.inecnigeria.org/documents/guidelines/REGULATIONS-AND-GUIDELINES-FOR-2026.pdf)

Track delivery by report and attachment. Preserve independent reports, select one verified field version with a reason, and resolve conflicting evidence before release. Check source integrity, image readability, the sum of party votes, ballots cast and accreditation independently of cross-source differences.

## INEC sourcing, comparison, and publication

1. **Stage the official source.** Begin with reviewer-assisted IReV imports. Record the official artifact or permitted reference, retrieval time, election run, contest, and unit code. Keep official collation documents and declarations with their own provenance. Evaluate INEC-authorized APIs, event feeds, file exports, MCP, and permitted polling of published artifacts. Confirm coverage, terms, request limits, and correction handling before enabling an adapter. Automated INEC access is still unverified. Partner alerts may identify new results for review. Verify the underlying INEC artifact before using it in an IReV comparison. [INEC contact](https://www.inecnigeria.org/contact) · [Nigeria Election Data Observatory](https://dataphyte.org/projects/nigeria-election-data-observatory)
2. **Verify each side.** Reviewers compare the field sheet and IReV artifact side by side. Verify each transcription against the original, with a second reviewer checking the figures. Use the announcement as supporting evidence. Flag unreadable sheets, incorrect forms, omissions, arithmetic issues, or conflicting submissions for review and retain each version.
3. **Compare the same poll.** Join by election run, contest, and official unit code. Compare the verified candidate or party votes and applicable totals. Show each field value, IReV value, and signed difference as `IReV − field`. Preserve blank values distinctly from confirmed zeroes. Use **Match** or **Discrepancy** for complete verified pairs, and **Awaiting field evidence**, **Awaiting IReV**, **Needs review**, or **No poll** as applicable. A discrepancy opens a review case with the affected fields, source versions, and resolution history.
4. **Publish as review is completed.** Give signed-in users live coverage, IReV availability, and released comparisons both before and after INEC declares the contest. Count each polling unit once per contest in coverage. Display the number of units covered and the expected total, source links, when the source was last checked, any known publication time, and when data was received. Release reviewed corrections with their revision history. Label monitoring figures as independent and show the official declaration when available. Publish aggregate incident statistics and protect small groups whose counts could reveal individuals. Confirm applicable publication rules before the live pilot. [Electoral Act 2026](https://www.inecnigeria.org/documents/Electoral-Act-2026.pdf)

### Release and correction rules

Track poll outcome, delivery, source availability, comparison, approval and INEC declaration separately. Include **Awaiting both** for an empty unit. Keep **Cancelled**, **Postponed** and **No poll** separate from vote figures. Failed checks show the last known source state and its age. Count field coverage, available IReV sheets and published comparisons against the eligible roster. Calculate discrepancy rates over published pairs.

Bind approval to both source revisions. Reopen on replacement, retain the earlier release in history, exclude it from current aggregates during review and require fresh approval. Use the same published snapshot for dashboard, MCP and reviewed CSV/PDF exports. Target online refresh within 60 seconds of an eligible change during the pilot. Report upstream discovery delay separately.

## MCP interfaces

Use Streamable HTTP and application OAuth for remote clients. Keep tool authorization, input validation, and audit rules in the same Go services used by the portal. Scope tokens to the intended interface and show connection details, scopes, import health, and activity in the staff portal. [MCP transports](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports) · [MCP authorization](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)

| Interface | Capabilities |
| --- | --- |
| Admin `/mcp/admin` | Manage elections, directories, users, roles, assignments, identity checks, evidence, incidents, source configuration, imports, discrepancy cases, exports, publication, corrections, and audit. Require a second authorized approver for publication, retraction, role elevation, and bulk deletion. |
| Ingestion `/mcp/ingestion` | Give internal workers scoped tools to stage source artifacts, submit batches, and check job state. Deduplicate by source reference and artifact hash, retry transient failures, and retain replaced source versions. Staff verify and publish through their authorized workflow. |
| Reports `/mcp/reports` | Provide read-only access for signed-in users. Filter by election, run, contest, and geography. Return paginated polling-unit reports and rollups through the highest level applicable to each contest. Include coverage, availability, comparison status, source freshness, published revisions, and aggregate incident statistics. |

Authorized staff MCP clients can retrieve originals with the same record-level permissions as the portal. Return a short-lived authenticated streaming reference with the content type and hash. Audit downloads and enforce identity-review permissions for PVC originals while the review is open.

## Pilot acceptance

Use hybrid delivery. Demonstrate each increment with synthetic records, incorporate observer and reviewer feedback, then apply the live pilot checks in the [product specification](product-specification.md#pilot-acceptance-and-delivery).

- **Field capture and enrolment.** On a low-cost Android device, exercise both reporting groups, capture photos and video offline, restart the app, interrupt sync, and verify each original arrives once. Confirm urgent text reaches triage while the PVC review is pending and the PVC image is deleted when review closes.
- **Verification and access.** Test missing, duplicate, delayed, unreadable, conflicting, misidentified, and replaced records, plus reruns and blank versus zero. Exercise election setup, import review, publication, correction, and original retrieval through MCP. Verify portal and MCP access parity and reporting at every applicable geographic level before and after a simulated declaration.
- **Rollout.** Rehearse with synthetic data. Confirm the pilot organizer, election location, forms, observer rules, publication policy, and data protection assessment before live collection. Measure upload reliability, import freshness, review turnaround, coverage, and comparison accuracy before expanding.
