# Requirements Baseline

## 1. Document Purpose and Scope

### Purpose

This document consolidates the current evidence from the project's analysis documents into a reviewable requirements baseline for the AI Academic Advisor Platform.

It establishes the present analysis state, not university approval of a requirement, academic rule, procedure, permission, or implementation decision.

### Evidence status model

- **Confirmed for analysis:** supported by the inspected project documents and retained as the current analysis scope. This does not mean the university has formally approved implementation.
- **Proposed:** a candidate requirement or workflow that requires university approval.
- **Conditional:** applicable only when specified evidence, data, scope, approval, or authority is available.
- **Unresolved:** source, authority, permission, policy, data, or workflow is not established.
- **Deferred:** outside the current MVP or not assigned to a role.
- **Out of scope:** excluded from the platform or the MVP by the current analysis.

### Scope

The baseline covers the Faculty of Artificial Intelligence at Menoufia University and all four programs:

- Data Science
- Machine Intelligence
- Cybersecurity
- Intelligent Systems

The current analysis scope is an academic information and advising platform, not a replacement for official university decisions.

### Baseline limitation

No business rule is approved for automated execution unless that approval is explicitly evidenced. The project documents do not provide a complete approved requirements specification or complete authority assignment.

---

## 2. Product Overview and Objectives

The platform is intended to:

- Provide trusted, explainable, source-grounded academic information.
- Preserve program, cohort, academic-year, study-plan, regulation-version, and effective-date context.
- Support general and personalized academic Q&A where authorized.
- Allow students to access their own authorized academic records.
- Provide deterministic course eligibility and proposed semester-load guidance.
- Explain approved evidence and existing deterministic results.
- Identify missing, inconsistent, ambiguous, or unsupported evidence.
- Route unresolved matters to approved university contacts or procedures.
- Support authorized staff and academic roles within separately approved boundaries.

The platform must distinguish:

- Evidence-based explanation.
- Deterministic automated evaluation.
- Human recommendation.
- Formal approval.
- Official academic decision.

The LLM may explain approved evidence and existing deterministic results. It must not calculate eligibility, make academic decisions, approve exceptions, or override rules.

---

## 3. Confirmed MVP Scope

The following scope is confirmed for analysis across the inspected documents:

| Capability | Status | Boundary |
|---|---|---|
| Arabic academic Q&A grounded in approved sources | Confirmed for analysis | Must cite approved evidence and must not invent or infer unsupported rules. |
| Student academic-record access | Confirmed for analysis | Own verified record only; read-only; record access depends on verified identity and authorization. |
| Deterministic individual-course eligibility guidance | Confirmed for analysis | Advisory; deterministic business rules only; implementation conditional on approved rules and data. |
| Deterministic proposed semester-load evaluation | Confirmed for analysis | Separate output from individual-course eligibility; implementation conditional on approved rules and data. |
| Explanation of approved evidence and existing results | Confirmed for analysis | LLM may explain; it may not calculate or decide eligibility. |
| Program/cohort/context preservation | Confirmed for analysis | Applies to all four programs and must preserve applicable versions and context. |
| Human-review and escalation route | Conditional | An approved university contact or procedure must be identified. |
| General academic Q&A | Confirmed for analysis | Does not require access to student-specific academic records. Whether authentication is required for general Q&A is an access-policy decision subject to university approval. |
| Personalized academic Q&A | Conditional | Requires verified identity, authorization, context, and record access only when record-specific information is needed. |

The MVP does not include actual course registration or Advising Case Management.

---

## 4. Functional Requirements by System Capability

### 4.1 General academic Q&A

