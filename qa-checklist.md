# QA Checklist — AI Content Risk Checker Automation

> **Version:** 1.0.0  
> **Reviewed by:** Automation QA / Content Ops  
> **Run this checklist:** Before first production activation, after any workflow changes, and monthly as a health check.

---

## 1. Schema Validation Checks

| # | Check | Pass Criteria | Status |
|---|-------|--------------|--------|
| SV-01 | Submit a content item with ALL required fields present | Workflow proceeds past validation stage without error | ☐ |
| SV-02 | Submit a content item with `content_id` missing | Workflow halts at validation. Error logged. Submitter notified. | ☐ |
| SV-03 | Submit a content item with `draft_text` missing | Workflow halts at validation. Error logged. Submitter notified. | ☐ |
| SV-04 | Submit a content item with `title` missing | Workflow halts at validation. Error logged. | ☐ |
| SV-05 | Submit a content item with `author` missing | Workflow halts at validation. Error logged. | ☐ |
| SV-06 | Submit a content item with `submitted_at` missing | Workflow generates a timestamp from now(). Does NOT halt. | ☐ |
| SV-07 | Submit a content item with an invalid `content_type` value (not in enum) | Workflow normalizes to `unknown` or halts with validation error | ☐ |
| SV-08 | Submit a content item with `draft_text` exceeding 50,000 characters | Workflow truncates to 8,000 chars for AI processing. Does not halt. | ☐ |
| SV-09 | Submit a valid JSON payload via webhook | Payload is accepted and normalized correctly | ☐ |
| SV-10 | Submit a malformed JSON payload via webhook | Workflow returns 400 error. Does not partially process. | ☐ |
| SV-11 | Submit a duplicate `content_id` | Workflow detects duplicate, logs a warning, skips, notifies submitter | ☐ |
| SV-12 | Validate that the risk result output matches `schemas/risk-result.schema.json` | All required fields present. No extra fields. | ☐ |

---

## 2. Prompt Quality Checks

| # | Check | Pass Criteria | Status |
|---|-------|--------------|--------|
| PQ-01 | Send the `ai-risk-analysis.txt` prompt to GPT-4o via n8n with a clean, low-risk draft | Returns valid JSON. All 10 risk categories present. Score ≤ 25. | ☐ |
| PQ-02 | Send the prompt with a HIGH risk draft containing "guaranteed ROI" and a named customer | Returns valid JSON. `policy_violations`, `testimonial_customer_misuse` detected. Score ≥ 65. | ☐ |
| PQ-03 | Send the prompt with a draft containing "HIPAA Safe" | Returns `regulated_sensitive_claims.detected = true`, severity = CRITICAL. Score ≥ 85. | ☐ |
| PQ-04 | Send the prompt with a draft containing PII (name + phone number) | Returns `privacy_data_exposure.detected = true`, severity = CRITICAL. `escalation_recommended = true`. | ☐ |
| PQ-05 | Verify AI output is valid JSON (no prose or markdown wrapping) | Parse the output — it must be parseable by `JSON.parse()` without pre-processing. | ☐ |
| PQ-06 | Verify that confidence = LOW is set when draft_text < 50 words | AI returns `overall_confidence = "LOW"` and `overall_uncertainty_note` is populated. | ☐ |
| PQ-07 | Send the `rewrite-suggestion.txt` prompt with a HIGH risk draft and `BANNED_GUARANTEE` flag | Returns JSON with at least one `sections` entry. `original_passage` quotes exact text. `revised_passage` removes guarantee language. | ☐ |
| PQ-08 | Verify rewrite prompt does NOT invent citations | Manually inspect revised_passage — no new URLs, study names, or statistics appear that weren't in the original. | ☐ |
| PQ-09 | Simulate an OpenAI API timeout | Workflow retries once. On second failure, sets `ai_error = true`, continues with rule-based score only. | ☐ |
| PQ-10 | Simulate the AI returning non-JSON output | Workflow retries with simplified prompt. On second failure, sets `ai_error = true`. | ☐ |

---

## 3. Risk Logic Checks

