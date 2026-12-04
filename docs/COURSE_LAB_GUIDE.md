# Course Lab Guide

Module-by-module practical assignments for **The AI Governance & Risk Practitioner Masterclass**. The same guide is in the Student workbook on worksheet **02B COURSE LAB GUIDE**.

## How the labs work

- Every assessment row in the workbook has a **Lab / Workpaper Ref** tag. Filter that column to find your rows.
  - *Worked example*: already complete; study it.
  - *Instructor demo*: follow the lesson video.
  - *Independent*: your exercise.
  - *Review & complete*: challenge a pre-filled judgement.
  - *Validate mapping*: verify a framework mapping.
  - *Extension*: optional.
- Support decreases as the course progresses:
  - Modules 1–5: guided.
  - Modules 6–7: semi-independent.
  - Modules 9–10: independent.
  - Module 11: brings earlier work together.
  - Module 12: independent capstone.
- **Module 8 is not taught.** Worksheet *11 ISO 27090 SECURITY* is an optional advanced exercise.
- Keep the HOME **Status as-at date** at **03-Nov-2026** for Modules 1–11. Change it to **15-Feb-2027** only in Module 12.
- NIST AI RMF and ISO/IEC 42001 use a 0–3 implementation scale: 0 Not implemented · 1 Partially · 2 Largely · 3 Fully. Evidence sufficiency is judged separately and never changes the score.
- **Reference solutions for Modules 1–11** are in `GlobalTech_AI_Governance_Toolkit_Completed_v2.xlsx`. Attempt each module in the Student workbook first, then compare. The capstone (Module 12) has no published solution.

