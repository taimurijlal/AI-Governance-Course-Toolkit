# User Guide and Data Dictionary — AI Governance & Risk Practitioner Toolkit v2

*Companion to the course* **The AI Governance & Risk Practitioner Masterclass**. *Version 2 · 21 November 2026 · EU AI Act references re-verified 21-Nov-2026.*

| File | Purpose |
|---|---|
| `GlobalTech_AI_Governance_Toolkit_Student_v2.xlsx` | Case-study workbook: case facts, worked examples, instructor-demo rows and tagged independent exercises |
| `GlobalTech_AI_Governance_Toolkit_Completed_v2.xlsx` | Reference solutions for Modules 1–11, with *Assessment Rationale* (evidence → conclusion → reasoning → limitations → alternatives). Attempt the exercises first. |
| `AI_Governance_Risk_Toolkit_Blank_v2.xlsx` | Professional template: same structure, formulas, questions, control library and mappings — no case-study data or course text |
| `GlobalTech_Evidence_Pack/` | 24 fictional evidence documents (EV-001–EV-024), 8 capstone documents (EV-025–EV-032), CISO capstone brief, index |

### What changed in v2 (summary)
New sheet **02B COURSE LAB GUIDE**; *Lab / Workpaper Ref* tags on every assessment register; evidence documents linked from 15 EVIDENCE REGISTER; **NIST Evidence Sufficiency**; **ISO 42001 Statement of Applicability working paper**; EU AI Act legal-detail fields (use context, role rationale, Art. 5 screening notes, Art. 6(3) consideration, legal source verification date, limitations, legal sign-off), *Implementation Status* (renamed from *Compliance Status*) and *applicable now / later* for obligations; repeatable **Impact Assessment Register**; vendor **Part C supplier decision** and five new DDQ questions; crosswalk actor/applicability context and validation status; dashboard **assurance metrics** with plain-language definitions; expanded CISO summary; ISO/IEC 27090 sheet marked **optional advanced**. See [CHANGELOG.md](../CHANGELOG.md).

> **Important.** The toolkit supports structured assessments. It does not provide legal advice, does not establish compliance with any law, does not certify conformity with ISO/IEC 42001 or any other standard, and does not replace qualified professional judgement.

---

## 1. Workbook architecture

The workbook has 20 worksheets in seven groups (v2 adds 02B COURSE LAB GUIDE; all v1 sheet names are unchanged). The **AI System ID** (from `05 AI SYSTEM INVENTORY`) is the key that links every record.

| Group | Worksheets | Role |
|---|---|---|
| A — Start here | 01 HOME · 02 START HERE · 02B COURSE LAB GUIDE · 03 REFERENCE DATA | Command centre, guide, module labs, lists and methodology |
| B — Foundation | 04 GOVERNANCE RACI · 05 AI SYSTEM INVENTORY · 06 AI SYSTEM PROFILE | Accountability and system context |
| C — Risk | 07 AI RISK REGISTER · 08 NIST AI RMF | Risk scoring and risk-management practice |
| D — Standards & regulation | 09 ISO 42001 GAP (+ SoA working paper) · 10 EU AI ACT · 11 ISO 27090 SECURITY (optional) | Management system, legal and AI-security assessments |
| E — Impact & suppliers | 12 AI IMPACT ASSESSMENT · 13 VENDOR ASSESSMENT | Effects on people; third-party AI |
| F — Controls & assurance | 14 CONTROL MATRIX · 15 EVIDENCE REGISTER · 16 ACTION PLAN · 17 FRAMEWORK CROSSWALK | Control testing, evidence, remediation, mappings |
| G — Reporting | 18 MGMT DASHBOARD · 19 CISO SUMMARY | Committee and executive reporting |

**Main data relationships**

```
04 Roles (Role Title) ──► every Owner dropdown (lst_Owners)
05 Inventory (AI System ID) ──► 06 Profile · 07 Risks · 10 EU AI Act · 11 Security · 12 Impact · 13 Vendors · 15 Evidence · 16 Actions
17 Crosswalk (Control ID) ──► framework reference columns in 14 Control Matrix
14 Controls (Control ID) ──► 15 Evidence · 10 Obligations · 17 Crosswalk
07 Risks / 14 Controls / assessments ──(Action ID typed by the user)──► 16 Action Plan
All registers ──► 01 HOME progress & KPIs ──► 18 Dashboard ──► 19 CISO Summary
```

## 2. Design conventions

| Convention | Meaning |
|---|---|
| White / pale-blue banded cells, **blue** column header | Input. Type or select values. |
| **Navy** column header | Input key field (IDs, titles) |
| Grey cells, **grey** column header | Formula or reference. Do not overwrite. |
| Teal-tinted cells, **teal** column header | Calculated output (scores, ratings, results) |
| Amber-outlined cell | Selector that drives a view (e.g. profile viewer, impact assessment system columns, as-at date) |
| Coloured "pill" text | Conditional formatting that follows the cell value (status, rating, completion) |

Each register is an Excel Table with filters, frozen headers, column notes (hover over header cells marked with a red triangle), print titles and an A4 landscape page set-up.

## 3. Risk scoring methodology (illustrative)

* **Inherent risk score** = Likelihood (1–5) × Impact (1–5), assessed as if existing controls were not working.
* **Residual risk score** = Residual Likelihood × Residual Impact, **judged by the assessor from evidence** of control effectiveness. The toolkit never subtracts a percentage for control effectiveness.
* **Rating bands** (configurable on `03 REFERENCE DATA` §1, named ranges `Band_Moderate_Min`, `Band_High_Min`, `Band_Critical_Min`):

