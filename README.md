# Test customer handoffs between Instagram, Messenger and WhatsApp

Use these test cases to check whether a teammate can continue a customer conversation after it changes channels. Run the cases manually with any messaging setup. The fixtures use fictional requests and require no account credentials, API calls or real customer data.

Maintained by the InfluenciMax team.

## Run a test

1. Pick a case from [handoff-test-cases.json](handoff-test-cases.json). Give the actor the incoming request and the next agent the details the handoff allows.
2. Reproduce the actions with test accounts. Mark when a customer clicks a WhatsApp link and when they actually send a message as separate events.
3. Ask the next agent to restate the request and identify the next action. Record **pass**, **fail**, or **blocked**, plus the missing information or rule.
4. Start with one case for each channel. Test a declined channel change and an unavailable template before you add business-initiated follow-ups.

## What to carry over

A local record can hold a ticket reference, source channel, short summary, pending next action, assigned owner and the customer's channel choice. If the customer opens WhatsApp through a link, keep the suggested text editable and include only the context they need to send. Keep private details in the internal record. When using both an inbox and a CRM, choose the authoritative record and include its reference in the handoff.

| Event | What it tells the next agent |
| --- | --- |
| Customer accepted the channel change | What the customer asked you to do and where |
| Customer sent a message on WhatsApp | The channel now has an incoming message and the service window can open or reset |
| Agent accepted assignment | Who owns the next reply |
| Template pending or rejected | Why the intended outreach cannot proceed and who must respond on the original channel |

When the business initiates contact on the WhatsApp Business Platform, verify permission and template eligibility before sending. Within an open service window the applicable message and pricing rules still matter. Fees may vary by message category and recipient market. [Messaging policy](https://whatsappbusiness.com/policy/) · [Meta pricing documentation](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/)

## Apply the tests in InfluenciMax

InfluenciMax can connect Instagram, Facebook Messenger and WhatsApp concurrently. Choose channel features and plan capacity for the flow under test. Contacts are unlimited without a subscription overage by contact count. Accounts, numbers, seats, automation features and applicable WhatsApp charges have their own rules. For an example of requesting a transition from Instagram with an approved WhatsApp template, see the channel guide. [WhatsApp channel guide](https://influencimax.com/en/whatsapp/?utm_source=github&utm_medium=referral&utm_campaign=launch_multichannel) · [Plans](https://influencimax.com/en/pricing/)
