# private-capital-prospecting-pipeline
Automated prospecting pipeline built with n8n, Gemini, and Google Sheets to research boutique M&amp;A data firms and draft outreach emails only after manual sign-off.
# Private Capital Prospecting Pipeline (n8n + Gemini)

An end-to-end, **human-in-the-loop** market mapping and executive outreach automation built in **n8n**, integrating **Serper Search API**, **Google Gemini LLMs**, custom **JavaScript entity normalization**, **Google Sheets CRM**, and **Gmail API**.

Designed to replace manual LinkedIn prospecting and repetitive outreach drafting with a governed, low-cost operational workflow.

---

## Business Problem & Operational Design

Manual market mapping across niche M&A and private capital data vendors typically consumes 3–4 hours per batch of target companies and introduces inconsistent data hygiene. Fully automated outbound tools, meanwhile, risk low-relevance spam and lack executive judgment.

This system separates **automated intelligence gathering** from **human-approved communication** across two modular workflows:

1. **Phase 1 — Automated Discovery & Entity Enrichment (`phase1_boutique_discovery.json`)**
   * Queries targeted LinkedIn company footprints via Serper Search API (avoiding fragile browser scraping).
   * Uses **batch-prompted Gemini classification** to filter out large conglomerates and retain boutique private capital / M&A data firms, inferring clean website domains and headquarters locations.
   * Runs a secondary targeted people search for Founders, CEOs, and Heads of Data/Operations, parsing unstructured LinkedIn titles into structured names, roles, and probable corporate emails via JavaScript.
   * Deduplicates and upserts records into a **Google Sheets CRM** keyed on `LinkedIn_URL`.

2. **Phase 2 — Governed Bespoke Outreach Drafting (`phase2_outreach_drafter.json`)**
   * Reads **only** rows manually marked `Approved` in the CRM alongside a custom angle note.
   * Generates concise, structured, peer-to-peer email drafts and pre-filled WhatsApp/LinkedIn follow-up links tailored to each firm's specific product focus.
   * Saves messages directly to **Gmail Drafts** (never auto-sending) and updates CRM status to `Drafted`.

---

## Architecture Overview

```text
[Phase 1: Discovery & Enrichment]
Manual Trigger ─► Serper API (Companies) ─► Gemini Batch Filter ─► JS Normalizer ─► Serper API (Leaders) ─► JS Parser ─► Google Sheets CRM

[Human Governance Gate in Google Sheets]
Review Location & Focus ─► Verify Email ─► Add Custom_Angle ─► Set Status = "Approved"

[Phase 2: Bespoke Outreach]
Manual Trigger ─► Sheets (Filter: Approved) ─► Gemini Personalizer ─► JS Link Builder ─► Gmail Create Draft ─► Sheets Update ("Drafted")
