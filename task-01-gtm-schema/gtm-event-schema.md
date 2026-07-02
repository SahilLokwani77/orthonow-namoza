# Task 01 — GTM Event Schema for OrthoNow

**Author:** Sahil Lokwani | **Client:** OrthoNow | **Prepared for:** Namoza Growth Engagement

---

## 1. Complete GTM Event Schema

| # | Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|---|-----------|-------------|----------------|----------------------|
| 1 | `booking_step_complete` | Custom Event (dataLayer push) | `step_number`, `step_name`, `clinic_location`, `specialty`, `preferred_date` | Funnel Exploration → Booking Funnel; Audience: "Partial Bookers" (Step 1–2 complete, Step 3 incomplete) |
| 2 | `booking_confirmed` | Custom Event (dataLayer push) | `clinic_location`, `specialty`, `doctor_name`, `preferred_date`, `patient_id` | Conversions report; GA4 Conversion Event; Audience: "Confirmed Appointments" |
| 3 | `call_now_click` | Click — Just Links / Click URL contains `tel:` | `page_location`, `clinic_name`, `button_position` (header/footer/float), `device_category` | Events report; Audience: "High Intent — Called" |
| 4 | `whatsapp_chat_open` | Click — Just Links / Click URL contains `wa.me` | `page_location`, `clinic_name`, `widget_type` (floating/inline), `device_category` | Events report; Audience: "High Intent — WhatsApp" |
| 5 | `pdf_gate_form_submit` | Form Submission (dataLayer push on submit) | `form_id`, `document_name` (Patient Guide), `clinic_location`, `phone_captured` (boolean) | Lead Gen report; Audience: "Downloaded Patient Guide" |
| 6 | `pdf_download_success` | Custom Event (dataLayer push after form success) | `document_name`, `file_url`, `clinic_location`, `user_type` | Content engagement; remarketing audience |
| 7 | `clinic_page_view` | Page View — Page Path matches `/clinic/*` | `clinic_name`, `clinic_city`, `clinic_id`, `page_title` | Location reports; Audience: "Interested in [City] Clinics" |
| 8 | `blog_scroll_depth` | Scroll Depth (25%, 50%, 75%, 90%) | `article_title`, `article_category`, `scroll_depth_percent`, `time_on_page` | Engagement report; Audience: "Blog Readers 75%+" |
| 9 | `consultation_form_submitted` | Custom Event (dataLayer push on form submit) | `form_source`, `clinic_preference`, `campaign_source`, `patient_name` (anonymised) | Conversions; Google Ads import; Landing page performance |
| 10 | `form_field_focus` | Element Visibility / Click Element | `field_name`, `form_id`, `step_number`, `page_location` | Funnel drop-off debug; UX analysis |

---

## 2. Booking Form Funnel — Step-by-Step Tracking

### Architecture Overview

GTM **cannot** natively detect multi-step form interactions. The front-end developer must write `window.dataLayer.push()` calls into the JavaScript that controls step transitions. GTM then listens for these custom events via **Custom Event triggers**.

> **Who writes the dataLayer push?**  
> The **front-end developer** writes these pushes inside the step-navigation JS (e.g., the `nextStep()` function). The GTM implementer (you) writes the briefing doc (see §2.4) telling them exactly what object to push and when.

---

### Step 1 — Location & Specialty Selected

**GTM Trigger:** Custom Event — Event Name equals `booking_step_complete`

**dataLayer Push (fires when user clicks "Next" on Step 1):**

```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Koramangala, Bengaluru",
  "specialty": "Knee Replacement",
  "timestamp": "2024-01-15T10:30:00+05:30",
  "session_id": "sess_abc123xyz"
}
```

---

### Step 2 — Patient Details Entered

**GTM Trigger:** Custom Event — Event Name equals `booking_step_complete` + condition step_number = 2

**dataLayer Push (fires when user clicks "Next" on Step 2):**

```json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "patient_details_entered",
  "clinic_location": "Koramangala, Bengaluru",
  "specialty": "Knee Replacement",
  "preferred_date": "2024-01-20",
  "phone_captured": true,
  "name_captured": true,
  "timestamp": "2024-01-15T10:31:45+05:30",
  "session_id": "sess_abc123xyz"
}
```

