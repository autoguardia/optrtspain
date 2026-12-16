# Operations and automation architecture

## Principle
Start reliable manually; automate only after states and exceptions are understood. Do not scale unclear offers or unowned leads.

## Source of truth
Use a private CRM spreadsheet/database outside Git. This repository contains blank schemas only. Never upload chats, phone numbers, birth dates, sensitive questions or payment data.

Required lead fields: ID, timestamp, country, source platform/content, consent, interest, stage, owner, last action, next action, offer, displayed price/currency, checkout status, provider order ID, payment status, fulfilment owner and due date.

## Order lifecycle
LEAD → QUALIFIED → OFFERED → CHECKOUT_PENDING → PAID_VERIFIED → ASSIGNED_TO_READER → IN_PROGRESS → DELIVERED → CUSTOMER_CARE → CLOSED.

Payment webhook must be verified server-side. Use provider event/order ID for idempotency. Do not rely on return URL or screenshot as proof of payment.

## Responsibilities
- Founder: offer, price, unit economics, channel strategy and access.
- Sales owner: inbox, CRM completeness, follow-up consent and escalation.
- Sandra/reader: confirms capacity and delivers paid reading.
- Editorial: source rights, content, QA and publishing log.
- Engineering: integrations, secrets, logs, retries, alerts and backup.

## Staged stack

### Pilot
- GitHub: SOPs, code, templates and change history.
- Private spreadsheet: lead CRM and daily metrics.
- WhatsApp Business app: manual-assisted support, labels and quick replies.
- Existing OpusClip + CapCut: baseline workflow; compare candidates against it.
- Meta Business Suite / TikTok Studio: native scheduling where supported.
- Hotmart/Cakto: approved checkout per product/country after account-level test.

### Controlled automation
Use Make or n8n for low-risk routing and alerts:
1. Payment verified → create paid order.
2. New order → notify reader with minimal brief.
3. SLA approaching → alert owner.
4. Delivery completed → one feedback request.
5. Content approved → add to schedule queue.
6. Published → save URL/content ID.
7. Daily metrics → aggregate content and sales outcomes.

### WhatsApp automation
Start with WhatsApp Business quick replies and labels. Before moving to Business Platform, confirm provider, number migration/coexistence, opt-in, templates outside the customer-service window, human escalation and opt-out suppression. Do not use unofficial browser automation or bulk messaging.

### TikTok
Use TikTok Studio/native drafts for the pilot. Direct Content Posting API requires registered app, user authorization, scopes and may require audit. Keep human approval.

### Lovable
Build public catalog/landing page first; private operator dashboard later. Keep data and access control in a dedicated project/backend. Never reuse Blany's Supabase project, secrets or database.

## Security
Secrets only in secret manager. Separate test and production. 2FA everywhere. Restrict admins. Rotate leaked credentials. Back up CRM/order records and test recovery.