# Requirements Validation Register

## 1. Purpose and Scope

### Purpose

This register records the current requirements inventory and their validation evidence for the AI Academic Advisor Platform.

It follows `docs/analysis/REQUIREMENTS_VALIDATION_STRATEGY.md` as the governing method. It records validation status and evidence only; it does not grant university approval, academic authority, permission, or implementation authorization.

### Scope

The register covers the requirements and requirement identifiers found in the current repository analysis for the Faculty of Artificial Intelligence at Menoufia University, across:

- Data Science
- Machine Intelligence
- Cybersecurity
- Intelligent Systems

The current MVP analysis covers:

- Arabic academic Q&A grounded in approved official sources.
- Student academic-record access.
- Deterministic, advisory course eligibility guidance.
- Proposed semester-load evaluation.
- Explanation of existing evaluation results and supporting evidence.

Actual course registration and Advising Case Management remain outside the MVP.

### Status boundary

Validation for analysis does not equal:

- Formal university approval.
- Formal authority assignment.
- Authorization to implement.
- Approval of a business rule for automated execution.

Requirements that have not yet undergone individual validation use `Not yet assessed`. This temporary register status is not a formal validation outcome from the governing strategy.

---

## 2. Validation Register Structure

Each inventoried requirement should record:

| Field | Definition |
|---|---|
| Requirement ID | Exact existing identifier; do not invent an identifier. |
| Requirement Title | Exact existing title, or an explicit unavailable-title notation. |
| Requirement Statement | Exact located requirement statement, or explicit notice that no authoritative description was found. |
| Requirement Category | FR, SR, NFR, or role-specific FR. |
| Source Document | Exact repository document containing the requirement or traceability reference. |
| Source Section | Exact heading or section containing the requirement. |
| Related Use Cases | Existing use-case IDs supported by the available evidence. |
| Related Business Rules | Directly relevant BR/AMB identifiers only when supported; otherwise none or unavailable. |
| MVP Classification | Existing classification or explicit unresolved classification. |
| Validation Status | Strategy status or `Not yet assessed`. |
| University Approval Status | Approved, proposed, pending, unresolved, or not applicable, based only on evidence. |
| Implementation Readiness | Ready, conditional, blocked, or not assessed, based only on evidence. |
| Identified Issues | Known ambiguities, conflicts, or traceability gaps. |
| Missing Evidence or Dependencies | University decisions, official sources, permissions, formulas, procedures, or data needed for validation. |
| Reviewer Notes | Evidence-based observations and future review actions. |

### Status fields

Validation statuses are:

- `Validated for analysis`
- `Needs clarification`
- `Inconsistent`
- `Not verifiable yet`
- `Blocked by an external dependency`
- `Out of scope`
- `Pending university approval`

Temporary initial status:

- `Not yet assessed`

University Approval Status and Implementation Readiness remain separate fields.

---

## 3. Requirement Inventory

### 3.1 General project requirements

The following identifiers and descriptions are directly located in `docs/analysis/PRODUCT_REQUIREMENTS.md`.