| Score | Rating | Expected response |
|---|---|---|
| 1–4 | Low | Routine controls; annual review |
| 5–9 | Moderate | Owner-managed treatment; semi-annual review |
| 10–16 | High | Treatment plan; committee visibility; quarterly review |
| 17–25 | Critical | Immediate escalation; consider suspension |

This is the toolkit's own illustrative method. ISO/IEC 42001, NIST AI RMF and the EU AI Act do not prescribe a scoring formula. Rating labels (Low/Moderate/High/Critical) should not be renamed because colour rules depend on them; thresholds can be changed safely.

**Implementation scoring** (NIST and ISO sheets): Fully = 3, Largely = 2, Partially = 1, Not implemented = 0, Not applicable = excluded from averages (`03 REFERENCE DATA` §5).

**Evidence sufficiency** (NIST, ISO, evidence register, vendor DDQ): Sufficient · Partially sufficient · Insufficient · Not provided. It answers *does the evidence justify the conclusion?* and is recorded **separately** from implementation status. It never lowers the 0–3 score; summaries report "low-assurance" items (Insufficient + Not provided) instead.

**Dashboard measures (v2 definitions)**

| Measure | Question it answers | Source |
|---|---|---|
| Documentation completion | How much assessment work is documented to the completion rules? *Not* compliance or certification readiness | All Completion columns |
| Control implementation | Which controls are designed effectively? | 14 Design Effectiveness |
| Evidence sufficiency | How much assurance supports conclusions? | 15 Evidence Sufficiency |
| Control effectiveness | Of concluded controls, how many operate effectively? | 14 Assessment Status |
| Risk exposure | Open Critical / High residual risks | 07 Residual rating |
| Remediation status | Open and overdue actions | 16 Action Plan |

## 4. Governance assessment workflow

1. **Discover**: confirm roles (04), register every AI system (05), and profile each one (06).
2. **Assess**: score risks (07), assess impacts on people (12) and AI-specific security threats (11), and run supplier due diligence (13).
3. **Classify**: follow the 8-step EU AI Act workflow (10), record a preliminary classification and rationale, and obtain legal review.
4. **Evaluate controls**: test design and operating effectiveness (14) against registered evidence (15); complete the NIST (08) and ISO 42001 (09) self-assessments.
5. **Remediate**: log every gap as an action (16) and write the Action ID back into the source record.
6. **Report**: review the dashboards (01, 18), write the management commentary, and complete the CISO summary (19).

## 5. Formula and dashboard behaviour

| Feature | How it works |
|---|---|
| **Status as-at date** (`AsAtDate`, HOME) | Drives Days Overdue, ageing, review alerts and milestone status. It is an input rather than `TODAY()`, so reports are reproducible and non-volatile. Update it whenever you report. |
| **Completion columns** | Each register returns *Complete / In progress / Not started* from explicit criteria (`03 REFERENCE DATA` §7). A record with only an ID and title is never counted as complete. |
| **KPIs** | `COUNTIF`/`COUNTIFS` over named column ranges (e.g. `Risk_ResRating`, `Act_Overdue`). Text IDs are counted with the `"?*"` criterion so blank rows are ignored. |
| **Top governance concerns** | A hidden *Dashboard Rank Key* column (residual score, or inherent score if residual not yet assessed, with a row tie-breaker) is ranked with `LARGE` + `MATCH` + `INDEX`. No dynamic-array functions are used. |
| **Priority remediation** | Rank key = priority weight × 100,000 + days overdue × 10 + tie-breaker, for open actions only. |
| **Dropdown lists** | Defined names such as `lst_RiskCat` use a non-volatile `INDEX/COUNTA` range, so values added to the blank slots appear automatically. ID lists (`lst_SystemIDs`, `lst_ControlIDs`, `lst_Owners`, `lst_Scope`) are generated from the registers. |
| **Profile viewer** | `MATCH` finds the selected system in the inventory and profile tables; `INDEX` retrieves the fields. Missing values show "— not recorded —"; nothing is inferred. |
| **Control matrix references** | Looked up from `17 FRAMEWORK CROSSWALK` so mappings are maintained in one place. |
| **Lab tags** | *Lab / Workpaper Ref* identifies course exercise rows (Worked example, Instructor demo, Independent, Review & complete, Validate mapping, Extension). In the Blank edition the column is empty and can hold working-paper references. |
| **Assessment Rationale** | Write your own reasoning here in the Student workbook (evidence considered → conclusion → reasoning → limitations → alternatives). The Completed workbook shows reference reasoning for comparison. |
| **Evidence links** | Relative hyperlinks `GlobalTech_Evidence_Pack/...` — keep the `GlobalTech_Evidence_Pack` folder next to the workbook. |
| **SoA effectiveness look-up** | The SoA shows the assessment status of the first related internal control so applicability and effectiveness can be compared side by side. |
| **Obligation applicability** | *Applicable now* vs *Applies later – n days*, calculated from *Applies From* and the as-at date. |
| **Action synchronisation** | Not automatic (no macros). Actions are linked by typed IDs; integrity checks flag e.g. *Closed without completion date* or *Closed but not verified*. Actions never close automatically. |
| **Charts** | Native Excel charts reading the calculated "source data" blocks at the bottom of HOME and 18 MGMT DASHBOARD. |
| **Recalculation** | The workbook is flagged to recalculate fully on open. No macros, external links, Power Query or volatile functions are used; formulas target Excel 2016 or later. |

