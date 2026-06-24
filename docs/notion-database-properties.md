# Notion Database Properties — AI Content Risk Checker

> **Purpose:** This document defines the exact property names, types, and field purposes for the two Notion databases used as alternate data sources/sinks in the AI Content Risk Checker Automation.

---

## Database 1: Content Review Queue

**Notion Database Name:** `Content Review Queue`  
**Purpose:** Tracks all content submissions awaiting or undergoing risk review. Can be used as an alternate trigger (instead of Google Sheets) or as a secondary log.

### Properties

| Property Name | Notion Type | Options / Format | Purpose |
|--------------|-------------|-----------------|---------|
| `Content ID` | Title | Text — Format: `CNT-YYYYMMDD-NNN` | Unique identifier for the content item. Used as the primary key across all systems. |
| `Title` | Rich Text | Free text | Title or headline of the content draft being reviewed. |
| `Content Type` | Select | `blog`, `product_page`, `paid_ad`, `social_post`, `newsletter`, `email`, `help_center`, `docs`, `customer_story`, `testimonial`, `landing_page`, `press_release`, `case_study`, `whitepaper`, `video_script`, `unknown` | Type of content submitted. Used for base risk scoring. |
| `Channel` | Select | `owned`, `paid_search`, `paid_social`, `display`, `programmatic`, `email`, `social_organic`, `linkedin`, `twitter_x`, `website`, `help-center`, `docs-portal`, `press`, `partner`, `unknown` | Distribution channel for this content. |
| `Author` | Email | Email format | Email address of the content author / submitter. |
| `Owner` | Email | Email format | Email address of the content team owner or team DL. |
| `Business Unit` | Select | `growth`, `enterprise`, `platform`, `health`, `finance`, `legal-tech`, `marketing`, `product`, `customer-success`, `docs`, `brand`, `other` | Business unit submitting the content. |
| `Audience` | Select | `external`, `internal`, `partner`, `prospect`, `customer`, `press` | Intended audience for the content. |
| `Region` | Select | `US`, `EU`, `GLOBAL`, `APAC`, `MENA`, `LATAM`, `UK`, `DACH` | Target geographic region. |
| `Draft Text` | Rich Text | Long text, up to 50,000 chars | Full text body of the content draft. |
| `Source Links` | URL (or Rich Text) | Comma-separated URLs | Links to citations, benchmarks, or supporting evidence. |
| `Claims Present` | Checkbox | Boolean | Author attestation: true if draft contains explicit claims. |
| `Customer Name Mentioned` | Checkbox | Boolean | Author attestation: true if a named customer/individual appears. |
| `Personal Data Present` | Checkbox | Boolean | Author attestation: true if PII is present in the draft. |
| `Legal Review Required` | Checkbox | Boolean | Flag indicating legal review is needed prior to publication. |
| `Due Date` | Date | Date only (no time) | Target publication or approval deadline. |
| `Priority` | Select | `low`, `medium`, `high`, `critical` | Submission priority level. |
| `Status` | Select | `PENDING`, `PROCESSING`, `PENDING-REVIEW`, `AUTO-APPROVED`, `APPROVED`, `REJECTED`, `REVISION-REQUIRED`, `ESCALATED`, `ERROR` | Current state in the automation pipeline. |
| `Submitted At` | Date | Date + time (ISO 8601) | Timestamp when the item was submitted. |
| `Workflow Notes` | Rich Text | Free text, max 1000 chars | Optional submitter notes for context. |
| `Last Updated` | Last edited time | Auto-populated by Notion | Tracks when the record was last modified. |
| `Created By` | Created by | Auto-populated by Notion | Notion user who created the record. |

---

### Notion Automation Setup (Trigger Mode)

When using Notion as the workflow trigger (instead of Google Sheets):

1. In n8n, use the **Notion Trigger** node.
2. Set the database to `Content Review Queue`.
3. Trigger on: **"New page in database"**.
4. Filter: `Status` is empty OR `Status = PENDING`.
5. Map Notion property names to the `content-item.schema.json` field names using a normalization Code node.

**Property name → Schema field mapping:**

| Notion Property | Schema Field |
|----------------|-------------|
| `Content ID` | `content_id` |
| `Title` | `title` |
| `Content Type` | `content_type` |
| `Channel` | `channel` |
| `Author` | `author` |
| `Owner` | `owner` |
| `Business Unit` | `business_unit` |
| `Audience` | `audience` |
| `Region` | `region` |
| `Draft Text` | `draft_text` |
| `Source Links` | `source_links` |
| `Claims Present` | `claims_present` |
| `Customer Name Mentioned` | `customer_name_mentioned` |
| `Personal Data Present` | `personal_data_present` |
| `Legal Review Required` | `legal_review_required` |
| `Due Date` | `due_date` |
| `Priority` | `priority` |
| `Status` | `status` |
| `Submitted At` | `submitted_at` |
| `Workflow Notes` | `workflow_notes` |

---

## Database 2: Content Incident Log

**Notion Database Name:** `Content Incident Log`  
**Purpose:** Audit trail for all risk events, decisions, escalations, and system errors processed by the automation.

### Properties