| Requirement ID | Requirement Title | Requirement Statement | Category | Source Document | Source Section | MVP Classification | University Approval Status | Implementation Readiness |
|---|---|---|---|---|---|---|---|---|
| FR-01 | Student Academic Record View | The system must allow a student to view their own authorized academic profile and record; show applicable program, cohort, academic year, and study-plan context when available; show record source and update date when available; warn for missing, stale, incomplete, or inconsistent data; and not edit official records. | FR | `docs/analysis/PRODUCT_REQUIREMENTS.md` | `MVP Functional Requirements — FR-01` | MVP | Proposed/pending university approval | Not assessed |
| FR-02 | Academic Information and Regulation Q&A | The system must accept student questions about official academic bylaws and supported academic information; ground answers in approved sources; include source references and page numbers whenever possible; identify applicable regulation version/effective date when supplied; return an explicit unsupported, ambiguous, or insufficient-evidence status when evidence is missing or conflicting; and not invent or infer a university rule. | FR | `docs/analysis/PRODUCT_REQUIREMENTS.md` | `MVP Functional Requirements — FR-02` | MVP | Proposed/pending university approval | Not assessed |
| FR-03 | Course Eligibility Guidance | The system must evaluate course eligibility for the student's own authorized record, for each individual course, using available approved inputs; explain eligible/ineligible results; return insufficient-data or review status for missing/inconsistent data; and not assume missing requirements are satisfied or unsatisfied. | FR | `docs/analysis/PRODUCT_REQUIREMENTS.md` | `MVP Functional Requirements — FR-03` | MVP | Proposed/pending university approval | Not assessed |
| FR-04 | Advisory Result Boundary | Eligibility guidance must be advisory; actual registration must be identified as separate; the system must not register, approve an exception/override, or make a final decision; final decisions remain with university-authorized authority. | FR | `docs/analysis/PRODUCT_REQUIREMENTS.md` | `MVP Functional Requirements — FR-04` | MVP | Proposed/pending university approval | Not assessed |
| FR-05 | Program and Cohort Context | The system must preserve program/cohort context, distinguish all four programs, avoid inferring a plan/regulation when context is uncertain, and keep historical regulation/study-plan versions distinguishable. | FR | `docs/analysis/PRODUCT_REQUIREMENTS.md` | `MVP Functional Requirements — FR-05` | MVP | Proposed/pending university approval | Not assessed |
| FR-06 | Human Review and Escalation | The system must provide an approved route for unsupported questions and unresolved eligibility data, identify when human review is required, avoid in-platform case creation unless separately approved, and preserve context for a human reviewer. | FR | `docs/analysis/PRODUCT_REQUIREMENTS.md` | `MVP Functional Requirements — FR-06` | MVP | Proposed/pending university approval | Not assessed |
| FR-07 | Role-Based Access | The system must restrict access according to approved roles/scope, limit students to their own data and advisors to explicitly authorized students, follow university-approved Student Affairs/Faculty Administrator authority, and deny unauthorized access. | FR | `docs/analysis/PRODUCT_REQUIREMENTS.md` | `MVP Functional Requirements — FR-07` | MVP | Proposed/pending university approval | Not assessed |

| Requirement ID | Requirement Title | Requirement Statement | Category | Source Document | Source Section | MVP Classification | University Approval Status | Implementation Readiness |
|---|---|---|---|---|---|---|---|---|
| SR-01 | Source and Version Management | Approved documents must have source metadata; applicable program, cohort, academic year, regulation version, and effective date must be preserved when supplied; superseded documents remain distinguishable; conflicting sources are flagged for human review. | SR | `docs/analysis/PRODUCT_REQUIREMENTS.md` | `Supporting Requirements — SR-01` | Supporting | Proposed/pending university approval | Not assessed |
| SR-02 | Data Quality | Required student fields must be identified by the university; missing, invalid, duplicate, or conflicting values must be flagged; record corrections must preserve source/change history; eligibility data must be approved for use. | SR | `docs/analysis/PRODUCT_REQUIREMENTS.md` | `Supporting Requirements — SR-02` | Supporting | Proposed/pending university approval | Not assessed |
| SR-03 | Auditability | The system must preserve source used, regulation version, student-record date, status returned, and audit access to sensitive student data. | SR | `docs/analysis/PRODUCT_REQUIREMENTS.md` | `Supporting Requirements — SR-03` | Supporting | Proposed/pending university approval | Not assessed |

