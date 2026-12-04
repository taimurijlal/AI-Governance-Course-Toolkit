# AI Governance & Risk Practitioner Toolkit

**Practical Excel Toolkit for AI Governance, Risk Management, ISO/IEC 42001, NIST AI RMF and the EU AI Act**

This repository contains the practical resources for **The AI Governance & Risk Practitioner Masterclass**. They teach how organisations discover, assess and govern their AI systems.

The materials follow **GlobalTech**, a fictional organisation that uses four AI systems. You take the role of an AI governance analyst. You build an inventory, assess risks, apply the NIST AI RMF, ISO/IEC 42001 and the EU AI Act, evaluate a supplier, test controls against evidence, and present findings to GlobalTech's CISO. The emphasis is on doing the governance work itself, not memorising framework terminology.

> **Download:** get `AI_Governance_Course_Toolkit_v2.0.zip` from the [latest release](https://github.com/taimurijlal/AI-Governance-Course-Toolkit/releases/latest). See [Download the Toolkit](#3-download-the-toolkit).

---

## 1. About the Toolkit

The toolkit is an Excel workbook with 20 linked worksheets, provided in three editions: Student, Completed (reference solutions) and Blank. Each worksheet produces a governance artefact you would create in practice:

| Artefact | What you practise |
|---|---|
| AI System Inventory and System Profiles | Discovering AI systems, ownership and context |
| AI Risk Register | Scoring inherent and residual risk with evidence |
| NIST AI RMF assessment | GOVERN · MAP · MEASURE · MANAGE gap assessment |
| ISO/IEC 42001 assessment | AI management system readiness and a Statement of Applicability working paper |
| EU AI Act applicability and obligations | Role, classification reasoning, obligations and dates |
| AI Impact Assessment | Effects on people: fairness, transparency, oversight and more |
| Third-Party AI Vendor Assessment | Supplier due diligence and an approval decision |
| Unified Control Matrix and Framework Crosswalk | One control library mapped across frameworks |
| Evidence Register | Judging whether evidence supports a conclusion |
| Remediation Action Plan | Tracking actions, overdue items and verification |
| CISO Dashboard and Executive Summary | Reporting risk, assurance and decisions to management |

## 2. What Is Included

| Resource | Purpose |
|---|---|
| [Student Workbook](toolkit/GlobalTech_AI_Governance_Toolkit_Student_v2.xlsx) | Guided and independent GlobalTech exercises |
| [Completed Workbook](toolkit/GlobalTech_AI_Governance_Toolkit_Completed_v2.xlsx) | Reference solutions for Modules 1–11, with the reasoning behind each judgement |
| [Blank Toolkit](toolkit/AI_Governance_Risk_Toolkit_Blank_v2.xlsx) | Reusable professional template with no case-study data |
| [Evidence Pack](toolkit/GlobalTech_Evidence_Pack/) | Fictional business records and supplier evidence (32 documents and an index) |
| [User Guide](docs/USER_GUIDE.md) | Workbook instructions and field definitions |
| [Course Lab Guide](docs/COURSE_LAB_GUIDE.md) | Module-by-module practical assignments |
| [Capstone](course-resources/CAPSTONE_INSTRUCTIONS.md) | Final independent governance assessment |
| [Module Resource Map](course-resources/MODULE_RESOURCE_MAP.md) | Worksheets and evidence needed for each module |
| [Framework References](docs/FRAMEWORK_REFERENCES.md) | Links to authoritative NIST, ISO and EU sources |
| [FAQ](docs/FREQUENTLY_ASKED_QUESTIONS.md) | Common questions and fixes |

## 3. Download the Toolkit

You do not need a GitHub account or any GitHub knowledge.

1. Go to the [latest release](https://github.com/taimurijlal/AI-Governance-Course-Toolkit/releases/latest) and download **`AI_Governance_Course_Toolkit_v2.0.zip`** (under *Assets*).
2. **Extract** (unzip) the file to a folder on your computer, for example *Documents*. On Windows, right-click → *Extract All*. On macOS, double-click the ZIP.
3. Open the extracted folder `AI_Governance_Course_Toolkit_v2.0` and open **`GlobalTech_AI_Governance_Toolkit_Student_v2.xlsx`** in Microsoft Excel.
4. If Excel shows a yellow *Protected View* bar, click **Enable Editing**. The workbook has no macros, so you never need to enable macros.
5. Go to worksheet **02B COURSE LAB GUIDE** and find your current module.
6. To open a fictional evidence document, go to worksheet **15 EVIDENCE REGISTER** and click the link in *Evidence Location or Hyperlink*.
7. After you finish a module, compare your work with **`GlobalTech_AI_Governance_Toolkit_Completed_v2.xlsx`**. Its *Assessment Rationale* columns explain the reasoning, including reasonable alternative answers. Attempt each exercise first; you will learn far more.

> **Keep the files together.** The Student and Completed workbooks open evidence using relative links to the `GlobalTech_Evidence_Pack` folder. That folder must stay in the **same folder** as the workbooks. Do not run the workbook from inside the ZIP, and do not move or rename the evidence folder.

The same files are browsable in the [`toolkit/`](toolkit/) folder of this repository. The release ZIP is the easiest way to get everything at once.

## 4. Workbook Overview

| Group | Worksheets |
|---|---|
| Getting started | 01 HOME · 02 START HERE · 02B COURSE LAB GUIDE · 03 REFERENCE DATA |
| Governance foundations | 04 GOVERNANCE RACI · 05 AI SYSTEM INVENTORY · 06 AI SYSTEM PROFILE |
| AI risk assessment | 07 AI RISK REGISTER |
| Framework and regulatory assessments | 08 NIST AI RMF · 09 ISO 42001 GAP · 10 EU AI ACT · 11 ISO 27090 SECURITY (optional) |
| Impact and supplier assessments | 12 AI IMPACT ASSESSMENT · 13 VENDOR ASSESSMENT |
| Unified controls and evidence | 14 CONTROL MATRIX · 15 EVIDENCE REGISTER · 16 ACTION PLAN · 17 FRAMEWORK CROSSWALK |
| Dashboards and reporting | 18 MGMT DASHBOARD · 19 CISO SUMMARY |

Colour conventions:
- **Pale-blue or white cells** are inputs.
- **Grey cells** are formulas.
- **Teal cells** are calculated outputs.

Every assessment row has a *Lab / Workpaper Ref* tag that shows which rows belong to which module.

## 5. GlobalTech Case Study

GlobalTech is a fictional organisation operating in several European countries. Its AI governance programme is still developing. You assess four AI systems:

| ID | System | In brief |
|---|---|---|
| GT-AI-001 | Recruitment Screening AI | Supplier system that screens and ranks job applicants |
| GT-AI-002 | Employee Knowledge Assistant | Internal assistant that answers questions from company documents |
| GT-AI-003 | Customer Service AI | Customer-facing chat assistant provided by a supplier |
| GT-AI-004 | Autonomous IT Support Agent | Agentic assistant that performs selected IT operations |

The evidence pack contains GlobalTech's policies, procedures, test reports, meeting minutes and supplier documents. Some are strong and some are incomplete or inconsistent. Deciding what they do and do not prove is the core skill the course develops.

## 6. Course Module Mapping

| Module | Topic | Main worksheet(s) |
|---|---|---|
| 3 | AI System Inventory | 05 AI SYSTEM INVENTORY · 06 AI SYSTEM PROFILE |
| 4 | AI Risk Assessment | 07 AI RISK REGISTER · 16 ACTION PLAN |
| 5 | NIST AI RMF | 08 NIST AI RMF |
| 6 | ISO/IEC 42001 | 09 ISO 42001 GAP (gap assessment and SoA working paper) |
| 7 | EU AI Act | 10 EU AI ACT |
| 9 | AI Impact Assessments | 12 AI IMPACT ASSESSMENT |
| 10 | Third-Party AI Vendor Risk | 13 VENDOR ASSESSMENT |
| 11 | Unified AI Governance Controls | 14 CONTROL MATRIX · 15 EVIDENCE REGISTER · 17 FRAMEWORK CROSSWALK · 18 MGMT DASHBOARD |
| 12 | Final Capstone: AI Expansion Readiness | 19 CISO SUMMARY (plus your earlier work and 18 MGMT DASHBOARD) |

Reference solutions for Modules 1–11 are in the Completed workbook. The Module 12 capstone has no published solution. Module 8 is intentionally not taught. ISO/IEC 27090 (worksheet 11) is an **optional advanced exercise**. Modules 1–2 use the HOME, RACI and profile worksheets. Full details are in the [Course Lab Guide](docs/COURSE_LAB_GUIDE.md) and the [Module Resource Map](course-resources/MODULE_RESOURCE_MAP.md).

## 7. Requirements

- **Excel:** Microsoft Excel 2016 or later is recommended; Microsoft 365 (Windows or Mac) is suitable.
- **Technology:** standard Excel formulas, tables, dropdowns and charts. No macros or VBA.
- **No other installs:** no Python, add-ins or cloud account are needed for the labs.
- **Other spreadsheet apps:** LibreOffice Calc, Google Sheets and Apple Numbers may display some formatting, charts or links differently. Use Excel for the best experience.
- **PDF reader:** any reader will open the evidence documents.

## 8. Important Limitations

- This is an **educational toolkit**.
- **GlobalTech is fictional.** Its people, suppliers and documents are invented for training.
- The toolkit **does not establish legal compliance** with any law or regulation.
- The toolkit **does not confer ISO certification** and is not a certification audit.
- **EU AI Act assessments are preliminary.** In professional use they must be reviewed by qualified legal counsel.
- **Risk ratings and governance findings require professional judgement.** Several answers can be defensible when evidence supports them.
- **Legal requirements and framework references change over time.** EU AI Act dates in the workbook were last verified on 21 November 2026. Check the current official sources in [Framework References](docs/FRAMEWORK_REFERENCES.md).

## 9. Licence and Use

Copyright © 2026 Taimur Ijlal. Licensed under **[Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE.md)**.

You may use, share and adapt the materials for any purpose, including the Blank toolkit at work, **provided you give credit**. Suggested credit:

> *AI Governance & Risk Practitioner Toolkit* by Taimur Ijlal — https://github.com/taimurijlal/AI-Governance-Course-Toolkit — licensed under CC BY 4.0.

**Disclaimer:** this is a learning resource. It has **not been independently reviewed or vetted**, is not legal or professional advice, and is provided "as is" without warranty. See [LICENSE.md](LICENSE.md) for the full disclaimer.

## 10. Updates and Feedback

Found a broken evidence link, a workbook issue or an unclear exercise instruction? [Open an issue](https://github.com/taimurijlal/AI-Governance-Course-Toolkit/issues) (a free GitHub account is required). Please include:
- the workbook name and worksheet;
- the row or evidence ID;
- what you expected and what happened.

Changes are listed in [CHANGELOG.md](CHANGELOG.md). Corrections and course updates are added to the current release's download; a major new version would be published as a new release, and older releases would stay available.

## 11. About the Author

Created by Taimur Ijlal, cybersecurity consultant, author and instructor specialising in cloud security, AI security, risk management and governance.

GitHub: [github.com/taimurijlal](https://github.com/taimurijlal)
