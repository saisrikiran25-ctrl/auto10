# Email Templates — AI Content Risk Checker

> **Usage:** These templates are used by the Email node in n8n. Substitute `{{placeholders}}` with values from the workflow data. The SMTP sender is configured as `EMAIL_FROM` in environment variables.

---

## Email 1: Review Request — MEDIUM Risk

**When to use:** Sent to `primary_reviewer` when `risk_level = "MEDIUM"`.  
**Subject:**

```
[Content Review Required] {{title}} — MEDIUM RISK ({{content_id}})
```

**Body:**

```
Hi {{primary_reviewer_name}},

A content draft has been submitted and requires your review before it can proceed to publication. The automated risk checker has assigned this item a MEDIUM risk classification.

─────────────────────────────────────
CONTENT DETAILS
─────────────────────────────────────
Content ID:     {{content_id}}
Title:          {{title}}
Content Type:   {{content_type}}
Channel:        {{channel}}
Author:         {{author}}
Business Unit:  {{business_unit}}
Submitted:      {{submitted_at}}
Review By:      {{review_deadline}}

─────────────────────────────────────
RISK ASSESSMENT
─────────────────────────────────────
Final Risk Score:  {{final_risk_score}} / 100
Rule-Based Score:  {{rule_based_score}}
AI Analysis Score: {{ai_score}}
Risk Level:        MEDIUM

Risk Flags Detected:
{{#each risk_flags}}
  • [{{this.severity}}] {{this.flag_code}} — {{this.reason}}
    Evidence: "{{this.evidence}}"
{{/each}}

Recommended Actions:
{{#each recommended_actions}}
  • {{this}}
{{/each}}

─────────────────────────────────────
YOUR DECISION
─────────────────────────────────────
Please respond within {{sla_hours}} hours by clicking one of the links below or updating the Google Sheet directly.

  ✅ APPROVE:
  {{n8n_base_url}}/webhook/content-risk-decision?content_id={{content_id}}&decision=APPROVE&reviewer_email={{primary_reviewer}}

  ✏️ REQUEST REVISION:
  {{n8n_base_url}}/webhook/content-risk-decision?content_id={{content_id}}&decision=REVISE&reviewer_email={{primary_reviewer}}

  ❌ REJECT:
  {{n8n_base_url}}/webhook/content-risk-decision?content_id={{content_id}}&decision=REJECT&reviewer_email={{primary_reviewer}}

If submitting via webhook, you may include a `reviewer_notes` query parameter with your rationale.

Google Sheet (for manual update):
{{google_sheet_url}}

─────────────────────────────────────

If you have questions, contact the content operations team or the submitting author directly: {{author}}

This message was sent automatically by the AI Content Risk Checker Automation (v{{workflow_version}}).
Do not reply to this email — it is unmonitored. Use the decision links or Google Sheet above.
```

---

## Email 2: High-Risk Review Request — Legal Copy

**When to use:** Sent to `legal@yourdomain.com` AND `primary_reviewer` when `risk_level = "HIGH"` AND `legal_required = true`.  
**Subject:**

```
[URGENT: Legal Review Required] {{title}} — HIGH RISK ({{content_id}})
```

**Body:**

```
Hi Legal Team,

An urgent content review has been flagged. This content item has been assigned a HIGH risk classification and requires legal review before any approval decision is made.

─────────────────────────────────────
CONTENT DETAILS
─────────────────────────────────────
Content ID:     {{content_id}}
Title:          {{title}}
Content Type:   {{content_type}}
Channel:        {{channel}}
Author:         {{author}}
Business Unit:  {{business_unit}}
Audience:       {{audience}}
Region:         {{region}}
Priority:       {{priority}}
Due Date:       {{due_date}}
Submitted:      {{submitted_at}}
Legal Review By: {{review_deadline}}

─────────────────────────────────────
RISK ASSESSMENT
─────────────────────────────────────
Final Risk Score:  {{final_risk_score}} / 100
Risk Level:        HIGH — LEGAL REVIEW REQUIRED

Critical Risk Flags:
{{#each risk_flags}}
  • [{{this.severity}}] {{this.flag_code}}
    Reason: {{this.reason}}
    Evidence: "{{this.evidence}}"
{{/each}}

Recommended Actions:
{{#each recommended_actions}}
  • {{this}}
{{/each}}

─────────────────────────────────────
DRAFT EXCERPT
─────────────────────────────────────
The following is an excerpt of the flagged content. Full draft is available in the Google Sheet.

"{{draft_text_excerpt}}"

─────────────────────────────────────
REVIEWER ASSIGNMENTS
─────────────────────────────────────
Primary Reviewer:   {{primary_reviewer}}
Secondary Reviewer: {{secondary_reviewer}}
Legal Contact:      legal@yourdomain.com
SLA Window:         {{sla_hours}} hours

─────────────────────────────────────
ACTIONS REQUIRED
─────────────────────────────────────
1. Review the full draft in the Google Sheet: {{google_sheet_url}}
2. Consult with the primary reviewer ({{primary_reviewer}}).
3. Submit your legal determination using the links below.

  ✅ APPROVE (Legal Cleared):
  {{n8n_base_url}}/webhook/content-risk-decision?content_id={{content_id}}&decision=APPROVE&reviewer_email=legal@yourdomain.com

  ✏️ REQUEST REVISION:
  {{n8n_base_url}}/webhook/content-risk-decision?content_id={{content_id}}&decision=REVISE&reviewer_email=legal@yourdomain.com

  ❌ REJECT:
  {{n8n_base_url}}/webhook/content-risk-decision?content_id={{content_id}}&decision=REJECT&reviewer_email=legal@yourdomain.com

  🚨 ESCALATE:
  {{n8n_base_url}}/webhook/content-risk-decision?content_id={{content_id}}&decision=ESCALATE&reviewer_email=legal@yourdomain.com

If no response is received within {{sla_hours}} hours, the item will be automatically escalated.

─────────────────────────────────────

Sent by AI Content Risk Checker Automation (v{{workflow_version}}) at {{processed_at}}.
Contact content-ops@yourdomain.com for system issues.
```

