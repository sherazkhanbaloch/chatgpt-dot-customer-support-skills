# Connection modes and provider requirements

Both **regular WhatsApp Messenger** and **WhatsApp Business** have explicit workflows in this package. Choose the route that is available for the actual account and executing agent. The instructions and example profiles describe how to use a connection; they do not provision or host that connection.

Provider documentation was checked on **2026-12-09**. Confirm current requirements, supported account types, and granted capabilities during implementation.

## WhatsApp: regular Messenger

### Owner-linked official WhatsApp Web

Use the official Web client with an available permitted browser-control capability. The owner links the device through WhatsApp's secure authentication flow and confirms the intended account on the primary phone. Follow the browser environment's authentication handoff requirements.

After linking, verify the account and permitted conversation scope. Read the history actually exposed, draft in the shared review store, obtain exact owner approval, recheck the destination and latest messages, then send the approved payload once through the live session.

Preserve an existing composer draft unless changing it is authorized. When the UI does not expose a provider message ID, retain the local operation record and observable message/status evidence. Inspect the conversation after an interrupted send before retrying.

WhatsApp documents that linked-device history can be incomplete. Treat unavailable history as a gap rather than an empty conversation. Session-based use requires the linked session and the execution environment to remain available.

Official references:

- [WhatsApp Web](https://web.whatsapp.com/)
- [About WhatsApp Web](https://faq.whatsapp.com/668538004658079/)
- [Link using a phone number](https://faq.whatsapp.com/1324084875126592/)
- [Linked-device message history](https://faq.whatsapp.com/653480766448040/)
- [Unlink a device](https://faq.whatsapp.com/834124628020911/)

### Supported personal-account connector

Use a connector only after its regular-account support, account eligibility, permissions, and actual operations are established. A product described generally as a WhatsApp integration may support Business accounts only. Verify read access, draft handling, sending, media access, and status evidence separately.

Keep the same exact owner-approval gate regardless of how much technical sending permission the connector holds. Store an authorized connection reference, never copied session credentials.

## WhatsApp Business app and Business Platform

The Business app can use an owner-linked official Web session with the same review and approval workflow. An eligible account can alternatively use coexistence or a configured Business Platform/provider integration.

For API operation, implement the documented event authentication, durable ingestion, history scope, and delivery-state handling. API free-form service messages require an applicable open customer-service window; eligible templates are used when required. Recheck eligibility when sending and show any changed rendered message for owner approval.

These API-specific window/template checks apply to the API transport. Ordinary Messenger and Business app/Web replies follow their own applicable rules. Record the actual transport and keep it within the owner's authorized scope.

Official references:

- [Business app device linking](https://faq.whatsapp.com/878854700132604/)
- [Business Platform overview](https://developers.facebook.com/documentation/business-messaging/whatsapp/overview/)
- [Business app coexistence onboarding](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-business-app-users/)
- [Service messages and customer-service windows](https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/send-messages/)
- [Create a webhook endpoint](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/create-webhook-endpoint/)

The package's [account-mode examples](../skills/dot-whatsapp-assistant/assets/account-modes.example.json) include regular linked Web, regular supported connector, Business linked Web, and Business Cloud API records. All start disabled and unconfigured.

## Tawk.to live support

Verify these capabilities individually for the intended property:

| Capability | Evidence needed |
| --- | --- |
| Visitor monitoring | Actual property-scoped visitor observations and their timestamps. |
| Live message access | Current customer and agent messages, including ownership changes. |
| Agent replying | A supported operation that posts as the intended support agent. |
| Human handoff | An observable transfer or accepted assignment, with an offline fallback. |
| Background operation | A running service and transport that remain healthy when owner clients close. |

The public JavaScript API controls the visitor widget; prefilling its input is not an agent-send operation. Documented webhooks provide lifecycle and transcript events, which do not by themselves establish a full live conversation stream. Tawk's REST overview describes an alpha API with access on request; verify the particular operations available to the authorized account.

An authenticated dashboard can support bounded, supervised work through an available browser capability. Continuous Dot operation requires a verified live transport and independent runtime. Native Tawk AI Assist is a separate hosted responder that Dot may help configure; its use does not prove an external Dot agent-send API exists.

Official references:

- [Visitor monitoring and chat sessions](https://help.tawk.to/article/understanding-visitor-monitoring-and-chat-sessions)
- [JavaScript API](https://developer.tawk.to/jsapi/)
- [Webhooks](https://developer.tawk.to/webhooks/)
- [REST API overview](https://help.tawk.to/article/rest-api)
- [AI Assist setup](https://help.tawk.to/article/getting-started-with-ai-assist)

## Microsoft Outlook

Prefer an available authorized Outlook connector with explicit read and draft operations. For an approved Microsoft Graph integration, use the documented reply-draft operation and verify the returned draft before reporting it saved. Graph's `createReply` operation requires `Mail.ReadWrite`; sending is a separate action.

Resolve the intended mailbox, including shared-mailbox access, instead of assuming every account visible in an Outlook client is accessible through Microsoft Graph. Keep the skill's default workflow read-and-draft even when a broader connection has send permission.

Save the provider-side draft and retain its ID so device changes reuse the same object. Microsoft documents cross-device draft synchronization for Microsoft 365/Office 365 and Outlook.com. Verify the account's actual behavior, preserve owner edits, and provide normal mailbox/folder navigation when a provider link is unavailable.

Official references:

- [Create a reply draft](https://learn.microsoft.com/en-us/graph/api/message-createreply?view=graph-rest-1.0)
- [Update a message or draft](https://learn.microsoft.com/en-us/graph/api/message-update?view=graph-rest-1.0)
- [Microsoft Graph permission reference](https://learn.microsoft.com/en-us/graph/permissions-reference)
- [Shared and delegated Outlook mail](https://learn.microsoft.com/en-us/graph/outlook-share-messages-folders)
- [Outlook draft synchronization](https://support.microsoft.com/en-us/outlook/does-your-app-support-draft-syncing)

## Mobile, desktop, and browser operation

Separate the owner's review surface from the worker or provider connection. A responsive authenticated control surface can show the same conversation, draft, approval, and result on mobile and desktop while a server or permitted browser worker performs the provider action.

Verify every required device path. Native app support does not establish that Dot can control the app or that every administrative menu is available there. Tawk documents mobile and desktop chat clients, while knowledge-base setup is currently through its web dashboard or Windows/macOS apps.

- [Tawk live chat clients](https://www.tawk.to/products/live-chat/)
- [Tawk knowledge-base setup](https://help.tawk.to/article/setting-up-your-knowledge-base)
- [Deployment and device checks](deployment-and-device-checks.md)

Keep exports and copied messages as clearly labeled offline drafting fallbacks. They do not establish live reading, sending, or background monitoring.
