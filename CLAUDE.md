# Working with SAP Document AI using Claude Code

Welcome to the AI162 learning repository! This guide explains how to use **Claude Code** (me!) to help you learn, build, and experiment with SAP Document AI and SAP Build Process Automation.

## Table of Contents

- [Getting Started](#getting-started)
- [How to Use This Repository with Claude](#how-to-use-this-repository-with-claude)
- [Local Setup in VS Code](#local-setup-in-vs-code)
- [Asking Claude for Help](#asking-claude-for-help)
- [Recommended Prompts](#recommended-prompts)
- [Troubleshooting with Claude](#troubleshooting-with-claude)
- [Example Workflows](#example-workflows)

---

## Getting Started

This repository contains hands-on exercises for learning SAP Document AI, a cloud-based intelligent document processing service that uses AI to extract structured data from documents.

### What You'll Learn

1. **Document AI Fundamentals**: Schemas, extraction, and confidence scores
2. **Schema Design**: Creating custom schemas for your document types
3. **Premium/GenAI Extraction**: Leveraging generative AI for flexible extraction
4. **Instant Learning**: Improving accuracy through feedback loops
5. **Workflows**: Orchestrating multi-step document processing
6. **SBPA Integration**: Building end-to-end automation workflows

---

## How to Use This Repository with Claude

I'm Claude Code, and I'm here to help you throughout your learning journey. Here's how we can work together:

### 1. Understanding Concepts

Ask me to explain any SAP Document AI concept:

```
"Explain how Instant Learning works in SAP Document AI"
"What's the difference between a schema field and a schema group?"
"How do confidence thresholds affect auto-confirmation?"
```

### 2. Code Generation and Schema Design

I can help you design schemas, create processing instructions, and build workflows:

```
"Help me design a schema for extracting data from invoices"
"Generate processing instructions for a date field that should handle multiple formats"
"Create a workflow that routes documents based on their classification"
```

### 3. Debugging and Troubleshooting

When things don't work as expected:

```
"My extraction is getting low confidence scores - what should I check?"
"The table extraction is missing rows - how can I improve it?"
"My workflow condition isn't branching correctly - help me debug"
```

### 4. Building Custom Solutions

For your hackathon or project:

```
"Help me build a NOC validation schema that extracts applicant info and property details"
"Create SBPA integration code for calling Document AI APIs"
"Design a decision table for validating extracted NOC data"
```

---

## Local Setup in VS Code

### Prerequisites

1. **VS Code** with Claude Code extension installed
2. **Git** for version control
3. **SAP BTP Account** with Document AI and SBPA entitlements
4. **Node.js** (optional, for running automation scripts)

### Initial Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Kannan-Ram/teched2025-AI162.git
   cd teched2025-AI162
   ```

2. **Open in VS Code**:
   ```bash
   code .
   ```

3. **Activate Claude Code**:
   - Open the Command Palette (Cmd/Ctrl + Shift + P)
   - Type "Claude Code" and start a session
   - I'll be ready to help!

### Repository Structure

```
teched2025-AI162/
├── exercises/           # Hands-on exercises (ex0 - ex7)
│   ├── documents/      # Sample PDF documents
│   └── ex*/            # Individual exercise folders with READMEs
├── learning/           # Comprehensive learning guides (created by Claude)
│   ├── LEARNING_JOURNEY.md
│   ├── NOC_HACKATHON_GUIDE.md
│   ├── DOCUMENT_AI_DEEP_DIVE.md
│   ├── SBPA_INTEGRATION.md
│   └── QUICK_REFERENCE.md
├── CLAUDE.md           # This file - how to work with Claude
└── README.md           # Main repository overview
```

---

## Asking Claude for Help

### Best Practices

**Be Specific**: The more context you provide, the better I can help.

Good:
```
"I'm working on Exercise 5. I created a Bill of Lading schema with a table for
carrier information, but the Material No field isn't extracting correctly.
The values are appearing in the Description field instead."
```

Not as helpful:
```
"My schema doesn't work"
```

**Share What You've Tried**: This helps me understand your thought process.

```
"I tried adding processing instructions to the Material No field telling it to
extract alphanumeric codes like 'X-1316', but it's still not working. Here's
what I wrote: [paste instructions]"
```

**Ask for Explanations**: Understanding why something works helps you learn.

```
"Can you explain why we need to deactivate a schema before editing it?"
"What's happening behind the scenes when I use Instant Learning?"
```

---

## Recommended Prompts

### For Learning Exercises

**Starting an Exercise**:
```
"I'm about to start Exercise 3. Can you give me an overview of what I'll learn
and any key concepts I should understand first?"
```

**Understanding Results**:
```
"I just uploaded a document and got these extraction results: [paste results].
Can you help me understand the confidence scores and what they mean?"
```

**Schema Design Help**:
```
"I want to add a custom field that determines if a document requires urgent
processing based on keywords in the text. How should I design this?"
```

### For the NOC Hackathon

**Project Planning**:
```
"Help me plan the NOC Validation Assistant project. What schemas do I need,
what fields should I extract, and how should I structure the workflow?"
```

**Schema Design**:
```
"Design a schema for NOC request documents that extracts:
- Applicant details (name, ID, address)
- Property information (address, type, size)
- Request type and urgency
- Supporting documents checklist"
```

**Validation Rules**:
```
"Create processing instructions for a field that validates if the applicant's
address matches the property address for owner-occupied applications"
```

**SBPA Integration**:
```
"Show me how to create an SBPA process that:
1. Receives a NOC PDF
2. Calls Document AI for extraction
3. Validates the extracted data
4. Routes to approval or rejection based on rules"
```

### For Deep Technical Understanding

**Architecture Questions**:
```
"Explain the architecture of SAP Document AI and how it integrates with SAP BTP"
"How does the GenAI/Premium extraction model differ from template-based extraction?"
```

**Best Practices**:
```
"What are best practices for structuring complex schemas with nested groups and tables?"
"How should I design processing instructions for fields that might appear in different formats?"
```

**Performance Optimization**:
```
"My document processing is slow. What can I optimize?"
"How do I balance extraction accuracy with processing speed?"
```

---

## Troubleshooting with Claude

### Common Issues and How to Ask for Help

#### Low Confidence Scores

**What to share**:
```
"I'm getting confidence scores below 50% for the 'Invoice Date' field.
The documents are in various formats (MM/DD/YYYY, DD-MM-YYYY, spelled out).
Here's my current field configuration: [paste config]"
```

**I'll help with**:
- Improving processing instructions
- Adjusting field data types
- Using Instant Learning effectively

#### Incorrect Extraction

**What to share**:
```
"The system is extracting the shipping address instead of the billing address
for the 'Customer Address' field. Here are the processing instructions I'm using:
[paste instructions]. Here's what the document looks like: [describe layout]"
```

**I'll help with**:
- More precise processing instructions
- Using contextual hints
- Leveraging visual layout understanding

#### Table Extraction Problems

**What to share**:
```
"My line items table is only extracting the first 3 rows, but the document has
10 rows. Here's my table structure: [describe columns and setup]"
```

**I'll help with**:
- Table detection improvements
- Column mapping strategies
- Handling complex table layouts

#### Workflow Branching Issues

**What to share**:
```
"My workflow condition isn't working. I'm trying to branch based on document_type,
but it always goes to the default branch. Here's my condition expression:
[paste expression]"
```

**I'll help with**:
- Debugging workflow expressions
- Understanding step references
- Proper syntax for fetchValue()

---

## Example Workflows

### Workflow 1: Learning an Exercise

**You**: "I want to learn about custom schemas. Which exercise should I do?"

**Me**: "Start with Exercise 5! It teaches you how to create a custom schema for Bill of Lading documents. You'll learn about:
- Creating groups, fields, and tables
- Structuring hierarchical data
- Activating and testing your schema

Would you like me to walk you through it step by step, or would you prefer an overview first?"

**You**: "Give me an overview, then help me if I get stuck."

**Me**: [Provides overview and waits for questions]

### Workflow 2: Debugging Together

**You**: "I'm stuck on Exercise 6. I corrected the Package Count field, but when I upload a new document, it's still empty."

**Me**: "Let's debug this step by step:

1. First, verify Instant Learning is activated in Settings > Manage Configuration > Learning
2. Did you click 'Confirm' after making the correction? (Just editing doesn't train the model)
3. Try uploading the same document again - Instant Learning works best with similar layouts
4. Check if the field has adequate processing instructions

Which of these might be the issue?"

**You**: "Oh! I didn't click Confirm, just edited and closed the document."

**Me**: "That's it! Corrections are only learned when you confirm the document. Go back, edit, make your corrections, and click 'Confirm'. Then try uploading again. The model should now learn from your feedback."

### Workflow 3: Building a Custom Solution

**You**: "Help me build a schema for extracting data from construction permits. They include project details, contractor info, and cost breakdowns."

**Me**: "Great use case! Let's design this schema together. I'll need some information:

1. What's the typical layout of these permits? (sections, tables, etc.)
2. What are the must-have fields you need to extract?
3. Are there any validation rules? (e.g., cost must be > 0, contractor must be licensed)
4. How consistent is the format across different permits?

Based on your answers, I'll create a complete schema structure with processing instructions."

**You**: [Provides details]

**Me**: [Creates detailed schema design with code, explanations, and best practices]

---

## Advanced Usage Patterns

### Schema Design Session

Start a focused session on schema design:

```
"Let's design a schema for [document type]. I'll share examples, and you help
me identify the optimal structure, field types, and processing instructions."
```

### Code Review and Optimization

```
"Review my schema configuration and suggest improvements for accuracy and performance:
[paste schema JSON or describe structure]"
```

### Learning Path Guidance

```
"I'm new to Document AI. Create a personalized learning path for me based on my
goal: [describe your goal, e.g., 'automate invoice processing for my company']"
```

### Comparative Analysis

```
"Compare these two approaches for [specific task] and recommend which one is better
for my use case: [describe use case]"
```

---

## Tips for Maximum Productivity

### 1. Iterate with Me

Don't try to build the perfect schema in one shot. Let's iterate:

```
"Here's my first draft schema for NOC requests. Let's review and improve it together."
```

### 2. Learn by Doing

Ask me to guide you through exercises hands-on:

```
"Walk me through Exercise 3 step by step. I'll tell you what I see, and you
explain what's happening and why."
```

### 3. Connect Concepts

Help reinforce learning by connecting concepts:

```
"How does Instant Learning from Exercise 6 relate to the auto-confirmation settings
I learned in Exercise 4?"
```

### 4. Prepare for Real Projects

Use the hackathon guide as practice:

```
"I want to build the NOC Validation Assistant as practice before implementing a
real solution at work. Guide me through the entire process."
```

### 5. Save Your Work

Ask me to document your solutions:

```
"Create a summary document of the schema I just built, including the structure,
processing instructions, and key learnings."
```

---

## Getting Help with SAP BTP Setup

While I can't directly access your SAP BTP account, I can help you:

### 1. Understand Prerequisites

```
"What SAP BTP services and entitlements do I need for Document AI and SBPA?"
```

### 2. Troubleshoot Access Issues

```
"I can't access the Document AI UI. What should I check?"
```

### 3. Navigate the SAP BTP Cockpit

```
"Guide me through finding my Document AI service instance in SAP BTP Cockpit"
```

### 4. API and Integration Setup

```
"Show me how to get my Document AI API credentials for use in SBPA"
```

---

## Quick Command Reference

### Common Requests

| What You Want | What to Ask |
|--------------|-------------|
| Explain a concept | "Explain [concept] in simple terms" |
| Design a schema | "Help me design a schema for [document type] with fields: [list]" |
| Debug an issue | "I'm seeing [problem]. Here's what I tried: [details]" |
| Generate code | "Generate [code type] for [purpose]" |
| Review work | "Review my [schema/workflow/config] and suggest improvements" |
| Learn best practices | "What are best practices for [topic]?" |
| Compare options | "Should I use [option A] or [option B] for [use case]?" |
| Create documentation | "Document my [solution/schema/workflow] with explanations" |

---

## Learning Resources Generated by Claude

I've created comprehensive guides in the `learning/` folder:

1. **LEARNING_JOURNEY.md**: Complete learning path from basics to advanced
2. **NOC_HACKATHON_GUIDE.md**: Hackathon project guide for NOC Validation
3. **DOCUMENT_AI_DEEP_DIVE.md**: Technical deep dive into Document AI
4. **SBPA_INTEGRATION.md**: Integration patterns and best practices
5. **QUICK_REFERENCE.md**: Cheat sheet and troubleshooting guide

Ask me to explain or expand on anything in these guides!

---

## Hackathon Mode

Starting a hackathon project? Use this template:

```
"I'm starting the NOC Validation Assistant hackathon project. Let's work together:

1. First, help me understand the requirements and architecture
2. Then, guide me through designing the schema
3. Next, help me build the SBPA workflow
4. Finally, assist with testing and refinement

Let's start with #1. Give me a comprehensive overview."
```

I'll guide you through each phase with detailed explanations, code examples, and best practices.

---

## Feedback and Continuous Improvement

As you work through exercises and projects:

**Share What Works**:
```
"The schema design approach you suggested worked perfectly! Can you explain
why it's more effective than my original approach?"
```

**Share What Doesn't**:
```
"I tried your suggestion for [X], but I'm getting [result]. Let's troubleshoot together."
```

**Ask for Alternatives**:
```
"This solution works, but is there a better/faster/more maintainable way?"
```

---

## Let's Get Started!

Ready to learn SAP Document AI? Here are some great first questions:

```
"Give me an overview of the SAP Document AI learning journey in this repository"
"I'm completely new to Document AI. Where should I start?"
"I want to build the NOC Validation Assistant. What do I need to know first?"
"Walk me through Exercise 1 step by step"
```

I'm here to help you succeed. Let's build something amazing together!

---

## Additional Resources

- **SAP Document AI Documentation**: https://help.sap.com/docs/document-information-extraction
- **SAP Build Process Automation**: https://help.sap.com/docs/build-process-automation
- **SAP BTP Free Tier**: https://www.sap.com/products/technology-platform/pricing.html
- **Exercise Materials**: `/exercises/` folder in this repository
- **Sample Documents**: `/exercises/documents/` folder

---

**Remember**: I'm here to help you learn, build, and succeed. Don't hesitate to ask questions, request clarifications, or explore creative solutions. Happy learning!