| Requirement | Status | Source | Related use cases |
|---|---|---|---|
| Accept questions about official academic bylaws and supported academic information. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-02 | STU-UC-02 |
| Ground answers only in approved source documents. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-02; `PROJECT_VISION.md` | STU-UC-02, ADV-UC-05, ADV-UC-06 |
| Include source references and page numbers whenever possible. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-02 | STU-UC-02, ADV-UC-05 |
| Identify applicable regulation version and effective date when supplied. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-02, FR-05 | STU-UC-02 |
| Return explicit unsupported, ambiguous, or insufficient-evidence status. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-02 | STU-UC-02, STU-UC-08 |
| Not invent or infer a university rule. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-02 | STU-UC-02 |

### 4.2 Student academic-record access

| Requirement | Status | Source | Related use cases |
|---|---|---|---|
| Allow a student to view the student's own authorized profile and record. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-01 | STU-UC-01, STU-UC-04 |
| Show applicable program, cohort, academic year, and study-plan context when available. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-01 | STU-UC-04 |
| Show record source and update date when available. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-01 | STU-UC-04 |
| Warn about missing, stale, incomplete, or inconsistent data. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-01 | STU-UC-04 |
| Do not edit official records. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-01 | STU-UC-04 |
| Restrict access to the student's own authorized record. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-07 | STU-UC-01, STU-UC-04 |

### 4.3 Course eligibility and proposed semester load

| Requirement | Status | Source | Related use cases |
|---|---|---|---|
| Evaluate course eligibility for the student's authorized record. | Confirmed for analysis | `PRODUCT_REQUIREMENTS.md` — FR-03 | STU-UC-06 |
| Evaluate each individual course independently. | Confirmed for analysis | `PRODUCT_REQUIREMENTS.md` — FR-03 | STU-UC-06 |
| Evaluate proposed semester load separately from individual-course eligibility. | Confirmed for analysis | `USER_WORKFLOWS.md`; role use-case analyses | STU-UC-05, STU-UC-06 |
| Any automated evaluation must use only business rules explicitly approved for automated execution. | Confirmed for analysis | `PRODUCT_REQUIREMENTS.md` — FR-03 | STU-UC-06 |
| Explain why a course is eligible or ineligible. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-03 | STU-UC-06, STU-UC-07 |
| Return insufficient-data or review status for missing or inconsistent data. | Confirmed for analysis | `PRODUCT_REQUIREMENTS.md` — FR-03 | STU-UC-06 |
| Block only the specific output that depends on missing or invalid data. | Confirmed for analysis | `USER_WORKFLOWS.md`; `STUDENT_USE_CASE_ANALYSIS.md` | STU-UC-05, STU-UC-06 |
| Clearly identify eligibility guidance as advisory. | Confirmed for analysis | `PRODUCT_REQUIREMENTS.md` — FR-04 | STU-UC-06, STU-UC-07 |
| Keep actual course registration separate and outside the MVP. | Out of scope | `PROJECT_VISION.md`; `PRODUCT_REQUIREMENTS.md`; `USER_WORKFLOWS.md` | STU-UC-EX-01 |

### 4.4 Program, cohort, and source context

| Requirement | Status | Source | Related use cases |
|---|---|---|---|
| Preserve program-specific and cohort-specific context. | Confirmed for analysis | `PRODUCT_REQUIREMENTS.md` — FR-05 | STU-UC-01, FA-UC-03 |
| Distinguish Data Science, Machine Intelligence, Cybersecurity, and Intelligent Systems. | Confirmed for analysis | `PROJECT_VISION.md`; `USER_WORKFLOWS.md` | STU-UC-01, FA-UC-03 |
| Do not infer an applicable plan or regulation when context is uncertain. | Confirmed for analysis | `PRODUCT_REQUIREMENTS.md` — FR-05 | STU-UC-01, STU-UC-02 |
| Keep historical regulation and study-plan versions distinguishable. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-05, SR-01 | FA-UC-04, FA-UC-05 |

### 4.5 Human review and escalation

