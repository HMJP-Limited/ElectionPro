# ElectionPro product specification

ElectionPro helps people answer three questions about a Nigerian polling unit. **What was observed? What did INEC publish? Where do the figures differ?** An observer can work offline, a citizen can report a disruption, and a reader can follow the same contest from one polling unit to the highest applicable level.

**Design status.** This specification describes the planned product. The screen concepts use a fictional training election, invented parties and synthetic counts. All times shown are West Africa Time (WAT).

![How the mobile app, review portal and reports connect to Go services, workers and data stores](screens/structure.png)

## One election day at River School

| Time | What happens in Ward 04, polling unit 007 | What the next person sees |
| --- | --- | --- |
| 07:45 | An assigned observer opens a downloaded polling pack. | The coordinator sees the last successful sync. The phone shows offline work separately. |
| 13:10 | A public reporter records an obstruction. | At 13:15 the text reaches the incident team while the video uploads. |
| 16:05 | The observer queues a sheet and announcement. A second person reports the same count. | Staff see two reports for one unit. The ward gains one unit of coverage. |
| 16:22 | Reviewers find differences in two party rows even though the totals agree. | A case opens with both source versions and the exact differences. |
| 16:30 | A second person approves publication. | Readers see the discrepancy during counting. A later correction keeps the earlier revision accessible. |

The [implementation plan](implementation-plan.md) defines delivery and the [deployment plan](deployment-plan.md) defines hosting. This document defines screen behaviour, evidence rules, who may act, and what the pilot must demonstrate.

## Who can do what

A single account may hold several roles. The active organization, election and assignment determine the records each role can access. Staff sign in with multifactor authentication (MFA). Every privileged read or change records the actor, time, record, and action. A person holding two roles still counts as one person for approval.

| Role | Starting screen | Actions and boundaries |
| --- | --- | --- |
| Signed-in reader | Live reports | Browse released results, status, source references, corrections and aggregate incidents. Reading requires sign-in only. |
| Public reporter | Reporter enrolment | Capture own Permanent Voter Card (PVC), attest ownership, select an observed unit, submit evidence and see personal receipts. |
| Assigned observer | My assignments | Use organization vetting, download polling packs, complete checklists and submit reports for assigned units. |
| Coordinator | Coverage | Manage organization members, assignments and replacements. Follow late check-ins and gaps by polling unit. |
| Identity reviewer | Card checks | Inspect pending PVCs, approve, decline or request a fresh capture. Record a reason and close the image review. |
| Incident responder | Incident inbox | Acknowledge, corroborate, refer and close cases within assigned scope. Access witness details only with explicit case permission. |
| Result reviewer | Verification queue | Transcribe or check evidence, resolve conflicts, request publication and explain proposed corrections. |
| Publication approver | Release queue | Inspect sources and changes. Approve or return another staff member's proposal, including a retraction. |
| Administrator | Election setup | Configure organizations, election data, staff roles, integrations, retention and audit. Sensitive media access requires the relevant record permission. |

### Navigation and common controls

- **Mobile** opens on Home with the current election, unit, contest and connection state. Bottom navigation links Home, My reports, Sync and Live reports. Keep Report incident within one tap of Home. Account holds language, permissions, help and sign-out.
- **Staff portal** groups Setup, Operations, Evidence, Results and Administration. Preserve filters and list position when opening and closing a case. Show assignment owner and last update. Reject a stale edit and offer to reload the latest version.
- **Reporting dashboard** offers election search, coverage, results, incident summaries and corrections. Carry the election run, contest and geographic filters into shared links, exports and MCP queries.
- **Accessibility** uses large touch targets, screen-reader labels, scalable text and words alongside colour. Provide a low-data list without auto-playing video. Pilot in English and prepare labels for Nigerian Pidgin, Hausa, Yoruba and Igbo.

## The election and its records

### Configure an election before inviting observers

1. **Election setup** creates the event, dates, time zone, run type and contests. Import versioned INEC reference data for units, boundaries, participating parties, candidates and applicable forms. A general election may have several contests at each unit.
2. **Import preview** shows the source, effective date, expected counts, proposed changes, duplicate codes, unmapped units and missing rosters. Resolve blocking errors before activating a revision. Preserve the revision already used for a submission.
3. **Assignment board** filters the eligible units by contest and location. Assign observers, show gaps and overlaps, and track invitations and downloaded packs. Reassignment preserves earlier submissions and updates access on the next connection.

### Geographic and electoral boundaries