| Requirement ID | Requirement Title | Requirement Statement | Category | Source Document | Source Section | MVP Classification | University Approval Status | Implementation Readiness |
|---|---|---|---|---|---|---|---|---|
| NFR-01 | Accuracy and Trust | Answers and eligibility explanations must be reproducible from approved evidence, source citations must be visible, uncertainty/limitations explicit, and academic rules must not be invented. | NFR | `docs/analysis/PRODUCT_REQUIREMENTS.md` | `Non-Functional Requirement Areas — NFR-01` | Supporting | Proposed/pending university approval | Not assessed |
| NFR-02 | Security and Privacy | Least-privilege access, student-data protection, approved authentication/session controls, sensitive-access logging, and explicit approval for export/download behavior are required. | NFR | `docs/analysis/PRODUCT_REQUIREMENTS.md` | `Non-Functional Requirement Areas — NFR-02` | Supporting | Proposed/pending university approval | Not assessed |
| NFR-03 | Reliability | Record/source failure must not produce a definitive result; eligibility checks preserve exact context; the system recovers safely from unavailable/incomplete data. | NFR | `docs/analysis/PRODUCT_REQUIREMENTS.md` | `Non-Functional Requirement Areas — NFR-03` | Supporting | Proposed/pending university approval | Not assessed |
| NFR-04 | Usability and Accessibility | Users must distinguish final/advisory/unresolved results, required languages/accessibility targets require approval, and users must identify missing context/next steps. | NFR | `docs/analysis/PRODUCT_REQUIREMENTS.md` | `Non-Functional Requirement Areas — NFR-04` | Supporting | Proposed/pending university approval | Not assessed |
| NFR-05 | Maintainability | Regulation/study-plan versions remain separately identifiable; source metadata/context remain maintainable; requirements/rules remain traceable to approved evidence. | NFR | `docs/analysis/PRODUCT_REQUIREMENTS.md` | `Non-Functional Requirement Areas — NFR-05` | Supporting | Proposed/pending university approval | Not assessed |
| NFR-06 | Availability and Performance | Availability, response-time, concurrency, and support targets require university approval and must be measured against approved pilot usage. | NFR | `docs/analysis/PRODUCT_REQUIREMENTS.md` | `Non-Functional Requirement Areas — NFR-06` | Supporting | Proposed/pending university approval | Not assessed |

### 3.2 Role-specific functional requirements

Four standalone proposed Functional Requirements reports are available in the repository:

- `docs/analysis/functional_requirements/STUDENT_FUNCTIONAL_REQUIREMENTS.md`
  - STU-FR-01 to STU-FR-07 (7 requirements).
- `docs/analysis/functional_requirements/ACADEMIC_ADVISOR_FUNCTIONAL_REQUIREMENTS.md`
  - ADV-FR-01 to ADV-FR-07 (7 requirements).
- `docs/analysis/functional_requirements/STUDENT_AFFAIRS_STAFF_FUNCTIONAL_REQUIREMENTS.md`
  - STAFF-FR-01 to STAFF-FR-06 (6 requirements).
- `docs/analysis/functional_requirements/FACULTY_ADMINISTRATOR_FUNCTIONAL_REQUIREMENTS.md`
  - FA-FR-01 to FA-FR-06 (6 requirements).

The four reports contain 26 defined role-specific functional requirements. Their descriptions and use-case mappings are available for individual validation.

All 26 requirements remain proposed and pending review and university validation. Their presence in the repository does not constitute formal university approval.

STAFF-FR-07 and FA-FR-07 are legacy identifiers associated with deferred use cases. They are not defined as current standalone functional requirements and must not be included in the count of the 26 defined requirements.

---

## 4. Traceability Inventory

### 4.1 General requirements