**Capacity.** The tables come pre-formatted for 100 AI systems, 250 risks, 100 controls, 150 evidence items, 200 actions, 50 vendors, 150 regulatory obligations and 120 security assessments. Summary named ranges read down to row 3,000. To add rows, type in the first blank table row, or drag the table's resize handle and copy the formula columns down. Beyond 3,000 rows, extend the named ranges in Name Manager.

## 6. Customising the toolkit

* **Organisation**: edit the HOME details. Titles, the dashboard and the CISO summary update automatically, and nothing depends on the name "GlobalTech".
* **Roles**: edit `04` role titles; owner dropdowns follow.
* **Lists**: edit or append values in `03 REFERENCE DATA` §8, keeping each list contiguous.
* **Methodology**: change the band thresholds, likelihood/impact descriptors and the review alert window (`ReviewAlertDays`).
* **Controls and mappings**: add controls in `14` and mapping rows in `17`, and record confidence and *Last Verified Date*.
* **Clearing data**: use the blank template. If you clear data manually, delete only input cells, never formula columns or table rows.

## 7. Limitations and assumptions

* **EU AI Act**: classifications are preliminary and must be confirmed by legal counsel. Legal reference date **21-Nov-2026**: Regulation (EU) 2024/1689 as amended by Regulation (EU) 2026/1744 (AI Omnibus, in force 27-Jul-2026), re-verified against the European Commission AI Act page (last updated 19-Oct-2026). Already applicable: Art. 4 and Art. 5 (2-Feb-2025), GPAI and governance (2-Aug-2025), general application incl. Art. 50 (2-Aug-2026). Later: Annex III high-risk (2-Dec-2027), Annex I (2-Aug-2028). The Art. 50(2) marking deadline for systems already on the market (2-Dec-2026) is from secondary sources — confirm in the Official Journal. A fundamental rights impact assessment (Art. 27) is not required of every private-sector deployer. Status fields never say "compliant".
* **ISO/IEC 42001:2023**: the toolkit uses clause numbers and Annex A topic identifiers only. All questions are original. It is an internal readiness assessment, not a certification audit.
* **ISO/IEC 27090:2026**: optional advanced exercise (not in the recorded curriculum); used as a conceptual reference for AI-specific threat themes. No clause identifiers are cited and no text is reproduced.
* **ISO/IEC 42001 SoA**: an educational working paper at Annex A topic level (A.2–A.10), not a complete Statement of Applicability.
* **NIST AI RMF 1.0**: voluntary. Subcategory identifiers were verified against the AI RMF Core; questions are original paraphrases. A self-assessment does not demonstrate conformity.
* **Crosswalk**: educational. Each mapping carries a relationship type and a confidence level, and meeting one framework does not satisfy another.
* **Case study**: GlobalTech, its people, vendors (Corvanta, Brightline, Altora) and evidence locations are fictional.
* **Formula verification**: the toolkit was recalculated without formula errors in LibreOffice 26.8.2 before release; open it once in your own Excel version.

## 8. Framework source references

| Source | Nature | Reference |
|---|---|---|
| ISO/IEC 42001:2023 *AI management system* | Certifiable management-system requirements | iso.org/standard/81230.html |
| NIST AI 100-1 *AI Risk Management Framework 1.0* (Jan 2023) | Voluntary framework | doi.org/10.6028/NIST.AI.100-1 |
| Regulation (EU) 2024/1689 *Artificial Intelligence Act* | EU law | eur-lex.europa.eu/eli/reg/2024/1689/oj |
| Regulation (EU) 2026/1744 *Digital Omnibus on AI* | Amending EU law | eur-lex.europa.eu/legal-content/EN/TXT/?uri=OJ:L_202601744 |
| European Commission — AI Act policy page | Official overview and timeline | digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai |
| ISO/IEC 27090:2026 *Cybersecurity — AI — Guidance for addressing security threats and compromises to AI systems* | Guidance | iso.org (project 56581) |

---

## 9. Field reference (generated from the workbook)

Column type: **Input**, **Input (key)**, **Formula** or **Calculated output**. Notes are the in-cell guidance shown on the header.


### 02B COURSE LAB GUIDE — `tblLabGuide`

| Field | Type | Validation / notes |
|---|---|---|
| Module | Input (key) |  |
| Title | Input (key) |  |
| Guidance Level | Formula |  |
| Learning Objective | Formula |  |
| Worksheet(s) | Formula |  |
| Go to | Formula |  |
| AI System(s) in Scope | Formula |  |
| Required Evidence IDs | Formula |  |
| Instructor Demonstration | Formula |  |
| Independent Student Exercise | Formula |  |
| Expected Completed Fields / Rows | Formula |  |
| Expected Deliverable | Formula |  |
| Est. Time | Formula |  |
| Completion Checklist | Formula |  |
| When to Compare with the Completed Workbook | Formula |  |
| My Status | Input | Dropdown `lst_LabStatus` |

### 04 GOVERNANCE RACI — `tblRoles`

| Field | Type | Validation / notes |
|---|---|---|
| Role ID | Input (key) |  |
| Role Title | Input (key) | Role titles feed every Owner dropdown in the workbook. Rename here to update them everywhere. |
| Name or Assigned Function | Input |  |
| Business Unit | Input | Dropdown `lst_BU` |
| Responsibilities | Input |  |
| Decision Authority | Input |  |
| Accountable Executive | Input |  |
| Approval Responsibility | Input |  |
| Review Frequency | Input | Dropdown `lst_ReviewFreq` |
| Status | Input | Dropdown `lst_RoleStatus` |
| Notes | Input |  |

### 05 AI SYSTEM INVENTORY — `tblInventory`

