# Slack Message Templates — AI Content Risk Checker

> **Usage:** Copy these templates into the n8n Slack node message body. Replace `{{placeholders}}` with the actual values from the workflow data.

---

## 1. LOW Risk — Auto-Approve Notification

**Channel:** `#content-ready`  
**Triggered by:** `risk_level = "LOW"`, auto-approve path  

```
✅ *Content Auto-Approved*

A content item has passed automated risk checks and is cleared for publication.

*Title:* {{title}}
*Content ID:* `{{content_id}}`
*Content Type:* {{content_type}} | *Channel:* {{channel}}
*Author:* {{author}}
*Submitted:* {{submitted_at}}

*Risk Score:* {{final_risk_score}}/100 — *LOW RISK*
*Rule Score:* {{rule_based_score}} | *AI Score:* {{ai_score}}

No flags were detected. This content is approved for publishing.

_Reviewed by: AI Content Risk Checker v{{workflow_version}}_
```

---

## 2. MEDIUM Risk — Review Request

**Channel:** `#content-risk-review`  
**Triggered by:** `risk_level = "MEDIUM"`  
**DM to:** `primary_reviewer`  

```
🟡 *Content Review Required — MEDIUM RISK*

A content draft has been flagged for human review. Please respond within *{{sla_hours}} hours*.

*Title:* {{title}}
*Content ID:* `{{content_id}}`
*Content Type:* {{content_type}} | *Channel:* {{channel}}
*Author:* {{author}} | *Business Unit:* {{business_unit}}
*Submitted:* {{submitted_at}}
*Review Deadline:* {{review_deadline}}

*Risk Score:* {{final_risk_score}}/100 — *MEDIUM RISK*
*Rule Score:* {{rule_based_score}} | *AI Score:* {{ai_score}}

*Risk Flags Detected:*
{{#each risk_flags}}
• `{{this.flag_code}}` ({{this.severity}}) — {{this.reason}}
{{/each}}

*Recommended Actions:*
{{#each recommended_actions}}
• {{this}}
{{/each}}

*To submit your decision:*
Approve → POST to: `{{n8n_base_url}}/webhook/content-risk-decision?content_id={{content_id}}&decision=APPROVE&reviewer_email=YOUR_EMAIL`
Revise  → POST to: `{{n8n_base_url}}/webhook/content-risk-decision?content_id={{content_id}}&decision=REVISE&reviewer_email=YOUR_EMAIL`
Reject  → POST to: `{{n8n_base_url}}/webhook/content-risk-decision?content_id={{content_id}}&decision=REJECT&reviewer_email=YOUR_EMAIL`

_Alternatively, update the Google Sheet row for `{{content_id}}` in the Submissions tab._

_Sent by AI Content Risk Checker v{{workflow_version}}_
```

---

## 3. HIGH Risk — Escalation Review Request

**Channel:** `#content-risk-review`  
**Also DM to:** `primary_reviewer` AND `secondary_reviewer`  
**CC Email:** `legal@yourdomain.com` (if legal_required = true)  

```
🔴 *HIGH RISK — Urgent Content Review Required*

A content draft has been assigned HIGH risk and requires multi-reviewer approval. Response required within *{{sla_hours}} hours*.

*Title:* {{title}}
*Content ID:* `{{content_id}}`
*Content Type:* {{content_type}} | *Channel:* {{channel}}
*Author:* {{author}} | *Business Unit:* {{business_unit}}
*Priority:* {{priority}} | *Due Date:* {{due_date}}
*Submitted:* {{submitted_at}}
*Review Deadline:* {{review_deadline}}

*Risk Score:* {{final_risk_score}}/100 — *HIGH RISK*
*Rule Score:* {{rule_based_score}} | *AI Score:* {{ai_score}}

*🚩 Risk Flags:*
{{#each risk_flags}}
• `{{this.flag_code}}` [{{this.severity}}] — {{this.reason}}
  _Evidence:_ "{{this.evidence}}"
{{/each}}

*Required Reviewers:*
{{#each required_reviewers}}
• {{this}}
{{/each}}

{{#if legal_required}}
⚖️ *Legal review is REQUIRED for this item. Legal team has been notified.*
{{/if}}

*Recommended Actions:*
{{#each recommended_actions}}
• {{this}}
{{/each}}

*Submit decision via webhook or Google Sheet (see MEDIUM risk template for URLs).*

⚠️ _Failure to respond within {{sla_hours}} hours will trigger automatic escalation._

_Sent by AI Content Risk Checker v{{workflow_version}}_
```

---

## 4. ESCALATE — Immediate Escalation Alert

**Channel:** `#legal-escalations`  
**Ping:** `@legal-team @compliance-lead`  
**Also DM:** `escalation_contact`  

```
🚨 *ESCALATION — Content Pipeline HALTED*

A content item has triggered MANDATORY ESCALATION and has been blocked from all further processing. Immediate action required.

*Title:* {{title}}
*Content ID:* `{{content_id}}`
*Content Type:* {{content_type}} | *Channel:* {{channel}}
*Author:* {{author}} | *Business Unit:* {{business_unit}}
*Submitted:* {{submitted_at}}

*Risk Score:* {{final_risk_score}}/100 — *ESCALATE*
*Hard Escalation Triggered:* {{hard_escalation_triggered}}

*🚨 Escalation Triggers:*
{{#each risk_flags}}
{{#if (eq this.severity "CRITICAL")}}
• ‼️ `{{this.flag_code}}` — {{this.reason}}
  _Evidence:_ "{{this.evidence}}"
{{/if}}
{{/each}}

*Status:* PIPELINE HALTED. No automated action will proceed until manual clearance.

*Actions required:*
1. Review the content item in the Google Sheet: `{{google_sheet_url}}`
2. Open the Incident Log row for `{{content_id}}`
3. Make a legal determination and update `approval_status` manually
4. If cleared, re-trigger the workflow with `status = "PENDING"` and a fresh submission

*Escalation Contact:* {{escalation_contact}}
*Incident ID:* `{{incident_id}}`

_Sent by AI Content Risk Checker v{{workflow_version}} at {{processed_at}}_
```

