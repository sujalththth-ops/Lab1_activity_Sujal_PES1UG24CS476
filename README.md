# Lab 1: Requirements Engineering & UML Use-Case Modelling

**Student:** Sujal (`PES1UG24CS476`)  
**Course:** Software Engineering — PES University, Dept. of CSE  
**Problem Statement #45:** Multi-Cloud Asset Cost Optimization Portal *(Developer Tools & IT Operations)*

---

## Problem Context
A FinOps analytics portal ingesting AWS, Azure, and GCP billing CSVs, identifying unattached storage volumes and idle compute instances (`< 5%` CPU utilization over 14 days), and dispatching budget breach alerts.

**Target Stakeholders / Actors:**
- **FinOps Analyst** *(Primary Actor)*
- **Cloud Administrator** *(Primary Actor)*
- **Cloud Billing Providers — AWS / Azure / GCP** *(External System Actor)*
- **Alert Notification Service — Email / Slack / Webhook** *(External System Actor)*

---

## Deliverables

| Deliverable | Description | File(s) |
|---|---|---|
| **1. Complete Requirements Table** | 5 Functional Requirements (`FR-001` to `FR-005`) and 2 Non-Functional Requirements (`NFR-001` & `NFR-002`) with ID, Type, Description, Priority, Measurable Pass/Fail Acceptance Criteria, Rationale, and Comments | [`Requirements_Table.docx`](./Requirements_Table.docx), [`Requirements_Table.pdf`](./Requirements_Table.pdf) |
| **2. UML Use-Case Diagram** | Models 4 actors, 5 primary use cases (`UC-01`–`UC-05`), and 3 included/extension use cases (`UC-06`–`UC-08`) with `«include»` and `«extend»` relationships inside the system boundary | [`UML_Use_Case_Diagram.pdf`](./UML_Use_Case_Diagram.pdf) |
| **3. Use-Case Flow Specification** | 1-page specification for core use case **`UC-01: Ingest Multi-Cloud Billing CSVs & Flag Idle Compute`** detailing Preconditions, Postconditions, Main Success Scenario, and Alternate Flow (`4a`) | [`Use_Case_Flow_Specification.docx`](./Use_Case_Flow_Specification.docx), [`Use_Case_Flow_Specification.pdf`](./Use_Case_Flow_Specification.pdf) |

---

## Requirements Summary
- **`FR-001` (High):** Ingest AWS/Azure/GCP billing CSVs, categorize costs by service & project tag, and highlight compute instances with `< 5%` CPU utilization over 14 days.
- **`FR-002` (High):** Identify unattached cloud storage volumes and compute projected monthly savings.
- **`FR-003` (High):** Configure monthly project budgets and dispatch automated breach alerts at `80%` (warning) and `100%` (critical).
- **`FR-004` (Medium):** Interactive multi-cloud cost dashboard with filtering by provider, service, project tag, and date range.
- **`FR-005` (Medium):** Remediation action tracking (`Decommission`, `Schedule Shutdown`, `Ignore`) with audit log and CSV/PDF savings report export.
- **`NFR-001` (High — Performance & Security):** Parse multi-gigabyte CSVs (up to `5 GB`) and refresh dashboards in `< 2 minutes`, enforcing TLS 1.3 and AES-256 encryption.
- **`NFR-002` (Medium — Reliability & Data Integrity):** Maintain `>= 99.9%` uptime and execute atomic rollback on malformed/interrupted CSV uploads.
