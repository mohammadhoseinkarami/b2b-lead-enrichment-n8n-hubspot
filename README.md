# AI-Powered B2B Lead Intake, Data Hygiene & HubSpot Routing Engine

An end-to-end Marketing Operations workflow built in self-hosted **n8n (Docker)** that captures inbound B2B consultation requests, normalizes dirty form inputs, enriches accounts with structured **Google Gemini** classification (as a lightweight, open-source alternative to Clay), applies deterministic MQL qualification rules, and upserts deduplicated contacts into **HubSpot CRM**.

Designed around a real-world B2B industrial equipment & SaaS scenario (regulated process industries such as Energy & Utilities, Chemical, Pharmaceutical, and Manufacturing) to demonstrate CRM data governance, AI workflow reliability, and clean lead routing.

---

## Business Problem

Inbound B2B web forms commonly create three operational bottlenecks for Marketing Operations and Sales teams:
1. **Dirty CRM data:** Inconsistent casing, trailing whitespace, duplicate records, and free-text country inputs break CRM segmentation and downstream BI reporting.
2. **Unqualified sales noise:** Personal email addresses (`gmail.com`, students, general inquiries) mix with high-intent industrial buyers unless filtered before entering MQL queues.
3. **Manual lead triage:** Marketing or SDR teams spend time reading inquiry text to classify industry verticals, infer product fit, and summarize context before routing leads regionally.

---

## Workflow Architecture

```mermaid
flowchart LR
    A["1. n8n Form Trigger<br/>(B2B Consultation Form)"] --> B["2. Edit Fields<br/>(Data Hygiene &<br/>Region Mapping)"]
    B --> C["3. Basic LLM Chain<br/>(Gemini + Strict JSON Schema<br/>+ Auto-Fix Parser)"]
    C --> D{"4. Qualify MQL (IF)<br/>Corporate Email = true<br/>AND Fit Score >= 4"}
    D -- "True (MQL)" --> E["5A. HubSpot Upsert<br/>Lifecycle: MQL<br/>Status: New"]
    D -- "False (Nurture)" --> F["5B. HubSpot Upsert<br/>Lifecycle: Lead<br/>Status: Unqualified"]
```

![n8n Workflow Canvas](assets/n8n-workflow-canvas.png)

---

## Key Marketing Operations & Engineering Decisions

* **Upstream Data Hygiene & Deduplication:** Before any AI or CRM call runs, the `Edit Fields` node strips leading/trailing whitespace, lowercases email addresses, extracts `email_domain`, flags corporate vs. free consumer domains (`is_corporate_email` Boolean), and maps countries to standardized sales territories (`EMEA`, `Americas`, `APAC`, `Unassigned`).
* **Idempotent HubSpot Upserts:** Both CRM branches use HubSpot's `Contact -> Create or Update` operation keyed on normalized `email`. Repeat submissions update the existing contact's enrichment notes without creating duplicate records.
* **Strict Schema Governance (No Dirty Strings):** Rather than letting an LLM output free-form paragraphs, a `Structured Output Parser` enforces a JSON Schema whose `enum` values match HubSpot's custom dropdown properties character-for-character, backed by n8n's **Auto-Fix Format** self-repair loop and low sampling temperature (`0.1`) for consistent scoring.
* **Decoupled, Auditable Routing Logic:** The LLM is responsible only for *classification and scoring* (`1–5`). The qualification gate (`is_corporate_email === true` AND `ai_icp_fit_score >= 4`) lives in a deterministic `IF` node so Marketing Ops can adjust MQL thresholds or inspect logic without rewriting prompts.
* **Privacy-by-Design (PII Minimization):** Personal identifiers (`First Name`, `Last Name`, full `Work Email`) are intentionally excluded from the LLM prompt; only non-PII business context (`Company`, `email_domain`, `Country`, `sales_region`, and `Inquiry`) is sent for enrichment.

---

## HubSpot CRM Data Model