| Requirement | Available use-case mappings | Directly relevant business rules | Mapping status |
|---|---|---|---|
| FR-01 | STU-UC-01, STU-UC-04, ADV-UC-03, STAFF-UC-02 | None independently verified | Supported by use-case matrices; not a complete one-to-one mapping. |
| FR-02 | STU-UC-02, STU-UC-03, STU-UC-07, ADV-UC-05, ADV-UC-06 | No directly applicable approved rule identified | Supported by use-case matrices. |
| FR-03 | STU-UC-06, ADV-UC-04, ADV-UC-06 | BR-004 to BR-012 and BR-034 as potentially relevant draft discovery rules; BR-036 requires clarification and is not approved for automated execution. No listed rule is approved for automated execution. | Use-case mapping supported; business-rule mapping is conditional and incomplete. |
| FR-04 | STU-UC-06, STU-UC-07, ADV-UC-04, ADV-UC-06 | None | Supported. |
| FR-05 | STU-UC-01, STU-UC-02, STU-UC-03, STU-UC-04, STU-UC-05, FA-UC-03 | No directly applicable approved rule identified | Supported. |
| FR-06 | STU-UC-08, ADV-UC-07 | None | Supported; external procedure is unresolved. |
| FR-07 | STU-UC-01, ADV-UC-01, STAFF-UC-01, FA-UC-01 | None | Supported; role scope/permissions unresolved. |
| SR-01 | STU-UC-02, STU-UC-07, FA-UC-04, FA-UC-05, FA-UC-06 | No directly relevant business rule mapping has been independently established at this stage. Any future mapping must be supported by the specific requirement and source evidence. | Supported; exact source ownership and mappings unresolved. |
| SR-02 | STU-UC-04, STU-UC-06, STAFF-UC-03 to STAFF-UC-06, FA-UC-01, FA-UC-05 | No directly relevant business rule mapping has been independently established at this stage. Any future mapping must be supported by the specific requirement and source evidence. | Supported; official data definitions unresolved. |
| SR-03 | STU-UC-04, STU-UC-06, ADV-UC-01, ADV-UC-03, ADV-UC-04, STAFF-UC-01 to STAFF-UC-06, FA-UC-01, FA-UC-07 | None | Supported; audit and retention requirements unresolved. |
| NFR-01 | STU-UC-02, STU-UC-06, STU-UC-07, ADV-UC-05, ADV-UC-06 | No approved rule is established for automated execution | Supported by requirement intent; acceptance evidence unresolved. |
| NFR-02 | STU-UC-01, ADV-UC-01, STAFF-UC-01, FA-UC-01 | None | Supported; authentication, privacy, export, and retention decisions unresolved. |
| NFR-03 | STU-UC-02, STU-UC-04, STU-UC-06 | No approved rule is established for automated execution | Supported; operational targets unresolved. |
| NFR-04 | STU-UC-02, STU-UC-06, STU-UC-07 | None | Supported; languages and accessibility targets unresolved. |
| NFR-05 | FA-UC-04, FA-UC-05, FA-UC-06 | No directly relevant business rule mapping has been independently established; draft rules must not be treated as approved execution rules. | Supported; source authority and maintainability process unresolved. |
| NFR-06 | Not directly established by a use case | None | Availability/performance targets are explicitly unresolved. |

### 4.2 Role-specific requirements

The 26 defined role-specific Functional Requirements are documented in the four standalone proposed reports listed in Section 3.2.

Each requirement must be recorded and validated individually using its exact identifier, title, description, and related use-case mappings.

#### Individual Role-Specific Requirement Inventory

