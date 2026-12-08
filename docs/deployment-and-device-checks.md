# Deployment and device verification

The required owner surfaces are **mobile**, **desktop**, and **web browsers**. Verify the specific devices, apps, and browsers the owner will use. This document defines acceptance work; it is not a record that any particular deployment has passed.

Use the [multidevice operations skill](../skills/dot-multidevice-operations/SKILL.md) and its [complete acceptance reference](../skills/dot-multidevice-operations/references/device-acceptance.md) during setup. The latter includes 19 shared-state and recovery scenarios.

## Choose an execution mode

| Mode | What must be available | What may be reported |
| --- | --- | --- |
| On-demand | An authorized agent session, required connection or permitted browser capability, and current context. | Work completed during the observed session. |
| Scheduled | A configured supported scheduler, available credentials/tools, and a verified execution result. | The actual schedule and observed runs, including failures or gaps. |
| Continuous | An independent running worker, suitable event/live transport, durable state, and health evidence. | Continuous coverage only for the verified channels and observation period. |

A linked Web workflow depends on the actual available session. Installing skills does not start a worker, keep a browser signed in, or establish uninterrupted monitoring.

## Establish shared authoritative state

The deployment supplies controlled stores for:

- Provider events, message references, and synchronization checkpoints.
- Conversations and the currently assigned human or agent.
- Draft IDs, versions, source context, and knowledge revisions.
- Authenticated owner decisions bound to the exact outgoing action.
- Dispatch claims, provider results, and unresolved outcomes.

Keep credentials in the supported secret store. Keep customer records separated by account and access scope. A device-local approval flag or a screenshot does not establish sending authority.

The approval fingerprint helper can detect changes to a materialized payload. The application's authenticated approval and dispatch controls enforce the decision. An implementation must verify both.

## Verify channel behavior first

1. Confirm the executing Dot's intended account or service identity and actual connections.
2. Verify read operations within the authorized account and conversation scope.
3. Prepare a complete draft with relevant source evidence.
4. For Outlook, save the reply draft and read it back to confirm the intended unsent object.
5. Verify owner review and current conversation ownership before any permitted send.
6. Use only an explicitly authorized test destination and exact payload for live send verification.
7. Record what the provider or UI actually confirms: drafted, saved, accepted, sent, delivered, read, failed, or unknown.

Use synthetic/local records for failure and concurrency exercises when possible. A request to install the package does not authorize sending a test to a customer.

## Verify the owner surfaces

Start each result as `not_tested`. A provider feature description is useful setup evidence but does not establish that a particular account or device has passed.

| Surface | Required experience |
| --- | --- |
| iOS/iPadOS | Read current context; inspect/edit drafts; approve or reject where applicable; see results; pause or request human takeover through a verified app or secure browser path. |
| Android | The same operations against the same shared records. |
| Windows | The same operations through the chosen desktop app or browser. |
| macOS | The same operations through the chosen desktop app or browser. |
| Mobile browsers | Readable full-message review, usable attachments and controls, current state, and a working authentication path. |
| Desktop browsers | Correct account identity, shared drafts and decisions, usable review controls, and visible operation results. |

Choose and test the actual browsers in scope. Do not infer Safari, Chrome, Edge, and Firefox behavior from a single client. When a native client lacks a function, verify and document the alternative browser/shared-interface path.

Tawk's knowledge-base setup currently uses its web dashboard or Windows/macOS apps; native Android/iOS app setup is not documented as available. See [the provider's setup guide](https://help.tawk.to/article/setting-up-your-knowledge-base), checked **2026-12-09**.

## Exercise the important transitions

Use the complete 19-scenario reference for detailed expected outcomes. At minimum, demonstrate these transitions before claiming device handoff or unattended support is ready:

- **Phone edit → desktop review:** the older preview cannot authorize the changed payload.
- **Two approvals → one attempt:** simultaneous clicks resolve to one authoritative dispatch claim.
- **Notification → review:** opening a link is read-only and cannot send a message.
- **Offline → online:** current drafts, recipient details, approvals, and conversation state are re-fetched.
- **Human takeover → paused agent:** a person's claim from another device stops pending automated replies.
- **Provider timeout → reconciliation:** an unknown result is investigated before a retry.
- **Credentials revoked → stopped actions:** the affected account stops live operations and exposes the real reconnect requirement.
- **All clients closed → worker check:** continuous coverage is claimed only if the independent service continues operating with evidence.
- **Outlook mobile edit → desktop continuation:** the same provider draft is refreshed and the owner's changes are preserved.

Include a global/channel pause and test it at the server dispatch gate. Preserve already accepted provider outcomes honestly; a pause or revocation does not undo a message already sent.

## Record evidence and readiness

For each check, record the account scope, client/OS version, timestamp, test method, observed result, evidence reference, and any remaining issue. Use `passed`, `failed`, `blocked`, or `not_tested` and keep private evidence in the approved store.

Report readiness in separate fields:

| Field | Evidence |
| --- | --- |
| Skills installed | All required names and referenced resources are available. |
| Connections verified | Actual permitted account operations have been observed. |
| Knowledge ready | Source inventory, usable evidence, freshness, and important gaps are recorded. |
| Authorization ready | Owner identity, review binding, scoped live support, and human takeover are established. |
| Runtime verified | The chosen on-demand, scheduled, or continuous mode has observed execution evidence. |
| Device paths verified | Required actions passed on the specific owner surfaces in scope. |

Describe partial readiness precisely. For example: “Outlook draft saving is verified on the server; the mobile client refresh remains untested.” Preserve pending work when a connection or session becomes unavailable, and report the actual interruption.

## Ongoing checks

Track worker health, event lag, subscription expiry where applicable, unanswered cases, unknown send outcomes, failed handoffs, and stale knowledge. Renew or recover using the provider's documented mechanisms. Recheck affected device paths after significant client, connector, authentication, or approval-interface changes.

Keep these observations in private operational records. Public contributions should use synthetic or redacted evidence and follow [the contribution guide](../CONTRIBUTING.md).