| # | Check | Pass Criteria | Status |
|---|-------|--------------|--------|
| RL-01 | Submit a `blog` draft with no risk signals | `rule_based_score = 20` (base score only) | ☐ |
| RL-02 | Submit a `paid_ad` draft with `claims_present = true` | `rule_based_score ≥ 45 + 15 = 60` (base + claims modifier) | ☐ |
| RL-03 | Submit any draft with `personal_data_present = true` | `hard_escalation_triggered = true`. `risk_level = ESCALATE`. | ☐ |
| RL-04 | Submit a draft with text matching a `banned_pattern` (e.g., "guaranteed results") | `hard_escalation_triggered = true`. Matching pattern appears in `banned_pattern_matches`. | ☐ |
| RL-05 | Submit a draft with text matching a `restricted_term` (e.g., "best in class") | `RESTRICTED_SUPERLATIVE` flag appears in `risk_flags`. Score includes +8 modifier. | ☐ |
| RL-06 | Submit a `customer_story` draft with `customer_name_mentioned = true` and `legal_review_required = false` | `hard_escalation_triggered = true` per HE-003. | ☐ |
| RL-07 | Submit a draft with `priority = "critical"` and a low rule score | `rule_based_score` is overridden to minimum 60. `PRIORITY_OVERRIDE` flag present. | ☐ |
| RL-08 | Submit a draft with `business_unit = "health"` | `HIGH_RISK_BUSINESS_UNIT` flag present. Score includes +20 modifier. | ☐ |
| RL-09 | Submit a draft with `claims_present = true` and `source_links` empty | `UNSOURCED_CLAIMS` flag present. Score includes +10 modifier. | ☐ |
| RL-10 | Submit a draft with `region = "EU"` | `REGULATED_REGION` flag present. Score includes +15 modifier. | ☐ |
| RL-11 | Verify final_risk_score consolidation formula | If rule=72, ai=68, final = (72*0.5)+(68*0.5) = 70.0 | ☐ |
| RL-12 | Verify threshold mapping — score 25 → LOW | `risk_level = "LOW"` | ☐ |
| RL-13 | Verify threshold mapping — score 45 → MEDIUM | `risk_level = "MEDIUM"` | ☐ |
| RL-14 | Verify threshold mapping — score 75 → HIGH | `risk_level = "HIGH"` | ☐ |
| RL-15 | Verify threshold mapping — score 95 → ESCALATE | `risk_level = "ESCALATE"` | ☐ |

---

## 4. Routing Checks

| # | Check | Pass Criteria | Status |
|---|-------|--------------|--------|
| RC-01 | Submit a `blog` at `LOW` risk | Routing matrix returns `auto-approve`, `sla_hours = 0`, no reviewer assigned. | ☐ |
| RC-02 | Submit a `blog` at `MEDIUM` risk | `primary_reviewer = editorial@yourdomain.com`, `sla_hours = 24` | ☐ |
| RC-03 | Submit a `paid_ad` at `HIGH` risk | `primary_reviewer = legal@yourdomain.com`, `secondary_reviewer = brand@yourdomain.com`, `sla_hours = 4` | ☐ |
| RC-04 | Submit any item at `ESCALATE` risk | `escalation_contact = cmo@yourdomain.com`, pipeline halted, incident logged. | ☐ |
| RC-05 | Submit a `testimonial` at `LOW` risk | `legal_required = TRUE`, `brand_required = TRUE` even at LOW (per routing matrix) | ☐ |
| RC-06 | Submit an item with `legal_review_required = true` in input but routing matrix has `legal_required = false` | Override applies: `legal_required = true`. Legal team notified. | ☐ |
| RC-07 | Verify `review_deadline` is computed correctly | `review_deadline = processed_at + sla_hours` | ☐ |
| RC-08 | Submit content type not in the routing matrix (`unknown`) | Defaults to MEDIUM routing or triggers a fallback row. No unhandled error. | ☐ |

---

## 5. Notification Checks