To prevent CRM property bloat (and operate cleanly within HubSpot Free CRM's 10-custom-property limit), standard HubSpot contact properties are reused wherever possible and only **4 custom properties** are added:

| HubSpot Property | Internal Name | Type | Source |
| :--- | :--- | :--- | :--- |
| Standard Contact Fields | `firstname`, `lastname`, `email`, `company`, `country` | Built-in | Cleaned form input (`Edit Fields`) |
| Funnel Stage & Status | `lifecyclestage`, `hs_lead_status` | Built-in | Deterministic `IF` routing branch |
| **Sales Region** | `sales_region` | Custom Dropdown (`EMEA`, `Americas`, `APAC`, `Unassigned`) | Deterministic country mapping (`Edit Fields`) |
| **Target Vertical** | `target_vertical` | Custom Dropdown (6 regulated B2B verticals) | Gemini structured classification |
| **AI ICP Fit Score** | `ai_icp_fit_score` | Custom Number (`1–5`) | Gemini rubric-based scoring |
| **AI Enrichment Notes** | `ai_enrichment_notes` | Custom Multi-line Text | Gemini recommended product fit + 2-sentence sales brief |

![HubSpot Enriched Contacts View](assets/hubspot-contacts-enriched.png)

---

## Verification & Edge-Case Testing

The pipeline was verified end-to-end against four scenarios covering routing accuracy, data hygiene, negative filtering, and idempotency:

| Test Scenario | Input Characteristics | Verified HubSpot Outcome |
| :--- | :--- | :--- |
| **EMEA High-Intent MQL** | Messy casing/spaces (`  ANNA.KORHONEN@fortum.com `), multi-site power plant digital calibration inquiry | Normalized email, `EMEA`, `Energy & Utilities`, Score `5`, Lifecycle: **Marketing Qualified Lead** |
| **Americas Chemical MQL** | Corporate US domain, portable calibrator + compliance software request | `Americas`, `Chemical & Petrochemical`, Score `5`, Lifecycle: **Marketing Qualified Lead** |
| **APAC Pharma MQL** | Corporate Japan domain, GMP audit-ready temperature calibration inquiry | `APAC`, `Pharmaceutical`, Score `4–5`, Lifecycle: **Marketing Qualified Lead** |
| **Negative Test (Personal Email)** | Student inquiry from `gmail.com` requesting free thesis brochures | `is_corporate_email: false`, routed to `false` branch, Lifecycle: **Lead (`Unqualified`)** |
| **Idempotency (Repeat Lead)** | Second submission from `anna.korhonen@FORTUM.COM` with updated quote request | Updated existing contact record in place; zero duplicate contacts created |

---

## Tech Stack & Local Setup

* **Orchestration:** Self-hosted n8n (Docker / Docker Compose with persistent named volume)
* **AI Enrichment:** Google Gemini API (`Basic LLM Chain` + `Structured Output Parser` with JSON Schema & Auto-Fix)
* **CRM:** HubSpot Free CRM authenticated via scoped **Service Key** (`crm.objects.contacts.read/write`, `crm.schemas.contacts.read`)

### Run Locally
1. Clone the repository and start n8n via Docker:
   ```bash
   docker compose up -d
   ```
2. Open `http://localhost:5678` and import `workflow/b2b-lead-intake-ai-enrichment.json`.
3. Create the 4 custom Contact properties listed in the Data Model table inside HubSpot.
4. Configure two credentials in n8n:
   * **HubSpot Service Key** (with contact read/write and contact schema read scopes)
   * **Google Gemini (PaLM) API** key
5. Execute or publish the workflow and submit a test entry via the n8n Form URL.

---

## Production Hardening Roadmap

If deploying this architecture into a live commercial Marketing Operations stack, the next four additions would be:
* **Zero-Data-Retention LLM Tier:** Migrate from Google AI Studio's free tier to an enterprise API agreement (Vertex AI / Azure OpenAI / Microsoft Copilot Studio) for full EU GDPR compliance.
* **Centralized Error Alerting:** Attach a dedicated n8n `Error Trigger` workflow pushing execution failures (API timeouts, schema mismatches) to Microsoft Teams or Slack.
* **Company Object Association:** Auto-upsert and associate HubSpot `Company` records via `email_domain` to support account-based reporting.
* **BI Reporting Loop:** Sync enriched HubSpot contact properties into **Power BI** to monitor MQL conversion rate by region, vertical, and email hygiene rate.