Store each full INEC polling-unit code as text, preserving leading zeroes. Short labels such as PU 007 are local display labels. The directory path is State or FCT → LGA or Area Council → registration area or ward → polling unit. Map each unit to its electoral boundaries for the selected contest. A legislative constituency may cover only part of an LGA.

| Contest | Highest reporting level |
| --- | --- |
| President | National, including the 36 states and FCT |
| Governor | Participating state |
| Senate | Senatorial district |
| House of Representatives | Federal constituency |
| State House of Assembly | State constituency |
| FCT Area Council chair or councillor | Area Council or ward respectively |

### How records relate

| Record | Relationship and ownership |
| --- | --- |
| Election run | Contains contests and a snapshot of eligible units. An off-cycle poll or by-election can cover a subset. Link reruns and supplementary polls to their predecessor and affected units. |
| Unit in a contest | One record per **run + contest + official unit code**. It can have many assignments, field reports, incident links and INEC source versions. A unit-wide incident may span contests and retains one case ID. |
| Report and evidence | One account submits a report with zero or more captures. Store each file once with its source, capture time and hash. Enrolment images belong to a separate identity record. |
| Comparison | References one accepted field version and one verified IReV version for the same key. Each revision has its own checks and possible discrepancy case. |
| Publication | References an approved comparison revision. Its rollups use eligible units once. An official declaration is a separate sourced record. |