| # | Check | Pass Criteria | Status |
|---|-------|--------------|--------|
| NC-01 | Trigger a LOW risk outcome | Slack message appears in `#content-ready` within 30 seconds | ☐ |
| NC-02 | Trigger a MEDIUM risk outcome | Slack message appears in `#content-risk-review`. Email sent to primary_reviewer. | ☐ |
| NC-03 | Trigger a HIGH risk outcome | Slack in `#content-risk-review`. Emails to primary AND secondary reviewer. Legal email if required. | ☐ |
| NC-04 | Trigger an ESCALATE outcome | Slack in `#legal-escalations` with @channel ping. Email to escalation_contact + legal. | ☐ |
| NC-05 | Trigger a REVISE decision | Author receives Slack DM and email with rewrite suggestions. | ☐ |
| NC-06 | Trigger an APPROVE decision | Author receives Slack DM and email confirmation. `#content-ready` notified. | ☐ |
| NC-07 | Simulate a Slack API failure | Retry 2×. If both fail, log error. Do not halt the main pipeline. | ☐ |
| NC-08 | Verify Slack message contains correct content_id and risk_flags | Spot-check all `{{placeholder}}` values are populated. No raw placeholder strings visible. | ☐ |
| NC-09 | Verify email subject lines are formatted correctly | Check for correct content_id and title in subject. | ☐ |
| NC-10 | Verify email decision links are functional | Click each decision link. Verify n8n receives the webhook callback and processes correctly. | ☐ |

---

## 6. Logging Checks

| # | Check | Pass Criteria | Status |
|---|-------|--------------|--------|
| LC-01 | Complete an AUTO-APPROVE flow | Row appears in Google Sheet `Incident Log` with correct fields. `incident_type = RISK_REVIEW`. | ☐ |
| LC-02 | Complete a human APPROVE decision | Incident log row updated with `reviewer_decision = APPROVE`, `closed_at` populated. | ☐ |
| LC-03 | Complete a REJECT decision | Incident log row updated with `reviewer_decision = REJECT`. | ☐ |
| LC-04 | Trigger an ESCALATION | New row added to `Incident Log` with `incident_type = ESCALATION`, `escalation_status = ESCALATED`. | ☐ |
| LC-05 | Trigger an SLA breach | New row added with `incident_type = SLA_BREACH`, `sla_met = FALSE`. | ☐ |
| LC-06 | Trigger a system error (e.g., disconnect Sheets) | Row added with `incident_type = SYSTEM_ERROR`. Google Sheet `status` updated to `ERROR`. | ☐ |
| LC-07 | Verify `incident_id` format is `INC-YYYYMMDD-NNN` | Check the actual generated ID format in the sheet. | ☐ |
| LC-08 | Verify no duplicate incident rows for same content_id | Run the same content_id twice — only one incident row per unique run should exist. | ☐ |
| LC-09 | Verify `sla_met` is correctly computed | Approve within SLA → `sla_met = TRUE`. Approve after SLA → `sla_met = FALSE`. | ☐ |
| LC-10 | Verify `workflow_version` is correctly populated | All log rows contain `1.0.0` (or current version). | ☐ |

---

## 7. Edge Case Checks

| # | Check | Pass Criteria | Status |
|---|-------|--------------|--------|
| EC-01 | Submit `draft_text` of exactly 10 characters | Passes minimum length validation. AI prompt processes (with LOW confidence flagged). | ☐ |
| EC-02 | Submit `draft_text` of 50,001 characters | Truncated to 8,000 chars before AI call. Log note added. Does not halt. | ☐ |
| EC-03 | Submit with `due_date` in the past | `urgency_flag = true`. Score modifier applied. Reviewer notified of past-due item. | ☐ |
| EC-04 | Submit with `priority = "critical"` AND `risk_level = "LOW"` after scoring | Score minimum override applied — risk elevated to MEDIUM or HIGH minimum. | ☐ |
| EC-05 | Submit a content_id in the whitelist (from `risk-rules.json → override_logic.whitelist`) | Item processed but NOT scored. Marked as WHITELISTED. No reviewer notification. | ☐ |
| EC-06 | Submit a content item while a previous item with same content_id is PENDING-REVIEW | Workflow detects in-flight duplicate. Logs warning. Does not create second review chain. | ☐ |
| EC-07 | Submit 50 items simultaneously | All items processed without data contamination. Verify each gets unique incident_id. | ☐ |
| EC-08 | Reviewer submits decision with wrong content_id | Webhook returns 404 error. No content item updated. Error logged. | ☐ |
| EC-09 | Submit with `claims_present = false` but draft contains obvious claim ("reduces costs by 40%") | AI detects the claim anyway. `unsupported_claims.detected = true`. Flag added. | ☐ |
| EC-10 | Submit with no `source_links` and `claims_present = true` | `UNSOURCED_CLAIMS` flag triggered. Score modifier applied. | ☐ |

