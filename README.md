<div align="center">

# NileCare Clinics — Cybersecurity Risk Case B

**A six stage risk programme for a two clinic healthcare provider, priced, tested and ready to audit.**

![Stages](https://img.shields.io/badge/stages-6-2E7D5B?style=flat-square)
![Risks](https://img.shields.io/badge/risks-8-C26A3F?style=flat-square)
![Annual loss exposure](https://img.shields.io/badge/ATLE-EGP%201%2C153%2C000-B4453D?style=flat-square)
![Dashboard](https://img.shields.io/badge/dashboard-offline%20HTML-2E7D5B?style=flat-square)

</div>

![NileCare risk dashboard](dashboard/screenshots/dash-desktop.png)

## Overview

NileCare Clinics is a fictional two site clinic group with 28 staff, a shared EHR, a flat network and a backup that has never been restored. This repository is the full Case B submission: the business case, the risk register, the budget decision, the policies, the access model and tests, the incident exercise and the final report.

Every figure in the pack comes from one chain of arithmetic and is reused unchanged from stage to stage, so a reader can follow a single number from an asset value to a board decision.

## Start here

| What | Where | Format |
| --- | --- | --- |
| **Interactive risk dashboard** (bonus) | [dashboard/nilecare-risk-dashboard.html](dashboard/nilecare-risk-dashboard.html) | HTML, opens in any browser, works offline |
| Phase 1 briefing and slide deck | [00-phase-1-presentation](00-phase-1-presentation) | DOCX, PPTX |
| Stage 1 — Business and assets | [01-business-and-assets](01-business-and-assets) | DOCX |
| Stage 2 — Risk assessment and decision | [02-risk-and-decisions](02-risk-and-decisions) | DOCX, XLSX |
| Stage 3 — Policies and compliance | [03-policies-and-compliance](03-policies-and-compliance) | DOCX |
| Stage 4 — Access model and tests | [04-access-and-tests](04-access-and-tests) | DOCX, JSON, log |
| Stage 5 — Incident and awareness | [05-incident-and-awareness](05-incident-and-awareness) | DOCX, poster, log |
| Stage 6 — Final report and roadmap | [06-final-report](06-final-report) | DOCX, PPTX |

Open the dashboard by downloading the file and double clicking it. There is no build step and no CDN. The only network call is the optional Gemini question panel; everything else renders offline, the same on a laptop, a phone or a locked down machine.

## The numbers

| Measure | Value | Where it is set |
| --- | --- | --- |
| Annualised loss exposure, all eight risks | **EGP 1,153,000** | Stage 2, workbook |
| Options package against the envelope | **EGP 28,200 of 30,000**, 1,800 left | Stage 2, Stage 5 |
| Net benefit of the preferred option, O1 | **EGP 207,400 a year** | Stage 2 |
| Break even attack chance for O1 | **2% a year** | Stage 2 |
| Risk that does not move | **R3, residual 15** | Stage 2, Stage 4 |

The eight risks are priced individually, so the total is auditable rather than asserted:

| Risk | Asset | ATLE | Residual |
| --- | --- | ---: | ---: |
| R1 | Patient medical records | 270,000 | 6 |
| R2 | Appointments and scheduling | 84,000 | 8 |
| R3 | Laboratory results and LabLink | 160,000 | 15 |
| R4 | Billing and insurance claims | 135,000 | 6 |
| R5 | Staff identity and mail | 99,000 | 8 |
| R6 | Local NAS share | 65,000 | 6 |
| R7 | Backups | 280,000 | 6 |
| R8 | Network and Wi-Fi | 60,000 | 4 |

## What each stage contains

**Stage 1 — Business and assets.** Clinic profile, eight assets with owners and values, the patient data flow, and the constraints that shape everything later.

**Stage 2 — Risk assessment and decision.** Eight risks scored with likelihood and impact, a full ARO, SLE and ATLE calculation in the workbook, five options compared on cost, risk reduction and payback, and the O1 decision.

**Stage 3 — Policies and compliance.** Five policies, ten standards and 43 clauses, a 15 row RACI, ten KPIs, and the PDPL obligation map: 16 obligations, 1 met, 4 partial, 9 gaps and 2 unverified, with actions A-1 to A-4.

**Stage 4 — Access model and tests.** Ten roles against eight resources, 80 pairs, 43 grants, 11 denials and nine rules, plus six access tests that take the model from 1 of 6 to 6 of 6.

**Stage 5 — Incident and awareness.** A dated tabletop exercise against the 17 November 2026 clock: the shared reception login is abused and a mailbox forwarding rule leaks claims (deliberately not a ransomware scenario). 35 h 25 min dwell time, 1 h 10 min containment, 24 h 10 min to notify, 3 of 7 checks met. Includes the exercise log, four policy amendments (AM-1 to AM-4) and two actions (A-5, A-6) at zero cost, an awareness quiz and an A3 staff poster.

**Stage 6 — Final report.** The narrative report, the slide deck for the panel, the question and answer preparation, the evidence chain and the 13 move roadmap with 11 KPIs.

## Additions to close the brief's checklist

These files fill brief requirements the six stage documents did not yet cover. They reuse the pack's IDs unchanged.

| Brief step | File |
| --- | --- |
| Step 6: one organisation-wide policy and one procedure | [POL-00 Information Security Policy](03-policies-and-compliance/POL-00-information-security-policy.md), [PROC-01 Two-person restore](03-policies-and-compliance/PROC-01-two-person-restore-procedure.md) |
| Step 7: ISO 27001, NIST CSF 2.0 and COBIT 2019 mapping | [Framework mapping](03-policies-and-compliance/framework-mapping-nist-iso-cobit.md) |
| Step 10 and report section 07: PAP/PIP/PDP/PEP, RBAC and ABAC, logic rules | [Authorisation architecture](04-access-and-tests/authorization-architecture.md) |
| Step 11: Detect, Contain, Investigate, Recover, Learn | [Incident phase mapping](05-incident-and-awareness/incident-phase-mapping.md) |
| Report sections 09–10: references and contribution log | [References](06-final-report/references.md), [Contribution log](06-final-report/contribution-log.md) |

## The dashboard

A single self contained HTML file that renders the whole pack as one scrolling story: headline exposure, the risk register, the ATLE build up, the residual position, the budget and package, the option decision, the method, then policy, access, incident, report and the pack index.

- Twelve sections, sticky navigation, a scroll spy and a mobile menu.
- Charts drawn in inline SVG, so nothing is fetched at runtime.
- A built in question and answer panel on the project. It calls Gemini directly from the browser with a key the reader pastes into the page; the key stays in the browser session, is never written to a file and is never sent anywhere except the model endpoint. Without a key the panel explains how to connect one.
- Respects reduced motion preferences and keeps a readable contrast ratio throughout.

## Repository layout

```text
nilecare-case-b/
├── README.md
├── dashboard/
│   ├── nilecare-risk-dashboard.html
│   └── screenshots/
├── 00-phase-1-presentation/
├── 01-business-and-assets/
│   ├── stage-1-business-and-assets.docx
│   └── figures/
├── 02-risk-and-decisions/
│   ├── stage-2-risk-assessment.docx
│   ├── risk-workbook.xlsx
│   └── figures/
├── 03-policies-and-compliance/
├── 04-access-and-tests/
│   ├── stage-4-access-and-tests.docx
│   ├── evidence/
│   └── figures/
├── 05-incident-and-awareness/
│   ├── stage-5-incident-and-awareness.docx
│   ├── awareness-quiz.docx
│   ├── staff-awareness-poster-a3.png
│   ├── evidence/
│   └── figures/
└── 06-final-report/
    ├── final-report.docx
    ├── final-slides.pptx
    ├── qa-preparation.docx
    └── figures/
```

## Scope and data

This is a teaching case. NileCare Clinics, its staff, its systems and its incident are invented for the exercise, and no real patient data is used anywhere in the pack. Asset values are stated assumptions with a written rationale, not audited figures.

The pack is written for a reader who has to defend the numbers: every stage restates the assumptions it inherits, and the workbook is the single place where the arithmetic lives.
