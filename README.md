# OrthoNow × Namoza — Developer Assignment

**Candidate:** Sahil Lokwani  
**Role:** Developer – Position 1 (Client Web + Martech)  
**Client:** OrthoNow – 9 orthopaedic clinics across Bengaluru, Hyderabad & Chennai  
**Submission:** GitHub repo + Loom walkthrough

---

## Repository Structure

```
orthonow-namoza/
├── README.md                          ← This file
├── task-01-gtm-schema/
│   └── gtm-event-schema.md            ← Full GTM event schema + dataLayer JSON
├── task-02-landing-page/
│   ├── index.html                     ← Single-file landing page (HTML + CSS + JS)
│   └── pagespeed-screenshot.png       ← PageSpeed Insights Mobile score
├── task-03-integration/
│   └── integration-design.md          ← Written integration architecture answer
└── presentation/
    └── index.html                     ← 12-slide HTML presentation for Co-Founders
```

---

## Task 01 — GTM Event Schema

📄 [View full schema →](./task-01-gtm-schema/gtm-event-schema.md)

**10 events instrumented** across all key OrthoNow interactions:

| Event | Type | Purpose |
|-------|------|---------|
| `booking_step_complete` | Custom Event (dataLayer) | Funnel drop-off tracking, Step 1–3 |
| `booking_confirmed` | Custom Event (dataLayer) | **Primary Google Ads conversion** |
| `call_now_click` | Click — `tel:` link | High intent audience |
| `whatsapp_chat_open` | Click — `wa.me` link | High intent audience |
| `consultation_form_submitted` | Custom Event (dataLayer) | Landing page conversion, secondary ads signal |
| `pdf_gate_form_submit` | Form Submission | Lead capture |
| `pdf_download_success` | Custom Event | Content engagement |
| `clinic_page_view` | Page View (URL match) | Location-based audiences |
| `blog_scroll_depth` | Scroll Depth trigger | Engagement segmentation |
| `form_field_focus` | Element / Click | UX debug data |

**Key decision:** `booking_confirmed` (Step 3 — actual appointment) is the primary Google Ads conversion, not `consultation_form_submitted` (landing page form fill). Smart Bidding optimises toward real bookings = real revenue.

**On dataLayer pushes:** GTM cannot natively detect multi-step form interactions. The front-end developer writes `window.dataLayer.push()` inside the step-navigation click handlers. The schema doc includes a full developer briefing for Step 2 implementation.

---

## Task 02 — Landing Page

🔗 [Open landing page →](./task-02-landing-page/index.html) *(open directly in browser — no server needed)*

**Tech stack:** Pure HTML + CSS + Vanilla JS. Zero dependencies. Single self-contained file.

**Conversion elements:**
- Pain-led headline: *"That knee pain is telling you something. Listen to an expert."*
- 2-field form (name + phone) + optional clinic selector — above the fold
- Trust bar: NABH accredited, 4.8★ Google Rating, Same-week appointments, Board-certified doctors
- Verified patient reviews (named, specific, location-tagged)
- Named doctor credentials with qualifications
- Mobile sticky CTA bar
- Thank-you state on submit — no page reload

**GTM dataLayer push** fires on successful form validation, not on page load:

```javascript
window.dataLayer.push({
  event:            'consultation_form_submitted',
  form_source:      'orthonow_consultation_lp',
  clinic_preference: 'Koramangala',
  campaign_medium:  'cpc',
  campaign_source:  'google',
  phone_captured:   true,   // Boolean — actual number never hits dataLayer
  name_captured:    true,
  timestamp:        '2024-01-15T10:32:10+05:30'
});
```

**To verify in browser:** Open `task-02-landing-page/index.html` → open DevTools Console → fill and submit the form → observe the `[OrthoNow] ✅ GTM dataLayer push fired:` log with the full push object.

---

## Task 03 — Integration Architecture

📄 [View full answer →](./task-03-integration/integration-design.md)

**Architecture:** Landing page form → Namoza serverless function (Cloudflare Worker / AWS Lambda) → HubSpot Contacts API v3 + Karix WhatsApp Business API. GTM/GA4 conversion fires client-side in parallel.

**Why not Zapier/Make:** Both introduce 1–15 minute queue latency on starter tiers. The 2-minute WhatsApp SLA requires < 30 second end-to-end execution — only achievable with a direct serverless function.

**Critical deduplication trap:** HubSpot deduplicates on email by default. Since this form captures phone only (no email), the function must search by phone first, then upsert — not blindly create. Covered with a `unique: true` custom phone property as a secondary safeguard.

---

## Presentation

🖥️ [Open presentation →](./presentation/index.html) *(open in browser — keyboard arrows to navigate)*

12 slides covering all three tasks. Designed for a 30–45 minute Co-Founders walkthrough. Includes:
- The brief and what was inherited
- GTM schema overview + funnel tracking deep-dive
- Landing page conversion architecture + dataLayer demo
- Integration architecture + failure points
- Key technical decisions and rationale
- Expected growth impact

---

## How to Run Locally

```bash
# No server needed for the landing page or presentation
# Just open the HTML files directly in a browser

# Landing page
open task-02-landing-page/index.html

# Presentation
open presentation/index.html
```

---

## Contact

**Sahil Lokwani**  
GitHub: [github.com/SahilLokwani77](https://github.com/SahilLokwani77)