| Field | Type | Validation / notes |
|---|---|---|
| AI System ID | Input (key) | Unique ID, e.g. GT-AI-005. Used as the link key in every other sheet—never reuse or rename an ID once assessments exist. |
| AI System Name | Input (key) |  |
| Business Unit | Input | Dropdown `lst_BU` |
| Business Purpose | Input |  |
| Business Owner | Input | AI System Owner: the accountable business person for the system's purpose, risks and controls across its lifecycle—not the IT administrator. |
| Technical Owner | Input |  |
| AI System Type | Input | Dropdown `lst_SystemType` |
| Deployment Model | Input | Dropdown `lst_Deploy` |
| AI Provider or Vendor | Input |  |
| Internal or Third-Party | Input | Dropdown `lst_Source` |
| Intended Users | Input |  |
| Geographic Scope | Input |  |
| Personal Data Used? | Input | Dropdown `lst_YesNo` |
| Sensitive Data Used? | Input | Dropdown `lst_YesNo` — Special category data (e.g. health, ethnicity, biometrics) used directly OR reasonably inferable from inputs. |
| Automated Decisions? | Input | Dropdown `lst_YesNo` — Does the system make or materially determine decisions about people without a human reviewing each one? 'Partial' = some outcomes automated. |
| Human Oversight Available? | Input | Dropdown `lst_YesNo` — Human oversight means competent people can understand, monitor, intervene in and override the system in time to prevent harm—not just that a human exists somewhere in the process. |
| External Integrations | Input |  |
| Lifecycle Status | Input | Dropdown `lst_Lifecycle` |
| Preliminary Risk Tier | Input | Dropdown `lst_Tier` — Internal tier used to scale governance effort. Distinct from EU AI Act classification (see 10 EU AI ACT). |
| EU AI Act Assessment Status | Input | Dropdown `lst_AssessStatus` |
| Last Review Date | Input | Valid date |
| Next Review Date | Input | Valid date |
| Review Alert | Formula |  |
| Open Risks | Formula |  |
| Risks Assessed | Formula |  |
| Notes | Input |  |
| Record Completeness | Calculated output |  |

### 06 AI SYSTEM PROFILE — `tblProfiles`

| Field | Type | Validation / notes |
|---|---|---|
| AI System ID | Input (key) | Dropdown `lst_SystemIDs` |
| AI System Name | Formula |  |
| Intended Purpose | Input |  |
| Business Justification | Input |  |
| AI Capabilities | Input |  |
| Model / Provider Information | Input |  |
| Data Inputs | Input |  |
| Data Outputs | Input |  |
| Data Subjects and Affected Stakeholders | Input | People whose data is processed AND people affected by outputs, even if their data is not used. |
| Dependencies | Input |  |
| Critical Business Processes | Input |  |
| Human Oversight Arrangements | Input | Describe who can monitor, interpret, override or stop outputs, with what information and authority. 'A human is in the loop' is not enough. |
| Security Architecture Summary | Input |  |
| Known Limitations | Input | Conditions where performance is weaker or untested (languages, groups, data formats, edge cases). |
| Relevant Jurisdictions | Input |  |
| Initial Governance Concerns | Input |  |
| Assessment Owner | Input | Dropdown `lst_Owners` |
| Review and Approval Status | Input | Dropdown `lst_Approval` |
| Profile Completion | Formula |  |

### 07 AI RISK REGISTER — `tblRisks`

| Field | Type | Validation / notes |
|---|---|---|
| Risk ID | Input (key) |  |
| AI System ID | Input | Dropdown `lst_Scope` |
| Business Unit | Formula |  |
| Risk Title | Input (key) |  |
| Risk Description | Input |  |
| Risk Category | Input | Dropdown `lst_RiskCat` |
| Threat or Harm Scenario | Input |  |
| Affected Stakeholders | Input |  |
| Business Impact | Input |  |
| Existing Controls | Input |  |
| Likelihood (1–5) | Input | Whole number 1–5 — Inherent likelihood: how likely the harm is if existing controls failed or did not exist. Use the scale on 03 REFERENCE DATA. |
| Impact (1–5) | Input | Whole number 1–5 — Severity of the worst credible outcome for people and the organisation. |
| Inherent Risk Score | Calculated output | Inherent risk = Likelihood × Impact, before relying on existing controls. |
| Inherent Risk Rating | Calculated output |  |
| Control Effectiveness | Input | Dropdown `lst_Effectiveness` — Your evidence-based judgement of how well existing controls work. It informs—but does not calculate—residual risk. |
| Residual Likelihood (1–5) | Input | Whole number 1–5 — Residual risk: likelihood AFTER considering controls that are evidenced as working. Do not reduce it for controls you have not tested. |
| Residual Impact (1–5) | Input | Whole number 1–5 |
| Residual Risk Score | Calculated output |  |
| Residual Risk Rating | Calculated output |  |
| Risk Owner | Input | Dropdown `lst_Owners` |
| Treatment Strategy | Input | Dropdown `lst_Treatment` |
| Treatment Action ID | Input | Enter the Action ID from 16 ACTION PLAN. Actions are not created automatically. |
| Target Date | Input | Valid date |
| Review Date | Input | Valid date |
| Status | Input | Dropdown `lst_RiskStatus` |
| Supporting Evidence | Input | Evidence IDs from 15 EVIDENCE REGISTER. |
| Notes | Input |  |
| Assessment Completion | Formula |  |
| Dashboard Rank Key | Formula | Helper used by the dashboards to rank open risks (residual score, or inherent if residual not yet assessed). Do not edit. |
| Lab / Workpaper Ref | Input | Course lab tag: Worked example = study it; Instructor demo = follow the lesson video; Independent = your exercise; Review & complete = challenge the pre-filled judgement; Extension = optional. Filter this column to find your rows. In professional use, record your working-paper reference here. |
| Assessment Rationale | Input | Assessor's reasoning: evidence considered → conclusion → reasoning → limitations → reasonable alternative conclusion. Filled in the instructor (Completed) edition only — write your own in the Student edition. |