| Requirement | Status | Source | Related use cases |
|---|---|---|---|
| Provide an approved route for unsupported questions and unresolved eligibility data. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-06 | STU-UC-08, ADV-UC-07 |
| Identify when human review is required. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-06 | STU-UC-08, ADV-UC-07 |
| Preserve context needed for a human reviewer. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-06 | STU-UC-08 |
| Not create in-platform cases in the MVP. | Out of scope | `PRODUCT_REQUIREMENTS.md` — FR-06; `USER_WORKFLOWS.md` | STU-UC-EX-02, ADV-UC-EX-05 |

### 4.6 Administration and role support

| Requirement | Status | Source | Related use cases |
|---|---|---|---|
| Establish authorized role context. | Proposed | Role use-case analyses | STU-UC-01, ADV-UC-01, STAFF-UC-01, FA-UC-01 |
| Restrict access according to approved roles and scope. | Proposed | `PRODUCT_REQUIREMENTS.md` — FR-07 | All role use cases |
| Maintain approved program/cohort context only within authorized administrative scope. | Conditional | `FACULTY_ADMINISTRATOR_USE_CASE_ANALYSIS.md` — FA-UC-03 | FA-UC-03 |
| Manage user accounts and role assignments only if included and authorized. | Conditional | `FACULTY_ADMINISTRATOR_USE_CASE_ANALYSIS.md` — FA-UC-02 | FA-UC-02 |
| Coordinate academic-reference review, approval, and publication through designated authorities. | Conditional | `FACULTY_ADMINISTRATOR_USE_CASE_ANALYSIS.md` — FA-UC-06 | FA-UC-06 |
| Apply a student-record correction only after approval by the designated authority and only when Student Affairs has explicit permission to modify the affected fields. | Conditional | `STUDENT_AFFAIRS_STAFF_USE_CASE_ANALYSIS.md` — STAFF-UC-06 | STAFF-UC-06 |

---

## 5. Role and Access Requirements

### 5.1 Students

- Access only their own verified academic record.
- Use only their own authorized academic context.
- View evidence, limitations, and result status.
- Report discrepancies through an approved process.
- Not edit official records.
- Not register for courses through the platform.
- Not approve exceptions or final academic decisions.

Status: Proposed in the role analyses; access model requires university approval.

### 5.2 Academic Advisors

- Access only assigned or explicitly authorized students.
- Review authorized records and existing deterministic results.
- Access source-grounded rules and supporting evidence.
- Provide evidence-based guidance, subject to authority.
- Not edit records.
- Not initiate or rerun eligibility evaluation unless separately authorized.
- Not make final academic decisions or approve exceptions unless separately authorized.

Status: Proposed; exact student scope and human-review responsibility remain unresolved.

### 5.3 Student Affairs Staff

- Access only within an approved staff scope.
- Validate incoming or existing academic record quality.
- Identify and review academic-record discrepancies and staged correction requests.
- Apply a student-record correction only after approval by the designated authority and only when Student Affairs has explicit permission to modify the specific affected fields.
- Record the applied correction and its source, approval reference, timestamp, and change history.
- Student Affairs must not independently approve a correction or modify fields outside its explicitly granted permissions.
- Not determine course eligibility.
- Not automatically calculate or overwrite GPA.
- Not approve exceptions unless separately authorized.
- Not publish or approve academic references without separate authority.

Status: Proposed; exact role scope, import method, correction authority, and edit fields remain unresolved.

### 5.4 Faculty Administrators

- Establish only authorized administrative context.
- Maintain or prepare approved program/cohort or reference context.
- Manage user and role assignments only if included and authorized.
- Coordinate approved academic-reference review, approval, and publication.
- Record or monitor approval/publication status.
- Not automatically approve academic rules or references.
- Not automatically publish academic references.
- Not directly modify student records unless separately authorized.
- Not make final academic decisions or approve exceptions unless separately authorized.

Status: Proposed; exact scope and authority assignment remain unresolved.

### 5.5 Access principles

- Least-privilege access.
- Explicit authorization for sensitive student data.
- Permission denial for unauthorized access.
- Separate administrative authority from academic approval authority.
- Auditability of sensitive data access.
- No role receives authority merely because it performs a supporting workflow step.