Keep each run independently inspectable. For combined reporting, apply the approved replacement mapping only to affected units and label the run contributing each figure. [INEC election information](https://www.inecnigeria.org/elections/2027-general-elections-update)

## Field app · assigned observer

![Assignment, field result entry and offline queue for the fictional River School polling unit](screens/field.png)

### From check-in to submission

| Screen | What the observer sees and does |
| --- | --- |
| My assignments | Select the election and full unit code, confirm the location and download the roster, forms and checklist. Show pack revision, storage needs, readiness and last successful sync. |
| Observe poll | Record arrival, opening, staff, materials, access for voters with disabilities, queue, ballot secrecy, BVAS accreditation, interruptions, resumption and closure. Capture time, notes and optional media at each stage. Allow unknown, not observed and not applicable. |
| Count and posting | Record observers or agents present, sorting, objections, recounts, announced figures, signing and stamping as observed, public posting, and transmission observed or unknown. Keep accreditation counts aggregate. |
| Record result | Pick the contest and source type. Photograph a readable sheet where allowed. Enter figures in roster order and add announcement photos and video. Switch contests via a fresh draft for the selected contest. |
| Review and send | Check full unit code, contest, sheet, totals and flags. Save exactly what was observed, including inconsistencies. Give each draft a stable ID before queueing. |
| My reports | Open a receipt, see the status of each file, respond to a reviewer or submit a correction linked to the original. The first submission stays traceable. |

**What offline means.** After initial enrolment and download, the observer can reopen work after a restart. Keep drafts encrypted and bound to the account. Show “Saved on device” until a server receipt arrives. If the session expires, preserve work during sign-in. If the unit changes or an assignment expires, keep the original location and route the submission to staff for resolution.

## Field app · public reporting and incidents

![Public reporter enrolment, an urgent obstruction report and a separate video upload receipt](screens/incident.png)

### Enrolment and privacy

A reader chooses **Become a reporter**, reads the purpose and deletion notice, attests ownership and photographs their own PVC. A reviewer checks legibility and appearance. A pending reporter can submit to private intake. A rejected or unreadable image prompts a new capture. A result waits for card approval and evidence review. Urgent incidents go to triage as soon as their text arrives.

Card review establishes a documented check and attestation. Ownership or registration verification would require an authorized INEC service. Delete the local image after confirmed transfer, close access and purge the server image when review closes, and retain the decision, reason code and timestamp. Keep card contents out of logs, reports, exports and backups.

### Incident handling

- **Report incident** captures unit, time, type, severity, witnessed or relayed account, description and optional media. Support violence, intimidation, voter suppression, obstruction, vote buying, accessibility failures, material delays and other irregularities. Staff can record a later update if the situation changes.
- **Receipt** distinguishes queued, delivered and acknowledged. Text goes first. If recording is unsafe or the camera fails, send the text alone. Show attachment progress independently. Delivery confirms receipt by ElectionPro.
- **Incident inbox** orders urgent and unacknowledged reports first. An assigned responder records acknowledgement, corroboration, referral, follow-up and closure. Link related submissions to one case while preserving every source. Publish only approved aggregates with identifying combinations suppressed. [Nigeria Data Protection Commission](https://ndpc.gov.ng/)

## Capture, forms and evidence integrity

### Camera and sync screens

**Open camera → Photo or Video → Preview → Retake or Attach.** Offer both modes for observations, public announcements and incidents. Capture a legible still for result transcription. The in-app camera is the only field-media input. Exclude gallery, file picker, share-in and externally supplied URLs. Use a separate import path for authorized INEC documents. Capture restrictions apply to both reporter groups.

Before recording, remind users to keep phones out of voting cubicles, avoid photographing voters while voting and protect marked ballots. Respect local directions. Provide a text-only path and record why expected evidence is unavailable. A public reporter account confers no observer accreditation. [INEC 2026 guidelines, pp. 15–17 and 37](https://www.inecnigeria.org/documents/guidelines/REGULATIONS-AND-GUIDELINES-FOR-2026.pdf)

| Evidence type | Capture and treatment |
| --- | --- |
| EC8A series | Record the correct contest-specific sheet, form identifier where visible, page completeness, signature and stamp observations. Use a verified legible image as primary field evidence. |
| EC60(E) posted result | Record whether and when the notice was posted. Capture the poster as a distinct source. A poster-only report can flag a lead and waits for sheet verification under the pilot policy. |
| Announcement | Attach photo or video and separately transcribe what was announced. Flag disagreement with the sheet for review. |
| EC40G or cancellation notice | Record observed non-holding, cancellation, reason, source and affected contest. Require corroboration of the official outcome and preserve the link to any later poll. |
| Collation and declaration | Record the applicable level, form and version, source, time, and declared figures. Support EC8B–EC8E series where applicable. Keep official totals separate from monitoring rollups. |

### Recovery and custody

The **Sync** screen shows progress per report and attachment, last attempt, reason for failure and Retry. Encrypt the local queue using device-protected keys. Persist capture ID, reporter, time, unit, contest when applicable, media type, byte count and hash. A hash checks file integrity. Reviewers still assess what the recording depicts.

On reconnect, send urgent text first and resume confirmed parts. Low storage triggers a warning before recording. A hash mismatch requests retransmission from the original. Release local evidence only after confirmed server integrity. Keep immutable originals, derived redactions and a record of every access. Limit precise locations and identities to authorized cases. Apply the operator's approved retention and hold schedule.

## Staff portal · verification and discrepancies

![Review screen with three fewer votes for Party A on IReV and three more for Party B](screens/review.png)

**River School illustrates why every party row matters.** Both sheets show 230 valid votes and 235 ballots cast. The field sheet records 138 for Party A and 72 for Party B. IReV shows 135 and 75. Two differences survive even though the totals agree.

1. **Verification queue** groups reports by run, contest and unit. A reviewer opens the field and IReV images, zooms or rotates the view, checks source identity and transcribes each column. A different reviewer checks each transcription. Show additional reports and a separately playable announcement. Record why one version was selected.
2. **Compare** calculates signed differences as IReV minus field. Check party sum against valid votes, valid plus rejected against ballots cast, and ballots cast against accredited voters where applicable. Capture registered, accredited and applicable ballot-accounting fields. Flag inconsistencies separately from cross-source differences.
3. **Discrepancy case** records source versions, owner, notes and resolution. Preserve printed figures when a check fails. Flag a suspected wrong form, cancellation or arithmetic issue for human review. Only INEC can establish the official outcome.
4. **Release queue** shows exactly what readers will see. A second authorized person can approve or return the proposal. A discrepancy can be published as a documented difference while investigation continues. Preserve the author, approver, reason and time.

## Live reports · dashboard and MCP

![Ward overview showing nine field sheets and eight IReV sheets out of twelve eligible units, with seven released comparisons](screens/reports.png)

### Read the same numbers at every level

**Choose election → Run → Contest → Area → Unit.** Show status, as-of time, coverage counts, revision and source links. Let readers find a full unit code directly, filter by discrepancies or missing evidence, and return to their previous results. Show independent monitoring and any official declarations in separate labelled sections before and after declaration.

In Ward 04, nine of twelve units have eligible field sheets, eight have an identified IReV sheet, and seven have a published comparison. Six match. One differs. The discrepancy rate is **1 of 7 compared**, with five units still outside the published comparison set. Each metric counts unique eligible units. Display cancelled and unheld units separately within the expected roster and disclose that denominator.

### Open a unit or export a report

The unit page shows polling status, field and IReV availability, whether review is pending, published rows and totals, correction history, and permitted source references. Include observed and retrieved times where known. A missing source is labelled pending or unknown. It contributes no invented votes. Label partial totals with their unit coverage. Compare aggregated votes over the same set of released pairs on both sides.

Reviewed CSV and PDF exports carry the filters, revision, source references, coverage and time. Restricted evidence packages require staff permission and an audited export record. The incident summary withholds small identifying groups, individual footage, witness details and precise locations. Apply the same release and suppression rules through MCP.

## Status, corrections and source freshness

Model these states separately so a delayed file, pending review or official declaration cannot silently change the evidence.

| Dimension | States and transitions |
| --- | --- |
| Poll | Scheduled, open, interrupted, closed, counting, announced. Record postponed, cancelled and no poll as distinct outcomes. Preserve the reason and source. |
| Submission | Draft → queued → received → under review → accepted, returned or declined. Each attachment tracks its own upload and integrity status. |
| IReV source | Unchecked, checked and pending, available, replaced. Show the last successful check and a separate stale or failed-check indicator. |
| Comparison | Awaiting both, awaiting field evidence, awaiting IReV, needs review, match or discrepancy. Confirmed no poll, cancellation or postponement replaces the comparison in the unit view. |
| Release | Pending approval, published, superseded or retracted. Readers see release history and a reason for each change. |
| Declaration | Pending or officially declared with source and date. An amended declaration gets a new version. Review and publication can continue across both phases. |

### Decision rules

- **Delay or outage.** Show when a successful check last found the unit, plus when the latest attempt failed. If an image was already seen, keep its provenance and flag its age. Unchecked and failed checks cannot establish that INEC has yet to publish a sheet.
- **Missing data.** When a source is absent, show which side is awaited. Blanks, illegible values, unresolved conflicting reports, wrong unit or contest and outstanding arithmetic checks require review. An explicit zero counts as a value. Only complete checked pairs yield match or discrepancy.
- **Repeat submissions.** A retry with the same ID reuses its receipt. Independent reports remain separate. Equivalent evidence can corroborate a unit. Conflicts require a recorded adjudication before comparison.
- **Correction.** Suppose a new IReV version for River School shows 138 and 72 at 17:10. Mark the previous comparison under review, retain it as history and exclude it from current rollups pending recheck. After fresh checks and approval, publish a match. Ward coverage returns to seven comparisons and the discrepancy count falls to zero if every other record stays unchanged. Invalidate outdated approvals when source versions change.

## Staff portal · coverage and review queues

![Coordinator view with assignment gaps, pending source checks and seven releases in Ward 04](screens/desk.png)

Eleven field reports can still leave three polling units uncovered. The coordinator opens the list of missing sheets, checks whether anyone is assigned and follows up with the organization. A submitted incident or a successful check-in alone cannot satisfy result-sheet coverage.

| Open from the portal | Staff action | What changes |
| --- | --- | --- |
| Coverage → Assignment board | Filter missing sheets, unassigned units, offline observers and overdue check-ins separately. Assign a replacement. | The replacement sees the unit in the next pack. Keep original receipts and assignment history. |
| Source checks → PU 006 | Confirm the contest and source, record a check and stage a newly located sheet. | IReV availability updates when the artifact is identified. Vote figures wait for verification. |
| Discrepancies → D-012 | Inspect the signed differences and linked evidence. Add a finding or flag a new source. | The case stays open after publication until the assigned reviewer records a resolution. |
| Publication → History | Review which source versions were released, by whom and when. | A correction goes to a separate approver with the old and proposed values visible. |

## Operations and component relationships

### From screen action to system record

| Surface | Service and dependency | Result visible elsewhere |
| --- | --- | --- |
| Election setup and assignments | Go validates INEC directories and writes versioned packs in PostgreSQL. | Observer downloads, available contests and reporting denominators use the same roster. |
| Camera, My reports and Sync | Go records intake and authorizes uploads. The private store holds originals. River workers verify integrity and create review copies. | Staff see text on receipt and individual media when verified. |
| Identity and incident inboxes | Separate scoped services track card review and incident handling. | A decision affects evidence eligibility. Urgent triage continues independently. |
| Source monitor | A Go adapter stages IReV artifacts through internal ingestion MCP. River schedules checks, retries and deduplication. | Reviewers see versions, queue age, errors and retrievable sources. |
| Review and release queues | Go stores checked transcriptions, compares the selected pair and commits an approved revision with its audit record. | The dashboard, reports MCP and exports read the same published snapshot. |
| Administration | Roles, integration scopes, media access, audit history, retention and worker health share the portal's authorization policies. | Coordinators track gaps and administrators investigate failures without exposing restricted data to readers. |

### INEC acquisition

Start with reviewer-assisted imports from [IReV](https://inecelectionresults.ng/elections/types). Record source identity, full unit code, contest, revision, retrieval time, permitted artifact or reference, and checksum when available. A fresh source can arrive before field evidence. Keep independent queues for either arrival order.

Evaluate authorized INEC events, APIs, secure exports, an upstream MCP service, and permitted checks of published artifacts. Compare access terms, election coverage, correction signals, freshness and request limits. A partner alert prompts verification against INEC. The source monitor shows last check, last success, backlog and retries. Preserve manual fallback and use bounded retry delays on errors. [INEC contact](https://www.inecnigeria.org/contact)

**Live reporting** means accepted coverage and approved releases refresh during counting. As a pilot target, refresh an online reader within 60 seconds of an eligible change. Measure the time from INEC publication to discovery separately when publication time is known. An automated INEC feed and its latency remain unconfirmed.

## MCP and staff administration

Use the same Go services for the staff portal and Model Context Protocol (MCP). Scope tokens to their interface and check the caller's role, organization, election and record on every operation. The portal's Integrations screen shows endpoint, authorized client, scopes, expiry, recent activity and revocation. [Deployment and hostnames](deployment-plan.md)

| Interface | Example request | Expected behaviour |
| --- | --- | --- |
| Reports · read only | “Which units in Ward 04 have a discrepancy in the governorship contest?” | Return PU 007 at 16:30, signed differences, seven published pairs out of twelve units, revision and time. Return the corrected snapshot after reapproval. |
| Reports · read only | “Show coverage for this senatorial district and list missing units.” | Resolve its eligible units, show the denominator and page through missing field evidence and IReV status separately. |
| Admin · scoped staff | “Reassign PU 007, open the evidence and propose a correction.” | Apply each permission independently. Return the assignment history, an authorized stream and a reviewable proposal. A second eligible person approves. |
| Ingestion · private service | “Stage this INEC batch and report failures.” | Check source keys, reuse known artifacts, retain replacements and return job and per-record status. New items enter review. |

### Staff portal and MCP parity

- **Setup and Operations** cover elections, units, rosters, organizations, roles, assignments, queues, incident cases, source configuration, failed jobs and retries.
- **Evidence and Results** cover card decisions, source selection, file review, comparison, dispute resolution, release, retraction, correction and exports. An authorized client may retrieve originals through short-lived, account-bound streams. Recheck permissions on resume and log each download.
- **Administration** covers integrations, scoped access, retention, holds, audit search and service health. A second authorized person must approve role elevation, bulk deletion, publication and retraction. Show the affected records and changes before approval.
- **Shared contract** returns stable IDs, active filters, revision, time, pagination and actionable errors. Use request IDs for retryable writes and reject stale versions. Test every portal operation against its MCP equivalent, including denied requests. Treat imported text as evidence data throughout review.

## Pilot acceptance and delivery

Use short development iterations with a field rehearsal after each usable increment. Review the screens with observers, responders and readers. Keep live election use behind the pilot checks below.

| Increment | Demonstration required |
| --- | --- |
| Polling pack and offline intake | On a low-cost Android phone, enrol both groups, switch concurrent contests, restart in airplane mode, capture photo and video, interrupt an upload and recover one intact copy with a receipt. Reject externally supplied field files. |
| Incidents and identity | With a pending PVC, send an urgent report while video is stalled. Confirm triage, restricted access, image deletion, resubmission and protection of personal details in summaries and exports. |
| Verification | Reproduce the River School example. Test equal totals with different rows, conflicting reports, a missing sheet, a poster alone, unreadable fields, zeroes, duplicate retries, wrong contest, cancellation and a rerun. |
| Publication and MCP | Rehearse publication, correction and retraction across declaration. Match dashboard, report queries and exports for the same revision. Verify two-person approval and original downloads, including denied, expired and revoked requests. |
| Private deployment | Exercise real tunnel routes, source outages, backup restoration, rollback and upload recovery. Verify private-only origins and internal ingestion. Measure peak load, review throughput and time from release to display. |

### Decisions still needed for a live election

| Owner | Evidence needed |
| --- | --- |
| Election lead | Participating organization, geography, election pack, actual forms, assignments, responder contacts and review staffing. |
| Privacy and election leads | Approved PVC processing basis and deletion procedure, evidence retention and transfer arrangements, recording guidance, incident disclosure thresholds and applicable live publication rules. |
| Data lead | Documented IReV retrieval method, permission for artifact use, correction handling and tested manual coverage if automation is unavailable. |
| Operations lead | Domain, storage and recovery targets, expected upload volumes, tested capacity and named support contacts during the pilot. |

After the pilot, review lost or duplicated reports, upload completion, stale-source time, case response, correction rate, coverage and comparison accuracy against manually checked samples. Use those results to decide how far to expand.
