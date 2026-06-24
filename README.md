# AI Content Risk Checker Automation

> **Version:** 1.0.0  
> **Type:** Internal Automation / Governance Workflow  
> **Primary Engine:** n8n  
> **Trigger (MVP):** Google Sheets — New Row  

---

## Project Purpose

The **AI Content Risk Checker Automation** is an internal governance workflow that accepts draft content from internal teams, evaluates it for compliance, reputational, legal, and brand risk, assigns a structured risk level, routes the item to the correct human reviewer(s), logs all outcomes, and optionally generates rewrite guidance.

This is not a publishing tool or a frontend product. It is a backend operations system designed to sit between draft creation and publication approval.

---

## What the Automation Does

1. **Ingests** a content draft from Google Sheets (or webhook, or Notion).
2. **Normalizes** the payload — standardizes field names, trims whitespace, coerces types.
3. **Validates** required fields are present and well-formed.
4. **Enriches** metadata — timestamp, content-type normalization, channel mapping.
5. **Applies rule-based scoring** from `risk-rules.json` — scores risk signals, detects banned patterns, triggers hard escalations.
6. **Calls an LLM (OpenAI GPT-4o)** with `prompts/ai-risk-analysis.txt` for semantic analysis.
7. **Consolidates** rule-score and AI-score into a final risk level (LOW / MEDIUM / HIGH / ESCALATE).
8. **Routes** the item to the correct reviewer(s) via `review-routing-matrix.csv` lookup.
9. **Sends notifications** via Slack and/or email using the templates in `docs/`.
10. **Waits** for the reviewer's human decision (Approve / Reject / Revise).
11. **Logs** the outcome to Google Sheets (incident log) and/or Notion.
12. **Generates rewrite suggestions** if the decision is "Revise", using `prompts/rewrite-suggestion.txt`.
13. **Escalates** if the risk level is ESCALATE or if no response is received within the SLA window.
14. **Handles errors** with retry logic and fallback alerting.

---

## What the Automation Does NOT Do

- It does **not** publish content to any external channel.
- It does **not** replace legal counsel or compliance review — it routes to them.
- It does **not** guarantee legal compliance — it is an operational aid.
- It does **not** have a user-facing web UI or dashboard.
- It does **not** store content long-term — logs reference IDs only.
- It does **not** send content drafts externally without human approval.

---

## Architecture Summary

```
[Trigger: Google Sheets New Row]
        ↓
[Normalize Payload]
        ↓
[Validate Required Fields]  ──→ [Error: Notify submitter, halt]
        ↓
[Enrich Metadata]
        ↓
[Rule-Based Risk Scoring]  (risk-rules.json)
        ↓
[AI Risk Analysis]  (OpenAI GPT-4o + prompts/ai-risk-analysis.txt)
        ↓
[Consolidate Risk Score → Risk Level: LOW / MEDIUM / HIGH / ESCALATE]
        ↓
[Routing Decision]  (review-routing-matrix.csv lookup)
        ↓
    ┌───────────────────────────────────┐
    │                                   │
  [LOW]                           [MEDIUM/HIGH]         [ESCALATE]
  Auto-log,                       Notify reviewer,      Immediate alert to
  mark ready                      wait for decision     legal + exec, halt
    │                                   │                      │
    ↓                             [Approve / Reject / Revise]  ↓
  [Done]                               │               [Incident Log + Halt]
                                 ┌─────┴──────┐
                             [Approve]    [Revise]
                                 │             │
                            [Publish OK]  [Rewrite Suggestions]
                                               │
                                        [Return to author]
```

---

## File Guide

| File | Purpose |
|------|---------|
| `README.md` | This file — project overview and setup |
| `automation-architecture.md` | Detailed node-by-node architecture docs |
| `risk-rules.json` | Rules engine config — scoring, thresholds, patterns |
| `review-routing-matrix.csv` | Maps content type + risk level → reviewers + SLA |
| `incident-log-template.csv` | Template for the audit/incident log sheet |
| `google-sheet-template.csv` | Input tracker — operational Google Sheet structure |
| `sample-content-items.csv` | 10+ sample content rows for testing |
| `prompts/ai-risk-analysis.txt` | Production LLM prompt for risk analysis |
| `prompts/rewrite-suggestion.txt` | Production LLM prompt for rewrite guidance |
| `schemas/content-item.schema.json` | JSON Schema for input validation |
| `schemas/risk-result.schema.json` | JSON Schema for risk output validation |
| `docs/slack-message-templates.md` | Slack notification templates |
| `docs/email-templates.md` | Email notification templates |
| `docs/notion-database-properties.md` | Notion DB property definitions |
| `qa-checklist.md` | Pre-production QA and testing checklist |
| `n8n-workflow.json` | Importable n8n workflow JSON |

---

## Setup Steps

