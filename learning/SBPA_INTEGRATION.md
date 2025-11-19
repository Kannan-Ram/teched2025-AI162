# SAP Build Process Automation Integration with Document AI

## Table of Contents

1. [Integration Overview](#integration-overview)
2. [Trigger Patterns](#trigger-patterns)
3. [Document AI Actions](#document-ai-actions)
4. [Decision Tables & Validation](#decision-tables--validation)
5. [Human Tasks](#human-tasks)
6. [Error Handling](#error-handling)
7. [Synchronous vs Asynchronous](#synchronous-vs-asynchronous)
8. [Complete Integration Patterns](#complete-integration-patterns)
9. [Best Practices](#best-practices)

---

## Integration Overview

### Why Integrate Document AI with SBPA?

**Document AI alone**:
- Extracts data from documents
- Provides confidence scores
- Stores results

**Document AI + SBPA**:
- Extracts data from documents
- Validates against business rules
- Routes for approval
- Integrates with backend systems
- Sends notifications
- Provides end-to-end automation

### Integration Architecture

```
┌──────────────────────────────────────────────────────────┐
│                 SAP Build Process Automation              │
│                                                            │
│   ┌──────────┐     ┌──────────────┐     ┌────────────┐  │
│   │ Trigger  │────▶│  Document AI │────▶│ Business   │  │
│   │          │     │  Action      │     │ Logic      │  │
│   └──────────┘     └──────────────┘     └──────┬─────┘  │
│                                                  │        │
│   ┌──────────┐     ┌──────────────┐            │        │
│   │  Human   │◀───│   Decision   │◀───────────┘        │
│   │  Task    │     │   Table      │                     │
│   └────┬─────┘     └──────────────┘                     │
│        │                                                  │
│        ▼                                                  │
│   ┌──────────┐     ┌──────────────┐                     │
│   │ Backend  │     │  Notification│                     │
│   │ System   │     │  (Email/SMS) │                     │
│   └──────────┘     └──────────────┘                     │
└──────────────────────────────────────────────────────────┘
```

---

## Trigger Patterns

### Pattern 1: Form Trigger

**Use Case**: User uploads document via web form

**Configuration**:
```yaml
Trigger Type: Form
Form Inputs:
  - document_file (File Upload)
  - user_email (String)
  - comments (Text, optional)
```

**Pros**:
- User-friendly
- Immediate feedback
- Can collect additional metadata

**Cons**:
- Requires user interaction
- Not suitable for batch processing

**Example**:
```
User fills form:
  [Upload Invoice: invoice.pdf]
  [Your Email: user@company.com]
  [Submit]
      ↓
SBPA Process starts
      ↓
Document AI extracts data
      ↓
User receives confirmation email
```

### Pattern 2: API Trigger

**Use Case**: External system submits documents programmatically

**Configuration**:
```yaml
Trigger Type: API
API Inputs:
  - document (Base64 encoded or URL)
  - metadata (JSON object)
```

**Pros**:
- Fully automated
- Supports batch processing
- Integrates with existing systems

**Cons**:
- Requires API development
- No built-in UI

**Example Flow**:
```javascript
// External system calls SBPA API
fetch('https://[sbpa-api]/processes/invoice-processing/start', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer <token>',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    document: base64EncodedPDF,
    supplierCode: 'SUP-123',
    purchaseOrder: 'PO-456'
  })
});
```

### Pattern 3: Email Trigger (via Integration)

**Use Case**: Documents arrive as email attachments

**Configuration**:
```yaml
Integration: Email connector
Monitors: specific inbox
Extracts: attachments (PDFs)
Triggers: SBPA process per email
```

**Flow**:
```
Email arrives → support@company.com
  Attachment: invoice.pdf
      ↓
Email Integration detects new email
      ↓
Extracts PDF attachment
      ↓
Triggers SBPA process with:
  - PDF file
  - Email subject
  - Sender address
```

### Pattern 4: Scheduled/Batch Trigger

**Use Case**: Process documents from a folder/storage on schedule

**Configuration**:
```yaml
Trigger Type: Scheduled
Schedule: Every hour / Daily at 2 AM
Source: Folder monitoring / Cloud storage
```

**Flow**:
```
Schedule triggers
      ↓
Script retrieves documents from folder
      ↓
For each document:
  - Start SBPA instance
  - Pass document for processing
```

---

## Document AI Actions

### Action 1: Call Document AI API

**Purpose**: Extract data from document using a schema

**Configuration**:
```yaml
Action: Call Document AI
Inputs:
  - document: ${form.document_file}
  - schemaVersionId: "schema-v1-abc123"
  - waitForCompletion: true
  - confidenceThreshold: 0.65
Outputs:
  - extractionResult: full extraction object
  - status: DONE / FAILED
  - confidence: average confidence score
```

**Implementation Steps**:

1. **Add Action to Process**:
   - In SBPA Process Builder, add "Action"
   - Select "Document AI" from action catalog
   - Configure as above

2. **Map Input Document**:
   ```javascript
   document = context.form.document_file
   ```

3. **Configure Schema**:
   - Find schema version ID in Document AI UI (from URL)
   - Example: `abc123-def456-ghi789`

4. **Handle Output**:
   ```javascript
   // Extract to process variables
   invoiceNumber = extractionResult.invoice_number.value;
   invoiceDate = extractionResult.invoice_date.value;
   totalAmount = extractionResult.total_amount.value.amount;

   // Check confidence
   invoiceNumberConfidence = extractionResult.invoice_number.confidence;
   ```

### Action 2: Check Extraction Quality

**Purpose**: Validate extraction quality before continuing

**Implementation** (Script Task after Document AI action):
```javascript
// Calculate average confidence
let totalConfidence = 0;
let fieldCount = 0;

for (const field in extractionResult) {
  totalConfidence += extractionResult[field].confidence;
  fieldCount++;
}

const avgConfidence = totalConfidence / fieldCount;

// Set process variable
context.averageConfidence = avgConfidence;

// Determine quality level
if (avgConfidence >= 0.85) {
  context.qualityLevel = "HIGH";
} else if (avgConfidence >= 0.65) {
  context.qualityLevel = "MEDIUM";
} else {
  context.qualityLevel = "LOW";
}
```

**Use in Condition**:
```
Condition: qualityLevel == "LOW"
  → Branch: Reject & request resubmission

Condition: qualityLevel == "MEDIUM"
  → Branch: Route to human review

Condition: qualityLevel == "HIGH"
  → Branch: Auto-process
```

### Action 3: Confirm Document in Document AI

**Purpose**: Mark document as reviewed/confirmed (triggers Instant Learning)

**Configuration**:
```yaml
Action: Call API (Custom)
Endpoint: /document-information-extraction/v1/document/jobs/{jobId}/confirm
Method: POST
Body:
  corrections:
    field_name: corrected_value
```

**When to Use**:
- After human review with corrections
- After successful validation
- To trigger Instant Learning

---

## Decision Tables & Validation

### What are Decision Tables?

Decision Tables encode business rules in a tabular format.

**Example - Invoice Approval Rules**:

| Total Amount | Supplier Approved | PO Exists | Department Budget | → Decision |
|--------------|------------------|-----------|-------------------|------------|
| > $10,000    | *                | *         | *                 | Senior Approval |
| ≤ $10,000    | No               | *         | *                 | Procurement Review |
| ≤ $10,000    | Yes              | Yes       | Sufficient        | Auto-Approve |
| ≤ $10,000    | Yes              | Yes       | Insufficient      | Manager Approval |
| ≤ $10,000    | Yes              | No        | *                 | Reject - No PO |

**`*` = Any value**

### Creating a Decision Table in SBPA

**Step 1: Define Inputs**

```yaml
Inputs:
  - total_amount (Number)
  - supplier_approved (Boolean)
  - po_exists (Boolean)
  - department_budget (String: "Sufficient" / "Insufficient")
```

**Step 2: Define Outputs**

```yaml
Outputs:
  - decision (String): "Auto-Approve" / "Manager Approval" / "Senior Approval" / "Reject"
  - rejection_reason (String): null or reason text
```

**Step 3: Create Rules**

Add rows for each combination of conditions and desired outcomes.

**Step 4: Integrate in Process**

```
Document AI Extraction
      ↓
Data Enrichment (lookup supplier, PO, budget)
      ↓
Decision Table: Invoice Validation
      ↓
Condition: Check decision output
  ├─ Auto-Approve → Post to backend → End
  ├─ Manager Approval → Human Task → End
  ├─ Senior Approval → Human Task → End
  └─ Reject → Send rejection email → End
```

### Validation Patterns

#### Pattern 1: Field-Level Validation

**Validate individual fields**:
```javascript
// Script Task: Validate Fields
let errors = [];

// Validate invoice number format
if (!/^INV-\d{4}-\d{3}$/.test(invoiceNumber)) {
  errors.push("Invalid invoice number format");
}

// Validate amount is positive
if (totalAmount <= 0) {
  errors.push("Total amount must be positive");
}

// Validate date is not in future
const invoiceDate = new Date(extractedInvoiceDate);
const today = new Date();
if (invoiceDate > today) {
  errors.push("Invoice date cannot be in the future");
}

// Store validation result
context.validationErrors = errors;
context.isValid = (errors.length === 0);
```

#### Pattern 2: Cross-Field Validation

**Validate relationships between fields**:
```javascript
// Line items total should equal invoice total
let lineItemsTotal = 0;
for (const item of extractedLineItems) {
  lineItemsTotal += item.total.value.amount;
}

const tolerance = 0.01; // Allow small rounding differences
if (Math.abs(lineItemsTotal - totalAmount) > tolerance) {
  errors.push(`Line items total (${lineItemsTotal}) doesn't match invoice total (${totalAmount})`);
}
```

#### Pattern 3: External System Validation

**Validate against external data**:
```javascript
// Call external API to validate supplier
const supplierResponse = await fetch(`https://api.erp.company.com/suppliers/${supplierCode}`);
const supplierData = await supplierResponse.json();

if (!supplierData.active) {
  errors.push("Supplier is not active in the system");
}

if (supplierData.blocked) {
  errors.push("Supplier is blocked for new orders");
}

// Validate PO exists and is open
const poResponse = await fetch(`https://api.erp.company.com/purchase-orders/${poNumber}`);
const poData = await poResponse.json();

if (!poData) {
  errors.push("Purchase Order not found");
} else if (poData.status !== "OPEN") {
  errors.push("Purchase Order is not open");
}
```

---

## Human Tasks

### When to Use Human Tasks

1. **Low Confidence Extraction**: Fields with confidence < 70%
2. **Validation Failures**: Business rules not met
3. **Exception Handling**: Unusual or complex cases
4. **Approval Workflows**: Manager/senior approval required
5. **Quality Assurance**: Random sampling for audit

### Creating Effective Human Task Forms

**Example - Invoice Review Form**:

```yaml
Form: Invoice Review Task
Sections:
  - Document Preview:
      - PDF viewer (embedded)

  - Extracted Data (editable):
      - Invoice Number
      - Invoice Date
      - Supplier Name
      - Total Amount
      - Line Items (table)

  - Validation Issues:
      - List of warnings/errors (display-only)
      - Confidence scores (display-only)

  - Review Decision:
      - Radio buttons: Approve / Reject / Escalate
      - Comments (required if Reject)

  - Actions:
      - [Approve] [Reject] [Escalate]
```

**Design Principles**:
- Show document alongside extracted data
- Highlight low-confidence fields
- Display validation warnings
- Require comments for rejections
- Make common actions easy

### Task Assignment Strategies

#### Strategy 1: Role-Based Assignment

```yaml
Task: Invoice Review
Assigned To: Role "Accounts Payable Clerk"
```

All users with that role can claim and complete the task.

#### Strategy 2: Dynamic Assignment

```javascript
// Assign based on amount
if (totalAmount > 10000) {
  taskAssignee = "Senior Approver";
} else {
  taskAssignee = "Junior Approver";
}
```

#### Strategy 3: Round-Robin

```javascript
// Distribute tasks evenly among team members
const team = ["user1@company.com", "user2@company.com", "user3@company.com"];
const taskCount = context.global.taskCounter || 0;
const assignedUser = team[taskCount % team.length];

context.global.taskCounter = taskCount + 1;
taskAssignee = assignedUser;
```

#### Strategy 4: Skill-Based

```javascript
// Assign based on supplier or document type
if (supplier == "ACME Corp") {
  // Specialist for ACME
  taskAssignee = "acme.specialist@company.com";
} else if (documentType == "Credit Note") {
  // Credit note specialist
  taskAssignee = "credit.specialist@company.com";
} else {
  // General queue
  taskAssignee = "ap.team@company.com";
}
```

### Handling Task Outcomes

```
Human Task: Review Invoice
      ↓
User Decision?
  ├─ Approve
  │    ↓
  │  Script: Update Document AI (confirm with corrections)
  │    ↓
  │  Action: Post to ERP system
  │    ↓
  │  Email: Confirmation to submitter
  │    ↓
  │  End
  │
  ├─ Reject
  │    ↓
  │  Email: Rejection notice with reasons
  │    ↓
  │  End
  │
  └─ Escalate
       ↓
     Human Task: Senior Review
       ↓
     [Continue based on senior decision]
```

---

## Error Handling

### Error Handling Patterns

#### Pattern 1: Retry Logic

```
Action: Call Document AI
      ↓
    Error?
      ├─ Yes
      │    ↓
      │  Wait 5 seconds
      │    ↓
      │  Retry (max 3 times)
      │    ↓
      │  Still failing?
      │    ├─ Yes → Send alert email → End
      │    └─ No → Continue
      │
      └─ No → Continue
```

**Implementation**:
```javascript
let retries = 0;
const maxRetries = 3;
let success = false;

while (retries < maxRetries && !success) {
  try {
    result = await callDocumentAI(document);
    success = true;
  } catch (error) {
    retries++;
    if (retries < maxRetries) {
      await sleep(5000); // Wait 5 seconds
    }
  }
}

if (!success) {
  // Send alert and fail gracefully
  sendEmail("admin@company.com", "Document AI API failure", error.message);
  throw new Error("Max retries exceeded");
}
```

#### Pattern 2: Fallback to Manual Processing

```
Action: Call Document AI
      ↓
    Success?
      ├─ Yes → Continue with automation
      └─ No  → Human Task: Manual Data Entry
               (User enters data manually)
```

#### Pattern 3: Partial Success Handling

```javascript
// Check which fields were extracted successfully
let missingFields = [];

if (!extractionResult.invoice_number || extractionResult.invoice_number.confidence < 0.5) {
  missingFields.push("Invoice Number");
}
if (!extractionResult.total_amount || extractionResult.total_amount.confidence < 0.5) {
  missingFields.push("Total Amount");
}

if (missingFields.length > 0) {
  // Route to human task with pre-filled data
  context.missingFields = missingFields;
  context.routeToHumanReview = true;
} else {
  // All critical fields extracted successfully
  context.routeToHumanReview = false;
}
```

#### Pattern 4: Circuit Breaker

```javascript
// Track API failures globally
const failureCount = context.global.documentAIFailures || 0;

if (failureCount >= 10) {
  // Too many failures, stop calling API temporarily
  sendAlert("Document AI appears to be down. Routing all documents to manual processing.");

  // Route to manual process
  routeToManualEntry();

} else {
  try {
    // Call Document AI
    result = await callDocumentAI(document);
    // Reset failure count on success
    context.global.documentAIFailures = 0;
  } catch (error) {
    // Increment failure count
    context.global.documentAIFailures = failureCount + 1;
    throw error;
  }
}
```

### Error Notification Strategy

**Who to notify**:
- Process owner (for process-level failures)
- IT team (for API/system failures)
- Business user (for data validation failures)
- Submitter (for document quality issues)

**What to include**:
- Error description (user-friendly)
- Process instance ID
- Document ID / reference
- Timestamp
- Next steps / action required

**Example Email**:
```
Subject: Invoice Processing Failed - Action Required

Dear Team,

An invoice processing request has failed:

Process ID: PROC-12345
Invoice Number: INV-2025-001 (if extracted)
Submitter: user@company.com
Failure Reason: Document AI extraction failed after 3 retries

Error Details:
API returned status 500 (Internal Server Error)

Action Required:
1. Check Document AI service status
2. Retry processing manually if needed
3. Contact support if issue persists

Document is available for download: [Link]
```

---

## Synchronous vs Asynchronous

### Synchronous Processing

**How it works**:
- SBPA calls Document AI and **waits** for extraction to complete
- Process continues only after extraction is done

**Pros**:
- Simple to implement
- Immediate results
- Easy to handle in process flow

**Cons**:
- Process waits (blocks)
- Not suitable for large batches
- Limited scalability

**Use When**:
- Real-time user interaction (web form)
- Small document volumes (< 100/day)
- Immediate decision needed

**Configuration**:
```yaml
Action: Call Document AI
Wait for Completion: true  # ← Synchronous
Timeout: 60 seconds
```

### Asynchronous Processing

**How it works**:
- SBPA initiates extraction and receives job ID
- SBPA process continues or ends
- Later, SBPA polls or receives webhook when extraction completes

**Pros**:
- Non-blocking
- Scales to high volumes
- Efficient resource usage

**Cons**:
- More complex to implement
- Requires polling or webhook setup
- Delayed results

**Use When**:
- Batch processing
- High document volumes (> 100/day)
- Processing can happen in background

**Implementation Pattern A: Polling**

```
1. Start Process
      ↓
2. Call Document AI (async) → Get Job ID
      ↓
3. End Process

---Separate Scheduled Process---

4. Poll for completed jobs (every 5 min)
      ↓
5. For each completed job:
     - Retrieve extraction results
     - Continue business logic
     - Send notifications
```

**Implementation Pattern B: Webhook**

```
1. Start Process
      ↓
2. Call Document AI (async) → Get Job ID
      ↓
3. End Process

---Document AI calls webhook when done---

4. Webhook Trigger starts new process instance
      ↓
5. Retrieve extraction results (using Job ID from webhook)
      ↓
6. Continue business logic
```

---

## Complete Integration Patterns

### Pattern 1: Simple Straight-Through Processing

```
1. Form Trigger (User uploads invoice)
      ↓
2. Send confirmation email
      ↓
3. Call Document AI (sync)
      ↓
4. Validation (all checks pass)
      ↓
5. Post to ERP system
      ↓
6. Send success email
      ↓
7. End
```

**Use Case**: High-quality, standard invoices with auto-approval

### Pattern 2: Approval Workflow

```
1. Form Trigger
      ↓
2. Call Document AI (sync)
      ↓
3. Decision Table: Approval Required?
      ├─ Auto-Approve → Post to ERP → Email → End
      └─ Requires Approval
           ↓
         Human Task: Manager Review
           ↓
         Approved?
           ├─ Yes → Post to ERP → Email → End
           └─ No → Send rejection email → End
```

**Use Case**: Invoices requiring manager approval based on amount or supplier

### Pattern 3: Quality-Gated Processing

```
1. API Trigger (External system submits)
      ↓
2. Call Document AI (async) → Job ID
      ↓
3. Wait for completion (polling)
      ↓
4. Check average confidence
      ├─ High (>85%) → Auto-process → End
      ├─ Medium (65-85%) → Human review → End
      └─ Low (<65%) → Reject & request resubmission → End
```

**Use Case**: High-volume processing with quality control

### Pattern 4: Exception-Based Review

```
1. Batch Trigger (Process folder of invoices)
      ↓
2. For each document:
     a. Call Document AI (async)
      ↓
3. Poll for results
      ↓
4. Validation
     ├─ Pass → Auto-process → End
     └─ Fail → Add to exception queue
      ↓
5. Daily Summary: Send exception report to team
      ↓
6. Human tasks created for exceptions
```

**Use Case**: Batch processing with exception handling

### Pattern 5: Multi-Document Processing

```
1. Email Trigger (Email with attachments)
      ↓
2. Extract all PDF attachments
      ↓
3. Classify each document (using classification workflow)
      ↓
4. For each document:
     - Route to appropriate schema
     - Extract data
      ↓
5. Correlate related documents (by reference number)
      ↓
6. Validate consistency across documents
      ↓
7. Create unified record → Post to system → End
```

**Use Case**: Processing document sets (invoice + PO + delivery note)

---

## Best Practices

### Design Best Practices

1. **Keep Processes Simple**:
   - One process = one business function
   - Don't try to handle every edge case in one mega-process

2. **Use Subprocesses**:
   - Extract reusable logic into subprocesses
   - Example: "Validate Invoice" subprocess used by multiple parent processes

3. **Error Handling from the Start**:
   - Don't add error handling as an afterthought
   - Design happy path and error path together

4. **Clear Naming**:
   - Process: `Invoice_Approval_Workflow`
   - Variables: `invoiceNumber`, `totalAmount`
   - Tasks: `Manager_Approval_Task`

### Performance Best Practices

1. **Use Async for Batch**:
   - Synchronous for user-facing forms
   - Asynchronous for batch processing

2. **Minimize API Calls**:
   - Cache reference data (don't lookup same supplier 100 times)
   - Batch external API calls where possible

3. **Optimize Decision Tables**:
   - Order rules from most specific to most general
   - Use wildcards (`*`) to reduce rule count

### Security Best Practices

1. **Credential Management**:
   - Never hard-code API keys
   - Use SBPA credential store
   - Rotate keys regularly

2. **Data Privacy**:
   - Mask sensitive fields in logs
   - Comply with data retention policies
   - Audit access to documents

3. **Least Privilege**:
   - Grant minimum necessary permissions
   - Use role-based access control

### Testing Best Practices

1. **Test Data**:
   - Create test documents covering:
     - Happy path
     - Edge cases
     - Error scenarios

2. **Test Environments**:
   - Dev: Frequent changes, test quickly
   - QA: Stable, thorough testing
   - Prod: Real data, monitored closely

3. **Automated Testing** (where possible):
   - API tests for integrations
   - Regression tests for decision tables

---

## Conclusion

You now have comprehensive knowledge of SBPA + Document AI integration patterns. Use this guide to:

- Choose the right trigger for your use case
- Design effective approval workflows
- Implement robust error handling
- Build scalable solutions

**Next Steps**:
- Build the NOC Validation Assistant (see NOC_HACKATHON_GUIDE.md)
- Experiment with different integration patterns
- Refer to Quick Reference for common scenarios

**Happy Integrating!**