### 08 NIST AI RMF — `tblNIST`

| Field | Type | Validation / notes |
|---|---|---|
| Assessment ID | Input (key) |  |
| Function | Input | Dropdown `lst_NISTFn` |
| Category/Outcome Reference | Input | NIST AI RMF 1.0 (NIST AI 100-1) subcategory identifier, verified against the AI RMF Core. |
| Plain-English Assessment Question | Input (key) |  |
| AI System ID or Programme Scope | Input | Dropdown `lst_Scope` |
| Expected Evidence | Input |  |
| Evidence Reference | Input |  |
| Evidence Sufficiency | Input | Dropdown `lst_Sufficiency` — Evidence sufficiency answers a different question from implementation status: does the evidence you examined justify your conclusion? Record it separately. It never changes the 0–3 score — low sufficiency means your conclusion is uncertain and needs follow-up. |
| Current Implementation Status | Input | Dropdown `lst_ImplStatus` — Implementation status: is the practice actually established and operating? Scale 0–3: Not implemented (0), Partially (1), Largely (2), Fully (3); Not applicable excluded. |
| Assessment Score | Calculated output | 0–3 from the implementation status (scale on 03 REFERENCE DATA). N/A excluded from averages. |
| Gap Description | Input |  |
| Recommendation | Input |  |
| Action Owner | Input | Dropdown `lst_Owners` |
| Due Date | Input | Valid date |
| Notes | Input |  |
| Completion | Formula |  |
| Lab / Workpaper Ref | Input | Course lab tag: Worked example = study it; Instructor demo = follow the lesson video; Independent = your exercise; Review & complete = challenge the pre-filled judgement; Extension = optional. Filter this column to find your rows. In professional use, record your working-paper reference here. |
| Assessment Rationale | Input | Assessor's reasoning: evidence considered → conclusion → reasoning → limitations → reasonable alternative conclusion. Filled in the instructor (Completed) edition only — write your own in the Student edition. |

### 09 ISO 42001 GAP — `tblISO42001`

| Field | Type | Validation / notes |
|---|---|---|
| Assessment ID | Input (key) |  |
| Topic | Input | Dropdown `lst_ISOTopic` |
| Verified Clause/Reference | Input | ISO/IEC 42001:2023 clause number or Annex A topic identifier only. No ISO text is reproduced—consult a licensed copy. |
| Assessment Question | Input (key) |  |
| Expected Evidence | Input |  |
| Evidence Reference | Input |  |
| Implementation Status | Input | Dropdown `lst_ImplStatus` |
| Evidence Sufficiency | Input | Dropdown `lst_Sufficiency` — Evidence sufficiency: does the evidence actually prove the requirement is met, for the full scope and period? A draft policy is not sufficient evidence of an operating process. |
| Gap | Input |  |
| Priority | Input | Dropdown `lst_Priority` |
| Recommended Action | Input |  |
| Owner | Input | Dropdown `lst_Owners` |
| Due Date | Input | Valid date |
| Readiness Score | Calculated output |  |
| Completion | Formula |  |
| Lab / Workpaper Ref | Input | Course lab tag: Worked example = study it; Instructor demo = follow the lesson video; Independent = your exercise; Review & complete = challenge the pre-filled judgement; Extension = optional. Filter this column to find your rows. In professional use, record your working-paper reference here. |
| Assessment Rationale | Input | Assessor's reasoning: evidence considered → conclusion → reasoning → limitations → reasonable alternative conclusion. Filled in the instructor (Completed) edition only — write your own in the Student edition. |

### 09 ISO 42001 GAP — `tblSoA`

| Field | Type | Validation / notes |
|---|---|---|
| SoA Ref | Input (key) |  |
| Annex A Control Area | Input (key) |  |
| Related Risks | Input | Risk IDs from 07 AI RISK REGISTER that this control area treats. |
| Control Objective (original summary) | Input |  |
| Implementation Evidence Required | Input |  |
| Evidence Reference | Input |  |
| Applicability Decision | Input | Dropdown `lst_Applicability` |
| Related Internal Controls | Input | Internal control IDs from 14 CONTROL MATRIX (first ID drives the effectiveness look-up). |
| Justification for Inclusion / Exclusion | Input |  |
| Implementation Status | Input | Dropdown `lst_ImplStatus` |
| Assessment Rationale | Input | Instructor reasoning (Completed edition only). |
| Control Effectiveness (from 14) | Formula |  |
| Completion | Formula |  |
| Lab / Workpaper Ref | Input |  |

### 10 EU AI ACT — `tblEUAIAct`