---

## Email 3: Escalation Notification

**When to use:** Sent when `risk_level = "ESCALATE"` OR `hard_escalation_triggered = true`.  
**To:** `escalation_contact`, `legal@yourdomain.com`, `compliance@yourdomain.com`  
**Subject:**

```
[ESCALATION — PIPELINE HALTED] {{title}} ({{content_id}})
```

**Body:**

```
This is an automated escalation alert. Immediate action is required.

─────────────────────────────────────
ESCALATION SUMMARY
─────────────────────────────────────
Content ID:       {{content_id}}
Title:            {{title}}
Content Type:     {{content_type}}
Author:           {{author}}
Business Unit:    {{business_unit}}
Submitted:        {{submitted_at}}
Escalated At:     {{processed_at}}
Incident ID:      {{incident_id}}

Risk Score:       {{final_risk_score}} / 100
Risk Level:       ESCALATE
Hard Escalation:  {{hard_escalation_triggered}}

─────────────────────────────────────
ESCALATION TRIGGERS
─────────────────────────────────────
The following critical risk conditions were detected:

{{#each risk_flags}}
{{#if (eq this.severity "CRITICAL")}}
  ‼️ [CRITICAL] {{this.flag_code}}
  Reason: {{this.reason}}
  Evidence: "{{this.evidence}}"
{{/if}}
{{/each}}

─────────────────────────────────────
PIPELINE STATUS
─────────────────────────────────────
The content pipeline has been HALTED for this item. 
No automated approval, notification, or publishing action will occur until this escalation is manually cleared.

─────────────────────────────────────
REQUIRED ACTIONS
─────────────────────────────────────
1. Open the incident log: {{google_sheet_url}} (Incident Log tab, ID: {{incident_id}})
2. Review the content item in full.
3. Make a determination and update the `approval_status` and `status` fields in the Google Sheet manually.
4. If cleared for resubmission, reset `status` to "PENDING" and clear the `content_id` from the hard-escalation block list.

Contacts:
  Submitting Author:    {{author}}
  Content Ops Lead:     content-ops@yourdomain.com
  Escalation Contact:   {{escalation_contact}}

─────────────────────────────────────

AI Content Risk Checker Automation v{{workflow_version}}
This is an automated system alert. Do not reply to this email.
```

---

## Email 4: Revision Required — Author Notification

**When to use:** Sent to the content `author` when reviewer decision = "REVISE".  
**Subject:**

```
[Revision Required] {{title}} — Please Update Your Draft ({{content_id}})
```

**Body:**

```
Hi {{author_name}},

Your content draft has been reviewed and requires revisions before it can be approved for publication. The reviewer has requested changes based on the risk flags identified below.

─────────────────────────────────────
YOUR CONTENT
─────────────────────────────────────
Content ID:    {{content_id}}
Title:         {{title}}
Content Type:  {{content_type}}
Channel:       {{channel}}
Reviewed by:   {{reviewer_email}}
Reviewed at:   {{reviewed_at}}

─────────────────────────────────────
WHY REVISIONS ARE REQUIRED
─────────────────────────────────────
{{#each risk_flags}}
  • [{{this.severity}}] {{this.flag_code}} — {{this.reason}}
{{/each}}

─────────────────────────────────────
REVIEWER NOTES
─────────────────────────────────────
{{reviewer_notes}}

─────────────────────────────────────
YOUR ACTION ITEMS
─────────────────────────────────────
{{#each author_action_items}}
  {{this}}
{{/each}}

─────────────────────────────────────
REWRITE SUGGESTIONS
─────────────────────────────────────
AI-generated rewrite suggestions are available in the Google Sheet for your content ID.
Access the submission tracker here: {{google_sheet_url}}

Look for the `rewrite_suggestions` column on your row.

─────────────────────────────────────
HOW TO RESUBMIT
─────────────────────────────────────
1. Update the `draft_text` in the Google Sheet with your revised content.
2. Clear the `status` column (leave it blank).
3. The automation will automatically re-process your updated submission.

─────────────────────────────────────

Questions? Contact your content operations lead or reply to {{reviewer_email}} directly.

AI Content Risk Checker Automation v{{workflow_version}}
```

