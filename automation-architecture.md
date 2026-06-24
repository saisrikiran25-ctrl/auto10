# Automation Architecture — AI Content Risk Checker

> **Document Type:** Technical Architecture Reference  
> **Automation Engine:** n8n (primary)  
> **Version:** 1.0.0  

---

## 1. Workflow Overview

The AI Content Risk Checker is a 14-stage linear pipeline with branching at the routing decision stage. It is designed as an event-driven, approval-centric automation that treats every content submission as a risk event until it is cleared by the rules engine and/or a human reviewer.

**Core design principles:**
- Fail-safe: errors halt the pipeline and notify operators — they do not silently skip.
- Audit-first: every decision (rule-based or AI) is logged before any notification is sent.
- Human-in-the-loop: no content is marked "publish-ready" without either a LOW risk auto-approval or an explicit human decision.
- Idempotent where possible: re-running the workflow on the same `content_id` should not create duplicate log rows (handled by `content_id` deduplication check).

---

## 2. Trigger Modes

### Primary (MVP): Google Sheets — New Row

The workflow polls a designated Google Sheet tab (`Submissions`) every 60 seconds. When a new row is detected (based on an empty `status` field or a new row index), it triggers the pipeline.

**Configuration:**
- Sheet: `Content Risk Tracker`
- Tab: `Submissions`
- Polling interval: 60s (n8n default)
- Trigger condition: Row has `status = ""` (blank) AND `submitted_at` is not empty

### Alternate Trigger A: Webhook POST

Any system (CMS, form, internal tool) can POST a JSON payload to the n8n webhook URL.

```
POST https://your-n8n-instance/webhook/content-risk-checker
Content-Type: application/json

{
  "content_id": "CNT-20240615-001",
  "title": "Why Our Product is HIPAA Safe",
  "content_type": "blog",
  ...
}
```

Enable by swapping the Google Sheets Trigger node for the Webhook node in n8n.

### Alternate Trigger B: Notion Database — New Item

Use n8n's Notion trigger node polling the `Content Review Queue` database. Map Notion property names to the `content-item.schema.json` fields using a normalization node.

### Alternate Trigger C: Manual / Test Execution

Use the Manual Trigger node in n8n for development and QA. Pair with the sample payload from `sample-content-items.csv`.

---

## 3. Node-by-Node Logic

### Stage 1 — Trigger / Intake

| Property | Value |
|----------|-------|
| Node Type | Google Sheets Trigger |
| Node Name | `TRIGGER: New Content Submission` |
| Output | Raw row data as flat JSON object |
| Error Behavior | If sheet unreachable: retry 3× then send Slack alert to `#automation-ops` |

The node outputs one item per new row. Multi-row batches are split into individual items by a downstream Split node.

---

### Stage 2 — Payload Normalization

| Property | Value |
|----------|-------|
| Node Type | Code (JavaScript) |
| Node Name | `NORMALIZE: Standardize Payload` |

**Logic:**
```javascript
// Trim all string fields
// Lowercase: content_type, channel, region, status
// Coerce booleans: claims_present, customer_name_mentioned, 
//                  personal_data_present, legal_review_required
// Parse date: submitted_at, due_date → ISO 8601
// Generate submission_timestamp = now() if submitted_at is blank
// Generate content_id if missing: "CNT-" + Date.now()
// Sanitize draft_text: remove null bytes, trim to 8000 chars max
```

**Output:** Single normalized JSON item matching `content-item.schema.json`.

---

### Stage 3 — Input Validation

| Property | Value |
|----------|-------|
| Node Type | Code (JavaScript) + IF node |
| Node Name | `VALIDATE: Required Fields Check` |

**Required fields (fail if missing or empty):**
- `content_id`
- `title`
- `content_type`
- `draft_text`
- `author`
- `submitted_at`

**On validation failure:**
- Set `validation_error = true`
- Set `error_reason = "Missing required field: {field_name}"`
- Route to **Error Branch** (see Stage 14)

---

### Stage 4 — Metadata Enrichment

| Property | Value |
|----------|-------|
| Node Type | Code (JavaScript) |
| Node Name | `ENRICH: Add Metadata` |

