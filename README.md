# AI Invoice Processing — Microsoft Power Platform

An end-to-end AI-driven automation solution that replaces manual invoice data extraction across bank financial operations, built using Microsoft Power Automate, Power Apps, and AI Builder.

## Problem

Financial operations teams were manually extracting data from invoices — a slow, error-prone process that consumed significant analyst time and introduced inconsistencies across reporting workflows.

## Solution

Designed and deployed an automated invoice processing pipeline using the Microsoft Power Platform:

- **AI Builder** — Trained a document processing model to extract key fields (vendor name, invoice number, amounts, dates, line items) from scanned and digital invoices with 90% processing accuracy
- **Power Automate** — Built multi-step workflows that trigger on invoice receipt, pass documents through AI Builder for extraction, validate extracted data against business rules, and route results for approval or exception handling
- **Power Apps** — Created a front-end interface for operations staff to review flagged invoices, correct extraction errors, and approve processed batches
- **SQL integration** — Extracted data is written to a SQL database for downstream reporting and reconciliation

## Architecture

```
Invoice received (email/upload)
        │
        ▼
  Power Automate Flow
        │
        ▼
  AI Builder — Document Processing Model
  (field extraction: vendor, amount, date, line items)
        │
        ├── Confidence > threshold ──▶ Auto-approved → SQL Database
        │
        └── Confidence < threshold ──▶ Power Apps Review UI → Manual check → SQL Database
                                                │
                                                ▼
                                        Feedback loop to retrain model
```

## Results

| Metric | Before | After |
|--------|--------|-------|
| Processing accuracy | ~70% (manual) | **90%** (AI-assisted) |
| Manual effort | ~4 hours/day | **< 1 hour/day** |
| Processing turnaround | 2–3 days | **Same day** |
| Error rate on key fields | ~15% | **< 5%** |

## Process

1. **Requirements gathering** — Worked with business stakeholders to map current-state manual workflows, identify pain points, and define success criteria
2. **Future-state design** — Designed the target automated workflow, including exception handling paths and approval routing
3. **AI model configuration** — Trained AI Builder document processing models on a sample set of real invoices, iterating on field definitions and confidence thresholds
4. **Workflow development** — Built Power Automate flows integrating email triggers, AI Builder processing, conditional routing, and SQL write-back
5. **Front-end development** — Created a Power Apps interface for exception handling and batch review
6. **Documentation** — Documented workflow logic, data mappings, and business rules for continuity and maintenance

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Workflow automation | Microsoft Power Automate |
| Front-end interface | Microsoft Power Apps |
| AI document processing | Microsoft AI Builder |
| Data storage | SQL Server |
| Infrastructure | RHEL (on-premise hosting) |

## Key Learnings

- AI Builder's document processing models require iterative training — initial accuracy was ~75%, reaching 90% after three rounds of retraining with corrected samples
- Exception handling design is critical; approximately 10% of invoices consistently fall below the confidence threshold and need human review
- Business stakeholder involvement in requirements gathering directly impacted adoption; the Power Apps review interface was redesigned twice based on user feedback

## Why This Isn't a Code Repository

Unlike Python or cloud-based projects, Power Platform solutions are built within Microsoft's low-code environment and don't produce traditional source code files. This repository serves as a **project case study and documentation**, demonstrating the architecture, process, and results of the solution. The actual Power Automate flows and Power Apps configurations live within the Microsoft 365 tenant.

---

**Author:** Adwait Sawant  
**Contact:** adwait191@gmail.com · [LinkedIn](https://www.linkedin.com/in/adwaitsawant/) · [GitHub](https://github.com/dragonemperor123)