---

## 6. Academic Rules and Eligibility Requirements

### 6.1 Deterministic evaluation

- When enabled, individual-course eligibility and proposed semester-load evaluation must use deterministic business rules explicitly approved for automated execution.
- The LLM must not calculate, approve, modify, or override eligibility.
- Missing or inconsistent data must produce insufficient-data or human-review status rather than a failed course or academic decision.
- The system must preserve the rule version, record snapshot, evaluation timestamp, and applicable context.

### 6.2 Evidence-derived rule areas

`BUSINESS_RULES.md` records 39 draft rule entries covering:

- Credit-hour and study-duration requirements.
- Regular and summer semester credit-load limits.
- Prerequisites and concurrent-prerequisite approval.
- Withdrawal statuses and limits.
- Attendance and final-exam entry.
- GPA and academic probation/dismissal.
- Study-period interruption and dismissal.
- Level progression.
- Passing scores and grading.
- GPA calculation.
- Repeated-course rules.
- Graduation-project and summer-training thresholds.

These entries are draft discovery evidence from selected bylaw pages. They are not approved for automated execution and do not cover course-plan tables or course-specific prerequisites.

### 6.3 Conditional and ambiguous rules

The following require academic clarification or approved policy:

- GPA formula and denominator.
- Consecutive low-GPA dismissal thresholds.
- Attendance above 25% and council decision.
- Treatment of repeated, withdrawn, incomplete, transferred, and exempted courses.
- Approved exception and council procedures.
- Withdrawal deadlines and minimum-load conditions.
- Accepted evidence for force-majeure absence.
- Exact grade/status representations.
- Academic-year/cohort applicability of the inspected bylaw.
- Course-specific prerequisites, co-requisites, credits, and study-plan placement.

### 6.4 Result separation

The system must keep separate:

- Course selection.
- Individual-course eligibility.
- Overall proposed semester-load evaluation.
- Human recommendation.
- Formal approval.
- Official academic decision.

---

## 7. Academic Data Requirements

### 7.1 Required data categories

The following data categories are identified as potentially required, subject to university confirmation:

- Student identity and account linkage.
- Official student academic record.
- Program.
- Cohort.
- Academic year.
- Semester or term.
- Study plan.
- Regulation version and effective date.
- Course catalog and course credits.
- Course prerequisites and restrictions.
- Passed, failed, withdrawn, incomplete, and repeated course statuses.
- GPA source and calculation inputs.
- Credit-load limits and load formula.
- Record source and update date.
- Approved document metadata and page references.

### 7.2 Data quality

- Required fields must be identified by the university.
- Missing, invalid, duplicate, and conflicting values must be flagged.
- Missing data must not be interpreted as a failed course or academic decision.
- Record corrections must preserve source and change history.
- Data used for eligibility guidance must be approved for use.
- Conflicting sources must be routed for human review.

### 7.3 Data authority

The following remain unresolved:

- Official student-record owner.
- Official regulation/bylaw owner.
- Study-plan and course-catalog owner.
- Academic-calendar owner.
- Record-correction approver.
- Source publication authority.
- Final eligibility authority.
- Exception and override authority.
- Official academic interpretation authority.

---

## 8. Conversational and Language Requirements

- Arabic academic Q&A is within the MVP direction.
- Answers must be grounded in approved sources.
- Answers must include source references and page numbers whenever available.
- Unsupported, ambiguous, conflicting, or insufficient-evidence responses must be explicit.
- Required languages and accessibility targets require university approval.
- The system must explain uncertainty and required next steps.
- LLM output must not be treated as the source of academic rules.

Status: Proposed, with language and accessibility targets unresolved.

---

## 9. Non-Functional Requirements

Only non-functional requirements supported by the existing documents are included below. No numerical target is established.