**Logic:**
- Map `content_type` to `normalized_content_type` (e.g., "blog post" → "blog", "paid ad" → "paid_ad")
- Map `channel` to `channel_category` (owned / paid / earned)
- Set `enriched_at = now()`
- Set `processing_version = "1.0.0"`
- Compute `content_word_count` from `draft_text`
- Set `is_customer_reference = true` if `customer_name_mentioned = true OR customer_story mentioned in title`
- Set `urgency_flag = true` if `due_date` is within 48 hours
- Look up `business_unit_risk_profile` from internal config (high-risk BUs: "legal-tech", "health", "finance")

---

### Stage 5 — Rule-Based Risk Scoring

| Property | Value |
|----------|-------|
| Node Type | Code (JavaScript) |
| Node Name | `SCORE: Rule-Based Risk Engine` |

**Logic (derived from `risk-rules.json`):**

1. Start with `base_score` from `base_risk_by_type[normalized_content_type]`.
2. Apply score modifiers for each signal present (e.g., `claims_present: +15`, `legal_review_required: +20`).
3. Check `draft_text` against `banned_patterns` list — any match sets `hard_escalation = true`.
4. Check `draft_text` against `restricted_terms` list — matches add to `risk_flags[]`.
5. Compute `rule_based_score` = base_score + sum(modifiers).
6. Apply `override_logic` if `priority = "critical"` — force minimum score of 60.
7. Set `hard_escalation_triggered = true` if any hard escalation condition is met.

**Output fields added:**
- `rule_based_score` (0–100)
- `risk_flags[]` (array of flag objects)
- `hard_escalation_triggered` (boolean)
- `banned_pattern_matches[]`

---

### Stage 6 — AI Risk Analysis

| Property | Value |
|----------|-------|
| Node Type | OpenAI Chat Model / HTTP Request |
| Node Name | `AI: Risk Analysis (GPT-4o)` |
| Model | gpt-4o |
| Temperature | 0.1 |
| Max Tokens | 1500 |

**Input construction:** The system prompt is the full content of `prompts/ai-risk-analysis.txt`. The user message is a JSON-serialized subset of the content item:
```json
{
  "content_type": "{{normalized_content_type}}",
  "title": "{{title}}",
  "draft_text": "{{draft_text}}",
  "claims_present": {{claims_present}},
  "customer_name_mentioned": {{customer_name_mentioned}},
  "personal_data_present": {{personal_data_present}},
  "audience": "{{audience}}",
  "region": "{{region}}"
}
```

**Output parsing:** Parse the JSON response from the AI. Extract:
- `ai_score` (0–100)
- `ai_risk_flags[]`
- `ai_findings[]` (category + explanation pairs)
- `ai_confidence` (high / medium / low)
- `ai_uncertainty_notes`

**Retry behavior:** If the AI call fails or returns non-JSON, retry once with a simplified prompt. If retry fails, set `ai_score = -1`, `ai_error = true`, and continue with rule-based score only.

---

### Stage 7 — Risk Consolidation

| Property | Value |
|----------|-------|
| Node Type | Code (JavaScript) |
| Node Name | `CONSOLIDATE: Final Risk Score` |

**Scoring formula:**
```
If hard_escalation_triggered → risk_level = "ESCALATE" (bypass formula)
If ai_error = true → final_risk_score = rule_based_score
Otherwise → final_risk_score = (rule_based_score * 0.5) + (ai_score * 0.5)
```

**Threshold mapping:**
- 0–29 → `risk_level = "LOW"`
- 30–59 → `risk_level = "MEDIUM"`
- 60–89 → `risk_level = "HIGH"`
- 90–100 → `risk_level = "ESCALATE"`
- `hard_escalation_triggered = true` → `risk_level = "ESCALATE"` (regardless of score)

**Merge risk_flags:** Combine `risk_flags[]` from rules engine and `ai_risk_flags[]` from AI. Deduplicate by flag code.

**Output:** Complete risk result object matching `schemas/risk-result.schema.json`.

---

### Stage 8 — Review Routing Decision

| Property | Value |
|----------|-------|
| Node Type | Code + IF nodes |
| Node Name | `ROUTE: Determine Reviewers` |

**Logic:**
1. Look up `review-routing-matrix.csv` by `[normalized_content_type, risk_level]`.
2. Extract `primary_reviewer`, `secondary_reviewer`, `legal_required`, `brand_required`, `sla_hours`, `approval_channel`, `escalation_contact`.
3. Build `required_reviewers[]` array.
4. If `legal_review_required = true` in input AND `legal_required = false` in matrix → override to `legal_required = true`.
5. Set `review_deadline = now() + sla_hours`.
6. Set `approval_status = "PENDING"`.

