# NOC Validation Assistant - Hackathon Project Guide

## Table of Contents

1. [Project Overview](#project-overview)
2. [Use Case & Requirements](#use-case--requirements)
3. [Architecture Design](#architecture-design)
4. [Phase 1: Schema Design](#phase-1-schema-design)
5. [Phase 2: Validation Rules](#phase-2-validation-rules)
6. [Phase 3: SBPA Workflow](#phase-3-sbpa-workflow)
7. [Phase 4: Testing & Refinement](#phase-4-testing--refinement)
8. [Phase 5: UI & Monitoring](#phase-5-ui--monitoring)
9. [Stretch Goals](#stretch-goals)
10. [Demo & Presentation Tips](#demo--presentation-tips)

---

## Project Overview

### What You'll Build

A complete **NOC (No Objection Certificate) Validation Assistant** that:
- Automatically extracts data from NOC request documents
- Validates extracted data against business rules
- Routes requests through an approval workflow
- Provides a simple UI for submission and tracking
- Monitors processing metrics

### Why This Project?

NOC processing is a real-world scenario in:
- **Real Estate**: Property modifications, rentals
- **Construction**: Building permits, alterations
- **Government**: Various authorization certificates
- **Corporate**: Employee relocation, asset transfers

It combines all Document AI and SBPA capabilities:
- Complex document extraction
- Multi-field validation
- Human-in-the-loop workflows
- Business rule automation

### Time Investment

| Phase | Estimated Time |
|-------|---------------|
| Phase 1: Schema Design | 3-4 hours |
| Phase 2: Validation Rules | 2-3 hours |
| Phase 3: SBPA Workflow | 4-6 hours |
| Phase 4: Testing | 3-4 hours |
| Phase 5: UI & Monitoring | 4-6 hours |
| **Total** | **16-23 hours** |

**Recommended schedule**: 2-3 days of focused work

---

## Use Case & Requirements

### Business Scenario

**PropertyCo Inc.** manages thousands of residential properties. Tenants frequently request permission for modifications (paint, fixtures, minor renovations). These requests arrive as:
- Email attachments (PDFs)
- Web form submissions
- Uploaded documents

Currently, this is a manual process:
1. Admin receives NOC request
2. Manual data entry into system
3. Checks against property records
4. Validates tenant eligibility
5. Routes to property manager for approval
6. Issues NOC or rejection letter

**Problems**:
- 2-3 days turnaround time
- Manual entry errors (wrong property ID, typos)
- Missed validations (expired lease, unauthorized tenant)
- Inconsistent decision-making
- No tracking or metrics

**Your Solution**: Automate this process with Document AI + SBPA!

### Requirements

#### Functional Requirements

**FR1: Data Extraction**
- Extract all relevant data from NOC request PDFs
- Support various document formats/templates
- Achieve >85% accuracy on key fields

**FR2: Data Validation**
- Validate applicant is authorized tenant
- Verify lease is active and valid
- Check modification type is allowed
- Validate property is eligible for requested modification
- Flag high-risk requests

**FR3: Approval Routing**
- Auto-approve low-risk, valid requests
- Route medium-risk requests to property manager
- Route high-risk requests to senior management
- Send rejections with clear reasons

**FR4: User Interface**
- Simple form for NOC request submission
- Status tracking dashboard
- Approval interface for managers

**FR5: Notifications**
- Email confirmation on submission
- Email to applicant on approval/rejection
- Email to manager for pending approvals

#### Non-Functional Requirements

**NFR1: Performance**
- Process document in <60 seconds
- End-to-end decision in <5 minutes (for auto-approved)

**NFR2: Accuracy**
- 90%+ field extraction accuracy
- 95%+ validation accuracy

**NFR3: Auditability**
- Log all extractions and decisions
- Track who approved/rejected
- Maintain document versions

### Sample NOC Request Document

Here's what a typical NOC request contains:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
           NO OBJECTION CERTIFICATE REQUEST
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Request ID: NOC-2025-00123
Date: January 15, 2025

APPLICANT INFORMATION
Name: John Smith
Tenant ID: TEN-45678
Email: john.smith@email.com
Phone: (555) 123-4567

PROPERTY INFORMATION
Property Address: 123 Main Street, Apt 4B, Springfield
Property ID: PROP-78901
Lease Start Date: January 1, 2024
Lease End Date: December 31, 2025

REQUEST DETAILS
Modification Type: Interior Painting
Description: Paint living room and bedroom walls.
             Colors: Light blue (living room), beige (bedroom)
Estimated Cost: $500
Contractor: Self (DIY)
Proposed Start Date: February 1, 2025
Proposed Completion Date: February 5, 2025

SUPPORTING DOCUMENTS
☑ Lease Agreement Copy
☑ Color Samples Attached
☐ Contractor License (N/A)
☐ Insurance Certificate (N/A)

DECLARATION
I certify that the information provided is accurate and
complete. I understand that I must restore the property
to its original condition at the end of my lease if
requested.

Signature: _________________    Date: __________

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
FOR OFFICE USE ONLY
Received: ____________  Assigned To: ____________
Status: ___________     Decision Date: __________
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Architecture Design

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     User/Tenant                              │
└────────────┬───────────────────────────────────┬────────────┘
             │ Submits NOC Request (PDF)         │ Receives
             ▼                                    │ Notification
┌─────────────────────────────────────────────────┼────────────┐
│         SAP Build Process Automation            │            │
│                                                  │            │
│  ┌─────────────────────────────────┐            │            │
│  │  1. Form Trigger                │            │            │
│  │     - Upload PDF                │            │            │
│  │     - Capture metadata          │            │            │
│  └──────────┬──────────────────────┘            │            │
│             ▼                                    │            │
│  ┌─────────────────────────────────┐            │            │
│  │  2. Call Document AI            │            │            │
│  │     - Extract NOC fields        │            │            │
│  │     - Get confidence scores     │            │            │
│  └──────────┬──────────────────────┘            │            │
│             ▼                                    │            │
│  ┌─────────────────────────────────┐            │            │
│  │  3. Data Enrichment             │            │            │
│  │     - Lookup tenant in DB       │            │            │
│  │     - Get property details      │            │            │
│  │     - Retrieve lease info       │            │            │
│  └──────────┬──────────────────────┘            │            │
│             ▼                                    │            │
│  ┌─────────────────────────────────┐            │            │
│  │  4. Validation (Decision Table) │            │            │
│  │     - Check tenant authorized   │            │            │
│  │     - Validate lease active     │            │            │
│  │     - Verify modification type  │            │            │
│  │     - Calculate risk level      │            │            │
│  └──────────┬──────────────────────┘            │            │
│             ▼                                    │            │
│  ┌─────────────────────────────────┐            │            │
│  │  5. Routing Decision            │            │            │
│  └────┬─────────┬──────────┬───────┘            │            │
│       │         │          │                    │            │
│       ▼         ▼          ▼                    │            │
│   Auto-    Manager    Rejection                │            │
│   Approve  Approval   (Immediate)               │            │
│       │         │          │                    │            │
│       │    ┌────▼─────┐   │                    │            │
│       │    │ Human    │   │                    │            │
│       │    │ Task     │   │                    │            │
│       │    │ (Approve │   │                    │            │
│       │    │  Review) │   │                    │            │
│       │    └────┬─────┘   │                    │            │
│       │         │          │                    │            │
│       └────┬────┴──────┬───┘                    │            │
│            ▼           ▼                        │            │
│       Approved      Rejected                    │            │
│            │           │                        │            │
│  ┌─────────▼───────────▼────────┐               │            │
│  │  6. Issue NOC / Send          │               │            │
│  │     Rejection Letter           │               │            │
│  │     - Generate document       │               │            │
│  │     - Send email              │◀──────────────┘            │
│  │     - Update database         │                            │
│  └────────────────────────────────┘                            │
│                                                                │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
          ┌────────────────────────────────┐
          │  Backend Systems               │
          │  - Tenant Database             │
          │  - Property Management System  │
          │  - Document Repository         │
          └────────────────────────────────┘
```

### Component Breakdown

**Document AI Components**:
1. **NOC Extraction Schema**: Custom schema for NOC request documents
2. **Confidence Validation**: Ensure extraction quality

**SBPA Components**:
1. **Submission Form**: User-facing form for document upload
2. **Document AI Integration**: Action to call extraction API
3. **Decision Table**: Business rules for validation
4. **Script Tasks**: Data enrichment and transformations
5. **Approval Forms**: Human task UI for managers
6. **Email Actions**: Notifications
7. **Process Visibility**: Dashboard for tracking

**External Systems** (can be mocked for hackathon):
1. **Tenant Database**: Lookup tenant information
2. **Property System**: Property details and lease data
3. **Document Storage**: Store NOC requests and approvals

---

## Phase 1: Schema Design

### Step 1: Analyze NOC Request Documents

Before designing the schema, understand what data appears in NOC requests:

**Applicant Section**:
- Full Name
- Tenant ID
- Email
- Phone Number
- Signature (image, we'll note if signed)

**Property Section**:
- Property Address
- Property ID
- Unit/Apartment Number
- Lease Start Date
- Lease End Date

**Request Section**:
- Modification Type (dropdown: Painting, Fixture Replacement, Minor Renovation, etc.)
- Description (free text)
- Estimated Cost
- Contractor Name
- Contractor Type (Licensed, Self, Property-Provided)
- Proposed Start Date
- Proposed Completion Date

**Supporting Documents Checklist**:
- Lease Agreement Copy (Yes/No)
- Contractor License (Yes/No)
- Insurance Certificate (Yes/No)
- Color Samples / Plans (Yes/No)

**Declaration Section**:
- Is Document Signed (Yes/No)
- Signature Date

### Step 2: Design Schema Structure

**Schema Name**: `NOC_REQUEST_EXTRACTION`
**Document Type**: Custom
**Version**: 1

**Entity Hierarchy**:

```
Schema: NOC_REQUEST_EXTRACTION
│
├── Group: request_metadata
│   ├── Field: request_id (String)
│   ├── Field: request_date (Date)
│   └── Field: received_date (Date)
│
├── Group: applicant_info
│   ├── Field: applicant_name (String)
│   ├── Field: tenant_id (String)
│   ├── Field: email (String)
│   └── Field: phone (String)
│
├── Group: property_info
│   ├── Field: property_address (String)
│   ├── Field: property_id (String)
│   ├── Field: unit_number (String)
│   ├── Field: lease_start_date (Date)
│   └── Field: lease_end_date (Date)
│
├── Group: modification_details
│   ├── Field: modification_type (String)
│   ├── Field: description (String)
│   ├── Field: estimated_cost (Currency)
│   ├── Field: contractor_name (String)
│   ├── Field: contractor_type (String)
│   ├── Field: start_date (Date)
│   └── Field: completion_date (Date)
│
├── Group: supporting_documents
│   ├── Field: has_lease_copy (Boolean)
│   ├── Field: has_contractor_license (Boolean)
│   ├── Field: has_insurance (Boolean)
│   └── Field: has_samples_plans (Boolean)
│
└── Group: declaration
    ├── Field: is_signed (Boolean)
    └── Field: signature_date (Date)
```

### Step 3: Configure Processing Instructions

**For Each Field** (examples):

#### request_metadata

**request_id**:
```
Extract the request ID or reference number from the document.
This is typically at the top of the document, labeled as "Request ID",
"Reference Number", "NOC Request No", or similar.
Format is usually "NOC-YYYY-NNNNN" (e.g., NOC-2025-00123).
```

**request_date**:
```
Extract the date when the NOC request was created or submitted by the applicant.
This is usually near the top of the document, labeled as "Date", "Request Date",
or "Submission Date". Return in YYYY-MM-DD format.
```

#### applicant_info

**applicant_name**:
```
Extract the full name of the person requesting the NOC.
This is typically in the "Applicant Information" section, labeled as "Name",
"Tenant Name", or "Applicant Name".
```

**tenant_id**:
```
Extract the tenant ID or account number.
This is usually an alphanumeric code in formats like "TEN-NNNNN", "T-NNNN",
or just a number. It appears in the applicant section near the tenant's name.
```

**email**:
```
Extract the applicant's email address.
Typically found in the contact information section.
```

**phone**:
```
Extract the applicant's phone number.
May appear in various formats: (555) 123-4567, 555-123-4567, +1-555-123-4567.
Return as found in the document.
```

#### property_info

**property_address**:
```
Extract the complete property address including street, unit/apartment number,
city, and state/zip if present. This is in the "Property Information" section.
```

**property_id**:
```
Extract the property ID or code used by the property management system.
Usually in format "PROP-NNNNN", "P-NNNN", or similar alphanumeric code.
Found near the property address in the property information section.
```

**lease_start_date** & **lease_end_date**:
```
Extract the lease start date / lease end date.
These dates define the current lease period. Return in YYYY-MM-DD format.
```

#### modification_details

**modification_type**:
```
Extract the type of modification being requested.
Common types include: Interior Painting, Exterior Painting, Fixture Replacement,
Appliance Installation, Minor Renovation, Structural Changes, etc.
Return the exact text as mentioned in the document.
```

**description**:
```
Extract the detailed description of the proposed modification.
This is usually a paragraph or bullet list explaining what work will be done,
materials used, colors (for painting), etc.
```

**estimated_cost**:
```
Extract the estimated or budgeted cost for the modification.
May be labeled as "Estimated Cost", "Budget", "Total Cost", etc.
Include currency symbol if present.
```

**contractor_type**:
```
Determine the type of contractor performing the work.
Return "Licensed Contractor" if a professional contractor is mentioned.
Return "Self (DIY)" if the tenant is doing the work themselves.
Return "Property-Provided" if the property management is providing the contractor.
Return "Unknown" if not specified.
```

**start_date** & **completion_date**:
```
Extract the proposed start date / proposed completion date for the modification work.
Return in YYYY-MM-DD format.
```

#### supporting_documents

**has_lease_copy**, **has_contractor_license**, etc.:
```
Determine if a [specific document] is included or attached.
Look for checkboxes or statements in the "Supporting Documents" section.
Return "Yes" if the checkbox is marked (☑) or if the document is mentioned as attached.
Return "No" if the checkbox is empty (☐) or if listed as N/A or not mentioned.
```

#### declaration

**is_signed**:
```
Determine if the document is signed by the applicant.
Return "Yes" if there is a signature (handwritten or electronic) in the signature area.
Return "No" if the signature line is blank or missing.
```

**signature_date**:
```
Extract the date next to the signature, if present.
This may be different from the request date. Return in YYYY-MM-DD format.
If no signature date is present, return null.
```

### Step 4: Configure Display Entities

**Worklist Columns**:
- Request ID
- Applicant Name
- Property Address
- Modification Type
- Request Date
- Status (from Document AI workflow status)

**Object Page Header**:
- Request ID
- Applicant Name
- Property ID
- Modification Type
- Estimated Cost

### Step 5: Create and Test Schema

**Create Schema**:
1. In Document AI UI, click "Create Schema"
2. Name: `NOC_REQUEST_EXTRACTION`
3. Document Type: Custom
4. Add all entities as defined above
5. Configure processing instructions for each field
6. Configure display entities
7. Save

**Test with Sample Document**:
1. Create a sample NOC request PDF (or use template)
2. Upload to the schema
3. Review extraction results
4. Note fields with low confidence or incorrect values
5. Refine processing instructions

**Iterate**:
- Test with 5-10 variations of NOC requests
- Pay attention to:
  - Different date formats
  - Various address formats
  - Optional fields (contractor license, etc.)
  - Checkboxes (use visual cues)

---

## Phase 2: Validation Rules

### Step 1: Define Validation Criteria

Based on business requirements, NOC requests must pass these validations:

**V1: Tenant Authorization**
- Applicant must be an active tenant
- Tenant ID must exist in system
- Tenant must be assigned to the property mentioned

**V2: Lease Validity**
- Lease must be currently active (today is between start and end date)
- Lease end date must be at least 30 days in the future
- Property ID in request must match tenant's property

**V3: Modification Approval**
- Some modifications are pre-approved (e.g., interior painting in neutral colors)
- Some require manager approval (e.g., fixture replacement, <$2000)
- Some require senior approval (e.g., structural changes, >$2000)
- Some are prohibited (e.g., unapproved structural work)

**V4: Documentation Requirements**
- For licensed contractors: Must have contractor license and insurance
- For costs >$1000: Must have detailed description
- All requests: Must have signed declaration

**V5: Risk Assessment**
- Calculate risk level based on:
  - Modification type
  - Cost
  - Contractor type
  - Lease remaining duration

### Step 2: Design Decision Table

Create SBPA Decision Table: `NOC_Validation_Rules`

**Inputs**:
- `tenant_exists` (Boolean) - from DB lookup
- `lease_active` (Boolean) - calculated from dates
- `lease_remaining_days` (Number) - calculated
- `property_match` (Boolean) - from DB lookup
- `modification_type` (String)
- `estimated_cost` (Number)
- `contractor_type` (String)
- `has_required_docs` (Boolean) - calculated based on type
- `is_signed` (Boolean)

**Outputs**:
- `validation_result` (String): PASS, FAIL
- `approval_required` (String): NONE, MANAGER, SENIOR
- `rejection_reason` (String): null or reason text
- `risk_level` (String): LOW, MEDIUM, HIGH

**Decision Table Rules** (simplified - you'll expand this):

| # | Tenant Exists | Lease Active | Property Match | Is Signed | Modification Type | Cost | Has Docs | → Result | → Approval | → Risk | → Reason |
|---|--------------|-------------|----------------|-----------|------------------|------|----------|----------|-----------|--------|----------|
| 1 | No | - | - | - | - | - | - | FAIL | - | - | "Tenant ID not found in system" |
| 2 | Yes | No | - | - | - | - | - | FAIL | - | - | "Lease is not currently active" |
| 3 | Yes | Yes | No | - | - | - | - | FAIL | - | - | "Property ID mismatch" |
| 4 | Yes | Yes | Yes | No | - | - | - | FAIL | - | - | "Document not signed" |
| 5 | Yes | Yes | Yes | Yes | "Interior Painting" | ≤1000 | - | PASS | NONE | LOW | - |
| 6 | Yes | Yes | Yes | Yes | "Interior Painting" | >1000 | Yes | PASS | MANAGER | MEDIUM | - |
| 7 | Yes | Yes | Yes | Yes | "Fixture Replacement" | ≤2000 | Yes | PASS | MANAGER | MEDIUM | - |
| 8 | Yes | Yes | Yes | Yes | "Fixture Replacement" | >2000 | Yes | PASS | SENIOR | HIGH | - |
| 9 | Yes | Yes | Yes | Yes | "Minor Renovation" | ≤5000 | Yes | PASS | SENIOR | HIGH | - |
| 10 | Yes | Yes | Yes | Yes | "Minor Renovation" | >5000 | - | FAIL | - | - | "Cost exceeds limit for minor renovation" |
| 11 | Yes | Yes | Yes | Yes | "Structural Changes" | - | - | FAIL | - | - | "Structural changes require separate permit application" |
| 12 | Yes | Yes | Yes | Yes | * | * | No | FAIL | - | - | "Missing required documentation" |

**Note**: `-` means "any value", `*` means "any value not covered by above rules"

### Step 3: Implement Data Enrichment

Before the decision table, you need to enrich extracted data with system data.

**Script Task: Lookup Tenant**

```javascript
// Input: tenant_id (from Document AI extraction)
// Output: tenant_exists, tenant_property_id, tenant_lease_start, tenant_lease_end

// Mock implementation (replace with real API call in production)
const tenantDatabase = {
  "TEN-45678": {
    exists: true,
    property_id: "PROP-78901",
    lease_start: "2024-01-01",
    lease_end: "2025-12-31"
  },
  "TEN-11111": {
    exists: true,
    property_id: "PROP-12345",
    lease_start: "2023-06-01",
    lease_end: "2025-05-31"
  }
};

let tenantData = tenantDatabase[tenant_id];

if (tenantData) {
  tenant_exists = true;
  tenant_property_id = tenantData.property_id;
  tenant_lease_start = tenantData.lease_start;
  tenant_lease_end = tenantData.lease_end;
} else {
  tenant_exists = false;
  tenant_property_id = null;
  tenant_lease_start = null;
  tenant_lease_end = null;
}
```

**Script Task: Calculate Lease Status**

```javascript
// Input: tenant_lease_start, tenant_lease_end
// Output: lease_active, lease_remaining_days

const today = new Date();
const leaseStart = new Date(tenant_lease_start);
const leaseEnd = new Date(tenant_lease_end);

if (today >= leaseStart && today <= leaseEnd) {
  lease_active = true;

  const diffTime = leaseEnd - today;
  lease_remaining_days = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
} else {
  lease_active = false;
  lease_remaining_days = 0;
}
```

**Script Task: Validate Property Match**

```javascript
// Input: property_id (from extraction), tenant_property_id (from DB)
// Output: property_match

property_match = (property_id === tenant_property_id);
```

**Script Task: Check Required Documents**

```javascript
// Input: contractor_type, estimated_cost, has_contractor_license, has_insurance
// Output: has_required_docs

let required = true;

// If using licensed contractor, need license and insurance
if (contractor_type === "Licensed Contractor") {
  if (!has_contractor_license || !has_insurance) {
    required = false;
  }
}

// If cost > $1000, need detailed description (assume we validate separately)
// Additional checks can be added here

has_required_docs = required;
```

---

## Phase 3: SBPA Workflow

### Step 1: Create the Process

**Process Name**: `NOC_Request_Processing`
**Description**: End-to-end NOC request processing with Document AI extraction and approval routing

### Step 2: Design the Workflow

**Workflow Steps**:

```
1. Form Trigger: NOC Request Submission
   ↓
2. Send Confirmation Email
   ↓
3. Call Document AI (NOC_REQUEST_EXTRACTION schema)
   ↓
4. Script Task: Lookup Tenant Data
   ↓
5. Script Task: Calculate Lease Status
   ↓
6. Script Task: Validate Property Match
   ↓
7. Script Task: Check Required Documents
   ↓
8. Decision Table: NOC_Validation_Rules
   ↓
9. Condition: Check validation_result
   ├─ FAIL → Send Rejection Email → End
   └─ PASS → Continue
      ↓
   10. Condition: Check approval_required
       ├─ NONE → Auto-Approve → Send Approval Email → End
       ├─ MANAGER → Manager Approval Task
       │     ├─ Approved → Send Approval Email → End
       │     └─ Rejected → Send Rejection Email → End
       └─ SENIOR → Senior Approval Task
             ├─ Approved → Send Approval Email → End
             └─ Rejected → Send Rejection Email → End
```

### Step 3: Configure Form Trigger

**Form Fields**:
- **Applicant Email** (Input - String): To send confirmation
- **NOC Request Document** (Input - File): PDF upload
- **Additional Comments** (Input - Text): Optional notes

**Form Design**:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   Submit NOC Request
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Your Email:
[____________________________________]

Upload NOC Request Form (PDF):
[Choose File] [                     ]

Additional Comments (optional):
[____________________________________]
[____________________________________]
[____________________________________]

          [Submit Request]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Step 4: Configure Document AI Action

**Action**: Call Document AI API

**Configuration**:
- **Document**: `NOC_Request_Document` (from form trigger)
- **Schema Version ID**: (copy from Document AI schema URL)
- **Wait for Completion**: Yes (synchronous)
- **Output Variable**: `extraction_result`

**Extract fields to variables**:
```javascript
// Map extracted fields to process variables
request_id = extraction_result.request_id.value;
applicant_name = extraction_result.applicant_name.value;
tenant_id = extraction_result.tenant_id.value;
property_id = extraction_result.property_id.value;
property_address = extraction_result.property_address.value;
modification_type = extraction_result.modification_type.value;
estimated_cost = extraction_result.estimated_cost.value;
contractor_type = extraction_result.contractor_type.value;
is_signed = extraction_result.is_signed.value;
// ... map all other fields
```

### Step 5: Configure Approval Forms

**Manager Approval Form**:

**Form Fields**:
- **Request ID** (Display - read-only)
- **Applicant Name** (Display)
- **Property Address** (Display)
- **Modification Type** (Display)
- **Description** (Display - multiline)
- **Estimated Cost** (Display)
- **Risk Level** (Display - highlighted if HIGH)
- **Validation Notes** (Display - any warnings)
- **Manager Decision** (Input - Radio): Approve / Reject
- **Manager Comments** (Input - Text): Required if rejecting

**Senior Approval Form**: Similar, with additional fields:
- **Risk Assessment Summary** (Display)
- **Manager Recommendation** (Display - if escalated from manager)

### Step 6: Configure Email Notifications

**Confirmation Email** (sent immediately):
```
Subject: NOC Request Received - {{request_id}}

Dear {{applicant_name}},

We have received your No Objection Certificate request for:
Property: {{property_address}}
Modification: {{modification_type}}

Your request is being processed. You will receive an update within 2 business days.

Request ID: {{request_id}}
Submission Date: {{current_date}}

Thank you,
Property Management Team
```

**Approval Email**:
```
Subject: NOC Request Approved - {{request_id}}

Dear {{applicant_name}},

Your No Objection Certificate request has been APPROVED.

Request Details:
- Property: {{property_address}}
- Modification: {{modification_type}}
- Estimated Cost: {{estimated_cost}}

Approved By: {{approver_name}}
Approval Date: {{approval_date}}

You may proceed with the modification as described in your request.

Please ensure:
1. Work is completed by {{completion_date}}
2. All safety regulations are followed
3. Property is returned to good condition

Attached: Official NOC Letter

Thank you,
Property Management Team
```

**Rejection Email**:
```
Subject: NOC Request Rejected - {{request_id}}

Dear {{applicant_name}},

Unfortunately, your No Objection Certificate request has been rejected.

Request Details:
- Property: {{property_address}}
- Modification: {{modification_type}}

Reason for Rejection:
{{rejection_reason}}

{{#if manager_comments}}
Additional Comments:
{{manager_comments}}
{{/if}}

If you believe this decision was made in error or would like to discuss
alternatives, please contact us at property@propertyco.com.

Thank you,
Property Management Team
```

---

## Phase 4: Testing & Refinement

### Step 1: Create Test Cases

Create a suite of test NOC request PDFs:

**Test Case 1: Happy Path - Auto-Approve**
- Valid tenant
- Active lease
- Interior painting
- Cost: $500
- All validations pass
- Expected: Auto-approved

**Test Case 2: Manager Approval Required**
- Valid tenant
- Active lease
- Fixture replacement
- Cost: $1,500
- All validations pass
- Expected: Route to manager approval

**Test Case 3: Senior Approval Required**
- Valid tenant
- Active lease
- Minor renovation
- Cost: $4,000
- All validations pass
- Expected: Route to senior approval

**Test Case 4: Rejection - Invalid Tenant**
- Tenant ID not in system
- Expected: Immediate rejection with reason

**Test Case 5: Rejection - Expired Lease**
- Valid tenant
- Lease ended 2 months ago
- Expected: Immediate rejection

**Test Case 6: Rejection - Missing Documents**
- Licensed contractor
- No contractor license attached
- Expected: Rejection for missing docs

**Test Case 7: Edge Case - Boundary Cost**
- Cost exactly $2,000
- Test decision table logic

**Test Case 8: Poor Quality Scan**
- Low-resolution PDF
- Test extraction confidence
- Test handling of low-confidence fields

### Step 2: Execute Test Cases

For each test case:

1. **Submit** the request through the form
2. **Verify** confirmation email sent
3. **Check** Document AI extraction results
   - Are all fields extracted correctly?
   - Are confidence scores reasonable?
4. **Validate** enrichment and validation logic
   - Did tenant lookup work?
   - Did decision table produce correct result?
5. **Confirm** routing
   - Did it go to the right path (auto/manager/senior/reject)?
6. **Test** approval/rejection
   - Complete human tasks
   - Verify final emails sent

### Step 3: Measure & Refine

**Track Metrics**:
- Extraction accuracy per field
- End-to-end processing time
- Auto-approval rate
- Decision table hit rate

**Refinement Areas**:

**If extraction accuracy is low (<85%)**:
- Review processing instructions
- Add more contextual hints
- Test with Instant Learning (correct and confirm)
- Consider field data type changes

**If wrong approval routing**:
- Review decision table logic
- Check input variable mapping
- Test boundary conditions
- Add logging to script tasks

**If processing is slow**:
- Check if Document AI call is synchronous (should be)
- Optimize script tasks
- Remove unnecessary steps

### Step 4: User Acceptance Testing

**Recruit test users**:
- 1-2 "tenants" (submit requests)
- 1 "manager" (approve/reject)
- 1 "admin" (monitor dashboard)

**Test Scenarios**:
1. Submit various NOC requests
2. Experience approval flow from manager perspective
3. Review metrics and tracking
4. Gather feedback on:
   - Form usability
   - Email clarity
   - Approval form information
   - Overall experience

**Iterate based on feedback**

---

## Phase 5: UI & Monitoring

### Step 1: Create Status Dashboard

Build a simple dashboard using SBPA Process Visibility or a custom UI.

**Dashboard Widgets**:

**1. Request Summary (Cards)**:
```
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│  Total      │ │  Pending    │ │  Completed  │
│  Requests   │ │  Approval   │ │  Today      │
│     156     │ │      12     │ │     23      │
└─────────────┘ └─────────────┘ └─────────────┘
```

**2. Processing Metrics**:
```
┌────────────────────────────────────────────┐
│  Straight-Through Processing Rate          │
│  ████████████████████░░░░░  72%            │
│                                            │
│  Average Processing Time:  2.3 minutes     │
│  Auto-Approval Rate:       68%             │
└────────────────────────────────────────────┘
```

**3. Recent Requests (Table)**:
```
┌──────────────────────────────────────────────────────────┐
│ Request ID    │ Applicant  │ Property │ Type    │ Status │
├──────────────────────────────────────────────────────────┤
│ NOC-2025-0123 │ John Smith │ PROP-789 │ Painting│ Approved │
│ NOC-2025-0124 │ Jane Doe   │ PROP-456 │ Fixture │ Pending  │
│ NOC-2025-0125 │ Bob Wilson │ PROP-123 │ Reno    │ Approved │
└──────────────────────────────────────────────────────────┘
```

**4. Rejection Reasons (Chart)**:
```
┌────────────────────────────────────────────┐
│  Top Rejection Reasons                     │
│  ███████████ Expired Lease (35%)           │
│  ████████ Missing Documents (25%)          │
│  █████ Unauthorized Tenant (15%)           │
│  ████ Property Mismatch (12%)              │
│  ███ Other (13%)                           │
└────────────────────────────────────────────┘
```

### Step 2: Add Tracking & Analytics

**Event Logging**:
- Request submitted (timestamp, request_id)
- Extraction completed (timestamp, confidence scores)
- Validation completed (timestamp, result)
- Approval decision (timestamp, approver, decision)
- Final outcome (timestamp, approved/rejected)

**Key Metrics to Track**:
1. **Volume**: Requests per day/week
2. **Performance**: Average processing time
3. **Quality**: Extraction accuracy, validation pass rate
4. **Efficiency**: Auto-approval rate, STP rate
5. **Outcomes**: Approval vs rejection ratio
6. **Bottlenecks**: Pending approval backlog

**Create Reports**:
- Daily summary email to admins
- Weekly performance report
- Monthly trend analysis

### Step 3: Build Simple Tracking Page

**Tenant-facing tracking page**:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
     Track Your NOC Request
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Request ID: [NOC-2025-0123____]  [Track]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Request Status: In Progress

┌──────────────────────────────────────────┐
│ ✅ Submitted          01/15/2025 10:30 AM│
│                                          │
│ ✅ Document Processed 01/15/2025 10:31 AM│
│                                          │
│ ✅ Validation Passed  01/15/2025 10:31 AM│
│                                          │
│ ⏳ Pending Manager Approval              │
│    (Estimated response: 2 business days) │
│                                          │
│ ⚪ Final Decision     Pending            │
└──────────────────────────────────────────┘

Request Details:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Property: 123 Main Street, Apt 4B
Modification Type: Interior Painting
Estimated Cost: $500
Submitted By: John Smith

Need help? Contact property@propertyco.com
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Implementation: Simple SBPA form or web page that queries process status by request_id

---

## Stretch Goals

### Stretch Goal 1: Multi-Language Support

**Challenge**: Support NOC requests in multiple languages (English, Spanish, French)

**Implementation**:
- Document AI natively supports multiple languages
- Translate email templates
- Update decision table to handle language-specific values
- Test with documents in different languages

### Stretch Goal 2: Intelligent Document Classification

**Challenge**: Handle multiple document types in one submission

**Implementation**:
- Create classification workflow (similar to Exercise 7)
- First extract: Classify document (NOC Request, Lease Agreement, Contractor License, etc.)
- Route to appropriate extraction schema
- Aggregate results

### Stretch Goal 3: OCR Quality Pre-Check

**Challenge**: Detect poor-quality scans before processing

**Implementation**:
- Add script task to analyze extraction confidence scores
- If average confidence < 50%, send request back to user
- Email: "Document quality is poor. Please resubmit a clearer scan."

### Stretch Goal 4: Predictive Approval

**Challenge**: Predict likelihood of approval before manager review

**Implementation**:
- Analyze historical approvals/rejections
- Build simple ML model (or rules-based scoring)
- Show "Approval Probability: 85%" to managers
- Help prioritize reviews

### Stretch Goal 5: Chatbot Interface

**Challenge**: Allow users to submit and track requests via chatbot

**Implementation**:
- Integrate SBPA with SAP Conversational AI or another bot platform
- Bot conversation:
  - "Hi! I'd like to submit a NOC request"
  - Bot: "Please upload your NOC request form"
  - User uploads document
  - Bot: "Got it! Your request ID is NOC-2025-0123. I'll email you when it's processed."
  - Later: User asks "What's the status of NOC-2025-0123?"
  - Bot: "Your request is pending manager approval. Expected response in 1 business day."

### Stretch Goal 6: Bulk Processing

**Challenge**: Process multiple NOC requests at once

**Implementation**:
- Accept ZIP file of PDFs
- Extract and process each individually
- Generate bulk status report
- Use case: Property manager processing backlog

### Stretch Goal 7: Integration with Property Management System

**Challenge**: Automatically update property records after approval

**Implementation**:
- After approval, call API to update property system
- Record modification in property history
- Update maintenance schedule
- Track modification cost against property value

### Stretch Goal 8: Dynamic Decision Tables

**Challenge**: Allow admins to update validation rules without code changes

**Implementation**:
- Build admin UI to modify decision table rules
- Store rules in database
- Decision table reads from database instead of hard-coded
- Version control for rule changes

---

## Demo & Presentation Tips

### Structure Your Demo

**1. Problem Statement (2 minutes)**
- Explain the manual NOC process pain points
- Show a sample NOC request document
- Quantify the problem (time, errors, costs)

**2. Solution Overview (2 minutes)**
- High-level architecture diagram
- Key technologies: Document AI, SBPA
- Benefits: Speed, accuracy, automation

**3. Live Demo (10-12 minutes)**

**Demo Flow**:
```
a) Tenant Perspective (3 min):
   - Show submission form
   - Upload NOC request PDF
   - Receive confirmation email
   - Check status on tracking page

b) Behind the Scenes (4 min):
   - Show Document AI extraction results
   - Explain confidence scores
   - Walkthrough validation logic in SBPA
   - Show decision table in action

c) Manager Perspective (3 min):
   - Show approval task in manager's inbox
   - Review request details
   - Approve request
   - Show approval email sent to tenant

d) Dashboard & Metrics (2 min):
   - Show processing dashboard
   - Highlight STP rate, avg processing time
   - Show analytics (rejection reasons, etc.)
```

**4. Technical Deep Dive (5 minutes)**
- Schema design decisions
- Processing instructions examples
- Decision table logic
- Integration architecture

**5. Results & Impact (3 minutes)**
- Before/After comparison
- Metrics: Processing time, accuracy, STP rate
- ROI calculation (time saved × cost per hour)

**6. Q&A (5 minutes)**

### Make It Engaging

**DO**:
- ✅ Use real-looking sample data (names, addresses)
- ✅ Show before/after comparison
- ✅ Highlight numbers (95% accuracy, 2 minute processing)
- ✅ Demonstrate error handling (rejection scenario)
- ✅ Show dashboard with real metrics
- ✅ Explain business value, not just technical details

**DON'T**:
- ❌ Get stuck in technical details too early
- ❌ Show every single field extraction
- ❌ Spend too much time on setup/configuration
- ❌ Assume audience knows SAP tools
- ❌ Skip the business value

### Prepare for Common Questions

**Q: How accurate is the extraction?**
A: In our testing, we achieved 92% field-level accuracy with >85% confidence scores on 90% of documents. We used Instant Learning to continuously improve.

**Q: How long does processing take?**
A: End-to-end processing for auto-approved requests is under 2 minutes. Manager approvals average 4-8 hours (human dependent).

**Q: What if the document quality is poor?**
A: Low-confidence extractions are automatically flagged for review. We're also implementing a quality pre-check to reject scans that are too blurry.

**Q: Can this scale to thousands of requests?**
A: Yes, Document AI and SBPA are cloud-native and auto-scale. We've tested with batches of 100 documents with no performance issues.

**Q: How do you handle edge cases?**
A: Our decision table has a default branch for unexpected scenarios. These are routed to manual review. We log all edge cases and update rules accordingly.

**Q: What's the ROI?**
A: Based on processing 500 requests/month:
- Manual process: 30 min per request = 250 hours/month
- Automated: 5 min per request (review time) = 42 hours/month
- **Savings: 208 hours/month = $8,320/month (at $40/hour)**
- Plus: Reduced errors, faster turnaround, better tenant satisfaction

---

## Conclusion

You're now equipped to build a complete NOC Validation Assistant! This project showcases:

✅ Real-world document AI application
✅ Complex schema design with 20+ fields
✅ Advanced validation logic with decision tables
✅ End-to-end workflow automation
✅ Human-in-the-loop approvals
✅ Monitoring and analytics

### Next Steps

1. **Start building**: Follow Phase 1-5 sequentially
2. **Test thoroughly**: Use the test cases provided
3. **Get creative**: Add your own features and improvements
4. **Prepare your demo**: Practice the presentation flow
5. **Win the hackathon!**

### Resources

- LEARNING_JOURNEY.md for Document AI concepts
- SBPA_INTEGRATION.md for integration patterns
- QUICK_REFERENCE.md for troubleshooting
- Exercise 5-7 for schema and workflow examples
- CLAUDE.md for getting help from me!

**Good luck with your hackathon! Build something amazing!**