---

## Email 5: Approval Confirmed — Content Cleared

**When to use:** Sent to the content `author` when decision = "APPROVE".  
**Subject:**

```
[Approved ✅] {{title}} is cleared for publishing ({{content_id}})
```

**Body:**

```
Hi {{author_name}},

Great news! Your content draft has been reviewed and approved. It is now cleared for publishing through your normal content workflow.

─────────────────────────────────────
APPROVAL SUMMARY
─────────────────────────────────────
Content ID:    {{content_id}}
Title:         {{title}}
Content Type:  {{content_type}}
Channel:       {{channel}}
Approved by:   {{reviewer_email}}
Approved at:   {{approved_at}}

Risk Score:    {{final_risk_score}} / 100 — {{risk_level}}

─────────────────────────────────────
REVIEWER NOTES
─────────────────────────────────────
{{#if reviewer_notes}}
{{reviewer_notes}}
{{else}}
No additional notes from the reviewer.
{{/if}}

─────────────────────────────────────

Please proceed with scheduling and publishing this content per your standard workflow.

If you make significant changes to the content after approval, re-submit for risk review before publishing.

AI Content Risk Checker Automation v{{workflow_version}}
```

---

## Email 6: SLA Breach Notification

**When to use:** Sent when a reviewer does not respond within the SLA window.  
**To:** `escalation_contact`, `content-ops@yourdomain.com`  
**Subject:**

```
[SLA BREACH] Review overdue for {{title}} ({{content_id}}) — {{sla_hours}}h deadline missed
```

**Body:**

```
An SLA breach has been detected in the content review pipeline.

─────────────────────────────────────
SLA BREACH DETAILS
─────────────────────────────────────
Content ID:       {{content_id}}
Title:            {{title}}
Content Type:     {{content_type}}
Assigned Reviewer: {{primary_reviewer}}
SLA Window:       {{sla_hours}} hours
SLA Deadline:     {{review_deadline}}
Breach Detected:  {{breach_at}}
Incident ID:      {{incident_id}}

─────────────────────────────────────
ACTION REQUIRED
─────────────────────────────────────
This item has been automatically escalated. Please:

1. Reach out to {{primary_reviewer}} directly.
2. Assign an alternate reviewer if needed.
3. Update the Google Sheet: {{google_sheet_url}}
4. Resolve the incident record: {{incident_id}}

─────────────────────────────────────

AI Content Risk Checker Automation v{{workflow_version}}
Contact content-ops@yourdomain.com for assistance.
```

---

## Placeholder Reference

| Placeholder | Example Value |
|------------|---------------|
| `{{author_name}}` | `Jane Doe` |
| `{{primary_reviewer_name}}` | `Editorial Team` |
| `{{content_id}}` | `CNT-20240615-001` |
| `{{title}}` | `Why Our Platform Delivers 3x ROI` |
| `{{content_type}}` | `paid_ad` |
| `{{channel}}` | `paid_search` |
| `{{author}}` | `jane.doe@company.com` |
| `{{business_unit}}` | `growth` |
| `{{audience}}` | `external` |
| `{{region}}` | `US` |
| `{{priority}}` | `high` |
| `{{due_date}}` | `2024-06-18` |
| `{{submitted_at}}` | `2024-06-15T08:00:00Z` |
| `{{processed_at}}` | `2024-06-15T09:12:00Z` |
| `{{reviewed_at}}` | `2024-06-15T13:00:00Z` |
| `{{approved_at}}` | `2024-06-15T14:00:00Z` |
| `{{review_deadline}}` | `2024-06-15T16:00:00Z` |
| `{{breach_at}}` | `2024-06-15T17:00:00Z` |
| `{{final_risk_score}}` | `70` |
| `{{rule_based_score}}` | `72` |
| `{{ai_score}}` | `68` |
| `{{risk_level}}` | `HIGH` |
| `{{sla_hours}}` | `8` |
| `{{reviewer_email}}` | `editorial@yourdomain.com` |
| `{{reviewer_notes}}` | Free text |
| `{{incident_id}}` | `INC-20240615-001` |
| `{{escalation_contact}}` | `cmo@yourdomain.com` |
| `{{hard_escalation_triggered}}` | `true` |
| `{{google_sheet_url}}` | Full Google Sheets URL |
| `{{n8n_base_url}}` | `https://n8n.yourdomain.com` |
| `{{workflow_version}}` | `1.0.0` |
| `{{draft_text_excerpt}}` | First 500 chars of draft_text |
| `{{author_action_items}}` | Array from rewrite result |