**Branching (IF nodes):**
- Branch A: `risk_level = "LOW"` → Auto-approve path
- Branch B: `risk_level = "MEDIUM"` → Single-reviewer notification path
- Branch C: `risk_level = "HIGH"` → Multi-reviewer notification path
- Branch D: `risk_level = "ESCALATE"` → Immediate escalation path

---

### Stage 9 — Notification / Approval Request

#### Branch A — LOW Risk

| Action | Details |
|--------|---------|
| Update Google Sheet | Set `status = "AUTO-APPROVED"`, `decision = "APPROVE"` |
| Slack notification | Post to `#content-ready` channel (low-risk template) |
| Email | Optional — send confirmation to author |

No human decision required.

#### Branch B — MEDIUM Risk

| Action | Details |
|--------|---------|
| Slack notification | Post to `#content-risk-review` with review request (medium template) |
| Email | Send to `primary_reviewer` with full risk summary |
| Update Google Sheet | Set `status = "PENDING-REVIEW"` |
| Wait node | Wait up to `sla_hours` for response |

#### Branch C — HIGH Risk

| Action | Details |
|--------|---------|
| Slack notification | Post to `#content-risk-review` (high-risk template) |
| Email | Send to `primary_reviewer` AND `secondary_reviewer` |
| Update Google Sheet | Set `status = "PENDING-REVIEW"` |
| If `legal_required` → email to legal team |
| Wait node | Wait up to `sla_hours` (reduced SLA) |

#### Branch D — ESCALATE

| Action | Details |
|--------|---------|
| Slack alert | Immediate post to `#legal-escalations` (escalation template) |
| Email | Send to `escalation_contact` + legal team |
| Update Google Sheet | Set `status = "ESCALATED"` |
| Log incident | Create row in Incident Log tab |
| HALT | Workflow pauses — no auto-resolution |

---

### Stage 10 — Human Decision Capture

For MEDIUM and HIGH paths, the workflow uses a **Wait node** (n8n) listening for a webhook callback from the reviewer.

**Reviewer action options:**
- **APPROVE** — `POST /webhook/content-risk-decision?content_id=XXX&decision=APPROVE`
- **REJECT** — `POST /webhook/content-risk-decision?content_id=XXX&decision=REJECT`
- **REVISE** — `POST /webhook/content-risk-decision?content_id=XXX&decision=REVISE`

**SLA timeout behavior:** If no decision is received within `sla_hours`:
- Escalate automatically.
- Notify the escalation contact.
- Log a `SLA_BREACH` incident.

The decision payload is validated (must include `content_id`, `decision`, `reviewer_email`).

---

### Stage 11 — Logging / Audit Trail

Runs after every terminal outcome (AUTO-APPROVE, APPROVE, REJECT, REVISE, ESCALATE, ERROR).

| Node Type | Google Sheets — Append Row |
|-----------|---------------------------|
| Sheet | `Content Risk Tracker` |
| Tab | `Incident Log` |

**Fields logged:** All fields from `schemas/risk-result.schema.json` plus:
- `reviewer_email`
- `reviewer_decision`
- `reviewer_notes`
- `sla_met` (boolean)
- `workflow_version`
- `logged_at`

---

### Stage 12 — Rewrite Guidance or Ready-for-Publish Outcome

#### On REVISE Decision:

1. Call OpenAI with `prompts/rewrite-suggestion.txt`.
2. Input: `draft_text` + `risk_flags[]` from consolidation step.
3. Parse rewrite suggestions JSON.
4. Update Google Sheet row: set `rewrite_suggestions = [JSON string]`, `status = "REVISION-REQUIRED"`.
5. Send Slack message (rewrite template) to author's channel or DM.
6. Send email to author with suggestions.

#### On APPROVE Decision:

1. Update Google Sheet: `status = "APPROVED"`, `approval_status = "APPROVED"`, `approved_at = now()`.
2. Send Slack notification (approval-complete template).
3. Optional: trigger downstream CMS/publishing webhook.

#### On REJECT Decision:

1. Update Google Sheet: `status = "REJECTED"`, `approval_status = "REJECTED"`.
2. Send email to author explaining rejection.
3. Log incident if HIGH risk.

---

### Stage 13 — Escalation Path

Triggered by:
- `risk_level = "ESCALATE"` in consolidation
- `hard_escalation_triggered = true`
- SLA breach in Wait node
- Reviewer decision of ESCALATE