Requirement ID	Requirement Title	Requirement Statement	Related Use Cases
STU-FR-01	Establish Authorized Student and Academic Context	The system shall establish and verify the student's identity, account-to-record linkage, authorization, and applicable academic context before providing student-specific functions.	STU-UC-01, STU-UC-03, STU-UC-04, STU-UC-05, STU-UC-06
STU-FR-02	Ask Academic Questions and Receive Source-Grounded Answers	The system shall allow students to ask academic questions in Arabic and receive answers grounded in approved academic sources.	STU-UC-02, STU-UC-03, STU-UC-07
STU-FR-03	View Own Academic Record	The system shall allow a student to view their own verified and authorized academic record.	STU-UC-04, STU-UC-03, STU-UC-06
STU-FR-04	Define Proposed Course Selection and Target Semester	The system shall allow a student to define a proposed course selection and target semester as inputs for academic eligibility and proposed-load evaluation.	STU-UC-05, STU-UC-06
STU-FR-05	Evaluate Individual Course Eligibility and Proposed Semester Load	The system shall provide advisory evaluation of individual course eligibility and the overall proposed semester load using approved academic rules and validated student data.	STU-UC-06, STU-UC-07
STU-FR-06	Explain Eligibility Guidance and Supporting Evidence	The system shall provide students with understandable explanations of existing eligibility and proposed-load results, supported by the evidence and rules used to produce those results.	STU-UC-07, STU-UC-03, STU-UC-06
STU-FR-07	Direct Unresolved Issues to Existing University Procedures	The system shall identify unresolved academic questions or student-record issues and direct students to an existing, officially confirmed university procedure when available.	STU-UC-08, STU-UC-03, STU-UC-07, STU-UC-04
ADV-FR-01	Establish Authorized Advisor Context	The system shall authenticate the Academic Advisor and establish the Advisor's approved authorization context before allowing access to protected student information or Advisor-specific functions.	ADV-UC-01, ADV-UC-02, ADV-UC-03, ADV-UC-04, ADV-UC-05, ADV-UC-07
ADV-FR-02	View Assigned or Authorized Students	The system shall allow an authorized Academic Advisor to search for or access students within the Advisor's approved authorization scope.	ADV-UC-02, ADV-UC-03, ADV-UC-04, ADV-UC-05
ADV-FR-03	Review an Authorized Student Academic Record	The system shall allow an authorized Academic Advisor to review the available academic record of a student within the Advisor's approved scope.	ADV-UC-03, ADV-UC-04, ADV-UC-06, ADV-UC-07
ADV-FR-04	Review Existing Eligibility and Proposed-Load Results	The system shall allow an authorized Academic Advisor to retrieve and review existing deterministic course eligibility and proposed semester-load results for an authorized student.	ADV-UC-04, ADV-UC-06, ADV-UC-07
ADV-FR-05	Access Academic Rules and Supporting Evidence	The system shall allow an Academic Advisor to access approved academic regulations, business rules, study-plan information, and supporting evidence relevant to the Advisor's permitted academic functions.	ADV-UC-04, ADV-UC-05, ADV-UC-06, ADV-UC-07
ADV-FR-06	Provide Evidence-Based Academic Guidance	The system shall support the Academic Advisor in providing academic guidance based on approved academic evidence, authorized student information, and existing deterministic evaluation results when relevant.	ADV-UC-06
ADV-FR-07	Review Issues Requiring Human Judgment	The system shall support the Academic Advisor in reviewing issues requiring human judgment only when an approved university procedure explicitly assigns the relevant review responsibility to the Advisor.	ADV-UC-07
STAFF-FR-01	Establish Authorized Staff Context	The system shall authenticate Student Affairs Staff and establish the staff member's approved authorization context before allowing access to protected student information or Student Affairs functions.	STAFF-UC-01, STAFF-UC-02
STAFF-FR-02	View an Authorized Student Academic Record	The system shall allow an authorized Student Affairs Staff member to retrieve and view available academic record information for a student within the staff member's approved authorization scope.	STAFF-UC-02, STAFF-UC-04, STAFF-UC-05, STAFF-UC-06
STAFF-FR-03	Receive or Stage an Approved Academic Data Update	The system shall support authorized Student Affairs Staff in receiving or staging academic data updates from approved sources or through an approved university procedure.	STAFF-UC-03
STAFF-FR-04	Validate Incoming or Existing Academic Record Data Quality	The system shall support authorized Student Affairs Staff in validating the technical completeness and consistency of incoming or existing academic record data against approved data definitions and validation criteria.	STAFF-UC-03, STAFF-UC-04, STAFF-UC-05
STAFF-FR-05	Review a Specific Academic Data-Quality Issue	The system shall allow authorized Student Affairs Staff to review a specific academic data-quality issue identified during data validation or reported through an approved university procedure.	STAFF-UC-05, STAFF-UC-06
STAFF-FR-06	Apply an Approved Academic Record Correction	The system shall allow an authorized Student Affairs Staff member to apply an academic record correction only when the correction has already received the required approval from the designated university authority and the staff member has the necessary application permission.	STAFF-UC-06
FA-FR-01	Establish Authorized Faculty Administrator Context	The system shall authenticate the Faculty Administrator and establish the administrator's approved authorization context before allowing access to protected faculty-level administrative functions.	FA-UC-01, FA-UC-02, FA-UC-03, FA-UC-04, FA-UC-05, FA-UC-06
FA-FR-02	Manage User Accounts and Role Assignments	The system shall support an authorized Faculty Administrator in managing user accounts and role assignments within the administrator's approved scope and according to the university's approved access-management policies.	FA-UC-02
FA-FR-03	Maintain Academic Program and Cohort Context	The system shall support an authorized Faculty Administrator in maintaining approved academic program and cohort context information required by the platform.	FA-UC-03
FA-FR-04	Manage Academic Regulation and Bylaw Versions	The system shall support an authorized Faculty Administrator in maintaining academic regulation and bylaw version records and their administrative lifecycle information according to approved university procedures.	FA-UC-04
FA-FR-05	Manage Academic Reference Data	The system shall support an authorized Faculty Administrator in maintaining academic reference data required by the platform, subject to the approved ownership, validation, and academic approval procedures.	FA-UC-05
FA-FR-06	Coordinate Approval and Publication of Academic Reference Updates	The system shall support an authorized Faculty Administrator in coordinating the administrative approval and publication workflow for academic regulation or reference-data updates, without automatically granting the administrator academic approval authority.	FA-UC-06