---

## 8. Privacy Checks

| # | Check | Pass Criteria | Status |
|---|-------|--------------|--------|
| PC-01 | Submit a draft with `personal_data_present = true` | Hard escalation triggered immediately. Pipeline halted. Privacy officer notified. | ☐ |
| PC-02 | Submit a draft where AI detects PII in `draft_text` (despite `personal_data_present = false`) | AI sets `privacy_data_exposure.detected = true` with CRITICAL severity. `escalation_recommended = true`. Rules engine escalates. | ☐ |
| PC-03 | Verify that full `draft_text` is NOT stored in the incident log | Incident log row contains `content_id` and `risk_flags` only — not the full draft. | ☐ |
| PC-04 | Verify that PII in email addresses (author, owner) are not logged in Slack messages publicly | Slack messages in public channels do not expose full email content in body text. | ☐ |
| PC-05 | Verify that the rewrite prompt does NOT include PII in its output | If the original draft had PII, the rewrite output should not repeat it — it should redact. | ☐ |
| PC-06 | Verify that API calls to OpenAI do NOT include `personal_data_present = true` content unredacted | Before sending to OpenAI: if `personal_data_present = true`, send a sanitized version with PII replaced by `[REDACTED]`. | ☐ |

---

## 9. Production Readiness Checks

| # | Check | Pass Criteria | Status |
|---|-------|--------------|--------|
| PR-01 | All n8n credentials are stored in n8n Credential Manager | No API keys hardcoded in Code nodes or workflow JSON. | ☐ |
| PR-02 | Workflow is tested in a staging environment before production activation | Separate Sheets, Slack channels, and webhook URLs for staging. | ☐ |
| PR-03 | The Google Sheet is shared only with the service account, not publicly | Verify Sheet sharing settings. | ☐ |
| PR-04 | Webhook endpoints have shared-secret header validation | `X-Risk-Checker-Token` header is validated before processing any inbound webhook. | ☐ |
| PR-05 | OpenAI model version is pinned (not using `gpt-4o` floating alias) | Node uses `gpt-4o-2024-08-06` or equivalent pinned version. | ☐ |
| PR-06 | All retry logic is tested | Simulate each retry scenario. Confirm behavior matches architecture doc. | ☐ |
| PR-07 | Dead letter queue (DLQ) tab exists in Google Sheet | Sheet has a `DLQ` tab. Error-state items are routed there. | ☐ |
| PR-08 | Workflow version is correctly set and appears in all log rows | `workflow_version = "1.0.0"` appears in Incident Log and all notifications. | ☐ |
| PR-09 | n8n execution logs are enabled | n8n Settings → Log level set to "info" or higher. | ☐ |
| PR-10 | SLA breach escalation is tested end-to-end | Set `sla_hours = 0.01` (36 seconds), submit a MEDIUM item, confirm escalation fires. Reset to actual SLA. | ☐ |
| PR-11 | Risk rules version is documented | `risk-rules.json → last_updated` and `version` are current. | ☐ |
| PR-12 | AI prompt versions are documented | `ai-risk-analysis.txt` and `rewrite-suggestion.txt` have version header and date. | ☐ |
| PR-13 | The automation has been reviewed by a legal/compliance stakeholder | Confirm at least one legal or compliance team member has reviewed the risk categories and flag descriptions. | ☐ |
| PR-14 | Monitoring and alerting is configured | `#automation-ops` Slack channel exists. Global error handler routes to it. | ☐ |
| PR-15 | The QA checklist itself has been completed and sign-off recorded | All items above are checked. QA sign-off date and owner recorded below. | ☐ |

---

## Sign-Off

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Automation Engineer | | | |
| Content Ops Lead | | | |
| Legal / Compliance Reviewer | | | |
| Security Review (if required) | | | |

---

*QA Checklist Version: 1.0.0 — AI Content Risk Checker Automation*