| Module | Title | Level | Worksheet(s) | Time |
|---|---|---|---|---|
| 1 | [Introduction to AI Governance](#module-1) | Guided | 01 HOME · 02 START HERE · 04 GOVERNANCE RACI | 30 min |
| 2 | [AI Fundamentals for Governance Professionals](#module-2) | Guided | 05 AI SYSTEM INVENTORY (read) · 06 AI SYSTEM PROFILE | 40 min |
| 3 | [AI System Discovery and Inventory](#module-3) | Guided | 05 AI SYSTEM INVENTORY · 06 AI SYSTEM PROFILE | 60 min |
| 4 | [Practical AI Risk Assessment](#module-4) | Guided | 07 AI RISK REGISTER · 16 ACTION PLAN | 75 min |
| 5 | [NIST AI RMF in Practice](#module-5) | Guided → semi-independent | 08 NIST AI RMF | 90 min |
| 6 | [ISO/IEC 42001 in Practice](#module-6) | Semi-independent | 09 ISO 42001 GAP (gap assessment + SoA working paper) | 120 min |
| 7 | [EU AI Act in Practice](#module-7) | Semi-independent | 10 EU AI ACT | 90 min |
| 8 | [Not taught — optional ISO/IEC 27090 advanced exercise](#module-8) | Optional | 11 ISO 27090 SECURITY (optional) | Optional (60 min) |
| 9 | [AI Impact Assessment](#module-9) | Independent | 12 AI IMPACT ASSESSMENT (matrix + register) | 90 min |
| 10 | [Third-Party AI Governance](#module-10) | Independent | 13 VENDOR ASSESSMENT (Parts A, B, C) | 75 min |
| 11 | [Unified AI Governance Controls](#module-11) | Integrative | 14 CONTROL MATRIX · 15 EVIDENCE REGISTER · 17 FRAMEWORK CROSSWALK · 18 MGMT DASHBOARD | 120 min |
| 12 | [Final Capstone: AI Expansion Readiness](#module-12) | Capstone — independent | 19 CISO SUMMARY (plus your earlier work and 18 MGMT DASHBOARD) | 2–3 hours |

<a id="module-1"></a>
## Module 1 — Introduction to AI Governance

**Level:** Guided · **Estimated time:** 30 min

**Learning objective.** Understand GlobalTech's AI governance set-up and how the toolkit links systems, risks, controls, evidence and actions.

**Worksheet(s):** 01 HOME · 02 START HERE · 04 GOVERNANCE RACI  
**AI system(s):** All four (GT-AI-001 to GT-AI-004)  
**Evidence:** EV-001, EV-018

**Instructor demonstration.** Tour HOME (KPIs, workflow, progress). Open EV-001 AI Governance Policy and EV-018 draft RACI. Trace one thread: R-001 → action A-001 → evidence EV-005 → control FAI-01.

**Your exercise.** On 04 GOVERNANCE RACI, find the RACI activities whose Accountability check shows '⚠ Needs exactly one A'. Using EV-001 (roles section) and EV-018, assign exactly one Accountable role to each and adjust R/C/I where needed. Explain each choice in the Notes column of the relevant role row.

**Expected completed fields / rows.** RACI matrix: every activity row shows '✓ One accountable'.

**Deliverable.** Corrected AI governance RACI.

**Checklist**

- [ ] HOME 'Status as-at date' left at 03-Nov-2026 (do not change until Module 12)
- [ ] Every RACI activity shows ✓
- [ ] Reasoning recorded

**Comparing your work.** After finishing every row tagged for this module, open GlobalTech_AI_Governance_Toolkit_Completed_v2.xlsx and compare the SAME rows. Compare reasoning in 'Assessment Rationale', not just ratings — different ratings can be acceptable if your evidence supports them.

<a id="module-2"></a>
## Module 2 — AI Fundamentals for Governance Professionals

**Level:** Guided · **Estimated time:** 40 min

**Learning objective.** Recognise how AI system types (predictive, generative, RAG, agentic) create different governance concerns.

**Worksheet(s):** 05 AI SYSTEM INVENTORY (read) · 06 AI SYSTEM PROFILE  
**AI system(s):** GT-AI-002 Employee Knowledge Assistant (RAG); GT-AI-004 Autonomous IT Support Agent (agentic)  
**Evidence:** EV-010, EV-011, EV-022

**Instructor demonstration.** Use the Profile Viewer to compare GT-AI-002 and GT-AI-004: inputs, outputs, autonomy and integrations. Show where each system's concerns come from (data access vs. tool actions).

**Your exercise.** In the PROFILE REGISTER on 06, complete 'AI Capabilities', 'Known Limitations' and 'Initial Governance Concerns' for GT-AI-002 and GT-AI-004 using EV-010 and EV-011. State facts from the evidence; mark anything unconfirmed as 'Unknown — to confirm with <owner>'.

**Expected completed fields / rows.** 06 PROFILE REGISTER: GT-AI-002 and GT-AI-004 — the three fields above.

**Deliverable.** Two system descriptions focused on governance concerns.

**Checklist**

- [ ] Each concern linked to a specific system feature
- [ ] No guessed technical facts

**Comparing your work.** After finishing every row tagged for this module, open GlobalTech_AI_Governance_Toolkit_Completed_v2.xlsx and compare the SAME rows. Compare reasoning in 'Assessment Rationale', not just ratings — different ratings can be acceptable if your evidence supports them.

<a id="module-3"></a>
## Module 3 — AI System Discovery and Inventory

**Level:** Guided · **Estimated time:** 60 min

**Learning objective.** Build a complete, defensible AI system inventory and system profiles.

**Worksheet(s):** 05 AI SYSTEM INVENTORY · 06 AI SYSTEM PROFILE  
**AI system(s):** All four  
**Evidence:** EV-002, EV-010, EV-011, EV-016

**Instructor demonstration.** Resolve GT-AI-001 'Sensitive Data Used? = Unknown' by reasoning about inferred special-category data; show Record Completeness and Review Alert updating.

**Your exercise.** Bring all four inventory records to 100% Record Completeness: GT-AI-002 Technical Owner; GT-AI-003 Human Oversight Available?; GT-AI-004 Last/Next Review Dates; re-check every 'Unknown'. Then complete the GT-AI-002 and GT-AI-004 rows of the 06 PROFILE REGISTER until Profile Completion shows Complete.

**Expected completed fields / rows.** 05: Record Completeness = 100% for 4 systems. 06: Profile Completion = Complete for GT-AI-002 and GT-AI-004.

**Deliverable.** Complete AI System Inventory and two system profiles.

**Checklist**

- [ ] No blank core fields
- [ ] Review alerts resolved or explained
- [ ] Unconfirmed facts flagged, not guessed

**Comparing your work.** After finishing every row tagged for this module, open GlobalTech_AI_Governance_Toolkit_Completed_v2.xlsx and compare the SAME rows. Compare reasoning in 'Assessment Rationale', not just ratings — different ratings can be acceptable if your evidence supports them.

<a id="module-4"></a>
## Module 4 — Practical AI Risk Assessment

**Level:** Guided · **Estimated time:** 75 min

**Learning objective.** Score inherent and residual AI risk and justify residual ratings with evidence of control effectiveness.

**Worksheet(s):** 07 AI RISK REGISTER · 16 ACTION PLAN  
**AI system(s):** All four  
**Evidence:** EV-003, EV-005, EV-006, EV-010, EV-011, EV-015, EV-017, EV-021

**Instructor demonstration.** Complete R-002 (Instructor demo): judge control effectiveness from EV-006, score residual likelihood and impact, choose treatment and link an action.

**Your exercise.** Filter 'Lab / Workpaper Ref' = 'M4 · Independent' (R-003, R-004, R-006, R-008, R-009, R-010). For each: confirm inherent scores, record Control Effectiveness, Residual Likelihood and Impact, Risk Owner, Treatment Strategy, Status, Supporting Evidence and a Treatment Action ID (add the action in 16 ACTION PLAN if it does not exist). Explain residual scores in 'Assessment Rationale'.

**Expected completed fields / rows.** 07: Assessment Completion = Complete for the 7 lab rows. 16: one action per treated risk.

**Deliverable.** Completed AI Risk Register with treatment actions.

**Checklist**

- [ ] Residual never lower because 'a control exists' without evidence
- [ ] Every High/Critical residual has an action
- [ ] Rationale cites evidence IDs

**Comparing your work.** After finishing every row tagged for this module, open GlobalTech_AI_Governance_Toolkit_Completed_v2.xlsx and compare the SAME rows. Compare reasoning in 'Assessment Rationale', not just ratings — different ratings can be acceptable if your evidence supports them.

<a id="module-5"></a>
## Module 5 — NIST AI RMF in Practice

**Level:** Guided → semi-independent · **Estimated time:** 90 min

**Learning objective.** Conduct a NIST AI RMF gap assessment using the workbook's 0–3 implementation scale and a separate evidence-sufficiency judgement.

**Worksheet(s):** 08 NIST AI RMF  
**AI system(s):** Programme + GT-AI-001, GT-AI-003, GT-AI-004  
**Evidence:** EV-001, EV-002, EV-004, EV-005, EV-006, EV-007, EV-008, EV-011, EV-012, EV-013, EV-016, EV-017, EV-018

**Instructor demonstration.** Assess NIST-01, NIST-04 and NIST-13: read the evidence, set Implementation Status (0 Not implemented · 1 Partially · 2 Largely · 3 Fully), then Evidence Sufficiency, gap and recommendation.

**Your exercise.** Review the GlobalTech governance evidence named in each row's 'Expected Evidence'. Assess the 12 'M5 · Independent (core)' items — three each from GOVERN, MAP, MEASURE and MANAGE. For each, record Evidence Reference, Evidence Sufficiency, Implementation Status, Gap Description, Recommendation, Action Owner, Due Date and your reasoning. 'Extension (optional)' rows are for extra practice.

**Expected completed fields / rows.** 08: Completion = Complete for the 12 core rows (+ demo rows). Function summary populated.

**Deliverable.** NIST AI RMF gap assessment with function summary.

**Checklist**

- [ ] Status and sufficiency judged separately
- [ ] Low-assurance items explained
- [ ] Every gap has a recommendation and owner

**Comparing your work.** After finishing every row tagged for this module, open GlobalTech_AI_Governance_Toolkit_Completed_v2.xlsx and compare the SAME rows. Compare reasoning in 'Assessment Rationale', not just ratings — different ratings can be acceptable if your evidence supports them.

<a id="module-6"></a>
## Module 6 — ISO/IEC 42001 in Practice

**Level:** Semi-independent · **Estimated time:** 120 min

**Learning objective.** Assess AI management system readiness and draft selected Statement of Applicability entries.

**Worksheet(s):** 09 ISO 42001 GAP (gap assessment + SoA working paper)  
**AI system(s):** Programme (AI management system)  
**Evidence:** EV-001, EV-002, EV-003, EV-008, EV-012, EV-015, EV-018, EV-019, EV-022

**Instructor demonstration.** Assess ISO-03 (scope) and ISO-09 (SoA); complete SOA-05 showing the difference between applicability and effectiveness.

**Your exercise.** (1) For 'M6 · Review & complete' rows, challenge the pre-filled judgement against the evidence, correct it if needed and add Recommended Action, Owner and Due Date. (2) Assess every 'M6 · Independent' row from scratch. (3) In the SoA working paper, complete SOA-02 to SOA-10: applicability decision, justification linked to risks, evidence reference and implementation status.

**Expected completed fields / rows.** 09: Completion = Complete for all lab rows; SoA Completion = Complete for SOA-01 to SOA-10.

**Deliverable.** AIMS readiness assessment and SoA working paper.

**Checklist**

- [ ] Exclusions justified (if any)
- [ ] Applicability not confused with effectiveness
- [ ] Readiness summary interpreted

**Comparing your work.** After finishing every row tagged for this module, open GlobalTech_AI_Governance_Toolkit_Completed_v2.xlsx and compare the SAME rows. Compare reasoning in 'Assessment Rationale', not just ratings — different ratings can be acceptable if your evidence supports them.

<a id="module-7"></a>
## Module 7 — EU AI Act in Practice

**Level:** Semi-independent · **Estimated time:** 90 min

**Learning objective.** Investigate applicability: role, prohibited practices, Annex I/III, Article 6(3), transparency, obligations and dates — without treating the result as a legal conclusion.

**Worksheet(s):** 10 EU AI ACT  
**AI system(s):** GT-AI-001 (demo); GT-AI-002, GT-AI-003, GT-AI-004 (you)  
**Evidence:** EV-002, EV-012, EV-013, EV-020, EV-022

**Instructor demonstration.** Walk GT-AI-001 through the 8-step workflow, including role rationale, Art. 6(3) consideration and why a FRIA is not automatically required.

**Your exercise.** Complete the GT-AI-002, GT-AI-003 and GT-AI-004 rows: Use Context, Role, Role Rationale, all screening columns, Prohibited-Practice Screening Notes, Art. 6(3) consideration, Preliminary Classification, Classification Rationale, Legal Review status, Applicable Obligations, Implementation Deadline and Assessment Limitations. Then assess every 'M7 · Independent' obligation row (Implementation Status, evidence, linked control).

**Expected completed fields / rows.** 10: Completion = Complete for 4 systems; obligation rows updated.

**Deliverable.** Preliminary EU AI Act classification memo (in the workbook) and obligations register.

**Checklist**

- [ ] Role justified per system
- [ ] Applicable-now vs later obligations distinguished
- [ ] Legal status kept separate from implementation

**Comparing your work.** After finishing every row tagged for this module, open GlobalTech_AI_Governance_Toolkit_Completed_v2.xlsx and compare the SAME rows. Compare reasoning in 'Assessment Rationale', not just ratings — different ratings can be acceptable if your evidence supports them.

<a id="module-8"></a>
## Module 8 — Not taught — optional ISO/IEC 27090 advanced exercise

**Level:** Optional · **Estimated time:** Optional (60 min)

**Learning objective.** Optional bonus for cybersecurity professionals: assess AI-specific threats using the threat library.

**Worksheet(s):** 11 ISO 27090 SECURITY (optional)  
**AI system(s):** GT-AI-002, GT-AI-003, GT-AI-004  
**Evidence:** EV-010, EV-011, EV-022

**Instructor demonstration.** None — not in the recorded course.

**Your exercise.** Optional: complete Assessment Result, Residual Concern and Recommended Action for SEC-A rows that are blank. Not required for the capstone; not a substitute for the official standard.

**Expected completed fields / rows.** 11: optional.

**Deliverable.** Optional AI security threat assessment.

**Checklist**

- [ ] Optional

**Comparing your work.** After finishing every row tagged for this module, open GlobalTech_AI_Governance_Toolkit_Completed_v2.xlsx and compare the SAME rows. Compare reasoning in 'Assessment Rationale', not just ratings — different ratings can be acceptable if your evidence supports them.

<a id="module-9"></a>
## Module 9 — AI Impact Assessment

**Level:** Independent · **Estimated time:** 90 min

**Learning objective.** Evaluate impacts on people — fairness, transparency, explainability, oversight, accessibility — and decide when specialist review is needed.

**Worksheet(s):** 12 AI IMPACT ASSESSMENT (matrix + register)  
**AI system(s):** GT-AI-001 Recruitment Screening AI; GT-AI-003 Customer Service AI  
**Evidence:** EV-003, EV-005, EV-006, EV-010, EV-017, EV-020

**Instructor demonstration.** Continue the GT-AI-001 column (Fairness, Transparency) and record assessment IA-002 in the register.

**Your exercise.** Complete every narrative field and all nine concern ratings for GT-AI-001, then assess GT-AI-003 in its column. Consider limitations of historical hiring data, possible discriminatory outcomes and inadequate explanations to applicants. Record IA-004 (GT-AI-003) in the IMPACT ASSESSMENT REGISTER with conclusion, review triggers and next review date. Check the automatic specialist-review flags.

**Expected completed fields / rows.** 12: Assessment completion = Complete for GT-AI-001 and GT-AI-003; register rows IA-002 and IA-004 Complete.

**Deliverable.** Two impact assessments with approval recommendations.

**Checklist**

- [ ] Answers cite evidence, not vendor claims
- [ ] Specialist/legal flags explained
- [ ] Review triggers recorded

**Comparing your work.** After finishing every row tagged for this module, open GlobalTech_AI_Governance_Toolkit_Completed_v2.xlsx and compare the SAME rows. Compare reasoning in 'Assessment Rationale', not just ratings — different ratings can be acceptable if your evidence supports them.

<a id="module-10"></a>
## Module 10 — Third-Party AI Governance

**Level:** Independent · **Estimated time:** 75 min

**Learning objective.** Assess an AI supplier and make a defensible approval decision with conditions and the right decision authority.

**Worksheet(s):** 13 VENDOR ASSESSMENT (Parts A, B, C)  
**AI system(s):** GT-AI-003 — supplier Brightline Support AI Ltd (VEN-002)  
**Evidence:** EV-004, EV-009, EV-021, EV-022, EV-023, EV-024

**Instructor demonstration.** Discuss DDQ-01 to DDQ-06 (worked examples): weak assurance vs missing evidence vs requires clarification.

**Your exercise.** Judge DDQ-07 to DDQ-21 (Evidence Sufficiency, Assessor Judgement, Follow-up). Update VEN-002 in Part A (Outstanding Concerns, Vendor Risk Rating, Review Status). In Part C decide: Approved / Conditionally approved / Deferred pending further assurance / Rejected for the proposed use — with rationale, specific conditions, decision authority and re-review date.

**Expected completed fields / rows.** 13: DDQ-07–21 judged; VEN-002 Completion = Complete; Part C VEN-002 Complete.

**Deliverable.** Supplier assessment and decision recommendation.

**Checklist**

- [ ] Each judgement cites the document
- [ ] Conditions are specific and time-bound
- [ ] Authority matches residual risk

**Comparing your work.** After finishing every row tagged for this module, open GlobalTech_AI_Governance_Toolkit_Completed_v2.xlsx and compare the SAME rows. Compare reasoning in 'Assessment Rationale', not just ratings — different ratings can be acceptable if your evidence supports them.

<a id="module-11"></a>
## Module 11 — Unified AI Governance Controls

**Level:** Integrative · **Estimated time:** 120 min

**Learning objective.** Map controls across frameworks, assess control effectiveness from evidence and produce executive reporting.

**Worksheet(s):** 14 CONTROL MATRIX · 15 EVIDENCE REGISTER · 17 FRAMEWORK CROSSWALK · 18 MGMT DASHBOARD  
**AI system(s):** All four  
**Evidence:** EV-001 to EV-024

**Instructor demonstration.** Conclude HOV-01 and SEC-02 (evidence requested): design vs operating effectiveness. Validate one mapping on 17.

**Your exercise.** (1) Assess every 'M11 · Independent' control: Design and Operating Effectiveness, Assessment Status, Evidence Reference, Gap, Remediation Action. (2) Complete Evidence Register reviews for items missing Sufficiency, Validity or Reviewer. (3) Validate the 8 'Validate mapping' rows on 17 (Validation Status + Notes). (4) Write the Management Commentary on 18 using the dashboard figures.

**Expected completed fields / rows.** 14: Completion = Complete for all controls; 15: all items Complete; 17: 8 validations; 18: commentary.

**Deliverable.** Unified control assessment and management dashboard commentary.

**Checklist**

- [ ] No control rated Effective without operating evidence
- [ ] Mappings not accepted blindly
- [ ] Commentary distinguishes completion, effectiveness, sufficiency and exposure

**Comparing your work.** After finishing every row tagged for this module, open GlobalTech_AI_Governance_Toolkit_Completed_v2.xlsx and compare the SAME rows. Compare reasoning in 'Assessment Rationale', not just ratings — different ratings can be acceptable if your evidence supports them.

<a id="module-12"></a>
## Module 12 — Final Capstone: AI Expansion Readiness

**Level:** Capstone — independent · **Estimated time:** 2–3 hours

**Learning objective.** Give the CISO an independent, evidence-based view of whether GlobalTech's AI governance is ready for its 2027 AI expansion, and what to fix first.

**Worksheet(s):** 19 CISO SUMMARY (plus your earlier work and 18 MGMT DASHBOARD)  
**AI system(s):** Programme (all four systems)  
**Evidence:** EV-025, EV-029, EV-030, EV-031, EV-032 (M12_Capstone folder); EV-026–EV-028 optional

**Instructor demonstration.** None — read the CISO brief (M12_Capstone/00_CISO_Capstone_Brief.pdf). The video shows where each part of the answer goes on sheet 19.

**Your exercise.** (1) Set HOME 'Status as-at date' to 15-Feb-2027. (2) Review your Modules 3–11 work and the dashboard on 18. (3) Read EV-030, EV-032, EV-029, EV-025 and EV-031. (4) On 19 CISO SUMMARY, rate the six areas of the Readiness Scorecard (Ready / Partly ready / Not ready) with evidence and the main gap. (5) Choose a Readiness Verdict. (6) List five priorities, each marked Fix before expanding / Fix during 2027 / Monitor, with an owner and target date. (7) Complete scope and basis, overall conclusion, top three findings and decisions required, then export sheet 19 to PDF. You do not need to update the registers.

**Expected completed fields / rows.** 19: Readiness Verdict, six scorecard rows, five priorities with timing, owner and date, overall conclusion, top three findings, decisions required.

**Deliverable.** Executive AI governance readiness assessment for the CISO (sheet 19 exported to PDF, about two pages).

**Checklist**

- [ ] Every readiness rating cites evidence
- [ ] Improvements are recognised, not just gaps
- [ ] Owner-reported 'Closed' actions are not taken at face value
- [ ] Each priority has a timing, an owner and a date
- [ ] The decisions for the Executive Committee are explicit

**Comparing your work.** Do not use the Completed workbook for Module 12 — it reflects the November 2026 baseline. There is no published capstone solution; it is assessed against the course rubric.
