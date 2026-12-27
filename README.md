# Samayu WhatsApp Automation (Dental and Skin Clinic)

Built by **Nihal Singh Rai**, Automation Developer · [Portfolio](https://nihalsinghrai.github.io) · [GitHub](https://github.com/nihalsinghrai) · [LinkedIn](https://www.linkedin.com/in/nihalsinghrai/)

Two n8n workflows that handle WhatsApp conversations for clinics: greeting patients, answering FAQs, taking booking requests, sending them to the clinic admin for YES/NO approval, and creating calendar events once a booking is confirmed. Google Sheets is the database.

| File | Purpose |
|---|---|
| `Samayu_Dental_WhatsApp_Automation.json` | Dental clinic workflow (28 nodes) |
| `Samayu_Skin_WhatsApp_Automation.json` | Skin clinic workflow (26 nodes) |

## What it does

- Patient WhatsApp chat: FAQs, services, prices, clinic timings and handoff to reception
- Booking request with a Google Sheets record (status `PENDING`)
- Admin replies `YES <BOOKING_ID>` or `NO <BOOKING_ID>` on WhatsApp
- On YES: slot marked booked, Google Calendar event created, patient notified
- Cancellation request handling (approved or rejected by admin)

## Setup

1. Create a Google Sheet with the tabs the workflow reads: `Bookings`, `FAQ`, `Fees`, `Sessions`, and the services/slots tabs used by the flow. Copy the sheet ID from its URL.
2. In n8n, go to **Workflows > Import from file** and import one JSON file.
3. Replace these placeholders:

| Placeholder | Replace with |
|---|---|
| `{{GOOGLE_SHEET_ID}}` | Your Google Sheet ID |
| `{{WHATSAPP_PHONE_NUMBER_ID}}` | Your WhatsApp Business phone number ID (from Meta) |
| `{{OWNER_EMAIL}}` | Calendar owner email |
| `{{CREDENTIAL_ID}}` | Re-select each credential in n8n after import |
| `{{WEBHOOK_ID}}`, `{{WORKFLOW_ID}}`, `{{INSTANCE_ID}}`, `{{VERSION_ID}}` | Let n8n generate, or leave as is |
| `{{GOOGLE_REVIEW_URL}}` | Your Google review link (if used) |
| `{{SAMPLE_PHONE_E164_NO_PLUS}}`, `{{SAMPLE_WA_USER_ID}}`, `{{WA_TEST_DISPLAY_NUMBER}}`, `{{SHEET_GID}}` | Your own test/admin values, or remove where not needed |

4. Connect credentials for Google Sheets, Google Calendar, WhatsApp Cloud API and WhatsApp Trigger.
5. Set the webhook URL in your Meta app, send a test message, then activate the workflow.

## Privacy

This repository contains no patient data, phone numbers, sheet IDs or credentials. Keep your real sheet, phone numbers and keys private. Do not commit them.

## Notes

- Test with dummy data before using with real patients.
- Clinic names, prices and FAQ text inside the workflows are examples; replace them with your own.
- This is not medical advice and does not replace clinical judgement.

## License

MIT. See `LICENSE`.