| Requirement | Status | Source |
|---|---|---|
| Answers and eligibility explanations must be reproducible from approved evidence. | Proposed | `PRODUCT_REQUIREMENTS.md` — NFR-01 |
| Source citations must be visible. | Proposed | `PRODUCT_REQUIREMENTS.md` — NFR-01 |
| Uncertainty and limitations must be explicit. | Proposed | `PRODUCT_REQUIREMENTS.md` — NFR-01 |
| Academic rules must not be invented. | Proposed | `PRODUCT_REQUIREMENTS.md` — NFR-01 |
| Least-privilege access is required. | Proposed | `PRODUCT_REQUIREMENTS.md` — NFR-02 |
| Student academic data must be protected. | Proposed | `PRODUCT_REQUIREMENTS.md` — NFR-02 |
| Authentication and session controls require university approval. | Conditional | `PRODUCT_REQUIREMENTS.md` — NFR-02 |
| Sensitive data access must be logged. | Proposed | `PRODUCT_REQUIREMENTS.md` — NFR-02 |
| Export/download behavior requires explicit approval. | Conditional | `PRODUCT_REQUIREMENTS.md` — NFR-02 |
| Record/source failure must not produce a definitive result. | Proposed | `PRODUCT_REQUIREMENTS.md` — NFR-03 |
| Eligibility checks must preserve exact context used. | Proposed | `PRODUCT_REQUIREMENTS.md` — NFR-03 |
| The system must recover safely from unavailable or incomplete data. | Proposed | `PRODUCT_REQUIREMENTS.md` — NFR-03 |
| Users must understand whether a result is final, advisory, or unresolved. | Proposed | `PRODUCT_REQUIREMENTS.md` — NFR-04 |
| Required languages and accessibility targets require university approval. | Conditional | `PRODUCT_REQUIREMENTS.md` — NFR-04 |
| Users must identify missing context and required next steps. | Proposed | `PRODUCT_REQUIREMENTS.md` — NFR-04 |
| Regulation and study-plan versions must remain separately identifiable. | Proposed | `PRODUCT_REQUIREMENTS.md` — NFR-05 |
| Source metadata and academic context must be maintainable. | Proposed | `PRODUCT_REQUIREMENTS.md` — NFR-05 |
| Requirements and academic rules must remain traceable to approved evidence. | Proposed | `PRODUCT_REQUIREMENTS.md` — NFR-05 |
| Availability, response-time, concurrency, and support targets require university approval. | Conditional | `PRODUCT_REQUIREMENTS.md` — NFR-06 |
| Performance requirements must be measured against approved pilot usage. | Conditional | `PRODUCT_REQUIREMENTS.md` — NFR-06 |

No availability percentage, response-time target, concurrency level, security certification, or retention period is established.

---

## 10. Data Governance and Authority Boundaries

### Governance principles

- Official university documents are the proposed source of truth.
- Superseded documents must remain distinguishable from active documents.
- Conflicting sources must be flagged for human review.
- Record corrections must preserve source and change history.
- Sensitive data access must be auditable.
- Automatic correction or publication is outside scope.
- Administrative authority does not automatically confer academic approval authority.

### Separate authority boundaries

| Workflow | Boundary |
|---|---|
| Student record correction | Student Affairs may apply a correction only after approval by the designated authority and only within explicitly granted field-level permissions. The approval and application must be traceable. Independent approval or unauthorized modification is outside scope. |
| Academic-reference publication | Faculty Administrator may coordinate the approval/publication lifecycle but does not automatically approve or publish. |
| Academic interpretation | A formally designated authority is required; the LLM and platform cannot make official interpretation. |
| Eligibility decision | The deterministic engine may produce advisory results; a final decision requires designated university authority. |
| Academic exception | Requires designated university authority; automated exception approval is out of scope. |
| Actual registration | Outside MVP. |
| Advising Case Management | Outside MVP. |

---

## 11. Traceability to Existing Analysis Documents

### 11.1 Source documents inspected

The baseline consolidates evidence from:

- `docs/analysis/PROJECT_VISION.md`
- `docs/analysis/PRODUCT_REQUIREMENTS.md`
- `docs/analysis/USER_WORKFLOWS.md`
- `docs/analysis/STAKEHOLDER_ANALYSIS.md`
- `docs/analysis/BUSINESS_RULES.md`
- `docs/analysis/OPEN_QUESTIONS.md`
- `docs/analysis/STUDENT_USE_CASE_ANALYSIS.md`
- `docs/analysis/ACADEMIC_ADVISOR_USE_CASE_ANALYSIS.md`
- `docs/analysis/STUDENT_AFFAIRS_STAFF_USE_CASE_ANALYSIS.md`
- `docs/analysis/FACULTY_ADMINISTRATOR_USE_CASE_ANALYSIS.md`
- `docs/analysis/SYSTEM_LEVEL_USE_CASE_ANALYSIS.md`
- `docs/analysis/functional_requirements/STUDENT_FUNCTIONAL_REQUIREMENTS.md`
- `docs/analysis/functional_requirements/ACADEMIC_ADVISOR_FUNCTIONAL_REQUIREMENTS.md`
- `docs/analysis/functional_requirements/STUDENT_AFFAIRS_STAFF_FUNCTIONAL_REQUIREMENTS.md`
- `docs/analysis/functional_requirements/FACULTY_ADMINISTRATOR_FUNCTIONAL_REQUIREMENTS.md`

### 11.2 Established identifiers

The following general requirement identifiers are established in `PRODUCT_REQUIREMENTS.md`:

- FR-01 to FR-07
- SR-01 to SR-03
- NFR-01 to NFR-06

The following identifiers are preserved from the role use-case analyses:

- STU-UC-01 to STU-UC-08
- ADV-UC-01 to ADV-UC-07
- STAFF-UC-01 to STAFF-UC-07
- FA-UC-01 to FA-UC-07
- STU-FR-01 to STU-FR-07
- ADV-FR-01 to ADV-FR-07
- STAFF-FR-01 to STAFF-FR-06
- FA-FR-01 to FA-FR-06

The role-specific Functional Requirements are documented in four standalone proposed reports under `docs/analysis/functional_requirements/`:

- `STUDENT_FUNCTIONAL_REQUIREMENTS.md` — STU-FR-01 to STU-FR-07.
- `ACADEMIC_ADVISOR_FUNCTIONAL_REQUIREMENTS.md` — ADV-FR-01 to ADV-FR-07.
- `STUDENT_AFFAIRS_STAFF_FUNCTIONAL_REQUIREMENTS.md` — STAFF-FR-01 to STAFF-FR-06.
- `FACULTY_ADMINISTRATOR_FUNCTIONAL_REQUIREMENTS.md` — FA-FR-01 to FA-FR-06.

These reports remain proposed and pending review and university validation; they are not formally approved requirements. STAFF-FR-07 and FA-FR-07 are legacy identifiers associated with deferred use cases and have no current standalone definitions.

The standalone role-specific Functional Requirements reports are:

- `docs/analysis/functional_requirements/STUDENT_FUNCTIONAL_REQUIREMENTS.md`
- `docs/analysis/functional_requirements/ACADEMIC_ADVISOR_FUNCTIONAL_REQUIREMENTS.md`
- `docs/analysis/functional_requirements/STUDENT_AFFAIRS_STAFF_FUNCTIONAL_REQUIREMENTS.md`
- `docs/analysis/functional_requirements/FACULTY_ADMINISTRATOR_FUNCTIONAL_REQUIREMENTS.md`

### 11.3 Traceability limitations

- No complete one-to-one mapping exists from every use case to an independently stored standalone requirement.
- `BUSINESS_RULES.md` provides draft rule discovery only; it does not approve rules for implementation.
- Source-document, authority, permission, and data-ownership references remain unresolved.
- Acceptance criteria are identified as required but are not yet approved.

---