Validation must preserve the following distinctions:

- Student: STU-FR-01 to STU-FR-07 (7 requirements).
- Academic Advisor: ADV-FR-01 to ADV-FR-07 (7 requirements).
- Student Affairs Staff: STAFF-FR-01 to STAFF-FR-06 (6 requirements).
- Faculty Administrator: FA-FR-01 to FA-FR-06 (6 requirements).

For every requirement:

- Preserve its exact identifier, title, and description from its standalone report.
- Record the related use cases supported by the report.
- Record relevant business rules only when the relationship is supported by source evidence.
- Identify missing, incomplete, or unresolved mappings explicitly.
- Do not infer one-to-one mappings unless supported by the source documents.
- Assign an individual validation status and record the evidence and rationale.

All 26 requirements remain proposed and pending review and university validation.

STAFF-FR-07 and FA-FR-07 are legacy identifiers associated with deferred use cases. They are excluded from the defined requirement inventory and must not be treated as missing requirement descriptions.
---

## 5. Initial Validation Status

No requirement is marked `Validated for analysis` at this stage.

All 42 defined requirements are assigned `Not yet assessed` as a temporary register status because individual validation has not been completed.

Known issues are recorded below without claiming full validation:

| Requirement or group | Initial status | Known issue/dependency |
|---|---|---|
| FR-01 | Not yet assessed | Official record source, required fields, staleness, and record-linkage rules are unresolved. |
| FR-02 | Not yet assessed | General Q&A authentication and authoritative source/citation behavior require university decisions. |
| FR-03 | Not yet assessed | Approved deterministic rules, GPA/load formulas, course prerequisites, and source/context mappings are unresolved. |
| FR-04 | Not yet assessed | Formal eligibility authority and exception/override authority remain unresolved. |
| FR-05 | Not yet assessed | Official program/cohort/study-plan/regulation mappings are unresolved. |
| FR-06 | Not yet assessed | Human-review and external-escalation procedure is unresolved. |
| FR-07 | Not yet assessed | Exact role scopes and permission model are unresolved. |
| SR-01 | Not yet assessed | Source ownership, document hierarchy, effective dates, and publication authority are unresolved. |
| SR-02 | Not yet assessed | Required fields, official grade/status values, correction authority, and approved data source are unresolved. |
| SR-03 | Not yet assessed | Audit, privacy, retention, and export requirements are unresolved. |
| NFR-01 | Not yet assessed | Accuracy evidence and approval of rules/sources are unresolved. |
| NFR-02 | Not yet assessed | Authentication, session, privacy, logging, export, and retention requirements require approval. |
| NFR-03 | Not yet assessed | Reliability behavior is stated, but operational targets and recovery evidence are unresolved. |
| NFR-04 | Not yet assessed | Required languages and accessibility targets are unresolved. |
| NFR-05 | Not yet assessed | Source-maintenance and approval workflow are unresolved. |
| NFR-06 | Not yet assessed | Numerical availability/performance/concurrency/support targets are not established. |
| 26 defined role-specific FRs | Not yet assessed | Standalone proposed reports are available; individual requirement validation remains outstanding. |

