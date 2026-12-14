# Desert Roof Concepts — AI Business Automation (n8n)

Complete n8n workflow automating lead capture, AI customer support, CRM, inspection scheduling and rescheduling, AI estimates with human approval, follow-ups, invoices, project tracking, and daily reporting for the roofing company **Desert Roof Concepts**.

**Test status: tested — PASS for the lead, appointment (`schedule_inspection`), reschedule, and daily report flows.** AI nodes are currently **disabled pending an OpenAI API key**, so AI-dependent flows are not live yet; connect the key, enable those nodes, and re-test them before production use.

## How it works

One webhook receives every event; a Switch routes by `event_type`. Two schedule triggers run follow-ups and the daily report. An Error Trigger logs failures.

| event_type | Module | What happens |
|---|---|---|
| `lead_inquiry` | 1 + 3 | Validates name/email/phone/address/service, dedups against CRM by email/phone, stores in Leads + CRM (status `New Lead`), emails team |
| `support_question` | 2 | OpenAI AI Agent answers, asks for missing info, never invents prices/guarantees/policies; escalates pricing/complaints/uncertainty to a human; logs to SupportLog |
| `schedule_inspection` | 4 | Checks Google Calendar conflicts for the requested 60-min slot, books inspection, CRM → `Inspection Scheduled`, confirmation email (busy slot = alternatives email, no booking) |
 Appointment reschedule | — | Moves an existing inspection appointment to a new time; tested PASS |
| `estimate_request` | 5 | Computes materials/labor/tax/total **only** from company-approved pricing rules in the Collect node, AI drafts the estimate, saved as `Draft — Pending Human Approval`, owner emailed for approval |
| `estimate_decision` | 5b | `decision: approved` → estimate emailed to customer, CRM → `Estimate Sent`; `rejected` → stored + team notified, customer receives nothing |
| `invoice_request` | 7 | Creates invoice **only** from a human-approved estimate, emails it, tracks as `Unpaid` |
| `payment_confirmation` | 7b | Marks Paid **only** with `invoice_id` + `payment_reference` + `payment_confirmed_by`; missing proof = stays Unpaid, attempt logged |
| `project_status_update` | 8 | Updates Projects + CRM status, notifies customer and internal team |
| `customer_reply` | 6 | Sets `followup_status: stopped` (decline detected by `reply_type` or keywords), so follow-ups end permanently |

Scheduled: **daily 09:00 follow-ups** (Estimate Sent, no contact 3+ days, max 3, stops on reply/decline) and **daily 18:00 owner report** (leads today, CRM by status, inspections, estimates, invoices paid/unpaid + unpaid total, projects/completed).

CRM statuses: `New Lead → Contacted → Inspection Scheduled → Estimate Sent → Approved → In Progress → Completed`.

Security/robustness: webhook requires `x-webhook-secret` header (fail-closed until set), all inputs validated/sanitized with allowlists (event types, services, statuses), external nodes retry 3×, errors logged to ErrorLog + owner alert. Set this workflow as its own **Error Workflow** in n8n Settings for the Error Trigger to fire.

## Setup

1. Import `workflow.json` into n8n.
2. Create a Google Sheet with tabs and header rows:
   - **Leads**: received_at, name, email, phone, address, service, project_description, source, status
   - **CRM**: customer_id, name, email, phone, address, service, status, source, created_at, updated_at, last_contact_at, followup_status, followup_count, estimate_status, invoice_status, project_status
   - **Appointments**: appointment_id, customer_id, name, email, phone, address, service, start_iso, end_iso, calendar_event_id, status, created_at
   - **SupportLog**: logged_at, name, email, question, reply, escalate, missing_info, summary
   - **Estimates**: estimate_id, name, email, phone, address, service, roof_size_sqft, roof_material, materials_cost, labor_cost, subtotal, tax, total_estimate, estimate_status, estimate_text, created_at, updated_at
   - **Invoices**: invoice_id, estimate_id, name, email, invoice_amount, payment_status, invoice_status, issued_at, due_date, paid_at, payment_reference, payment_confirmed_by
   - **Projects**: project_id, name, email, service, project_status, status, updated_at
   - **ErrorLog**: logged_at, workflow, node, error
3. Connect credentials in n8n on the nodes: Google Sheets, Gmail, Google Calendar, OpenAI (API key lives in the OpenAI credential — never paste it into a node).
4. Replace every placeholder (below).
5. Set company-approved pricing in **Collect Estimate Details and Pricing Rules** (`materials_per_sqft`, `labor_per_sqft`, `inspection_fee`, `tax_percent`). Until set, estimates say "Pricing to be confirmed" and state no amount — by design.
6. Point the website form / integrations at the production webhook URL, sending header `x-webhook-secret`. Publish/activate the workflow.
7. Check workflow timezone (set to `America/Phoenix` — change to the business timezone).

## Placeholders to replace

| Placeholder | Where |
|---|---|
| `PASTE_YOUR_WEBHOOK_SECRET_HERE` | Verify Webhook Secret node (same value callers send in `x-webhook-secret`) |
| `PASTE_YOUR_GOOGLE_SHEET_ID_HERE` | Every Google Sheets node |
| `PASTE_YOUR_GOOGLE_CALENDAR_ID_HERE` | Calendar — Get Day Events, Calendar — Book Roof Inspection |
| `PASTE_YOUR_OWNER_EMAIL_HERE` | Estimate approval, daily report, error alert emails |
| `PASTE_YOUR_TEAM_EMAIL_HERE` | New lead, escalation, project-change emails |
| Pricing rates (`null` values) | Collect Estimate Details and Pricing Rules node |

## Example payloads

Lead:
```json
{"event_type":"lead_inquiry","name":"Jane Doe","email":"jane@example.com","phone":"+1 555 010 0100","address":"123 Desert Rd","service":"roof_repair","project_description":"Leak above kitchen after storm"}
```
Inspection:
```json
{"event_type":"schedule_inspection","name":"Jane Doe","email":"jane@example.com","phone":"+1 555 010 0100","address":"123 Desert Rd","service":"roof_inspection","requested_datetime":"2026-12-20T10:00:00-07:00"}
```
Estimate approval (human): `{"event_type":"estimate_decision","estimate_id":"EST-...","decision":"approved"}`
Payment (only with proof): `{"event_type":"payment_confirmation","invoice_id":"INV-...","payment_reference":"TXN-123","payment_confirmed_by":"owner"}`

## Notes / limits

- CRM is Google-Sheets-based (dedup by email/phone, `appendOrUpdate` matching on email). Swap the Sheets CRM nodes for HubSpot/GoHighLevel later if needed; module boundaries are sticky-noted.
- Availability check prevents double-booking the requested slot; it does not yet auto-propose specific alternative times (customer is emailed to pick another time).
- Invoice is an emailed record (no PDF/payment gateway); payment confirmation is a trusted internal event — protect the webhook secret accordingly.
- Modular layout: one sticky note per module; each event route can be split into its own workflow later without redesign.
