# Task 03 — Integration Design: OrthoNow Landing Page → HubSpot + WhatsApp + Google Ads

**Author:** Sahil Lokwani | **Client:** OrthoNow | **Prepared for:** Namoza Growth Engagement

---

## Architecture: End-to-End Integration

The integration uses a **direct HubSpot Forms API call** (not native embed, not Zapier, not Make) fired from the landing page's JavaScript `form submit` handler — then a webhook to trigger downstream actions. Here is the sequence:

**Step 1 — Form Submit on Landing Page**

On submit, the page JavaScript fires two things simultaneously:
1. `window.dataLayer.push({ event: 'consultation_form_submitted', ... })` — captured by GTM, forwarded to GA4 as a Key Event, and imported as a Google Ads conversion action. This fires client-side, immediately, so attribution is not dependent on server latency.
2. A `fetch()` POST to a **Namoza-owned serverless function** (e.g., a Cloudflare Worker or AWS Lambda). The form never posts directly to HubSpot from the browser — this protects the HubSpot API key and lets us control the flow.

**Step 2 — Serverless Function Handles Orchestration**

The Namoza backend function does three things in order:

1. **HubSpot Contacts API (v3) — upsert via phone.** The function calls `POST /crm/v3/objects/contacts/search` to look up the contact by phone number first. If found, it calls `PATCH /crm/v3/objects/contacts/{id}` to update. If not found, it calls `POST /crm/v3/objects/contacts` to create. Properties set: `firstname`, `phone`, `clinic_preference` (custom property), `lead_source` = `Google Ads - Consultation Landing Page`, `hs_lead_status` = `NEW`.

2. **Karix WhatsApp Business API — trigger confirmation message.** After the HubSpot upsert resolves, the function calls the Karix REST API with the patient's phone number and a pre-approved WhatsApp template message (e.g., "Hi [Name], your consultation request at OrthoNow [Clinic] has been received. Our team will call you within 2 hours to confirm."). This must fire within the same function execution, targeting < 30 seconds total — well within the 2-minute SLA.

3. **Return 200 to the page** — the landing page shows the thank-you state.

**Why direct API over Zapier/Make?** Zapier and Make introduce a third-party queue with unpredictable latency (1–15 minutes on free/starter tiers) and no guaranteed delivery on the Karix leg. The 2-minute WhatsApp SLA makes this unacceptable. A serverless function executes in < 2 seconds end-to-end under normal load.

---

## Biggest Failure Point + Fallback

**Biggest failure point: HubSpot phone deduplication.**

HubSpot's native deduplication key is **email address** — not phone. Since this form captures name and phone only (no email), a second submission with the same phone number but a different name will create a **duplicate contact** unless the search-first approach described above is implemented. This is the most common integration mistake in Indian healthcare lead gen where email is rarely captured.

**Fallback:** The serverless function always searches by `phone` before creating. If HubSpot search returns a result, it patches the existing record. A secondary safeguard is a **unique phone property constraint** enforced via a HubSpot custom property set to `unique: true` (available in Professional+ tiers) — this makes HubSpot itself reject duplicates as a belt-and-suspenders measure.

**Secondary fallback — form submission logging:** Every inbound payload is written to a Cloudflare KV store (or DynamoDB table) before any API call is made. If HubSpot or Karix returns a non-200, the function retries up to 3 times with exponential backoff, then flags the record for manual review in a Slack alert channel.

---

## WhatsApp 2-Minute SLA: What Could Break It + Monitoring

**What breaks it:**
- Karix API rate limiting or downtime (they have a 99.9% SLA but outages happen)
- WhatsApp template not pre-approved — templates rejected by Meta take 24–48h to re-approve
- Phone number format errors (Karix requires `91XXXXXXXXXX` — Indian numbers without country code will fail silently)
- Cold-start latency on serverless functions if traffic spikes after a campaign launch

**Monitoring:**
1. **Karix webhook callbacks** — configure delivery receipts to POST back to a Namoza endpoint. Log `delivered`, `failed`, and `pending` status per submission.
2. **Prometheus + Grafana alert** (or Datadog if Namoza has it) — alert if `whatsapp_delivery_latency_p95 > 90 seconds` or `delivery_failure_rate > 2%` over a 5-minute window.
3. **Daily SLA report** — a scheduled function pulls Karix delivery logs and posts a summary to Slack: messages sent, delivered < 2 min, delivered 2–10 min, failed.
4. **Fallback action** — if Karix fails after 3 retries, the function triggers an SMS via Exotel or MSG91 as a backup channel, then alerts the OrthoNow ops team via Slack so they can manually follow up.