| Field | Type | Validation / notes |
|---|---|---|
| AI System ID | Input (key) | Dropdown `lst_SystemIDs` |
| Intended Purpose | Input | Classification depends on the actual intended purpose and context of use—not the system's name or the AI technique. |
| Jurisdiction and Market | Input |  |
| Provider/Deployer/Other Role | Input | Dropdown `lst_Role` — Provider develops or has an AI system developed and places it on the market / puts it into service under its own name. Deployer uses an AI system under its authority. Roles can change (Art. 25). |
| Potential Prohibited Practice? | Input | Dropdown `lst_YesNo` |
| Potential Annex III Use Case? | Input | Dropdown `lst_YesNo` |
| Potential Annex I Product Context? | Input | Dropdown `lst_YesNo` |
| GPAI Relevance | Input | Dropdown `lst_YesNo` |
| Transparency Obligations Relevant? | Input | Dropdown `lst_YesNo` |
| Preliminary Risk Classification | Input | Dropdown `lst_EUClass` — Regulatory classification is a preliminary, evidence-based view to be confirmed by legal counsel. It is not a legal conclusion. |
| Classification Rationale | Input | Annex I / Annex III reasoning tied to the intended purpose and context of use. Preliminary — not a legal conclusion. |
| Legal Review Required? | Input | Dropdown `lst_LegalReview` — LEGAL ASSESSMENT STATUS. Kept separate from Implementation Status: a system can be fully implemented yet legally unconfirmed, or legally confirmed with work still outstanding. |
| Legal Sign-off (Name / Date) | Input | Name of qualified counsel and date of sign-off. Leave blank until legal review is completed. |
| Use Context | Input | Who uses the system, on whom, where, and how outputs influence decisions. Classification follows purpose AND context, not technology. |
| Role Rationale | Input | Why the organisation is provider, deployer or both for THIS system (Art. 3, Art. 25). Branding, substantial modification or in-house build can change the role. |
| Prohibited-Practice Screening Notes | Input | Record what you checked against Art. 5 and why each practice does or does not apply. |
| Article 6(3) Exception Consideration | Input | For Annex III systems: does the narrow derogation apply? It is not available where the system performs profiling of natural persons. Document the reasoning either way. |
| Applicable Obligations | Input |  |
| Evidence Required | Input |  |
| Implementation Deadline | Input | Valid date |
| Source and Reference | Input | Legal source text: article, paragraph, annex point, and the amending act where relevant. |
| Legal Source Verified On | Input | Valid date — Date the article references and application dates were last checked against EUR-Lex / the European Commission. |
| Implementation Status | Input | Dropdown `lst_EUCompliance` — IMPLEMENTATION PROGRESS only (renamed from 'Compliance Status' in v2). Separate from legal assessment status. The toolkit never declares a system 'compliant'. |
| Assessment Owner | Input | Dropdown `lst_Owners` |
| Last Reviewed | Input | Valid date |
| Next Review | Input | Valid date |
| Notes | Input |  |
| Assessment Limitations | Input | What this assessment could not establish (missing vendor documents, unconfirmed scope, assumptions). |
| Completion | Formula |  |
| Lab / Workpaper Ref | Input | Course lab tag: Worked example = study it; Instructor demo = follow the lesson video; Independent = your exercise; Review & complete = challenge the pre-filled judgement; Extension = optional. Filter this column to find your rows. In professional use, record your working-paper reference here. |

### 10 EU AI ACT — `tblEUObligations`

| Field | Type | Validation / notes |
|---|---|---|
| Obligation ID | Input (key) |  |
| Obligation Summary | Input (key) | Original plain-language summary. Check the official text before relying on it. |
| AI System ID | Input | Dropdown `lst_Scope` |
| Actor Role | Input |  |
| Article Reference | Input |  |
| Applies From | Input | Valid date |
| Linked Control ID | Input | Dropdown `lst_ControlIDs` |
| Linked Action ID | Input |  |
| Owner | Input | Dropdown `lst_Owners` |
| Implementation Status | Input | Dropdown `lst_EUCompliance` |
| Evidence Required | Input |  |
| Notes | Input |  |
| Applicability at As-at Date | Formula | Compares 'Applies From' with the Status as-at date on HOME: obligations already applicable vs those that apply later. |
| Lab / Workpaper Ref | Input | Course lab tag: Worked example = study it; Instructor demo = follow the lesson video; Independent = your exercise; Review & complete = challenge the pre-filled judgement; Extension = optional. Filter this column to find your rows. In professional use, record your working-paper reference here. |

### 11 ISO 27090 SECURITY — `tblAISecurity`

| Field | Type | Validation / notes |
|---|---|---|
| Assessment ID | Input (key) |  |
| AI System ID | Input | Dropdown `lst_Scope` |
| AI Lifecycle Stage | Input | Dropdown `lst_Stage` |
| Threat Category | Input | Dropdown `lst_Threat` |
| Threat Scenario | Input (key) |  |
| Potential Consequences | Input |  |
| Existing Safeguards | Input |  |
| Expected Safeguards | Input |  |
| Available Evidence | Input |  |
| Evidence Sufficiency | Input | Dropdown `lst_Sufficiency` |
| Assessment Result | Input | Dropdown `lst_AssessResult` |
| Residual Concern | Input | Dropdown `lst_Residual` |
| Recommended Action | Input |  |
| Owner | Input | Dropdown `lst_Owners` |
| Due Date | Input | Valid date |
| Completion | Formula |  |

### 11 ISO 27090 SECURITY — `tblThreatLibrary`

| Field | Type | Validation / notes |
|---|---|---|
| Theme ID | Formula |  |
| Typical Stage | Formula |  |
| Threat Theme | Formula |  |
| Assets Affected | Formula |  |
| Description | Formula |  |
| Typical Consequences | Formula |  |
| Related Controls | Formula |  |
| Example Safeguards | Formula |  |

### 12 AI IMPACT ASSESSMENT — `tblImpactRegister`

