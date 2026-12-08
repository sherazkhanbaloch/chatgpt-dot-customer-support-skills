# Install the Dot customer-support skills

The package contains seven skills in [`skills/`](../skills/). Use the installation mechanism supported by your ChatGPT or other Agent Skills-compatible environment. Availability and interfaces vary by runtime; this repository does not claim that every agent product supports the same installation workflow.

## Install through a skill manager

In an environment that supports personal skills and repository imports, use a request such as:

> Install all seven Dot customer-support skills from https://github.com/sherazkhanbaloch/chatgpt-dot-customer-support-skills. Use the complete folders under skills/, preserve their supporting resources, and validate them before installation. Keep provider delivery disabled until the accounts, owner authority, and connection capabilities are verified.

If the environment accepts uploaded packages instead, download the repository's source ZIP from GitHub and provide it to that installer. Identify `skills/` as the package location and ask it to install the seven skill folders. The installer should inspect and validate the actual content using its normal supported process.

Cloning or downloading the repository gives you the source files. Installation and provider connection are subsequent steps.

## Preserve complete skill folders

Each skill includes:

- `SKILL.md`: the skill name, description, and operating instructions.
- `agents/openai.yaml`: optional interface metadata for runtimes that understand it.
- `references/`: provider guidance and detailed operating contracts.
- `assets/`: non-secret example records and any referenced interface assets.
- `scripts/`: executable helpers where present.

Copying only `SKILL.md` leaves referenced resources unavailable. Keep each folder intact and retain its exact frontmatter name. The public folder names match the skill names, while a managed installer may choose different internal storage names.

The seven names are:

1. `dot-support-director`
2. `dot-whatsapp-assistant`
3. `dot-tawkto-live-support`
4. `dot-outlook-assistant`
5. `dot-website-knowledge`
6. `dot-owner-approval`
7. `dot-multidevice-operations`

For another compatible agent runtime, follow that runtime's documented skill-loading procedure. Point it at the complete folders and verify that it can load their references. Optional interface metadata may be ignored by runtimes that do not use it.

## Verify installation

Ask the agent to identify the seven installed names and inspect the relevant supporting references. Have it describe the current state separately for skill availability, provider access, business knowledge, authorization, background execution, and device testing.

Use a synthetic request first:

> Use Dot Support Director with the other six skills. Prepare a setup report for regular WhatsApp, WhatsApp Business, Tawk.to, Outlook, and website knowledge. Identify the actual available connection paths. Use mobile, desktop, and browser access as requirements. Prepare drafts without contacting any customer.

An installed skill should discover actual tools rather than inventing a connector or treating configuration examples as working accounts.

## Configure your business

Copy the applicable example profiles into your approved private configuration store. Keep real business state and credentials outside the repository and the installed skill files.

| Configuration | Supply through the appropriate trusted workflow |
| --- | --- |
| Business knowledge | Approved website URLs, source documents, product/catalog sources, languages, regions, and business policies. |
| WhatsApp | Account mode, supported connection route, intended account/conversation scope, and verified owner-approval surface. |
| Tawk.to | Property, available visitor/message/reply capabilities, routine support scope, hours, and escalation destination. |
| Outlook | Intended mailbox/folders, read and draft capabilities, and the required client access paths. |
| Shared operation | Authoritative draft/approval store, conversation ownership, runtime, retention rules, and owner controls. |

Complete provider sign-in and account linking through the provider's secure flow. Keep credentials in the deployment's approved secret mechanism. A user's personal connection does not establish that a separately executing Dot or service account has the same access.

See [connection modes](connection-modes.md) for route-specific requirements.

## Verify before customer-facing operation

Read and draft within the authorized scope first. Verify that the owner can inspect the same draft from the required devices. Any test that sends a message needs authorization for the actual recipient and payload.

For WhatsApp, bind approval to the exact outgoing action. For Tawk.to, record the owner's routine live-support scope and exceptions. Keep Outlook in draft mode unless a separate explicit sending task is authorized.

Complete the [deployment and device checks](deployment-and-device-checks.md). Report partial readiness honestly; a working desktop session does not establish every mobile or background path.

## Run the bundled local tests

The existing Python helper uses the Python standard library. From the repository root, run:

```bash
python3 -B skills/dot-owner-approval/scripts/test_payload_digest.py
```

The tests make no provider calls and send no messages. They validate the payload fingerprint's integrity behavior. Authentication, permission enforcement, shared state, and actual provider operations belong to the connected deployment.

## Update an installation

Use the same supported skill manager to review and apply updated folders. Preserve private configuration, account credentials, and customer records in their separate stores. Read changed operating rules and provider references, then repeat the acceptance checks affected by the update.

Avoid creating duplicate installed copies merely because the managed storage directory differs from the public folder name. Resolve a skill by its exact frontmatter name.

## Common setup gaps

| Observation | Next action |
| --- | --- |
| The agent cannot find a companion skill | Verify all seven names and complete folders were installed. |
| The skills are installed but no account is available | Configure a supported connection for the executing agent identity. |
| Outlook replies exist only in chat | Provide a draft-capable connection, then save and verify the actual mailbox draft. |
| Regular WhatsApp has no live route | Provide available permitted browser control for the owner-linked official Web session, or verify a supported personal-account connector. |
| Tawk.to exposes transcripts but no live agent reply operation | Verify another supported agent transport or retain supervised/draft operation; do not label it unattended live support. |
| A phone and desktop show different draft versions | Refresh from the authoritative shared store or provider draft before approving or changing anything. |