> **Note:** Do NOT push PII (actual name/phone) into dataLayer — capture boolean flags only. Raw PII should never flow into GA4.

---

### Step 3 — Booking Confirmed

**GTM Trigger:** Custom Event — Event Name equals `booking_confirmed`

**dataLayer Push (fires on successful API response / confirmation screen render):**

```json
{
  "event": "booking_confirmed",
  "step_number": 3,
  "step_name": "booking_confirmation",
  "clinic_location": "Koramangala, Bengaluru",
  "specialty": "Knee Replacement",
  "preferred_date": "2024-01-20",
  "booking_id": "ORN-2024-00847",
  "doctor_assigned": "Dr. Ramesh Kumar",
  "confirmation_method": "sms_and_whatsapp",
  "timestamp": "2024-01-15T10:32:10+05:30",
  "session_id": "sess_abc123xyz"
}
```

---

### 2.3 Surfacing Step-Level Drop-off in GA4 Funnel Exploration

1. In GA4 → **Explore** → **Funnel Exploration**, create a new funnel.
2. Set funnel type to **Open** (users can enter at any step).
3. Define 3 steps:
   - **Step 1:** Event = `booking_step_complete` AND parameter `step_number` = `1`
   - **Step 2:** Event = `booking_step_complete` AND parameter `step_number` = `2`
   - **Step 3:** Event = `booking_confirmed`
4. Set **Breakdown dimension** to `clinic_location` to see which clinics have highest drop-off.
5. Apply **device_category** segment to compare mobile vs. desktop abandonment.
6. Set **Elapsed time** between steps to identify where users take longest.

**Key metric to watch:** If Step 1→2 drop-off is > 40%, the clinic/specialty selector UX is broken. If Step 2→3 drop-off is high, the form fields or date picker is the friction point.

---

### 2.4 Front-End Developer Briefing — How to Implement Step 2 dataLayer Push

> **To: Front-End Dev**  
> **Re: GTM Booking Funnel Tracking — Step 2 Implementation**

When the user completes Step 2 (name, phone, preferred date) and clicks **"Next"** or **"Proceed to Confirm"**, add this JS call **inside the click handler, after your form validation passes** but **before** you render Step 3:

```javascript
// Inside your nextStep() or handleStep2Submit() function
// Fire AFTER validation, BEFORE rendering step 3

window.dataLayer = window.dataLayer || [];

window.dataLayer.push({
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "patient_details_entered",
  "clinic_location": selectedClinic,      // Variable already in your JS scope
  "specialty": selectedSpecialty,          // Variable already in your JS scope
  "preferred_date": preferredDate,         // Format: YYYY-MM-DD
  "phone_captured": true,                  // Boolean only — do NOT push the actual number
  "name_captured": true,                   // Boolean only — do NOT push the actual name
  "timestamp": new Date().toISOString(),
  "session_id": getSessionId()             // Your existing session helper, or generate one
});
```

**Do NOT** push this inside `fetch()/.then()` callbacks — it must fire on click/tap intent, not on server confirmation. Step 3 (`booking_confirmed`) handles the server-confirmation event.

---

## 3. Google Ads Conversion Action Recommendation

**Recommended conversion: `booking_confirmed` (Step 3 — Booking Confirmed)**

**Why this one over others:**

| Option | Reason Against |
|--------|---------------|
| `consultation_form_submitted` (landing page) | Too high in funnel — captures intent, not real bookings. Optimising to this inflates volume with low-quality leads. |
| `call_now_click` | Unmeasured outcome — we don't know if the call resulted in a booking. |
| `booking_step_complete` (Step 1 or 2) | Micro-conversion only — signals interest, not intent to book. |
| `booking_confirmed` ✅ | **This is the actual appointment.** The patient committed. Google Ads Smart Bidding (Target CPA / Max Conversions) optimises toward the action that generates real revenue for OrthoNow. |

**Secondary conversion (for bid signal volume):** Import `consultation_form_submitted` as a **secondary conversion** (not used for bidding). This gives the algorithm more signal data when `booking_confirmed` volume is low in early campaign phases.

**Implementation:** In GTM, create a GA4 Event tag for `booking_confirmed` → mark it as a **Key Event** in GA4 → import into Google Ads via the Google Ads → Linked GA4 property flow.