| Field | Type | Validation / notes |
|---|---|---|
| Impact Assessment ID | Input (key) | Unique per assessment version, e.g. IA-006. Re-assessing a system creates a new row that supersedes the old one. |
| Scope and Purpose | Input |  |
| AI System ID | Input | Dropdown `lst_SystemIDs` |
| AI System Name | Formula |  |
| Assessment Version | Input |  |
| Assessment Date | Input | Valid date |
| Assessment Owner | Input | Dropdown `lst_Owners` |
| Affected Stakeholders | Input |  |
| Identified Benefits | Input |  |
| Identified Harms | Input |  |
| Safeguards | Input |  |
| Evidence References | Input |  |
| Highest Concern Level | Input | Dropdown `lst_Concern` |
| Assessment Conclusion | Input |  |
| Approval Status | Input | Dropdown `lst_Approval` |
| Review Triggers | Input | Events that require re-assessment: model or vendor change, new use, new population, incidents, legal change. |
| Next Review Date | Input | Valid date |
| Supersedes IA ID | Input |  |
| Completion | Formula |  |
| Lab / Workpaper Ref | Input | Course lab tag: Worked example = study it; Instructor demo = follow the lesson video; Independent = your exercise; Review & complete = challenge the pre-filled judgement; Extension = optional. Filter this column to find your rows. In professional use, record your working-paper reference here. |

### 13 VENDOR ASSESSMENT — `tblVendors`

| Field | Type | Validation / notes |
|---|---|---|
| Vendor ID | Input (key) |  |
| Vendor Name | Input (key) |  |
| AI System ID | Input | Dropdown `lst_SystemIDs` |
| Service Description | Input |  |
| Data Processing Arrangements | Input |  |
| Model Provider | Input |  |
| Subprocessors | Input |  |
| Hosting Location | Input |  |
| Security Assurance Available | Input |  |
| AI Governance Documentation | Input |  |
| Data Retention | Input |  |
| Training on Customer Data | Input |  |
| Incident Notification | Input |  |
| Human Oversight Controls | Input |  |
| Security Testing Evidence | Input |  |
| Model Change Notification | Input |  |
| Contractual Protections | Input |  |
| Outstanding Concerns | Input |  |
| Vendor Risk Rating | Input | Dropdown `lst_VendorRating` |
| Review Status | Input | Dropdown `lst_AssessStatus` |
| Reviewer | Input | Dropdown `lst_Owners` |
| Review Date | Input | Valid date |
| Completion | Formula |  |

### 13 VENDOR ASSESSMENT — `tblVendorDDQ`

| Field | Type | Validation / notes |
|---|---|---|
| Question ID | Input (key) |  |
| Domain | Input |  |
| Vendor ID | Input |  |
| Question | Input (key) |  |
| Why It Matters | Input |  |
| Expected Evidence | Input |  |
| Vendor Response Summary | Input |  |
| Evidence Received | Input |  |
| Evidence Sufficiency | Input | Dropdown `lst_Sufficiency` |
| Assessor Judgement | Input | Dropdown `lst_Judgement` |
| Follow-up Required? | Input | Dropdown `lst_YesNo` |
| Notes | Input |  |
| Lab / Workpaper Ref | Input | Course lab tag: Worked example = study it; Instructor demo = follow the lesson video; Independent = your exercise; Review & complete = challenge the pre-filled judgement; Extension = optional. Filter this column to find your rows. In professional use, record your working-paper reference here. |

### 13 VENDOR ASSESSMENT — `tblVendorDecision`

| Field | Type | Validation / notes |
|---|---|---|
| Vendor ID | Input (key) |  |
| Vendor Name | Formula |  |
| Decision Date | Input | Valid date |
| Proposed Use | Input |  |
| Decision Rationale | Input | Summarise the evidence for and against. Distinguish gaps that block use from gaps that can be closed by conditions. |
| Decision | Input | Dropdown `lst_VendorDecision` |
| Conditions / Required Assurance | Input | Specific, time-bound conditions (what, by when, evidence required). |
| Decision Authority | Input | Dropdown `lst_Owners` — Who may accept the residual supplier risk? High residual risk normally requires the AI Governance Committee or accountable executive. |
| Re-review Date | Input | Valid date |
| Completion | Formula |  |
| Lab / Workpaper Ref | Input | Course lab tag: Worked example = study it; Instructor demo = follow the lesson video; Independent = your exercise; Review & complete = challenge the pre-filled judgement; Extension = optional. Filter this column to find your rows. In professional use, record your working-paper reference here. |
| Assessment Rationale | Input | Assessor's reasoning: evidence considered → conclusion → reasoning → limitations → reasonable alternative conclusion. Filled in the instructor (Completed) edition only — write your own in the Student edition. |

### 14 CONTROL MATRIX — `tblControls`