**Escalation actions:**
1. Create incident row in `Incident Log` tab with `incident_type = "ESCALATION"`.
2. Send Slack alert to `#legal-escalations`.
3. Send email to `escalation_contact` and `legal@yourdomain.com`.
4. Set `escalation_required = true`, `incident_logged = true` on the content row.
5. Block any further automated processing of this `content_id`.
6. Require manual clearance before re-submission.

---

### Stage 14 — Error Handling / Retry

**Error types handled:**

| Error | Behavior |
|-------|---------|
| Google Sheets unreachable | Retry 3× at 30s intervals. After 3 failures, Slack alert to `#automation-ops`. |
| OpenAI API failure | Retry once after 10s. If second failure, continue with `ai_error = true`, rule-score only. |
| Schema validation failure | Halt pipeline for this item. Log error to `Incident Log`. Notify submitter. |
| Webhook callback timeout | Treat as SLA breach. Escalate. |
| Duplicate `content_id` | Detect on intake. Log warning. Skip duplicate. Notify original submitter. |
| Invalid JSON from AI | Retry with simplified prompt. If fails, set `ai_error = true`. |

**Global error handler:** All unhandled exceptions route to an Error node that:
1. Logs the error to Google Sheets (`Incident Log`, `incident_type = "SYSTEM_ERROR"`).
2. Sends a Slack alert to `#automation-ops`.
3. Sets the content row `status = "ERROR"`.

---

## 4. Approval Flow Detail

```
[Content Item Submitted]
         ↓
[Risk Level Determined]
         ↓
    ┌────┴─────────────────────────────────────────┐
    │              │                │              │
   LOW           MEDIUM           HIGH         ESCALATE
    │              │                │              │
Auto-approve   1 reviewer      2+ reviewers   Legal + Exec
    │              │                │              │
   Done      Wait (SLA)        Wait (SLA)     Halt
                   │                │
           ┌───────┴──────┐  ┌──────┴──────────┐
        Approve        Revise   Approve      Revise/Reject
           │              │       │                │
       Mark Ready   Rewrite   Mark Ready      Log Incident
                   Guidance
```

---

## 5. Logging Strategy

All log entries use the `Incident Log` tab in the Google Sheet as the primary audit trail.

**Log entry triggers:**
- Every AUTO-APPROVE decision
- Every human APPROVE / REJECT / REVISE decision
- Every ESCALATION event
- Every SLA breach
- Every system error
- Every validation failure
- Every AI error fallback

**Log fields include:** `incident_id`, `content_id`, `risk_level`, `final_risk_score`, `rule_based_score`, `ai_score`, `decision`, `reviewer_email`, `flagged_patterns`, `sla_met`, `logged_at`, `workflow_version`.

**Retention:** Google Sheets log is the operational log. For compliance-grade audit trails, export the sheet to a data warehouse or Notion database weekly.

---

## 6. Retry Strategy

| Operation | Max Retries | Backoff |
|-----------|------------|---------|
| Google Sheets read | 3 | 30s linear |
| Google Sheets write | 3 | 30s linear |
| OpenAI API call | 2 | 10s, then 30s |
| Slack notification | 2 | 5s |
| Email send | 2 | 10s |
| Webhook callback wait | N/A | SLA timer |

---

## 7. Production Hardening Suggestions

1. **Rate limiting:** Add a throttle node before the OpenAI call if processing high-volume batches.
2. **Secret management:** Use n8n's built-in credential store — never hardcode API keys in Code nodes.
3. **Idempotency key:** Store processed `content_id` values in a lookup sheet. Check before processing to prevent duplicate runs.
4. **Dead letter queue:** Route all error-state items to a `DLQ` tab in the sheet for manual reprocessing.
5. **Monitoring:** Enable n8n execution logging. Set up a weekly execution summary report.
6. **Webhook security:** Add a shared secret header (`X-Risk-Checker-Token`) to all inbound webhooks. Validate in n8n before processing.
7. **Data minimization:** Do not log full `draft_text` in the incident log. Log `content_id` and `risk_flags` only.
8. **SLA alerts:** If SLA is within 1 hour of breaching, send a pre-breach reminder to the reviewer.
9. **Multi-environment:** Use separate Google Sheets, Slack channels, and webhook URLs for dev/staging/prod.
10. **Version pinning:** Pin the OpenAI model to a specific version (e.g., `gpt-4o-2024-08-06`) to prevent behavior drift from model updates.
