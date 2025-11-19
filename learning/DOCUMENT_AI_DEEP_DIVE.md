# SAP Document AI - Technical Deep Dive

## Table of Contents

1. [GenAI/Premium Extraction Model](#genai-premium-extraction-model)
2. [Schema Field Types & Data Types](#schema-field-types--data-types)
3. [Processing Instructions Mastery](#processing-instructions-mastery)
4. [Table Extraction Deep Dive](#table-extraction-deep-dive)
5. [Instant Learning Internals](#instant-learning-internals)
6. [Confidence Scoring Algorithm](#confidence-scoring-algorithm)
7. [Multi-Language Processing](#multi-language-processing)
8. [Performance Optimization](#performance-optimization)
9. [API Reference](#api-reference)
10. [Advanced Use Cases](#advanced-use-cases)

---

## GenAI/Premium Extraction Model

### How It Works

SAP Document AI's Premium extraction uses **Large Language Models (LLMs)** trained on vast amounts of document data.

#### Architecture

```
Document (PDF/Image)
         │
         ▼
  ┌──────────────┐
  │ OCR Engine   │  ← Extract text and layout
  └──────┬───────┘
         │
         ▼
  ┌──────────────┐
  │ Layout       │  ← Understand document structure
  │ Analysis     │     (sections, tables, headers)
  └──────┬───────┘
         │
         ▼
  ┌──────────────┐
  │ GenAI/LLM    │  ← Semantic understanding
  │ Extraction   │     + Processing instructions
  └──────┬───────┘
         │
         ▼
  ┌──────────────┐
  │ Post-        │  ← Format validation
  │ Processing   │     Data type conversion
  └──────┬───────┘
         │
         ▼
    Structured Data
```

### Key Capabilities

**1. Zero-Shot Extraction**

No training required! Just define your schema and processing instructions.

**Example**:
```
Schema Field: supplier_code
Processing Instruction: "Extract the supplier code, typically
found near the supplier name, format SUP-NNNNN"
```

**First document**: AI extracts correctly (no training examples needed)

**2. Contextual Understanding**

AI understands relationships and context, not just patterns.

**Example Document**:
```
Bill To:                    Ship To:
ABC Corp                    XYZ Warehouse
123 Main St                 456 Industrial Blvd
```

Field: `billing_address`
Instruction: "Extract the billing address"
→ AI correctly identifies "123 Main St" (not "456 Industrial Blvd") because it understands "Bill To" context

**3. Layout Invariance**

Works even if document layout changes.

**Traditional template**: Expects "Total" at position (x:450, y:720)
→ Breaks if layout changes

**GenAI**: Understands "total amount" semantically
→ Finds it regardless of position

### When to Use Processing Instructions

**Simple fields**: Minimal instructions needed
```
Field: invoice_date
Instruction: "Extract the invoice date"
```

**Ambiguous fields**: Detailed instructions help
```
Field: shipment_date
Instruction: "Extract the shipment date (when goods were sent),
NOT the order date or delivery date. Usually found in the
shipment details section."
```

**Derived/Calculated fields**: Explain the logic
```
Field: payment_status
Instruction: "Return 'Overdue' if due date has passed.
Return 'Due Soon' if due date is within 7 days.
Return 'Current' otherwise."
```

---

## Schema Field Types & Data Types

### Field Types

#### 1. Regular Fields

Simple single-value fields.

**Properties**:
- Name (identifier)
- Label (display name)
- Data Type
- Parent (Group or top-level)
- Required (yes/no)
- Default Value

**Example**:
```json
{
  "name": "invoice_number",
  "label": "Invoice Number",
  "dataType": "string",
  "required": true,
  "parent": "header_info"
}
```

#### 2. Fields in Groups

Fields nested under groups for organization.

**Example**:
```
Supplier Information (Group)
├── supplier_name (Field)
├── supplier_address (Field)
└── supplier_tax_id (Field)
```

**Benefits**:
- Logical organization
- UI display control
- Semantic grouping

#### 3. Table Columns

Fields that are columns in tables.

**Example**:
```
Line Items (Table)
├── product_code (Column/Field)
├── description (Column/Field)
├── quantity (Column/Field)
└── unit_price (Column/Field)
```

**Special Considerations**:
- Each row is an instance of the table
- AI automatically detects rows
- Columns must all be Field type

### Data Types Explained

#### String

**Use for**: Text values of any kind

**Examples**:
- Names: "John Smith"
- IDs: "INV-2025-001"
- Addresses: "123 Main Street"
- Notes: "Deliver to back entrance"

**Validation**: None (accepts any text)

**Processing**: As-is from document

#### Number

**Use for**: Numeric values without currency

**Examples**:
- Quantities: 10, 25.5
- Counts: 3
- Percentages (as numbers): 15.5

**Validation**: Must be parseable as a number

**Processing**:
- Removes thousands separators: "1,000" → 1000
- Parses decimals: "10.5" → 10.5
- Rejects non-numeric text

**Example**:
```
Document: "Quantity: 1,250"
Field Data Type: Number
Extracted Value: 1250 (as number)
```

#### Currency

**Use for**: Monetary amounts

**Examples**:
- $1,234.56
- €500,00
- ¥10,000

**Validation**: Must be parseable as currency

**Processing**:
- Identifies currency symbol
- Handles different formats:
  - US: $1,234.56 (comma thousands, dot decimal)
  - EU: €1.234,56 (dot thousands, comma decimal)
- Stores as structured object: `{ amount: 1234.56, currency: "USD" }`

**Example**:
```
Document: "Total: $1,234.56"
Field Data Type: Currency
Extracted Value: { amount: 1234.56, currency: "USD" }
```

#### Date

**Use for**: Dates (with or without time)

**Examples**:
- 01/15/2025
- January 15, 2025
- 2025-01-15
- 15-Jan-2025

**Validation**: Must be parseable as a date

**Processing**:
- Recognizes various formats automatically
- Normalizes to ISO format: YYYY-MM-DD
- Handles language variations (month names)

**Example**:
```
Document: "Invoice Date: January 15, 2025"
Field Data Type: Date
Extracted Value: "2025-01-15"
```

**Tip**: Processing instructions can specify preferred format:
```
Extract the date in ISO format (YYYY-MM-DD)
```

#### Boolean

**Use for**: True/False, Yes/No values

**Examples**:
- Checkbox states (checked/unchecked)
- Yes/No questions
- Flags (urgent/not urgent)

**Validation**: Must resolve to true or false

**Processing**:
- Maps various representations:
  - "Yes", "Y", "✓", checked box → true
  - "No", "N", "✗", empty box → false

**Example**:
```
Document: "Express Shipping: [✓]"
Field Data Type: Boolean
Processing Instruction: "Return true if express shipping is selected"
Extracted Value: true
```

### Data Type Selection Guide

| If field contains... | Use Data Type... | Why |
|---------------------|-----------------|-----|
| Person/company names | String | No special formatting needed |
| Addresses | String | Complex, varies by country |
| Phone numbers | String | Not mathematical, varies by country |
| Email addresses | String | Text-based |
| Item quantities | Number | Numeric calculations possible |
| Discount percentages | Number | Store as 15.5 (not "15.5%") |
| Prices, totals, amounts | Currency | Handles symbols and formatting |
| Dates (any format) | Date | Automatic normalization |
| Yes/No, checkboxes | Boolean | Binary state |
| Free-form notes | String | Unstructured text |
| IDs, codes, SKUs | String | Not mathematical |

---

## Processing Instructions Mastery

### Anatomy of Great Processing Instructions

**Bad**:
```
Extract the amount
```
→ Vague, which amount?

**Good**:
```
Extract the final total amount to be paid, usually labeled as
"Total", "Grand Total", or "Amount Due", typically found at
the bottom of the invoice.
```
→ Specific, contextual, handles variations

### Patterns & Templates

#### Pattern 1: Simple Extraction
```
Extract the [field name] from the document.
```

**Use when**: Field is unambiguous and clearly labeled

**Example**:
```
Extract the invoice number from the document.
```

#### Pattern 2: Contextual Extraction
```
Extract the [field name], which is typically [context clues].
```

**Use when**: Field might appear in multiple places or needs clarification

**Example**:
```
Extract the customer email address, which is typically in the
contact information section near the customer name.
```

#### Pattern 3: Conditional/Categorical
```
Return "[value1]" if [condition1].
Return "[value2]" if [condition2].
Return "[default]" otherwise.
```

**Use when**: Field value depends on document content (classification, flags)

**Example**:
```
Return "High" if the document contains "urgent", "immediate", or "priority".
Return "Medium" if it mentions a specific deadline.
Return "Low" otherwise.
```

#### Pattern 4: Derived/Calculated
```
Determine [field name] based on [logic].
```

**Use when**: Value is not explicitly stated but can be inferred

**Example**:
```
Determine if approval is required. Return "Yes" if the total amount
exceeds $10,000 OR if the document contains "exception" or "special case".
Return "No" otherwise.
```

#### Pattern 5: Format Specification
```
Extract [field name] in the format [format].
```

**Use when**: You need a specific output format regardless of input format

**Example**:
```
Extract the phone number in the format XXX-XXX-XXXX, even if it appears
in a different format like (XXX) XXX-XXXX or XXX.XXX.XXXX.
```

#### Pattern 6: List/Multiple Values
```
Extract all [field name] mentioned in the document.
```

**Use when**: Field can have multiple values

**Example**:
```
Extract all countries mentioned in the shareholder section.
Return as a comma-separated list.
```

### Advanced Techniques

#### Technique 1: Reference Examples
```
Extract the [field]. Examples of valid values: "[example1]", "[example2]".
```

**Example**:
```
Extract the document type. Examples of valid types: "Invoice",
"Purchase Order", "Receipt", "Credit Note".
```

#### Technique 2: Negative Examples
```
Extract [field], NOT [what to avoid].
```

**Example**:
```
Extract the shipment date (when goods were shipped),
NOT the order date or expected delivery date.
```

#### Technique 3: Fallback Logic
```
Extract [field]. If not found, try [alternative]. If still not found,
return [default].
```

**Example**:
```
Extract the supplier code from the "Supplier Information" section.
If not present there, check for it in the header or footer.
If still not found, return "UNKNOWN".
```

#### Technique 4: Multi-Step Logic
```
First, identify [context]. Then, extract [field] from that context.
```

**Example**:
```
First, locate the "Billing Address" section. Then, extract the
street address from within that section, excluding the city,
state, and zip code.
```

### Common Pitfalls

**Pitfall 1: Overloading**
❌ Don't write a novel
```
Extract the invoice number which is a unique identifier for this invoice
and is used for tracking and reference purposes and appears at the top of
the document in the header section usually near the invoice date and is
formatted as a combination of letters and numbers...
```

✅ Be concise but complete
```
Extract the invoice number, typically at the top of the document near the date,
in format like "INV-2025-001" or similar.
```

**Pitfall 2: Contradicting Data Type**
❌ Mismatch between instruction and data type
```
Field Data Type: Number
Instruction: "Extract the phone number"
```
→ Phone number is not a mathematical number! Use String.

✅ Align instruction with data type
```
Field Data Type: String
Instruction: "Extract the phone number in any format present"
```

**Pitfall 3: Ambiguity**
❌ Multiple possible interpretations
```
Extract the date
```
→ Which date? Invoice date? Due date? Shipment date?

✅ Be specific
```
Extract the invoice date (when the invoice was issued), usually near
the invoice number in the header.
```

---

## Table Extraction Deep Dive

### How Table Extraction Works

#### Step 1: Table Detection

AI identifies table boundaries using:
- Grid lines (if present)
- Consistent spacing and alignment
- Repeated patterns (rows have similar structure)
- Header row indicators

#### Step 2: Header Matching

AI matches table headers to schema columns:

**Schema Columns**:
- Description
- Quantity
- Unit Price
- Total

**Document Headers**:
- "Product Description" → matches "Description"
- "Qty" → matches "Quantity"
- "Price per Unit" → matches "Unit Price"
- "Line Total" → matches "Total"

**Fuzzy Matching**: AI understands synonyms and variations

#### Step 3: Row Extraction

AI extracts each row, cell by cell:
- Detects row boundaries (horizontal lines or spacing)
- Associates cells with columns
- Handles merged cells
- Skips non-data rows (headers, footers, subtotals)

#### Step 4: Value Extraction

For each cell:
- Extract text
- Apply data type (Number, Currency, String, etc.)
- Calculate confidence score

### Handling Complex Tables

#### Scenario 1: Merged Cells

**Document**:
```
┌─────────────┬──────────┬────────┬────────┐
│ Description │ Quantity │  Price │  Total │
├─────────────┼──────────┼────────┼────────┤
│ Widget A    │    10    │ $5.00  │ $50.00 │
├─────────────┴──────────┴────────┼────────┤
│ Special handling fee             │ $10.00 │
├──────────────────────────────────┼────────┤
│ Grand Total                      │ $60.00 │
└──────────────────────────────────┴────────┘
```

**Solution**: Use processing instructions to skip merged rows
```
Table: Line Items

Extract only product line items, NOT fees, taxes, subtotals, or totals.
Each row should have a product description, quantity, unit price, and total.
Skip rows that span multiple columns or don't have all four values.
```

#### Scenario 2: Multi-Line Cells

**Document**:
```
┌────────────────────────┬──────────┬────────┐
│ Description            │ Quantity │  Price │
├────────────────────────┼──────────┼────────┤
│ Premium Widget         │    5     │ $20.00 │
│ Model: PW-2025         │          │        │
│ Color: Blue            │          │        │
├────────────────────────┼──────────┼────────┤
```

**Solution**: AI automatically concatenates multi-line content within a cell
```
Extracted Description: "Premium Widget Model: PW-2025 Color: Blue"
```

If you want just the first line:
```
Column: Description
Processing Instruction: "Extract only the main product name (first line)"
```

#### Scenario 3: Nested Tables

**Document**: Table within a table (rare)

**Solution**: Define separate tables in schema or extract as a single complex table

**Example**:
```
Main Table: Orders
├─ Order Number
├─ Order Date
└─ Items (nested)

Items Table:
├─ Product
├─ Quantity
└─ Price
```

Typically, flatten to one table:
```
Orders_And_Items Table:
├─ Order Number
├─ Order Date
├─ Item Product
├─ Item Quantity
└─ Item Price
```

#### Scenario 4: Tables Without Borders

**Document**: Data aligned in columns without grid lines

```
Product             Qty    Price     Total
Widget A            10     $5.00     $50.00
Widget B             5     $12.00    $60.00
```

**AI handles this**: Recognizes column alignment and spacing

**Tip**: Clear header row helps AI identify columns

### Table Processing Instructions

**Basic**:
```
Table: Line Items
No additional instructions needed for standard tables.
```

**Filtered Rows**:
```
Table: Line Items

Extract only the individual product rows.
Skip rows labeled "Subtotal", "Tax", "Shipping", "Total", or "Grand Total".
Each row should have a product code, description, quantity, and price.
```

**Column-Specific**:
```
Table: Line Items

Column: quantity
Extract the numeric quantity only, excluding units like "pcs", "kg", "lbs".

Column: unit_price
Extract the price per single unit, NOT the total price for the line.
```

---

## Instant Learning Internals

### How Instant Learning Works

#### Learning Cycle

```
1. User uploads document
         ↓
2. AI extracts data (initial model)
         ↓
3. User reviews and corrects errors
         ↓
4. User clicks "Confirm"  ← Triggers learning!
         ↓
5. Corrections are stored as training examples
         ↓
6. Model is fine-tuned with new examples
         ↓
7. Next document benefits from learning
```

### What Gets Learned

**Field-Level Corrections**:
- User changes "January 15" to "2025-01-15" → Model learns date format preference
- User corrects extraction from wrong table cell → Model learns spatial context

**Pattern Recognition**:
- After 3-5 corrections of same type, model recognizes the pattern
- Applies learning to similar fields in future documents

**Layout Understanding**:
- If a field is consistently in a specific location, model learns that preference
- Adapts to document variations within the schema

### When Learning Happens

**Triggers**:
- ✅ User confirms document (with or without corrections)
- ❌ User just edits and closes (learning does NOT happen)
- ❌ Auto-confirmed documents (no human review, no learning)

**Best Practice for Training**:
1. Disable auto-confirmation initially
2. Manually review and correct 10-20 documents
3. Click "Confirm" after each review (this triggers learning)
4. Re-enable auto-confirmation after accuracy improves

### Instant Learning vs. Traditional ML

| Aspect | Instant Learning | Traditional ML |
|--------|------------------|---------------|
| **Training Data** | User corrections (5-20 examples) | Hundreds of labeled documents |
| **Training Time** | Real-time (immediate) | Hours to days |
| **Training Process** | Automatic on confirmation | Manual training job |
| **Model Updates** | Continuous | Periodic retraining |
| **Expertise Required** | None (just review documents) | Data scientists |

### Maximizing Learning Effectiveness

**1. Consistent Corrections**:
- Always correct the same way
- Don't sometimes accept "Jan 15" and sometimes insist on "2025-01-15"

**2. Volume Matters**:
- More confirmed documents = better learning
- Aim for at least 10-20 confirmations before evaluating improvement

**3. Variety Helps**:
- Confirm documents with variations (different formats, layouts)
- Model learns to generalize

**4. Focus on Low-Confidence Fields**:
- Prioritize correcting fields with confidence < 70%
- High-confidence fields rarely need correction

---

## Confidence Scoring Algorithm

### How Confidence is Calculated

Confidence score (0-100%) is a composite of multiple factors:

```
Final Confidence = weighted_average(
  OCR_Quality_Score,
  Model_Certainty_Score,
  Pattern_Match_Score,
  Validation_Score,
  Historical_Accuracy_Score
)
```

### Component Scores

#### 1. OCR Quality Score

**Measures**: Text clarity and OCR confidence

**High Score** (90-100%):
- Clear, high-resolution text
- Standard fonts
- Good contrast

**Low Score** (0-50%):
- Blurry or pixelated
- Handwritten or unusual fonts
- Poor contrast (light text on light background)

#### 2. Model Certainty Score

**Measures**: AI model's confidence in its extraction

**High Score**:
- Clear field labels ("Invoice Number: 12345")
- Unambiguous values
- Strong context clues

**Low Score**:
- Ambiguous labels
- Multiple possible values
- Weak context

#### 3. Pattern Match Score

**Measures**: How well extracted value matches expected patterns

**Examples**:

Field: Invoice Number
Expected Pattern: `INV-NNNN`
Extracted: "INV-2025" → High score (100%)
Extracted: "2025" → Lower score (70%) - missing prefix

Field: Email
Expected Pattern: `user@domain.com`
Extracted: "john@company.com" → High (100%)
Extracted: "john@company" → Lower (60%) - missing TLD

#### 4. Validation Score

**Measures**: Data type validation success

**Examples**:

Field Data Type: Number
Extracted: "1234" → 100% (valid number)
Extracted: "1,234" → 95% (valid, minor formatting)
Extracted: "N/A" → 0% (not a number)

Field Data Type: Date
Extracted: "2025-01-15" → 100% (valid date)
Extracted: "2025-13-40" → 0% (invalid date)

#### 5. Historical Accuracy Score

**Measures**: Past performance of this field (via Instant Learning)

**High Score**:
- Field has been extracted correctly in past documents
- Few or no corrections needed historically

**Low Score**:
- Field frequently requires correction
- Model still learning this field

### Interpretation

| Confidence Range | Interpretation | Recommended Action |
|------------------|----------------|-------------------|
| **95-100%** | Extremely confident | Safe to auto-confirm |
| **85-94%** | Highly confident | Auto-confirm or light spot-check |
| **70-84%** | Confident | Review if critical field |
| **50-69%** | Moderate confidence | Always review |
| **Below 50%** | Low confidence | Review and likely correct |

---

## Multi-Language Processing

### Supported Languages

SAP Document AI supports 40+ languages including:
- **European**: English, German, French, Spanish, Italian, Portuguese, Dutch, Swedish, Danish, Norwegian, Finnish, etc.
- **Asian**: Chinese (Simplified & Traditional), Japanese, Korean, Thai, Vietnamese
- **Other**: Arabic, Hebrew, Turkish, Russian, Polish, Czech, Hungarian

### How Multi-Language Works

#### 1. Automatic Language Detection

AI automatically detects document language - no configuration needed.

**Example**:
```
Document in German:
"Rechnung Nr: 12345"
"Datum: 15. Januar 2025"
"Gesamtbetrag: €1.500,00"

Schema (defined in English):
Field: invoice_number
Field: invoice_date
Field: total_amount

→ AI extracts correctly despite language difference
```

#### 2. Language-Agnostic Processing Instructions

Processing instructions can be written in English even for non-English documents.

**Schema** (English):
```
Field: total_amount
Instruction: "Extract the final total amount"
```

**Documents**:
- English: "Total: $1,500.00" ✓
- German: "Gesamtbetrag: €1.500,00" ✓
- French: "Total: 1 500,00 €" ✓
- Spanish: "Total: $1.500,00" ✓

### Multi-Language Best Practices

**1. Use Generic Terminology**:
```
Good: "Extract the total amount"
Avoid: "Extract the 'Grand Total' field" (assumes English label)
```

**2. Don't Specify Exact Labels**:
```
Good: "Extract the invoice date, typically near the invoice number in the header"
Avoid: "Extract the date labeled 'Invoice Date'"
```

**3. Be Format-Agnostic**:
```
Good: "Extract the amount in any currency format"
Avoid: "Extract the amount in USD format with comma thousands separator"
```

**4. Handle Date Variations**:
Different languages format dates differently:
- US: 01/15/2025
- EU: 15/01/2025
- ISO: 2025-01-15
- German: 15. Januar 2025
- French: 15 janvier 2025

**Solution**: Use Date data type - AI automatically normalizes to ISO format

---

## Performance Optimization

### Extraction Performance

**Factors Affecting Speed**:

1. **Document Size**:
   - 1-page document: 5-15 seconds
   - 5-page document: 15-30 seconds
   - 20-page document: 1-2 minutes

2. **Image Quality**:
   - Clear PDF text: Faster
   - Scanned images: Slower (requires OCR)

3. **Schema Complexity**:
   - 10 fields: Fast
   - 50 fields: Moderate
   - Tables with many columns: Slower

4. **Processing Instructions**:
   - Simple: Fast
   - Complex conditional logic: Slightly slower

### Optimization Strategies

#### 1. Schema Design

**Before** (inefficient):
```
50 separate fields for each possible piece of data
```

**After** (optimized):
```
20 fields for must-have data only
Add more fields later if needed
```

**Impact**: 40% faster processing

#### 2. Document Preprocessing

**Optimize PDFs before upload**:
- Remove unnecessary pages (cover pages, blank pages)
- Ensure good resolution (300 DPI recommended)
- Convert scans to searchable PDFs if possible

#### 3. Batch Processing

**Instead of**:
```
For each document:
  Upload → Extract → Wait → Process
```

**Do**:
```
Upload all documents
Process asynchronously
Retrieve results in batch
```

**API Pattern**:
```javascript
// Upload batch
const jobs = await Promise.all(
  documents.map(doc => uploadDocument(doc))
);

// Poll for completion
const results = await waitForAll(jobs);
```

#### 4. Caching

**Cache**:
- Schema version IDs (don't look up every time)
- API tokens (reuse until expiry)
- Static configuration data

**Don't cache**:
- Extraction results (document-specific)
- Confidence scores

### Scalability

**For High-Volume Processing** (1000+ documents/day):

1. **Use Asynchronous APIs**:
   - Don't wait for each extraction
   - Process in batches
   - Poll or use webhooks for results

2. **Parallel Processing**:
   - Upload multiple documents simultaneously
   - API rate limits apply (check documentation)

3. **Load Balancing**:
   - Distribute requests over time
   - Avoid bursts (spread submissions)

4. **Monitoring**:
   - Track API usage
   - Monitor response times
   - Set up alerts for failures

---

## API Reference

### Authentication

**OAuth 2.0** with Client Credentials

```http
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
  "token_type": "bearer",
  "expires_in": 3600
}
```

Use token in subsequent requests:
```http
Authorization: Bearer eyJhbGc...
```

### Key Endpoints

#### 1. Upload Document for Extraction

```http
POST /document-information-extraction/v1/document/jobs
Headers:
  Authorization: Bearer <token>
  Content-Type: multipart/form-data

Body (form-data):
  file: <binary file>
  schemaId: <schema-version-id>
  options: {
    "autoConfirm": true,
    "confidenceThreshold": 0.65
  }
```

Response:
```json
{
  "id": "document-job-12345",
  "status": "PENDING",
  "schemaId": "schema-v1-abc123"
}
```

#### 2. Get Extraction Results

```http
GET /document-information-extraction/v1/document/jobs/{job-id}
Headers:
  Authorization: Bearer <token>
```

Response (while processing):
```json
{
  "id": "document-job-12345",
  "status": "PROCESSING",
  "progress": 45
}
```

Response (completed):
```json
{
  "id": "document-job-12345",
  "status": "DONE",
  "documentStatus": "CONFIRMED",
  "extraction": {
    "invoice_number": {
      "value": "INV-2025-001",
      "confidence": 0.95
    },
    "invoice_date": {
      "value": "2025-01-15",
      "confidence": 0.89
    },
    "total_amount": {
      "value": {
        "amount": 1250.00,
        "currency": "USD"
      },
      "confidence": 0.92
    }
  }
}
```

#### 3. Confirm Document

```http
POST /document-information-extraction/v1/document/jobs/{job-id}/confirm
Headers:
  Authorization: Bearer <token>
Content-Type: application/json

Body:
{
  "corrections": {
    "invoice_date": "2025-01-16"
  }
}
```

Response:
```json
{
  "id": "document-job-12345",
  "documentStatus": "CONFIRMED"
}
```

---

## Advanced Use Cases

### Use Case 1: Multi-Document Sets

**Scenario**: One transaction consists of multiple related documents (e.g., invoice + PO + receipt)

**Solution**:
1. Create schemas for each document type
2. Extract from each document separately
3. Use workflow to correlate and merge results
4. Store aggregated data

**Implementation**:
```
Workflow:
1. Classify each document
2. Extract based on type
3. Script Task: Correlate by reference number
4. Validate consistency (amounts match, etc.)
5. Store merged record
```

### Use Case 2: Hybrid Human-AI Review

**Scenario**: Some fields need AI extraction, others always need human input

**Solution**:
1. Extract what AI can handle
2. Present human review form with:
   - AI-extracted fields (editable)
   - Human-only fields (required input)
3. Combine before confirmation

**Example - Contract Review**:
- AI extracts: Parties, dates, amounts
- Human reviews: Legal clauses, special terms, risk assessment

### Use Case 3: Progressive Extraction

**Scenario**: Extract basic info first, then detailed info based on initial classification

**Solution**:
1. First extraction: Document type and key ID
2. Route based on type
3. Second extraction: Type-specific detailed schema
4. Combine results

**Example**:
```
Round 1: Classify as "Employment Contract"
Round 2: Extract detailed employment terms using specialized schema
```

### Use Case 4: Quality-Gated Processing

**Scenario**: Only process documents that meet quality standards

**Solution**:
1. Initial extraction
2. Check average confidence score
3. If < threshold, reject and request resubmission
4. If >= threshold, continue processing

**Implementation**:
```javascript
// After extraction
const avgConfidence = calculateAverageConfidence(extraction);

if (avgConfidence < 0.5) {
  sendEmail("Document quality too low. Please resubmit a clearer scan.");
  end();
} else {
  continueProcessing();
}
```

---

## Conclusion

You now have a deep technical understanding of SAP Document AI's inner workings. Use this knowledge to:

- Design optimal schemas
- Write effective processing instructions
- Troubleshoot extraction issues
- Build high-performance solutions
- Leverage advanced capabilities

**Next Steps**:
- Apply these concepts in your projects
- Experiment with advanced use cases
- Refer to Quick Reference for common patterns
- Use API reference for integration work

**Happy building!**