| Field | Type | Validation / notes |
|---|---|---|
| Internal Control ID | Input (key) |  |
| Control Domain | Input | Dropdown `lst_Domain` |
| Control Name | Input (key) |  |
| Control Objective | Input |  |
| Control Description | Input |  |
| ISO 42001 Reference | Formula | Pulled from 17 FRAMEWORK CROSSWALK so mappings are maintained in one place. |
| NIST AI RMF Reference | Formula |  |
| EU AI Act Reference | Formula |  |
| ISO 27090 Reference | Formula |  |
| Applicable AI Systems | Input |  |
| Control Owner | Input | Dropdown `lst_Owners` |
| Control Type | Input | Dropdown `lst_ControlType` |
| Control Frequency | Input | Dropdown `lst_Frequency` |
| Expected Evidence | Input |  |
| Design Effectiveness | Input | Dropdown `lst_Effectiveness` — Design effectiveness: if the control operated exactly as described, would it address the risk? Assessed from documentation. |
| Operating Effectiveness | Input | Dropdown `lst_Effectiveness` — Operating effectiveness: did the control actually operate as designed throughout the period? Requires evidence of operation (records, logs, samples). |
| Assessment Status | Input | Dropdown `lst_ControlStatus` |
| Evidence Reference | Input |  |
| Gap | Input |  |
| Remediation Action | Input | Action ID from 16 ACTION PLAN. |
| Review Date | Input | Valid date |
| Completion | Formula |  |
| Lab / Workpaper Ref | Input | Course lab tag: Worked example = study it; Instructor demo = follow the lesson video; Independent = your exercise; Review & complete = challenge the pre-filled judgement; Extension = optional. Filter this column to find your rows. In professional use, record your working-paper reference here. |
| Assessment Rationale | Input | Assessor's reasoning: evidence considered → conclusion → reasoning → limitations → reasonable alternative conclusion. Filled in the instructor (Completed) edition only — write your own in the Student edition. |

### 15 EVIDENCE REGISTER — `tblEvidence`

| Field | Type | Validation / notes |
|---|---|---|
| Evidence ID | Input (key) |  |
| Evidence Title | Input (key) |  |
| Evidence Description | Input |  |
| Related AI System | Input | Dropdown `lst_Scope` |
| Related Control ID | Input | Dropdown `lst_ControlIDs` |
| Framework/Requirement Reference | Input |  |
| Evidence Owner | Input | Dropdown `lst_Owners` |
| Evidence Type | Input | Dropdown `lst_EvidenceType` |
| Collection Date | Input | Valid date |
| Review Date | Input | Valid date |
| Evidence Location or Hyperlink | Input | Relative link to the document. Case-study files live in the GlobalTech_Evidence_Pack folder — extract the pack ZIP into the SAME folder as this workbook so links open. In professional use, record your own document location. |
| Evidence Sufficiency | Input | Dropdown `lst_Sufficiency` — Evidence sufficiency: does this item prove the control/requirement for the full scope and period? Consider relevance, reliability, completeness and age. |
| Validity Status | Input | Dropdown `lst_Validity` |
| Reviewer | Input | Dropdown `lst_Owners` |
| Review Notes | Input |  |
| Review Alert | Formula |  |
| Completion | Formula |  |
| Course Module(s) | Input | Course modules in which this evidence is used (Student and Completed editions). |

### 16 ACTION PLAN — `tblActions`

| Field | Type | Validation / notes |
|---|---|---|
| Action ID | Input (key) |  |
| Source Assessment | Input | Dropdown `lst_SourceAssess` |
| Related AI System | Input | Dropdown `lst_Scope` |
| Related Risk/Control | Input |  |
| Gap Description | Input |  |
| Required Action | Input (key) |  |
| Action Owner | Input | Dropdown `lst_Owners` |
| Priority | Input | Dropdown `lst_Priority` |
| Open Date | Input | Valid date |
| Target Date | Input | Date ≥ Open Date |
| Completion Date | Input | Date ≥ Open Date — Date the work was finished. Status stays open until you change it—closing is never automatic. |
| Action Status | Input | Dropdown `lst_ActionStatus` |
| Days Overdue | Calculated output | Days past target date at the Status as-at date (HOME). Blank once closed or completed. |
| Evidence of Completion | Input |  |
| Verification Status | Input | Dropdown `lst_Verification` |
| Management Comments | Input |  |
| Ageing (Days Open) | Formula |  |
| Ageing Band | Formula |  |
| Integrity Check | Formula |  |
| Dashboard Rank Key | Formula |  |

### 17 FRAMEWORK CROSSWALK — `tblCrosswalk`

| Field | Type | Validation / notes |
|---|---|---|
| Internal Control ID | Input (key) | Dropdown `lst_ControlIDs` |
| Control Domain | Formula |  |
| ISO 42001 Mapping | Input |  |
| ISO 42001 Relationship | Input | Dropdown `lst_MapType` |
| NIST AI RMF Mapping | Input |  |
| NIST Relationship | Input | Dropdown `lst_MapType` |
| EU AI Act Obligation | Input |  |
| EU AI Act Relationship | Input | Dropdown `lst_MapType` |
| ISO 27090 Mapping | Input |  |
| ISO 27090 Relationship | Input | Dropdown `lst_MapType` |
| Mapping Rationale | Input |  |
| Mapping Confidence | Input | Dropdown `lst_Confidence` |
| Evidence Required | Formula |  |
| Source Reference | Input | Framework and version for every mapping: ISO/IEC 42001:2023; NIST AI 100-1 AI RMF 1.0; Regulation (EU) 2024/1689 as amended by (EU) 2026/1744; ISO/IEC 27090:2026. |
| Last Verified Date | Input | Valid date |
| EU AI Act Actor & Applicability | Input | Which actor carries the AI Act duty (provider / deployer / other) and when it applies. A provider duty is not automatically a deployer duty. |
| Applicable Scope | Formula | AI systems the internal control applies to (from 14 CONTROL MATRIX). |
| Validation Status | Input | Dropdown `lst_Validation` — Validated = checked against the source; Requires validation = unverified, do not rely on it; Disputed = reviewer disagrees (see notes). |
| Validation Notes | Input |  |
| Lab / Workpaper Ref | Input | Course lab tag: Worked example = study it; Instructor demo = follow the lesson video; Independent = your exercise; Review & complete = challenge the pre-filled judgement; Extension = optional. Filter this column to find your rows. In professional use, record your working-paper reference here. |
