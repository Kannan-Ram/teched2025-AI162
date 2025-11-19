# AI162 - Get a hands-on experience with SAP Document AI
[![REUSE status](https://api.reuse.software/badge/github.com/SAP-samples/teched2025-AI162)](https://api.reuse.software/info/github.com/SAP-samples/teched2025-AI162)

## Description

Welcome to **AI162** - your comprehensive, hands-on learning journey into **SAP Document AI**! This repository contains everything you need to master intelligent document processing, from basic concepts to building production-ready solutions.

Whether you're attending SAP TechEd 2025, participating in a hackathon, or learning independently, this repository will take you from zero to hero in document automation using SAP's cutting-edge AI technology.

## What You're In For

### The Challenge
Every day, organizations process millions of documents - invoices, contracts, permits, forms, certificates. Manual data entry is slow, error-prone, and expensive. **You're about to learn how to automate this with AI.**

### What You'll Master

By the end of this learning journey, you'll be able to:

- ✅ **Extract data from any document type** using pre-built and custom schemas
- ✅ **Build intelligent workflows** that classify, route, and process documents automatically
- ✅ **Leverage generative AI** for flexible extraction without rigid templates
- ✅ **Train models** using Instant Learning to continuously improve accuracy
- ✅ **Integrate with SAP Build Process Automation** for end-to-end business processes
- ✅ **Design production-ready solutions** with confidence scoring and human-in-the-loop review
- ✅ **Build a complete NOC Validation Assistant** (hackathon project)

### The Technology

[SAP Document AI](https://www.sap.com/products/artificial-intelligence/ai-foundation-os/document-ai.html) is SAP's enterprise-grade intelligent document processing solution built on SAP Business Technology Platform (BTP). It combines:

- **Premium GenAI Extraction**: State-of-the-art language models for understanding complex documents
- **Instant Learning**: Adaptive AI that learns from your corrections in real-time
- **Flexible Schema Design**: Create custom extraction templates for any document type
- **Workflow Orchestration**: Multi-step processing with conditional logic
- **Enterprise Integration**: Seamless connectivity with SAP Build Process Automation and other SAP solutions


## Learning Path

### 🚀 Quick Start Guide

**New to Document AI?** Follow this path:
1. Read [CLAUDE.md](CLAUDE.md) - Learn how to use Claude Code as your learning companion
2. Start with [Exercise 0](exercises/ex0/) - Get access and familiarize yourself with the UI
3. Progress through Exercises 1-7 sequentially
4. Explore the comprehensive learning guides in the `learning/` folder
5. Build the NOC Validation Assistant (hackathon project)

**Already familiar?** Jump to specific topics:
- Custom schema design → [Exercise 5](exercises/ex5/)
- Instant Learning → [Exercise 6](exercises/ex6/)
- Workflows → [Exercise 7](exercises/ex7/)
- SBPA Integration → [learning/SBPA_INTEGRATION.md](learning/SBPA_INTEGRATION.md)

---

### 📚 Hands-On Exercises

**Progressive Learning Track** - Each exercise builds on previous knowledge:

#### [Exercise 0 - Getting Started](exercises/ex0/)
**Time: 10 minutes | Difficulty: Beginner**

Get access to SAP Document AI and download sample documents.
- [Access the SAP Document AI User Interface](exercises/ex0#access-the-sap-document-ai-user-interface)
- [Download Sample Documents](exercises/ex0#sample-documents)

**What you'll learn**: Environment setup, UI navigation, available document types

---

#### [Exercise 1 - Activate a Schema and Upload Your First Document](exercises/ex1/)
**Time: 15 minutes | Difficulty: Beginner**

Process your first document using SAP's pre-built schema for Company Registry Extracts.
- [Activate a Content Schema](exercises/ex1#exercise-11-sub-exercise-1-description)
- [Upload and Process a Document](exercises/ex1#exercise-12-sub-exercise-2-description)

**What you'll learn**: Schema activation, document upload, extraction review, confidence scores

**Key Concepts**: Schemas, Worklists, Document Status

---

#### [Exercise 2 - Configure a Schema](exercises/ex2/)
**Time: 15 minutes | Difficulty: Beginner**

Customize how extracted data appears in the UI.

**What you'll learn**: Display entities, Worklist configuration, Object Page headers

**Key Concepts**: UI customization, Field visibility, User experience design

---

#### [Exercise 3 - Add Custom Fields to Your Schema](exercises/ex3/)
**Time: 20 minutes | Difficulty: Intermediate**

Extend a pre-built schema with custom fields and processing instructions.

**What you'll learn**: Adding custom fields, Writing processing instructions, Conditional logic in extraction

**Key Concepts**: Custom fields, Processing instructions, GenAI prompting for extraction

**Real-world use case**: Adding a field to detect international shareholders in company documents

---

#### [Exercise 4 - Review Documents and Automate the Review](exercises/ex4/)
**Time: 20 minutes | Difficulty: Intermediate**

Learn the human-in-the-loop review process and configure auto-confirmation.

**What you'll learn**: Manual review and correction, Auto-confirmation based on confidence thresholds, Production readiness

**Key Concepts**: Confidence thresholds, Auto-confirmation, Document confirmation, STP (Straight-Through Processing)

---

#### [Exercise 5 - Create a Custom Schema from Scratch](exercises/ex5/)
**Time: 30 minutes | Difficulty: Intermediate**

Build a complete custom schema for Bill of Lading documents.

**What you'll learn**: Schema design from scratch, Creating groups, fields, and tables, Hierarchical data structures

**Key Concepts**: Custom schemas, Entity hierarchy, Table extraction, Parent-child relationships

**Real-world use case**: Processing logistics documents with complex table structures

---

#### [Exercise 6 - Use Instant Learning to Improve Accuracy](exercises/ex6/)
**Time: 25 minutes | Difficulty: Intermediate**

Train the AI model using your corrections to continuously improve extraction quality.

**What you'll learn**: Enabling Instant Learning, Training through corrections, Verifying learning results, Multi-language support

**Key Concepts**: Instant Learning, Model training, Feedback loops, Adaptive AI

**Real-world use case**: Improving extraction for documents with varying formats (English and French BoLs)

---

#### [Exercise 7 - Create a Document Workflow](exercises/ex7/)
**Time: 40 minutes | Difficulty: Advanced**

Build an intelligent workflow that classifies documents and routes them for type-specific extraction.

**What you'll learn**: Workflow design, Document classification, Conditional branching, Multi-step processing

**Key Concepts**: Workflows, Classification schemas, Branching logic, fetchValue() expressions

**Real-world use case**: Automated document routing based on type (Bill of Lading vs. Company Registry)

---

### 📖 Comprehensive Learning Guides

Beyond the exercises, we've created in-depth guides for mastering SAP Document AI:

#### [CLAUDE.md](CLAUDE.md) - Your AI Learning Companion
**Start here!** Learn how to use Claude Code to accelerate your learning, debug issues, and build solutions.

#### [learning/LEARNING_JOURNEY.md](learning/LEARNING_JOURNEY.md)
**Complete learning path** from fundamentals to advanced topics, with conceptual explanations, architecture diagrams, and best practices.

**Topics covered**:
- Document AI architecture and components
- Schema design principles
- Extraction techniques (template-based vs. GenAI)
- Confidence scoring and quality metrics
- Production deployment patterns

#### [learning/NOC_HACKATHON_GUIDE.md](learning/NOC_HACKATHON_GUIDE.md)
**Hackathon project guide** for building a complete NOC (No Objection Certificate) Validation Assistant.

**What you'll build**:
- Custom NOC extraction schema
- Rule-based validation logic
- SBPA approval workflow
- Complete end-to-end solution

**Perfect for**: Applying your learning to a real-world project, hackathon preparation, portfolio building

#### [learning/DOCUMENT_AI_DEEP_DIVE.md](learning/DOCUMENT_AI_DEEP_DIVE.md)
**Technical deep dive** into how SAP Document AI works under the hood.

**Topics covered**:
- GenAI/Premium extraction models
- Schema field types and data types
- Processing instructions best practices
- Table extraction algorithms
- Multi-language support
- Performance optimization

#### [learning/SBPA_INTEGRATION.md](learning/SBPA_INTEGRATION.md)
**Integration patterns** for connecting Document AI with SAP Build Process Automation.

**Topics covered**:
- SBPA trigger types
- Document AI API calls from SBPA
- Decision tables and business rules
- Human task integration
- Error handling patterns
- Synchronous vs. asynchronous processing

#### [learning/QUICK_REFERENCE.md](learning/QUICK_REFERENCE.md)
**Cheat sheet and troubleshooting guide** for quick lookup during development.

**Includes**:
- Common error messages and solutions
- Best practices checklist
- API reference
- Workflow expression syntax
- Processing instruction templates

---

## Prerequisites

### Required

- **SAP BTP Account** with access to SAP Document AI
  - Free trial available at [SAP BTP Free Tier](https://www.sap.com/products/technology-platform/pricing.html)
- **Web Browser** (Chrome, Edge, or Firefox recommended)
- **Basic understanding** of:
  - Document processing concepts
  - JSON data structures (helpful for schemas)
  - Basic programming concepts

### Recommended

- **VS Code** with Claude Code extension (for enhanced learning experience)
- **Git** for version control
- **SAP Build Process Automation** access (for Exercise 7 and hackathon project)
- **Familiarity with SAP BTP Cockpit** (helpful but not required)

### No Prior AI/ML Experience Required!

This course is designed for developers and business analysts with **no prior AI or machine learning experience**. We'll teach you everything you need to know.

---

## Sample Documents Included

The `exercises/documents/` folder contains real-world sample documents:

| Document Type | Files | Use Case |
|--------------|-------|----------|
| **Birth Certificates** | 2 samples | Personal document processing, identity verification |
| **Company Registry Extracts** | 1 sample (UK) | Corporate due diligence, KYC processes |
| **Bills of Lading** | 2 samples (EN, FR) | Logistics, supply chain automation |
| **Curriculum Vitae (CV)** | 1 sample | HR automation, candidate screening |
| **Statement of Work (SoW)** | 1 sample | Contract management, procurement |

These documents cover various complexities:
- Structured (forms with clear fields)
- Semi-structured (documents with sections and tables)
- Unstructured (free-text heavy documents)
- Multi-language (English and French)

---

## Repository Structure

```
teched2025-AI162/
│
├── README.md                          # You are here! Main overview
├── CLAUDE.md                          # Guide for using Claude Code
├── CONTRIBUTING.md                    # Contribution guidelines
│
├── exercises/                         # Hands-on exercises
│   ├── ex0/                          # Getting Started
│   ├── ex1/                          # Activate schema & upload document
│   ├── ex2/                          # Configure schema UI
│   ├── ex3/                          # Add custom fields
│   ├── ex4/                          # Review & automation
│   ├── ex5/                          # Create custom schema
│   ├── ex6/                          # Instant Learning
│   ├── ex7/                          # Document workflows
│   └── documents/                    # Sample PDF files
│       ├── Bill of Lading 1.pdf
│       ├── Bill of Lading 2 FR.pdf
│       ├── Company Registry Extract House of Companies UK.pdf
│       ├── birth certificate li.pdf
│       ├── birth certificate priya.pdf
│       ├── priya_cv.pdf
│       └── SoW.pdf
│
└── learning/                         # Comprehensive learning guides
    ├── LEARNING_JOURNEY.md           # Complete conceptual guide
    ├── NOC_HACKATHON_GUIDE.md        # Hackathon project walkthrough
    ├── DOCUMENT_AI_DEEP_DIVE.md      # Technical deep dive
    ├── SBPA_INTEGRATION.md           # Integration patterns
    └── QUICK_REFERENCE.md            # Cheat sheet & troubleshooting
```

---

## Learning Outcomes

### After Completing This Course, You Will Be Able To:

**Technical Skills**:
- Design and implement custom schemas for any document type
- Write effective processing instructions for GenAI extraction
- Configure confidence thresholds and auto-confirmation rules
- Build multi-step workflows with classification and routing
- Integrate Document AI with SAP Build Process Automation
- Use Instant Learning to continuously improve extraction quality
- Handle complex table extraction and hierarchical data
- Work with multi-language documents

**Practical Applications**:
- Automate invoice processing for accounts payable
- Extract data from contracts and legal documents
- Process logistics documents (bills of lading, customs forms)
- Automate HR document processing (CVs, certificates)
- Build approval workflows for permit applications
- Implement KYC/compliance document verification
- Create document classification and routing systems

**Best Practices**:
- Production-ready schema design patterns
- Error handling and quality assurance
- Human-in-the-loop review workflows
- Performance optimization techniques
- Security and compliance considerations

---

## How to Get Started

### Option 1: TechEd Workshop Participant

1. Attend the AI162 session at SAP TechEd 2025
2. Use the shared SAP Document AI environment provided by the moderator
3. Follow along with the exercises
4. Ask questions and collaborate with other participants

### Option 2: Self-Paced Learning

1. **Set up your environment**:
   - Get an SAP BTP account (free trial available)
   - Subscribe to SAP Document AI service
   - Access the Document AI UI

2. **Clone this repository**:
   ```bash
   git clone https://github.com/Kannan-Ram/teched2025-AI162.git
   cd teched2025-AI162
   ```

3. **Start learning**:
   - Read [CLAUDE.md](CLAUDE.md) if using VS Code + Claude Code
   - Begin with [Exercise 0](exercises/ex0/)
   - Progress through exercises sequentially
   - Explore learning guides in `learning/` folder

4. **Get help**:
   - Use Claude Code as your learning companion
   - Check [learning/QUICK_REFERENCE.md](learning/QUICK_REFERENCE.md) for troubleshooting
   - Open issues in this repository

### Option 3: Hackathon Preparation

1. Complete Exercises 1-7 to build foundational skills
2. Read [learning/NOC_HACKATHON_GUIDE.md](learning/NOC_HACKATHON_GUIDE.md)
3. Build the NOC Validation Assistant end-to-end
4. Customize and extend for your specific use case

---

## Estimated Time Investment

| Track | Time Required | Recommended Pace |
|-------|--------------|------------------|
| **Quick Overview** | 2-3 hours | Exercises 0, 1, 5 only |
| **Core Learning** | 6-8 hours | All exercises (0-7) |
| **Complete Mastery** | 15-20 hours | Exercises + all learning guides |
| **Hackathon Project** | 20-30 hours | Everything + NOC assistant build |

**Recommended Schedule**:
- **Day 1 (2-3 hours)**: Exercises 0-3 + LEARNING_JOURNEY fundamentals
- **Day 2 (2-3 hours)**: Exercises 4-5 + DOCUMENT_AI_DEEP_DIVE
- **Day 3 (2-3 hours)**: Exercises 6-7 + workflows
- **Day 4-5 (8-12 hours)**: Hackathon project build

---

## Success Stories & Use Cases

### Real-World Applications

**Finance & Accounting**:
- Automated invoice processing (80% STP rate)
- Purchase order matching
- Expense report validation

**Logistics & Supply Chain**:
- Bill of lading data extraction
- Customs declaration processing
- Delivery note automation

**Human Resources**:
- CV screening and data extraction
- Certificate verification
- Onboarding document processing

**Legal & Compliance**:
- Contract data extraction
- KYC document processing
- Regulatory filing automation

**Real Estate & Construction**:
- Permit application processing (the NOC use case!)
- Lease agreement extraction
- Property document management

---

## Tips for Success

### Learning Tips

1. **Hands-on Practice**: Don't just read - actually do each exercise
2. **Experiment**: Try variations of the exercises with different documents
3. **Use Claude Code**: Leverage AI assistance for faster learning
4. **Take Notes**: Document your learnings and "aha!" moments
5. **Build Real Projects**: Apply concepts to your actual business problems

### Common Pitfalls to Avoid

- ❌ Skipping exercises - each builds on the previous
- ❌ Not reading processing instruction best practices
- ❌ Ignoring confidence scores during testing
- ❌ Over-complicating schema design initially
- ❌ Not using Instant Learning to improve results

### Best Practices

- ✅ Start simple, then add complexity
- ✅ Test with multiple document variations
- ✅ Write clear, specific processing instructions
- ✅ Use groups to organize related fields
- ✅ Always review confidence scores
- ✅ Iterate based on actual extraction results

---

## Additional Resources

### SAP Documentation

- [SAP Document AI Help Portal](https://help.sap.com/docs/document-information-extraction)
- [SAP Build Process Automation Documentation](https://help.sap.com/docs/build-process-automation)
- [SAP BTP Documentation](https://help.sap.com/docs/btp)
- [SAP API Business Hub - Document AI APIs](https://api.sap.com/)

### SAP Community

- [SAP Document AI Community](https://community.sap.com/)
- [SAP Build Community](https://community.sap.com/topics/build)
- [SAP BTP Community](https://community.sap.com/topics/business-technology-platform)

### Learning Resources

- [SAP Learning Hub](https://learning.sap.com/)
- [SAP Discovery Center](https://discovery-center.cloud.sap/)
- [SAP YouTube Channel](https://www.youtube.com/user/SAP)

---

## Feedback & Support

### During TechEd 2025

- Ask questions during the live session
- Connect with SAP experts at the booth
- Join the community discussions

### After TechEd / Self-Paced Learning

- **Issues**: Report problems or ask questions via [GitHub Issues](../../issues)
- **Discussions**: Share ideas and solutions in [GitHub Discussions](../../discussions)
- **Community**: Join SAP Community for broader discussions
- **Claude Code**: Use your AI learning companion for real-time help

---

## What's Next After This Course?

### Continue Your Learning Journey

1. **Explore Advanced Topics**:
   - Custom machine learning models
   - Advanced workflow patterns
   - API integration and automation

2. **Build Production Solutions**:
   - Design enterprise-scale document processing systems
   - Implement monitoring and analytics
   - Set up CI/CD for schema deployments

3. **Expand Your SAP Skills**:
   - SAP Build Apps (UI for your workflows)
   - SAP Integration Suite (connect to external systems)
   - SAP AI Core (custom ML models)

4. **Get Certified**:
   - Explore SAP certification paths
   - Build a portfolio of projects
   - Share your expertise with the community

---

## Contributing
Please read the [CONTRIBUTING.md](./CONTRIBUTING.md) to understand the contribution guidelines.

## Code of Conduct
Please read the [SAP Open Source Code of Conduct](https://github.com/SAP-samples/.github/blob/main/CODE_OF_CONDUCT.md).

## How to obtain support

Support for the content in this repository is available during the actual time of the online session for which this content has been designed. Otherwise, you may request support via the [Issues](../../issues) tab.

---

## Ready to Transform Document Processing?

You're about to embark on a journey that will change how you think about document automation. From tedious manual data entry to intelligent, AI-powered extraction - you'll gain the skills to build real solutions that save time, reduce errors, and unlock business value.

**Start your journey now**: [Exercise 0 - Getting Started](exercises/ex0/)

**Need help?**: Read [CLAUDE.md](CLAUDE.md) to learn how to use Claude Code as your learning companion

**Want to build something amazing?**: Jump to [NOC Hackathon Guide](learning/NOC_HACKATHON_GUIDE.md)

---

### Share Your Success

Built something cool with SAP Document AI? We'd love to hear about it!
- Share on SAP Community
- Submit a pull request with your use case
- Open a discussion to help others learn

### Stay Connected

- Follow SAP on [Twitter/X](https://twitter.com/SAP)
- Join [SAP Community](https://community.sap.com/)
- Subscribe to [SAP YouTube](https://www.youtube.com/user/SAP)

---

## License
Copyright (c) 2025 SAP SE or an SAP affiliate company. All rights reserved. This project is licensed under the Apache Software License, version 2.0 except as noted otherwise in the [LICENSE](LICENSES/Apache-2.0.txt) file.

---

**Happy Learning! Let's build the future of intelligent document processing together.**
