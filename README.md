# Air Data Validation Module (ADVM)
### DO-178C DAL C - Software Portfolio Project

A software-only implementation of an Air Data Validation Module, developed
following a DO-178C Design Assurance Level C lifecycle. The module validates
pitot-static sensor inputs across three redundant channels and outputs a
consolidated validity status (VALID / DISAGREE / FAULT).

This repository demonstrates a complete DO-178C software lifecycle from
planning through closure, suitable for review by aerospace employers and
DER-adjacent stakeholders.

---

## Quick Start

**Requirements:** GCC 12+, Make, CUnit, lcov

```bash
git clone https://github.com/abcwarrior/advm-do178c.git
cd advm-do178c
make
make test
make coverage
```

Coverage report is generated at `coverage_html/index.html`.

---

## Project Overview

| Property | Value |
|---|---|
| Function | Pitot-static sensor disagreement detection and validity flagging |
| DAL Level | C (Major failure condition per ARP4761 FHA) |
| Language | C (ISO C99, MISRA-C:2012) |
| Test Framework | CUnit 2.1 |
| Coverage Tool | gcov / lcov |
| Inputs | Calibrated airspeed (3 ch), pressure altitude (3 ch) |
| Outputs | `advm_status_t` — VALID, DISAGREE, or FAULT |
| Update Rate | 10 Hz (100 ms cycle) |

---

## Document Index

All lifecycle documents are located in numbered directories matching the
DO-178C development sequence. Status reflects current progress.

### Phase 1 — Plans

| # | Document | File | DO-178C Ref | Status |
|---|---|---|---|---|
| 1 | Plan for Software Aspects of Certification (PSAC) | `00_plans/PSAC_v1.0.md` | Table A-1 | In Progress |
| 2 | Software Development Plan (SDP) | `00_plans/SDP_v1.0.md` | Table A-1 | In Progress |
| 3 | Software Verification Plan (SVP) | `00_plans/SVP_v1.0.md` | Table A-1 | In Progress |
| 4 | Software Configuration Management Plan (SCMP) | `00_plans/SCMP_v1.0.md` | Table A-1 | In Progress |
| 5 | Software Quality Assurance Plan (SQAP) | `00_plans/SQAP_v1.0.md` | Table A-1 | In Progress |

### Phase 2 — Standards

| # | Document | File | DO-178C Ref | Status |
|---|---|---|---|---|
| 6 | Software Requirements Standards (SRS) | `01_standards/Software_Requirements_Standards.md` | Table A-2 | ⬜ Not Started |
| 7 | Software Code Standards | `01_standards/Software_Code_Standards.md` | Table A-2 | ⬜ Not Started |

### Phase 3 — Requirements

| # | Document | File | DO-178C Ref | Status |
|---|---|---|---|---|
| 8 | High-Level Requirements (HLR) | `02_requirements/HLR_ADVM_v1.0.md` | Table A-3 | ⬜ Not Started |
| 9 | Low-Level Requirements (LLR) | `02_requirements/LLR_ADVM_v1.0.md` | Table A-4 | ⬜ Not Started |

### Phase 4 — Design

| # | Document | File | DO-178C Ref | Status |
|---|---|---|---|---|
| 10 | Software Design Description (SDD) | `03_design/SDD_ADVM_v1.0.md` | Table A-4 | ⬜ Not Started |

### Phase 5 — Source Code

| # | Item | File | DO-178C Ref | Status |
|---|---|---|---|---|
| 11 | Core module | `04_source/advm_core.c` | Table A-5 | ⬜ Not Started |
| — | Header | `04_source/advm_core.h` | Table A-5 | ⬜ Not Started |
| — | Type definitions | `04_source/advm_types.h` | Table A-5 | ⬜ Not Started |

### Phase 6 — Verification

| # | Document | File | DO-178C Ref | Status |
|---|---|---|---|---|
| 12 | SW Verification Cases & Procedures (SVCP) | `05_verification/SVCP_ADVM_v1.0.md` | Table A-6 | ⬜ Not Started |
| 13 | SW Verification Results (SVR) | `05_verification/SVR_ADVM_v1.0.md` | Table A-7 | ⬜ Not Started |
| 14 | Structural Coverage Analysis Report | `05_verification/Coverage_Analysis_Report.md` | Table A-7 | ⬜ Not Started |

### Phase 7 — Traceability

| # | Document | File | DO-178C Ref | Status |
|---|---|---|---|---|
| 15 | Traceability Matrix | `06_traceability/Traceability_Matrix.md` | A-3 through A-7 | ⬜ Not Started |

### Phase 8 — Configuration & Quality

| # | Document | File | DO-178C Ref | Status |
|---|---|---|---|---|
| 16 | Software Configuration Index (SCI) | `07_configuration/Software_Configuration_Index.md` | Table A-8 | ⬜ Not Started |
| 17 | Software Quality Assurance Log | `07_configuration/SQA_Log.md` | Table A-9 | ⬜ Not Started |
| 18 | Problem Reports | `07_configuration/Problem_Reports/` | Section 11 | ⬜ Not Started |

### Phase 9 — Closure

| # | Document | File | DO-178C Ref | Status |
|---|---|---|---|---|
| 19 | Software Accomplishment Summary (SAS) | `08_closure/Software_Accomplishment_Summary.md` | Table A-10 | ⬜ Not Started |

---

## Repository Structure

```
advm-do178c/
├── 00_plans/               # PSAC, SDP, SVP, SCMP, SQAP
├── 01_standards/           # Requirements and code standards
├── 02_requirements/        # HLR and LLR documents
├── 03_design/              # Software Design Description
├── 04_source/              # C source code (MISRA-C:2012)
├── 05_verification/        # SVCP, SVR, coverage report
├── 06_traceability/        # Bidirectional traceability matrix
├── 07_configuration/       # SCI, SQA log, problem reports
│   └── Problem_Reports/
└── 08_closure/             # Software Accomplishment Summary
```

---

## Traceability Summary

Every artifact in this repository is traceable. The chain runs in both directions:

```
System Requirement → HLR → LLR → Source Code → Test Case → Pass/Fail Result
```

The full matrix is maintained in `06_traceability/Traceability_Matrix.md`.

---

## Lifecycle Progress

```
[x] Phase 1  - Environment setup
[x] Phase 2  - Plans (current)
[ ] Phase 3  - Standards
[ ] Phase 4  - Requirements
[ ] Phase 5  - Design
[ ] Phase 6  - Source code
[ ] Phase 7  - Verification cases
[ ] Phase 8  - Testing and coverage
[ ] Phase 9  - Traceability matrix
[ ] Phase 10 - Configuration and quality records
[ ] Phase 11 - Software Accomplishment Summary
```

---

## Notes on Scope and Deviations

This is a portfolio project intended to demonstrate DO-178C process understanding.
The following deviations from a certifiable project are noted intentionally:

- **Tool qualification:** gcov/lcov are used for coverage measurement without
  DO-330 qualification. In a certifiable project, a qualified tool or
  supplemental manual review would be required.
- **Independence:** Reviews are conducted by the author. A certifiable DAL C
  project requires independence for certain verification activities.
- **Target hardware:** Testing is host-based (x86/Ubuntu). No target hardware
  or cross-compiler is used. Timing constraints are analysed but not
  empirically measured on target.