---

## 5. REVISE — Rewrite Suggestions Sent to Author

**DM to:** Author (`{{author}}`)  
**Channel:** `#content-risk-review` (optional)  

```
✏️ *Revision Required — Rewrite Suggestions Ready*

Your content draft has been reviewed and requires revisions before it can be approved. An AI-generated rewrite guide is attached.

*Title:* {{title}}
*Content ID:* `{{content_id}}`
*Content Type:* {{content_type}}
*Reviewer Decision:* REVISE
*Reviewed by:* {{reviewer_email}}

*Why revisions are needed:*
{{#each risk_flags}}
• `{{this.flag_code}}` — {{this.reason}}
{{/each}}

*Reviewer Notes:*
> {{reviewer_notes}}

*Your action items before resubmission:*
{{#each author_action_items}}
• {{this}}
{{/each}}

The rewrite suggestions have been added to the Google Sheet row for `{{content_id}}` in the `rewrite_suggestions` column.

Please revise the draft, update the `draft_text` column in the sheet, clear the `status` field, and the workflow will automatically re-process the submission.

_Sent by AI Content Risk Checker v{{workflow_version}}_
```

---

## 6. Approval Complete — Content Cleared for Publishing

**Channel:** `#content-ready`  
**DM to:** Author (`{{author}}`)  

```
🎉 *Content Approved — Ready for Publishing*

Your content draft has been reviewed and approved.

*Title:* {{title}}
*Content ID:* `{{content_id}}`
*Content Type:* {{content_type}} | *Channel:* {{channel}}
*Author:* {{author}}
*Approved by:* {{reviewer_email}}
*Approved at:* {{approved_at}}

*Final Risk Score:* {{final_risk_score}}/100 — *{{risk_level}}*

This content is cleared for publishing through your normal content workflow. 

{{#if reviewer_notes}}
*Reviewer Notes:*
> {{reviewer_notes}}
{{/if}}

_Approved by AI Content Risk Checker v{{workflow_version}}_
```

---

## 7. SLA Breach — Reviewer Did Not Respond

**Channel:** `#content-risk-review`  
**Ping:** `@content-ops-lead`  
**DM to:** `escalation_contact`  

```
⏰ *SLA BREACH — Reviewer Did Not Respond*

A content review has exceeded its SLA window. Automatic escalation has been triggered.

*Title:* {{title}}
*Content ID:* `{{content_id}}`
*Content Type:* {{content_type}}
*Assigned Reviewer:* {{primary_reviewer}}
*SLA Window:* {{sla_hours}} hours
*SLA Deadline:* {{review_deadline}}
*Time of Breach:* {{breach_at}}

The content item has been escalated. An incident row has been created: `{{incident_id}}`

Please assign an alternate reviewer or resolve the SLA breach manually in the Google Sheet.

_Sent by AI Content Risk Checker v{{workflow_version}}_
```

---

## Template Variables Reference

| Variable | Source | Example |
|----------|--------|---------|
| `{{content_id}}` | content item | `CNT-20240615-001` |
| `{{title}}` | content item | `Why Our Platform Delivers 3x ROI` |
| `{{content_type}}` | normalized | `paid_ad` |
| `{{channel}}` | content item | `paid_search` |
| `{{author}}` | content item | `jane.doe@company.com` |
| `{{business_unit}}` | content item | `growth` |
| `{{submitted_at}}` | content item | `2024-06-15T08:00:00Z` |
| `{{due_date}}` | content item | `2024-06-18` |
| `{{priority}}` | content item | `high` |
| `{{final_risk_score}}` | consolidation | `70` |
| `{{rule_based_score}}` | rules engine | `72` |
| `{{ai_score}}` | AI analysis | `68` |
| `{{risk_level}}` | consolidation | `HIGH` |
| `{{risk_flags}}` | consolidated array | Array of flag objects |
| `{{recommended_actions}}` | rules + AI | Array of strings |
| `{{required_reviewers}}` | routing matrix | Array of emails |
| `{{sla_hours}}` | routing matrix | `8` |
| `{{review_deadline}}` | computed | `2024-06-15T16:00:00Z` |
| `{{reviewer_email}}` | decision capture | `editorial@yourdomain.com` |
| `{{reviewer_notes}}` | decision capture | Free text |
| `{{approved_at}}` | decision capture | `2024-06-15T14:00:00Z` |
| `{{incident_id}}` | logging node | `INC-20240615-001` |
| `{{escalation_contact}}` | routing matrix | `cmo@yourdomain.com` |
| `{{google_sheet_url}}` | workflow config | Google Sheets URL |
| `{{n8n_base_url}}` | workflow config | `https://n8n.yourdomain.com` |
| `{{workflow_version}}` | enrichment | `1.0.0` |
| `{{hard_escalation_triggered}}` | rules engine | `true` |
| `{{legal_required}}` | routing matrix | `true` |