## 12. Unresolved Questions and Dependencies

### Authority

1. Who owns official student records?
2. Who approves record corrections?
3. Who owns and approves regulations/bylaws?
4. Who may interpret ambiguous regulations?
5. Who owns course catalogs, study plans, prerequisites, and academic calendars?
6. Who approves academic-reference publication?
7. Who has final eligibility authority?
8. Who approves academic exceptions and overrides?
9. Who owns the platform after launch?

### Permissions

10. What exact student scope applies to Advisors?
11. What exact organizational scope applies to Student Affairs Staff?
12. What exact scope applies to Faculty Administrators?
13. Which fields may each role view or edit?
14. Can Advisors initiate or rerun eligibility evaluation?
15. Can Student Affairs apply corrections, and under what approval conditions?
16. Can Faculty Administrators approve or publish academic references?
17. Is general Q&A available without authentication?

### Academic rules and data

18. Which program/cohort/bylaw mappings are official?
19. Which course prerequisites and restrictions are approved?
20. What GPA source and calculation method apply?
21. What exact proposed-load formula applies?
22. What credit-hour limits apply and under which conditions?
23. What official academic-term source applies?
24. Which rules are approved for deterministic execution?
25. Which rules require human judgment?
26. What rule applies to missing or conflicting evidence?
27. What course-plan and course-description evidence is authoritative?

### Workflows and operations

28. What is the approved record-discrepancy procedure?
29. What is the approved exception procedure?
30. What is the approved academic-interpretation procedure?
31. What external procedure handles unresolved issues?
32. How are records corrected and then reused for eligibility evaluation?
33. How are prior eligibility results reevaluated after approved corrections or source updates?
34. What staleness and retention policies apply to prior results?
35. Is direct platform import or Excel import included in the MVP?
36. What privacy, retention, audit, availability, support, and export requirements apply?

---

## 13. Deferred and Out-of-Scope Capabilities

### Deferred

- Advising Case Management.
- Case assignment, tracking, closure, and notifications.
- Complaints and requests.
- Internal advisor notes.
- Full faculty-wide reporting and broad administrative dashboards.
- Full platform administration.
- Direct platform data import or Excel import unless separately approved.
- Full Student Affairs correction workflow unless approved.
- Faculty Administrator reports containing identifiable student data unless approved.

### Out of scope

- Actual course registration.
- Automated final eligibility decisions.
- Automated academic exception approval.
- Automatic student-record correction.
- Automatic GPA overwrite.
- Automatic academic interpretation.
- Automatic publication of unapproved academic references.
- LLM calculation or modification of eligibility.
- Full all-student Advisor access.
- Financial, HR, or unrelated institutional dashboards.

---

## 14. Baseline Readiness Assessment

### Current readiness

The project has a coherent preliminary scope and a set of proposed requirements, use cases, workflows, and unresolved questions. The baseline is suitable for stakeholder review, policy confirmation, and further analysis.

It is **not ready for final architecture approval or establishment of an implementation baseline** because:

- Core academic rules are not fully approved for automated execution.
- Course-specific prerequisites and course-plan mappings are not established.
- GPA and proposed-load calculations are unresolved.
- Student-record ownership, source, schema, and correction authority are unresolved.
- Role scopes and permissions are unresolved.
- Academic approval and publication authorities are unresolved.
- Human-review and external-procedure routes are unresolved.
- Privacy, retention, audit, availability, and performance targets are not approved.
- The repository's role-specific FR identifiers are prior-analysis identifiers rather than independently verified standalone requirements.

The requirements baseline is ready for stakeholder review and university validation.

Preliminary, non-binding architecture exploration may begin to identify technical options, risks, and dependencies. However, no architecture or technology choice should be treated as approved or used as a final implementation baseline until the critical authority, academic-rule, data, permission, security, and acceptance decisions are resolved or explicitly accepted as controlled dependencies.

Final architecture approval and implementation planning must remain conditional on these decisions.