### Prerequisites

- n8n instance (self-hosted or n8n Cloud) — version 1.30+
- Google account with Sheets API enabled
- OpenAI API key (GPT-4o recommended)
- Slack workspace with a Bot token (scopes: `chat:write`, `channels:read`)
- SMTP credentials for email (or SendGrid API key)

### Step 1 — Google Sheets Setup

1. Create a new Google Sheet named **Content Risk Tracker**.
2. Copy the column headers from `google-sheet-template.csv` into Sheet 1 (Tab: `Submissions`).
3. Create a second tab named `Incident Log` — copy headers from `incident-log-template.csv`.
4. Share the sheet with your Google service account or OAuth credentials.

### Step 2 — Environment Variables

Set the following credentials in n8n (Settings → Credentials):

| Credential Name | Type | Notes |
|----------------|------|-------|
| `Google Sheets OAuth` | Google OAuth2 | Needs Sheets read/write scope |
| `OpenAI API` | API Key | GPT-4o access required |
| `Slack Bot Token` | Slack OAuth2 | `chat:write` scope minimum |
| `SMTP / Email` | SMTP or SendGrid | For email notifications |

### Step 3 — Import the Workflow

1. Open n8n → Workflows → Import.
2. Upload `n8n-workflow.json`.
3. Update all credential references in each node to match your saved credentials.
4. Update the Google Sheet ID in the trigger node and all Sheets nodes.
5. Update the Slack channel IDs in the Slack nodes.

### Step 4 — Configure Risk Rules

Review `risk-rules.json`. Update:
- `banned_patterns` to match your organization's restricted terminology.
- `reviewer_map` email addresses to your actual team.
- `thresholds` if you want to adjust sensitivity.

### Step 5 — Test

1. Use the sample rows in `sample-content-items.csv`.
2. Paste a test row into your Google Sheet.
3. Trigger the workflow manually in n8n first (Manual Trigger node).
4. Verify Slack notifications arrive in the correct channel.
5. Verify the incident log is updated in the Google Sheet.
6. Work through the full QA checklist in `qa-checklist.md`.

### Step 6 — Activate

Toggle the workflow to **Active** in n8n. The Google Sheets trigger will now poll for new rows every 60 seconds.

---

## Environment Variables Reference

```env
OPENAI_API_KEY=sk-...
GOOGLE_SHEETS_ID=1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVl...
SLACK_BOT_TOKEN=xoxb-...
SLACK_RISK_CHANNEL=#content-risk-review
SLACK_ESCALATION_CHANNEL=#legal-escalations
SMTP_HOST=smtp.sendgrid.net
SMTP_PORT=587
SMTP_USER=apikey
SMTP_PASSWORD=SG....
EMAIL_FROM=automation@yourdomain.com
REVIEWER_EMAIL_EDITORIAL=editorial@yourdomain.com
REVIEWER_EMAIL_LEGAL=legal@yourdomain.com
REVIEWER_EMAIL_BRAND=brand@yourdomain.com
REVIEWER_EMAIL_COMPLIANCE=compliance@yourdomain.com
```

---

## How to Test

| Test Type | Method |
|-----------|--------|
| Schema validation | Paste a content item JSON into `schemas/content-item.schema.json` validator |
| Rule scoring | Run `risk-rules.json` against sample items manually or with a code node |
| Full flow | Use Manual Trigger node in n8n with a sample payload |
| AI prompt | Test `prompts/ai-risk-analysis.txt` directly in OpenAI Playground |
| Routing | Check `review-routing-matrix.csv` against expected risk levels |
| Notifications | Send a test Slack message from n8n credentials page |

---

## How to Extend

- **Add a new content type:** Add an entry to `risk-rules.json → base_risk_by_type` and `review-routing-matrix.csv`.
- **Add a new risk category:** Extend `risk_categories` in `risk-rules.json` and update the AI prompt.
- **Add Notion trigger:** See `automation-architecture.md → Alternate Triggers`.
- **Add a PII scanner:** Add a Code node after normalization using a regex library for PII detection.
- **Add approval UI:** Use n8n's built-in Form trigger or integrate with Typeform/Tally for reviewer decisions.
- **Connect to Jira/Linear:** Add a node to create a ticket for any HIGH or ESCALATE risk item.

---

## Known Limitations

- The AI risk analysis is probabilistic and may miss novel risk patterns not covered by training data.
- Rule-based scoring requires manual updates to `risk-rules.json` as policies evolve.
- Google Sheets polling interval is ~60 seconds — not suitable for real-time SLA requirements under 2 minutes.
- The workflow does not support concurrent review by multiple humans simultaneously without n8n Enterprise queue features.
- Rewrite suggestions are AI-generated guidance only — they require human review before use.
- The automation does not integrate with DRM, version control, or CMS systems out of the box.
