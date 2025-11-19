# SAP Document AI - Quick Reference & Troubleshooting

## Table of Contents

1. [Quick Reference Cheat Sheet](#quick-reference-cheat-sheet)
2. [Common Issues & Solutions](#common-issues--solutions)
3. [Processing Instructions Templates](#processing-instructions-templates)
4. [Workflow Expression Syntax](#workflow-expression-syntax)
5. [API Quick Reference](#api-quick-reference)
6. [Error Messages & Fixes](#error-messages--fixes)
7. [Performance Troubleshooting](#performance-troubleshooting)
8. [Best Practices Checklist](#best-practices-checklist)

---

## Quick Reference Cheat Sheet

### Schema Field Data Types

| Data Type | Use For | Example Input | Output |
|-----------|---------|---------------|--------|
| String | Text, names, addresses, IDs | "John Smith", "INV-001" | "John Smith" |
| Number | Quantities, counts, percentages | "1,250", "15.5" | 1250, 15.5 |
| Currency | Money amounts | "$1,234.56", "€500,00" | {amount: 1234.56, currency: "USD"} |
| Date | Dates | "Jan 15, 2025", "2025-01-15" | "2025-01-15" |
| Boolean | Yes/No, checkboxes | "Yes", "☑", "No" | true, false |

### Confidence Score Interpretation

| Score Range | Meaning | Action |
|-------------|---------|--------|
| 95-100% | Very high confidence | Auto-confirm safe |
| 85-94% | High confidence | Auto-confirm or spot-check |
| 70-84% | Good confidence | Review if critical field |
| 50-69% | Medium confidence | Review recommended |
| 0-49% | Low confidence | Always review |

### Document Status Flow

```
UPLOADED → PROCESSING → REVIEW_NEEDED → CONFIRMED
                   ↓
                FAILED
```

### Auto-Confirmation Quick Setup

1. Schema → Automation tab
2. Enable Auto-confirmation
3. Set threshold: 65-85% (recommended start: 70%)
4. Optional: Set per-field thresholds
5. Save and activate schema

### Instant Learning Quick Start

1. Settings → Manage Configuration → Learning
2. Set Instant Learning: Active
3. Save
4. Review documents, make corrections, **click Confirm**
5. Learning happens automatically on confirmation

---

## Common Issues & Solutions

### Issue 1: Low Extraction Accuracy

**Symptoms**:
- Many fields extracted incorrectly
- Confidence scores consistently < 50%

**Possible Causes & Solutions**:

| Cause | Solution |
|-------|----------|
| **Poor document quality** | Ask users to submit higher-quality scans (300 DPI recommended) |
| **Vague processing instructions** | Make instructions more specific with context clues |
| **Wrong data type** | Review field data types (e.g., phone number should be String, not Number) |
| **Complex layout** | Break complex fields into simpler sub-fields |
| **New document format** | Use Instant Learning: review 10-20 docs, correct, and confirm |

**Quick Fix**:
```
1. Review 5 failed extractions
2. Identify pattern in errors
3. Update processing instructions with specific guidance
4. Test with same 5 documents
5. Repeat until accuracy improves
```

---

### Issue 2: Table Extraction Missing Rows

**Symptoms**:
- Table has 10 rows, but only 3-5 extracted
- Random rows missing

**Possible Causes & Solutions**:

| Cause | Solution |
|-------|----------|
| **Table boundaries unclear** | Ensure table has clear visual separation (lines or spacing) |
| **Subtotal/total rows confusing AI** | Add processing instruction: "Extract only product rows, not totals" |
| **Merged cells** | Processing instruction: "Skip rows with merged cells" |
| **Poor scan quality** | Request better quality document |

**Quick Fix**:
Add to table processing instructions:
```
Extract all data rows from the table, including rows that may be
faint or have light borders. Do not skip rows with empty cells.
Ignore header rows and total/subtotal rows.
```

---

### Issue 3: Wrong Field Extracted

**Symptoms**:
- "Billing Address" field contains shipping address
- "Ship Date" contains order date
- Fields mixed up

**Possible Causes & Solutions**:

| Cause | Solution |
|-------|----------|
| **Ambiguous field names** | Add context to processing instructions |
| **Multiple similar fields in document** | Specify location or distinguishing characteristics |
| **Conflicting labels** | Use negative examples: "NOT the shipping address" |

**Quick Fix**:
Update processing instruction with context:
```
Before:
"Extract the customer address"

After:
"Extract the billing address from the 'Bill To' section,
NOT the shipping address. The billing address is typically
on the left side of the document header."
```

---

### Issue 4: Dates in Wrong Format

**Symptoms**:
- Extracted date: "01/15/2025" but you want "2025-01-15"
- Inconsistent date formats

**Solution**:

1. **Ensure field data type is Date** (not String)
2. **Add format specification**:
   ```
   Extract the invoice date and return in ISO format (YYYY-MM-DD),
   regardless of the format in the document.
   ```

**Quick Fix**:
- Data Type: Date ← This auto-converts to ISO format
- Processing Instruction: "Extract the invoice date"
- Output will always be YYYY-MM-DD

---

### Issue 5: Schema Won't Activate

**Symptoms**:
- Click "Activate" but schema stays in "Draft" status
- Error message appears

**Common Errors & Solutions**:

| Error Message | Cause | Solution |
|--------------|-------|----------|
| "Required field missing" | Field marked required but has no default | Uncheck "required" or add default value |
| "Invalid parent reference" | Field references non-existent parent | Fix parent assignment in entity hierarchy |
| "Duplicate field name" | Two fields with same name | Rename one field (names must be unique) |
| "Processing instructions too long" | Instructions exceed character limit | Shorten instructions, remove unnecessary details |

**Quick Fix**:
1. Check error message details
2. Fix reported issue
3. Save
4. Try activating again

---

### Issue 6: Auto-Confirmation Not Working

**Symptoms**:
- Documents always go to "Review Needed" even with high confidence

**Checklist**:

- [ ] Is auto-confirmation **enabled** in schema → Automation tab?
- [ ] Are confidence scores actually **above** the threshold?
- [ ] Are **all required fields** present?
- [ ] Is schema **activated** (not in draft)?

**Quick Fix**:
```
1. Schema → Automation tab
2. Verify "Auto-confirmation: Enabled"
3. Check threshold (e.g., 65%)
4. Save & Activate schema
5. Upload test document with high confidence
```

---

### Issue 7: Workflow Condition Not Working

**Symptoms**:
- Workflow always takes default branch
- Expected branch never triggers

**Common Mistakes**:

| Mistake | Example | Fix |
|---------|---------|-----|
| **Wrong step identifier** | `classifier.fetchValue(...)` but step is `classify` | Use exact step identifier |
| **Wrong field name** | `fetchValue("docType")` but field is `document_type` | Use exact field name |
| **Syntax error** | `classify.getValue(...)` | Use `fetchValue`, not `getValue` |
| **Missing quotes** | `fetchValue(document_type)` | Add quotes: `fetchValue("document_type")` |

**Quick Fix**:
```javascript
// Correct syntax
stepId.fetchValue("fieldName") == "value"

// Example
classify.fetchValue("document_type") == "invoice"
```

**Debugging**:
1. Add script task before condition to log values:
   ```javascript
   console.log("Document type:", classify.fetchValue("document_type"));
   ```
2. Check process logs for output
3. Verify value matches exactly (case-sensitive!)

---

### Issue 8: API Call Failing (401 Unauthorized)

**Symptoms**:
- API returns 401 error
- "Unauthorized" or "Invalid token"

**Solutions**:

| Cause | Solution |
|-------|----------|
| **Token expired** | Refresh OAuth token (tokens expire after 1 hour typically) |
| **Wrong credentials** | Verify client ID and client secret |
| **Missing Authorization header** | Add: `Authorization: Bearer <token>` |
| **Wrong token type** | Use Bearer token, not Basic auth |

**Quick Fix**:
```bash
# Get fresh token
curl -X POST https://[auth-url]/oauth/token \
  -d "grant_type=client_credentials" \
  -d "client_id=<your-client-id>" \
  -d "client_secret=<your-client-secret>"

# Use token in subsequent requests
curl -H "Authorization: Bearer <new-token>" \
  https://[doc-ai-url]/...
```

---

### Issue 9: Instant Learning Not Improving Results

**Symptoms**:
- Corrected same field 10 times
- Still extracts incorrectly

**Checklist**:

- [ ] Did you click **"Confirm"** after corrections? (Just editing doesn't train)
- [ ] Is Instant Learning **enabled** in settings?
- [ ] Are you correcting **consistently**? (Don't sometimes accept "01/15" and sometimes change to "2025-01-15")
- [ ] Have you corrected at least **5-10 documents**? (Learning needs examples)

**Quick Fix**:
```
1. Settings → Manage Configuration → Learning
2. Verify Instant Learning: Active
3. Review a document
4. Make corrections
5. Click "Confirm" (this triggers learning!)
6. Repeat for 10+ documents with similar corrections
7. Test with new document
```

---

## Processing Instructions Templates

### Template 1: Simple Field
```
Extract the [field name] from the document.
```

Example:
```
Extract the invoice number from the document.
```

---

### Template 2: Field with Context
```
Extract the [field name], which is typically [location/context clues].
```

Example:
```
Extract the total amount, which is typically at the bottom of the
invoice, labeled as "Total", "Grand Total", or "Amount Due".
```

---

### Template 3: Conditional Field
```
Return "[value1]" if [condition1].
Return "[value2]" if [condition2].
Return "[default]" otherwise.
```

Example:
```
Return "Urgent" if the document contains "urgent", "immediate", or "rush".
Return "Standard" if it mentions a deadline more than 7 days away.
Return "Low Priority" otherwise.
```

---

### Template 4: Date Field
```
Extract the [date description] and return in ISO format (YYYY-MM-DD).
```

Example:
```
Extract the invoice date and return in ISO format (YYYY-MM-DD),
even if it appears in a different format in the document.
```

---

### Template 5: Currency Field
```
Extract the [amount description], including the currency symbol.
```

Example:
```
Extract the final total amount to be paid, including the currency symbol.
```

---

### Template 6: Boolean Field (Checkbox)
```
Return "Yes" if [condition indicating checked/true].
Return "No" if [condition indicating unchecked/false].
```

Example:
```
Return "Yes" if the checkbox next to "Express Shipping" is marked (☑).
Return "No" if it is empty (☐) or not mentioned.
```

---

### Template 7: Table Field
```
Table: [table name]

Extract [description of rows to include].
Skip [description of rows to exclude].
```

Example:
```
Table: Line Items

Extract all individual product rows.
Skip rows labeled "Subtotal", "Tax", "Shipping", or "Total".
Each row should have a product code, description, quantity, and unit price.
```

---

### Template 8: Derived/Calculated Field
```
Determine [field name] based on [logic].
Return "[value]" if [condition].
```

Example:
```
Determine if manager approval is required.
Return "Yes" if the total amount exceeds $10,000 OR if the
document contains "exception" or "special approval needed".
Return "No" otherwise.
```

---

## Workflow Expression Syntax

### Basic Syntax
```javascript
stepIdentifier.fetchValue("fieldName")
```

### Comparison Operators
```javascript
==    Equal to
!=    Not equal to
>     Greater than
<     Less than
>=    Greater than or equal
<=    Less than or equal
```

### Logical Operators
```javascript
&&    AND
||    OR
!     NOT
```

### Examples

**Simple Equality**:
```javascript
classify.fetchValue("document_type") == "invoice"
```

**Numeric Comparison**:
```javascript
extract.fetchValue("total_amount") > 10000
```

**Multiple Conditions (AND)**:
```javascript
extract.fetchValue("total_amount") > 10000 &&
extract.fetchValue("supplier_approved") == "Yes"
```

**Multiple Conditions (OR)**:
```javascript
extract.fetchValue("priority") == "Urgent" ||
extract.fetchValue("total_amount") > 50000
```

**Complex Expression**:
```javascript
(extract.fetchValue("total_amount") > 10000 && extract.fetchValue("department") == "IT") ||
(extract.fetchValue("total_amount") > 5000 && extract.fetchValue("department") == "Marketing")
```

**Checking for Null/Empty**:
```javascript
extract.fetchValue("po_number") != null &&
extract.fetchValue("po_number") != ""
```

---

## API Quick Reference

### 1. Get OAuth Token
```bash
POST https://[auth-url]/oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_id=<your-client-id>
&client_secret=<your-client-secret>
```

Response:
```json
{
  "access_token": "eyJhbGc...",
  "expires_in": 3600
}
```

---

### 2. Upload Document for Extraction
```bash
POST https://[doc-ai-url]/document-information-extraction/v1/document/jobs
Authorization: Bearer <token>
Content-Type: multipart/form-data

Form Data:
  file: <PDF binary>
  schemaId: <schema-version-id>
  options: {"autoConfirm": true, "confidenceThreshold": 0.65}
```

Response:
```json
{
  "id": "job-12345",
  "status": "PENDING"
}
```

---

### 3. Get Extraction Results
```bash
GET https://[doc-ai-url]/document-information-extraction/v1/document/jobs/job-12345
Authorization: Bearer <token>
```

Response:
```json
{
  "id": "job-12345",
  "status": "DONE",
  "extraction": {
    "invoice_number": {"value": "INV-001", "confidence": 0.95},
    "total_amount": {"value": {"amount": 1250.00, "currency": "USD"}, "confidence": 0.89}
  }
}
```

---

### 4. Confirm Document
```bash
POST https://[doc-ai-url]/document-information-extraction/v1/document/jobs/job-12345/confirm
Authorization: Bearer <token>
Content-Type: application/json

{
  "corrections": {
    "invoice_date": "2025-01-16"
  }
}
```

---

## Error Messages & Fixes

### Document AI Errors

| Error Code | Error Message | Cause | Solution |
|-----------|---------------|-------|----------|
| 400 | Bad Request: Invalid schema ID | Schema ID is wrong or schema not activated | Verify schema version ID from UI URL |
| 401 | Unauthorized | Token expired or invalid | Refresh OAuth token |
| 404 | Job not found | Wrong job ID or job expired | Check job ID, jobs expire after 30 days |
| 413 | Payload too large | Document file too big | Compress PDF or reduce file size (max 10 MB) |
| 429 | Too many requests | Rate limit exceeded | Slow down requests, implement backoff |
| 500 | Internal server error | Service issue | Retry after a few seconds, contact support if persists |

### SBPA Errors

| Error | Cause | Solution |
|-------|-------|----------|
| "Variable not found" | Referencing undefined variable | Check variable spelling and scope |
| "Invalid expression" | Syntax error in condition | Review expression syntax |
| "Action failed" | External API call failed | Check API credentials and endpoint |
| "Task assignment failed" | Invalid user/role | Verify user email or role name exists |

---

## Performance Troubleshooting

### Slow Extraction (> 2 minutes)

**Checklist**:
1. **Document size**: Is the file > 5 MB? Compress it
2. **Page count**: > 10 pages? Consider processing pages separately
3. **Image quality**: Is it a scanned image? OCR takes longer
4. **Schema complexity**: > 50 fields? Simplify schema

**Optimization**:
- Use PDF with embedded text (not scanned images)
- Remove unnecessary pages
- Reduce schema to essential fields only

---

### High Volume Processing Slow

**Issue**: Processing 1000 docs takes hours

**Solutions**:
1. **Use async API** instead of waiting for each document
2. **Parallel processing**: Upload multiple docs simultaneously
3. **Batch uploads**: Group documents
4. **Off-peak processing**: Schedule batch jobs during low-traffic times

---

### API Rate Limiting

**Symptoms**: 429 errors, requests failing

**Solutions**:
1. **Implement exponential backoff**:
   ```javascript
   let delay = 1000; // Start with 1 second
   while (retries < maxRetries) {
     try {
       await callAPI();
       break;
     } catch (error) {
       if (error.status === 429) {
         await sleep(delay);
         delay *= 2; // Double delay each retry
       }
     }
   }
   ```
2. **Throttle requests**: Max 10 requests/second
3. **Contact SAP** for higher rate limits if needed

---

## Best Practices Checklist

### Schema Design ✓

- [ ] Use clear, descriptive field names
- [ ] Choose appropriate data types (Date for dates, Currency for money)
- [ ] Group related fields logically
- [ ] Write specific processing instructions with context
- [ ] Test with 5-10 varied documents before production
- [ ] Start with essential fields only (add more later)

### Processing Instructions ✓

- [ ] Be specific about field location or context
- [ ] Provide examples of valid values
- [ ] Handle edge cases (missing values, variations)
- [ ] Use conditional logic for categorical fields
- [ ] Specify output format for dates and numbers
- [ ] Keep instructions concise (< 200 words per field)

### Extraction Quality ✓

- [ ] Set realistic confidence thresholds (start with 70%)
- [ ] Review low-confidence extractions
- [ ] Use Instant Learning (correct + confirm)
- [ ] Test with real documents, not just samples
- [ ] Monitor accuracy metrics over time

### Workflows ✓

- [ ] Design error handling from the start
- [ ] Use clear, descriptive step identifiers
- [ ] Test all branches (including default/error branches)
- [ ] Add logging for debugging
- [ ] Document business logic in comments

### Production Readiness ✓

- [ ] Test with production-like data
- [ ] Set up monitoring and alerts
- [ ] Document schema design and business rules
- [ ] Train end users on review process
- [ ] Have rollback plan (keep previous schema version active)
- [ ] Monitor API usage and costs

### Security ✓

- [ ] Never hard-code credentials
- [ ] Use OAuth tokens with appropriate expiry
- [ ] Implement role-based access control
- [ ] Audit document access
- [ ] Comply with data retention policies
- [ ] Mask sensitive data in logs

---

## Quick Tips & Tricks

### Tip 1: Copy Schema Version ID Quickly
Navigate to schema → Click on version → Copy ID from browser URL after `SchemaVersions(`

### Tip 2: Test Processing Instructions Before Activating
Use the "Test" feature in schema configuration to see how AI interprets instructions

### Tip 3: Reuse Schemas
Clone an existing schema instead of creating from scratch (faster and reduces errors)

### Tip 4: Use Workflow Logging
Add script tasks to log variable values for debugging:
```javascript
console.log("Total amount:", totalAmount);
console.log("Approval required:", approvalRequired);
```

### Tip 5: Handle Missing Fields Gracefully
```javascript
const invoiceNumber = extraction.invoice_number?.value || "UNKNOWN";
const confidence = extraction.invoice_number?.confidence || 0;
```

### Tip 6: Create Test Documents
Use a PDF editor to create varied test documents:
- High quality vs low quality
- Different layouts
- Edge cases (missing fields, unusual values)

### Tip 7: Monitor First 100 Documents Closely
In production, manually review first 100 docs to catch issues early

### Tip 8: Version Your Schemas
When making significant changes, create a new version instead of modifying the active version

---

## Getting Help

### When You're Stuck

1. **Check this guide** for common issues
2. **Review LEARNING_JOURNEY.md** for conceptual understanding
3. **Consult DOCUMENT_AI_DEEP_DIVE.md** for technical details
4. **Ask Claude Code** (use CLAUDE.md for prompts)
5. **SAP Help Portal**: https://help.sap.com/docs/document-information-extraction
6. **SAP Community**: https://community.sap.com/

### Reporting Issues

When reporting issues, include:
- Schema version ID
- Sample document (if possible)
- Expected vs actual extraction results
- Error messages (full text)
- Steps to reproduce

---

## Summary

This quick reference provides:
- ✅ Common issues and quick fixes
- ✅ Processing instruction templates
- ✅ Workflow expression syntax
- ✅ API reference
- ✅ Troubleshooting guides
- ✅ Best practices checklist

**Bookmark this page** for quick access during development!

**Happy Building!**