| Property Name | Notion Type | Options / Format | Purpose |
|--------------|-------------|-----------------|---------|
| `Incident ID` | Title | Text — Format: `INC-YYYYMMDD-NNN` | Unique identifier for this incident log entry. |
| `Content ID` | Rich Text | Text — Format: `CNT-YYYYMMDD-NNN` | Reference to the content item this incident relates to. |
| `Incident Type` | Select | `RISK_REVIEW`, `ESCALATION`, `SLA_BREACH`, `SYSTEM_ERROR`, `VALIDATION_FAILURE`, `AI_ERROR`, `DUPLICATE_SUBMISSION`, `MANUAL_OVERRIDE` | Categorizes the type of incident logged. |
| `Risk Level` | Select | `LOW`, `MEDIUM`, `HIGH`, `ESCALATE` | Risk classification at the time of incident. |
| `Final Risk Score` | Number | 0–100 | Final consolidated risk score at incident time. |
| `Rule Based Score` | Number | 0–100 | Score from the rules engine. |
| `AI Score` | Number | 0–100 (or empty if AI failed) | Score from the AI analysis. |
| `Summary` | Rich Text | Free text | Plain-language description of the incident. |
| `Flagged Patterns` | Rich Text | Pipe-separated flag codes | E.g., `BANNED_GUARANTEE|CUSTOMER_REFERENCE` |
| `Flagged By` | Select | `rules-engine`, `ai-analysis`, `sla-timer`, `system-error`, `manual-escalation` | Origin of the incident trigger. |
| `Review Owner` | Email | Email format | Primary reviewer assigned to this item. |
| `Reviewer Decision` | Select | `APPROVE`, `REJECT`, `REVISE`, `ESCALATE`, (empty if pending) | Decision made by the human reviewer. |
| `Action Taken` | Rich Text | Free text | Description of what action was taken post-decision. |
| `Escalation Status` | Select | `NOT_ESCALATED`, `ESCALATED`, `ESCALATION_CLEARED` | Whether the item was escalated and the current escalation state. |
| `SLA Met` | Checkbox | Boolean | Whether the reviewer responded within the defined SLA window. |
| `SLA Hours` | Number | Hours | SLA window in hours as defined in the routing matrix. |
| `Author Email` | Email | Email format | Email of the content author. |
| `Business Unit` | Select | Same options as Content Review Queue | Business unit of the submitter. |
| `Content Type` | Select | Same options as Content Review Queue | Type of content at time of incident. |
| `Channel` | Select | Same options as Content Review Queue | Distribution channel. |
| `Workflow Version` | Rich Text | Semver string | Version of the automation that generated this log. |
| `AI Error` | Checkbox | Boolean | True if the AI analysis call failed during this run. |
| `Hard Escalation Triggered` | Checkbox | Boolean | True if a hard escalation rule was triggered. |
| `Created At` | Date | Date + time | Timestamp when this incident log was created. |
| `Closed At` | Date | Date + time (or empty if open) | Timestamp when the incident was resolved. |
| `Notes` | Rich Text | Free text | Additional operational notes from reviewers or automation ops. |
| `Related Incident` | Relation | Links to another `Content Incident Log` entry | For linking SLA breach incidents to the original risk review incident. |

---

## Database 3: Reviewer Decision Inbox (Optional)

**Notion Database Name:** `Reviewer Decision Inbox`  
**Purpose:** Optional simplified view for reviewers who prefer to make decisions in Notion rather than via webhook URL. The automation polls this database for new decisions.

### Properties

| Property Name | Notion Type | Options / Format | Purpose |
|--------------|-------------|-----------------|---------|
| `Decision ID` | Title | Auto-generated or `DEC-YYYYMMDD-NNN` | Unique identifier for this decision entry. |
| `Content ID` | Rich Text | Text | Reference to the content item being decided on. |
| `Decision` | Select | `APPROVE`, `REJECT`, `REVISE`, `ESCALATE` | Reviewer's decision. |
| `Reviewer Email` | Email | Email format | Email of the reviewer making the decision. |
| `Reviewer Notes` | Rich Text | Free text | Optional notes explaining the decision. |
| `Submitted At` | Date | Date + time | When the reviewer submitted this decision. |
| `Processed` | Checkbox | Boolean | True once the automation has picked up and processed this decision. |

---

## Notion API Integration Notes

### Authentication
- Use a **Notion Integration Token** (internal integration).
- Grant the integration access to all three databases above.
- Store the token in n8n as the `Notion API` credential.

### Rate Limits
- Notion API rate limit: 3 requests/second per integration.
- For high-volume deployments, batch updates and add a throttle node before any Notion write operations.

### Property Name Sensitivity
- Notion property names are **case-sensitive** and must match exactly in n8n node configurations.
- Use the exact property names as listed in this document — do not abbreviate or reformat.

### Filtering for New Items
When using the Notion Trigger node, use the Notion filter:
```json
{
  "property": "Status",
  "select": {
    "equals": "PENDING"
  }
}
```
Or filter for empty status:
```json
{
  "property": "Status",
  "select": {
    "is_empty": true
  }
}
```

### Writing Back Results
Use the **Notion (Update Page)** node to write risk results back to the `Content Review Queue` database after processing. Key fields to update:
- `Status` → pipeline status
- `Risk Level` → from consolidation
- `Final Risk Score` → numeric
- `Rule Based Score` → numeric
- `AI Score` → numeric
- `Flagged Patterns` → pipe-separated string of flag codes
- `Workflow Notes` → append processing summary
