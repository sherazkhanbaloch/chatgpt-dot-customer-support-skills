# Contributing

Contributions should make the skills easier to use, more accurate, or more dependable in a real support workflow. Keep changes focused and explain the problem, the resulting behavior, and the evidence used to verify it.

## Preserve the operating rules

- Support regular WhatsApp Messenger and WhatsApp Business through their documented, available connection modes.
- Keep exact owner approval for WhatsApp sends and preserve valid approval when the owner changes devices.
- Apply provider-specific restrictions to the transport that actually sends the message.
- Keep Outlook drafts-only by default and respect an owner's changes to existing drafts.
- Reuse an explicitly authorized Tawk.to support scope for covered replies; preserve human takeover and escalation.
- Distinguish a skill, an available connection, a deployed worker, and a tested device path.

Do not add unconditional sends, inferred owner approvals, fabricated endpoints, or claims of completed actions without observable results.

## Use public-safe examples

Use fictional recipients and reserved example domains. Keep account profiles disabled or unconfigured until a user supplies their own deployment details.

Never commit access tokens, session cookies, QR login captures, private keys, real customer messages, mailbox exports, contact lists, screenshots with personal information, or production connection identifiers. Keep private business configuration and runtime data outside the skill folders.

## Update sources and verification

When provider behavior changes, link the relevant primary documentation, record the check date, and update every affected workflow. Read the shared approval and multidevice rules when changing a channel skill so the package remains consistent.

Keep `SKILL.md` focused. Place detailed operating contracts in `references/`, non-secret templates in `assets/`, and executable helpers in `scripts/`. Preserve relative resource links and exact companion skill names.

For a change to the approval helper, run the existing tests from the repository root:

```bash
python3 -B skills/dot-owner-approval/scripts/test_payload_digest.py
```

Add or adjust meaningful cases when behavior changes. For instruction changes, describe a realistic synthetic scenario and the observed outcome. Mark live provider, account, and device checks as untested unless they were actually performed with appropriate authorization.

## Submit a change

Open a pull request with a concise description, affected skills, source links where relevant, and validation results. Explain any behavior or setup requirement that users will need to change. Keep unrelated formatting or workflow changes in a separate contribution.

Contributions to this repository are provided under its [MIT license](LICENSE).