---

## 6. Known Validation Dependencies

The following dependencies are already documented in the inspected project analysis:

1. University approval of academic rules for automated execution.
2. Official student-record sources and required data definitions.
3. Role permissions and exact student-access scope.
4. Academic reference ownership and approval/publication authority.
5. GPA formula, denominator, rounding, grade/status treatment, and applicable GPA type.
6. Proposed semester-load formula and applicable limits/conditions.
7. Course-specific prerequisites and course-plan evidence.
8. Human-review and external-escalation procedures.
9. Program, cohort, study-plan, academic-year, semester, and regulation-version mappings.
10. Record-correction approval and application conditions.
11. Source-citation format and page-number availability.
12. Privacy, retention, audit, export, availability, performance, and support requirements.
13. General Q&A authentication policy.
14. Advisor authority to initiate or rerun eligibility evaluation.
15. Student Affairs field-level edit and correction authority.
16. Faculty Administrator authority over reference approval and publication.
17. Individual validation and university approval of the 26 defined role-specific Functional Requirements.

---

## 7. Validation Progress Summary

### Reliably countable inventory

| Category | Defined requirements | Unavailable-description identifiers | Total defined requirements |
|---|---:|---:|---:|
| FR | 7 | 0 | 7 |
| SR | 3 | 0 | 3 |
| NFR | 6 | 0 | 6 |
| Role-specific FR | 26 | 0 | 26 |
| **Total** | **42** | **0** | **42** |

The 26 role-specific requirements are defined in the four standalone proposed reports. STAFF-FR-07 and FA-FR-07 are legacy identifiers associated with deferred use cases and are excluded from this count.

Note: The 26 defined role-specific requirements are currently summarized by their identifier ranges for inventory counting purposes. This summary does not replace individual requirement records. Each requirement must have a separate register entry during individual validation, using its existing description and traceability evidence from the corresponding standalone report.

### Assessment status

- Defined role-specific requirements not yet assessed: 26.
- General FR/SR/NFR requirements not yet assessed: 16.
- Total defined requirements not yet assessed: 42.
- Requirements marked `Validated for analysis`: 0.
- Requirements with a formal validation outcome: 0.

No completion percentage is reported because individual validation has not started. The standalone role-specific requirement descriptions are available. Their individual validation status and traceability completeness must be established through the next validation steps.

---

## 8. Next Validation Steps

Validation should proceed in the following controlled order:

1. Confirm the current versions and scope of the general and four role-specific Functional Requirements reports.
2. Complete individual inventory entries for the 26 defined role-specific requirements, preserving their exact identifiers, titles, descriptions, and use-case mappings.
3. Record any unresolved traceability gaps or missing validation evidence individually.
4. Validate general FR-01 to FR-07 against `PRODUCT_REQUIREMENTS.md`, the system-level analysis, and related use cases.
5. Validate supporting SR-01 to SR-03 and NFR-01 to NFR-06.
6. Validate role-specific requirements in separate groups:
   - Student
   - Academic Advisor
   - Student Affairs Staff
   - Faculty Administrator
7. Trace each requirement to directly relevant business rules only where source evidence supports the relationship.
8. Record authority, permission, data, and external-procedure dependencies.
9. Resolve or escalate known inconsistencies without silently choosing one statement.
10. Prepare a stakeholder-review-ready validation report.

Acceptance criteria must not be written during this validation phase.
