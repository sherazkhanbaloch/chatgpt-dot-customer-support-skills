# ChatGPT Dot Customer Support Skills

Seven reusable Agent Skills for **regular WhatsApp Messenger and WhatsApp Business**, **Tawk.to live chat**, **Microsoft Outlook email drafts**, and **website product knowledge**. The workflows include owner-approved WhatsApp replies, natural customer support, human handoff, and shared operation across **mobile, desktop, and web browsers**.

This repository contains skill instructions, provider references, example configurations, and a local approval-payload integrity helper. Live operation uses the account connections, browser capabilities, and execution service available in your deployment. Install the skills, configure those connections, and verify the required device paths before enabling customer-facing operation.

## Start here

1. [Install the complete skill folders](docs/installation.md) in a skill-enabled environment.
2. [Choose the connection mode](docs/connection-modes.md) for regular WhatsApp, WhatsApp Business, Tawk.to, and Outlook.
3. Give Dot the approved website and business policies to build its support knowledge.
4. Configure owner approval and human handoff, then complete the [deployment and device checks](docs/deployment-and-device-checks.md).

All supplied account and runtime profiles are examples. They intentionally start disabled or unconfigured.

## Included skills

| Skill | Purpose |
| --- | --- |
| [Dot Support Director](skills/dot-support-director/SKILL.md) | Coordinate channels, prioritize cases, apply business rules, manage human handoffs, and report actual support outcomes. |
| [Dot WhatsApp Assistant](skills/dot-whatsapp-assistant/SKILL.md) | Read available conversations, draft replies, and send exact owner-approved messages through a supported regular or Business account connection. |
| [Dot Tawk.to Live Support](skills/dot-tawkto-live-support/SKILL.md) | Observe supported visitor/chat activity, handle authorized customer conversations, and transfer cases to people. |
| [Dot Outlook Assistant](skills/dot-outlook-assistant/SKILL.md) | Read customer email threads and create verified, unsent reply drafts in the correct mailbox. |
| [Dot Website Knowledge](skills/dot-website-knowledge/SKILL.md) | Build source-backed product and policy knowledge, measure website coverage, and refresh changed facts. |
| [Dot Owner Approval](skills/dot-owner-approval/SKILL.md) | Present complete message reviews, bind approval to the exact action, and handle edits, revocation, and uncertain send outcomes. |
| [Dot Multidevice Operations](skills/dot-multidevice-operations/SKILL.md) | Keep drafts, approvals, conversation ownership, and results consistent across mobile, desktop, and browser sessions. |

Each folder includes its own `SKILL.md` and the supporting resources it references. Install or copy the complete folder.

## Regular and Business WhatsApp support

The WhatsApp skill provides explicit workflows for both account types. An owner of regular WhatsApp Messenger can use an authorized linked WhatsApp Web session or a connector whose personal-account support has actually been verified. A WhatsApp Business app account can use the linked-client workflow, while an eligible Business Platform integration can use its API route.

| Account | Connection path | Reply workflow |
| --- | --- | --- |
| Regular WhatsApp Messenger | Owner-linked official WhatsApp Web with available permitted browser control, or a verified personal-account connector | Read available chats, prepare a draft, obtain exact owner approval, then send through the verified connection. |
| WhatsApp Business app | Owner-linked official Web session, or an eligible configured Business integration | Use the selected transport and preserve the same owner-approval requirement. |
| WhatsApp Business Platform | Configured Cloud API or authorized provider; eligible coexistence where applicable | Process authorized events/history and send approved replies under the API's current delivery rules. |

The account owner completes linking through the provider's secure flow. The package does not collect session cookies, authentication tokens, or phone backup keys. Read access covers the history the chosen connection actually exposes; missing synchronized history is recorded as a gap.

Cloud API service-window and template checks apply to API sends. The linked Messenger and Business app/Web workflows follow their own applicable transport rules. The skill never switches routes to bypass a restriction or the owner's scope.

See the [regular and Business mode reference](skills/dot-whatsapp-assistant/references/personal-and-business-modes.md) and the [account-mode examples](skills/dot-whatsapp-assistant/assets/account-modes.example.json).

## Customer support behavior

### Tawk.to live chat

Dot reads the latest available conversation, retrieves relevant product knowledge, and writes clear, natural replies in the customer's language. It preserves an honest automated identity, avoids unsupported promises, and hands off when a person is requested or an issue exceeds its authority.

Routine incoming replies can use an owner's explicitly authorized live-support scope. Proactive outreach and exceptional business actions need their own scope. The integration must demonstrate actual visitor observation, live-message access, and agent replying before those capabilities are marked ready. Tawk's visitor-widget JavaScript methods are not proof of an external agent-send transport.

### Outlook email drafts

Dot reviews the relevant email thread and prepares a threaded reply in the intended mailbox. The workflow verifies the saved draft, recipients, body, attachments, and provider reference. It preserves edits made from another Outlook client and keeps email delivery outside the default scope.

Microsoft documents draft synchronization for Microsoft 365/Office 365 and Outlook.com across mobile, desktop, and web clients. Each deployment still verifies its account, connection, and client behavior. See [Microsoft's draft-sync guidance](https://support.microsoft.com/en-us/outlook/does-your-app-support-draft-syncing).

### Website knowledge

The knowledge skill inventories approved products, variants, specifications, FAQs, manuals, shipping information, returns, warranties, and other support sources. It records source references, extraction dates, meaningful qualifications, and unresolved conflicts.

Coverage is measured against the discovered in-scope inventory. Blocked, partial, failed, and pending sources stay visible in the report. Current stock, personal order status, and other changing operational facts require an appropriate current business source before a firm claim.

## Owner approval and device handoff

The owner reviews the sending account, recipient, exact message, links, and attachments. Approval applies to that action and version. An unchanged valid approval remains usable when the owner switches devices; an edit to the approved action requires a revised review.

The deployment keeps one authoritative record for conversations, drafts, approvals, ownership, and dispatch outcomes. Mobile review may use an authenticated shared interface even when a worker uses a desktop-oriented provider client. A link opening or notification does not authorize a send.

Continuous monitoring requires an independently running, verified service. A session-bound browser workflow reports its actual availability. Device acceptance includes human takeover, stale previews, reconnects, and simultaneous approvals, with results recorded from observation.

## Validation

The included approval helper computes a fingerprint for the message envelope. It does not authenticate an owner, grant authorization, or transmit messages. Its nine local tests cover content and recipient changes, template variables, links, attachment digests, malformed values, and stable serialization.

From the repository root, run:

```bash
python3 -B skills/dot-owner-approval/scripts/test_payload_digest.py
```

Live provider and device checks are separate deployment work. The [multidevice acceptance reference](skills/dot-multidevice-operations/references/device-acceptance.md) contains 19 shared-state and recovery scenarios, initially marked untested.

## Documentation and contribution

- [Installation and updates](docs/installation.md)
- [Connection modes and official sources](docs/connection-modes.md)
- [Deployment and device verification](docs/deployment-and-device-checks.md)
- [Contributing](CONTRIBUTING.md)
- [MIT license](LICENSE)

Provider guidance was checked on **9 December 2026**. Recheck the linked documentation when implementing or changing a connection. This is an independent community project; product names identify the services the skills can work with and do not imply endorsement by their providers.
