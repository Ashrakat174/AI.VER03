# System-Level Use Case Analysis

## 1. Scope and Evidence

This analysis integrates the existing Student, Academic Advisor, Student Affairs Staff, and Faculty Administrator use-case analyses into a unified system-level view.

Evidence inspected:

- [PROJECT_VISION.md](PROJECT_VISION.md)
- [PRODUCT_REQUIREMENTS.md](PRODUCT_REQUIREMENTS.md)
- [BUSINESS_RULES.md](BUSINESS_RULES.md)
- [USER_WORKFLOWS.md](USER_WORKFLOWS.md)
- [STAKEHOLDER_ANALYSIS.md](STAKEHOLDER_ANALYSIS.md)
- [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md)
- [STUDENT_USE_CASE_ANALYSIS.md](STUDENT_USE_CASE_ANALYSIS.md)
- [ACADEMIC_ADVISOR_USE_CASE_ANALYSIS.md](ACADEMIC_ADVISOR_USE_CASE_ANALYSIS.md)
- [STUDENT_AFFAIRS_STAFF_USE_CASE_ANALYSIS.md](STUDENT_AFFAIRS_STAFF_USE_CASE_ANALYSIS.md)
- [FACULTY_ADMINISTRATOR_USE_CASE_ANALYSIS.md](FACULTY_ADMINISTRATOR_USE_CASE_ANALYSIS.md)
- [STUDENT_FUNCTIONAL_REQUIREMENTS.md](functional_requirements/STUDENT_FUNCTIONAL_REQUIREMENTS.md)
- [ACADEMIC_ADVISOR_FUNCTIONAL_REQUIREMENTS.md](functional_requirements/ACADEMIC_ADVISOR_FUNCTIONAL_REQUIREMENTS.md)
- [STUDENT_AFFAIRS_STAFF_FUNCTIONAL_REQUIREMENTS.md](functional_requirements/STUDENT_AFFAIRS_STAFF_FUNCTIONAL_REQUIREMENTS.md)
- [FACULTY_ADMINISTRATOR_FUNCTIONAL_REQUIREMENTS.md](functional_requirements/FACULTY_ADMINISTRATOR_FUNCTIONAL_REQUIREMENTS.md)

### Evidence labels

- **Evidence-supported:** directly established by the inspected project documents.
- **Proposed:** candidate responsibility or workflow requiring university approval.
- **Conditional:** applies only when approved data, source, scope, or authority is available.
- **Unresolved:** source, authority, permission, workflow, or policy is not established.

### System scope

The MVP is intended to support:

1. Arabic academic Q&A grounded in approved academic sources.
2. Student academic-record access.
3. Deterministic course eligibility evaluation.
4. Proposed semester-load evaluation.
5. Explanation of results and supporting evidence.

The platform must remain advisory and must not perform actual course registration or make official academic decisions.

---

## 2. System Boundary

### Inside the system boundary

- Authentication and role-context establishment.
- Authorized student-record retrieval.
- Academic source and version retrieval.
- Arabic Q&A grounded in approved sources.
- Student proposed-course selection.
- Deterministic course eligibility evaluation.
- Deterministic proposed semester-load evaluation.
- Source-grounded explanation of existing results.
- Missing/inconsistent/unverifiable result handling.
- Role-scoped record and source access.
- Student Affairs record validation and discrepancy support.
- Advisor record and existing-result review.
- Faculty Administrator configuration and reference-data coordination, when authorized.
- Approved application of a corrected student record under STAFF-UC-06, subject to authority.
- Coordination of academic-reference approval and publication under FA-UC-06, subject to designated authorities.
- Traceability of sources, rule versions, record snapshots, and evaluation timestamps.
- Handoff to existing university procedures.

### Outside the system boundary

- Actual course registration.
- Advising Case Management.
- Case creation, assignment, tracking, closure, or notifications.
- Official academic decision-making.
- Automated academic exception approval.
- Automatic record correction or publication.
- Automatic GPA overwrite.
- Automatic academic interpretation.
- Financial, HR, and unrelated institutional management.

---

## 3. Primary and Supporting Actors

### Primary actors

- Student
- Academic Advisor
- Student Affairs Staff
- Faculty Administrator

### Supporting actors

- Identity/access authority
- Official student-record owner
- Regulation/bylaw owner
- Academic department or program owner
- Study-plan/course-catalog owner
- Academic Calendar Owner (Evidence-supported in project documents; ownership remains unresolved)
- Academic Approval Authority (Proposed/Unresolved)
- Publication Authority (Proposed/Unresolved)
- Designated Human Authority (Proposed/Unresolved)

The existing university procedure is not itself an actor; the external human authority or organization that operates the procedure is the actor if identified by approved evidence.

### Actor-boundary principles

- Students access only their own verified records.
- Advisors access only assigned or explicitly authorized students.
- Student Affairs Staff access only within approved staff scope.
- Faculty Administrators receive only approved administrative scope.
- External academic authorities remain external actors unless the university assigns a platform role.
- The Eligibility Engine calculates deterministic results; it does not make official decisions.
- The LLM explains approved evidence and existing results; it does not calculate eligibility or approve exceptions.

Internal processing components, including the deterministic eligibility engine and the LLM, are not UML actors.

External actors are limited to actors supported by the current evidence, such as identity/access authority, official record owner, academic owners/approvers, publication authority, and designated human authority. An external actor must not be invented where the responsible party remains unresolved.

---

## 4. Unified System Use Case Inventory

### Student use cases

| Use Case ID | Use Case Name | Classification |
|---|---|---|
| STU-UC-01 | Establish Authorized Student and Academic Context | Essential MVP |
| STU-UC-02 | Ask a General Academic Question | Essential MVP |
| STU-UC-03 | Ask a Personalized Academic Question | Conditional MVP |
| STU-UC-04 | View Own Academic Record | Essential MVP supporting capability |
| STU-UC-05 | Define Proposed Course Selection and Target Semester | Essential MVP supporting capability |
| STU-UC-06 | Evaluate Individual Course Eligibility and Proposed Semester Load | Essential MVP, implementation conditional on approved rules/data |
| STU-UC-07 | Understand Eligibility Guidance and Supporting Evidence | Essential MVP |
| STU-UC-08 | Use an Existing University Procedure for an Unresolved Issue | Conditional MVP |

### Academic Advisor use cases

| Use Case ID | Use Case Name | Classification |
|---|---|---|
| ADV-UC-01 | Establish Authorized Advisor Context | Essential MVP |
| ADV-UC-02 | View Assigned or Authorized Students | Essential MVP |
| ADV-UC-03 | Review an Authorized Student Academic Record | Essential MVP |
| ADV-UC-04 | Review an Existing Eligibility and Proposed-Load Result | Essential MVP |
| ADV-UC-05 | Access Academic Rules and Supporting Evidence | Essential MVP |
| ADV-UC-06 | Provide Evidence-Based Academic Guidance | Essential MVP, subject to authority |
| ADV-UC-07 | Review an Issue Requiring Human Judgment | Conditional MVP |

### Student Affairs Staff use cases

| Use Case ID | Use Case Name | Classification |
|---|---|---|
| STAFF-UC-01 | Establish Authorized Staff Context | Essential MVP |
| STAFF-UC-02 | View an Authorized Student Academic Record | Essential MVP |
| STAFF-UC-03 | Receive or Stage an Approved Academic Data Update | Conditional MVP |
| STAFF-UC-04 | Validate Incoming or Existing Academic Record Quality | Essential MVP when data validation is included |
| STAFF-UC-05 | Review a Specific Academic Data-Quality Issue | Essential MVP supporting capability |
| STAFF-UC-06 | Apply an Approved Academic Record Correction | Conditional MVP |
| STAFF-UC-07 | Manage Academic Reference Data | Deferred |

### Faculty Administrator use cases

| Use Case ID | Use Case Name | Classification |
|---|---|---|
| FA-UC-01 | Establish Authorized Faculty Administrator Context | Essential MVP supporting capability |
| FA-UC-02 | Manage Authorized User Accounts and Role Assignments | Conditional MVP |
| FA-UC-03 | Maintain Program and Cohort Context | Essential MVP supporting capability |
| FA-UC-04 | Manage Academic Regulation and Bylaw Versions | Conditional MVP |
| FA-UC-05 | Manage Academic Reference Data | Conditional MVP |
| FA-UC-06 | Coordinate Approval and Publication of Academic Reference Updates | Conditional MVP |
| FA-UC-07 | Access Faculty-Level Administrative Oversight | Deferred |

### Out-of-scope use cases

- Student actual course registration.
- Advising Case Management.
- Advisor initiation/rerun of eligibility evaluation unless separately authorized.
- Automated academic exceptions or overrides.
- Automated final eligibility decisions.
- Direct or automatic student-record correction without authority.
- Automatic GPA calculation or overwrite.
- Automatic academic-reference publication.
- Automatic eligibility reevaluation after a correction or reference update unless an approved trigger and policy exist.
- Financial, HR, or unrelated administrative dashboards.

---

## 5. Cross-Role Use Case Relationships and Dependencies

The relationships below are workflow dependencies or actor-to-use-case associations unless a detailed role use case explicitly establishes an UML include or extend relationship. No include or extend relationship is assumed solely because two use cases share data or participate in the same workflow.

| System workflow | Participating use cases | Relationship type |
|---|---|---|
| Establish identity and context | STU-UC-01, ADV-UC-01, STAFF-UC-01, FA-UC-01 | Actor-to-use-case associations; workflow dependency |
| General academic Q&A | STU-UC-02, ADV-UC-05, ADV-UC-06 | Workflow dependency on approved academic sources and applicable context |
| Personalized academic Q&A | STU-UC-03 | Workflow dependency on verified identity, context, authorization, and conditional record access |
| Student record review | STU-UC-04, ADV-UC-03, STAFF-UC-02 | Workflow dependency on authorized record access and source traceability |
| Record validation | STAFF-UC-04, STAFF-UC-05 | Workflow dependency on official/approved reference data and existing record source |
| Proposed course selection | STU-UC-05 | Workflow dependency on target-semester validation and approved course/reference data only for operations that require them |
| Course eligibility evaluation | STU-UC-06 | Workflow dependency on approved deterministic rules, student record, and reference data; missing unrelated data blocks only dependent outputs |
| Semester-load evaluation | STU-UC-06 | Workflow dependency on existing registered courses, proposed courses, credit values, load formula, and a valid target semester where required |
| Existing-result review | ADV-UC-04, STU-UC-07 | Workflow dependency on an existing deterministic result and traceability metadata |
| Evidence-based guidance | ADV-UC-06, STU-UC-07 | Workflow dependency on approved sources and an existing result |
| Record discrepancy | STU-UC-08, ADV-UC-03, STAFF-UC-05 | Workflow dependency on an external record-correction procedure; no platform case lifecycle |
| Human judgment | ADV-UC-07, STU-UC-08 | Workflow dependency on an approved external authority/procedure; no platform case lifecycle |
| Program/cohort setup | FA-UC-03 | Workflow dependency on academic owner and approved version mapping |
| Regulation/reference lifecycle | FA-UC-04, FA-UC-05, FA-UC-06 | Workflow dependency on academic review, approval, and publication authorities; FA-UC-06 coordinates but does not replace FA-UC-04/FA-UC-05 |
| User/role management | FA-UC-02 | Actor-to-use-case association and workflow dependency on identity/access authority |
| Administrative oversight | FA-UC-07 | Workflow dependency on approved reports, scope, and data quality |

UML include/extend relationships are not asserted where the role use-case specifications do not establish them. The table documents actor associations and workflow dependencies only. Include/extend relationships require evidence from detailed use-case flows.

### Key cross-role boundaries

- Student Affairs validates data; it does not determine course eligibility.
- Academic Advisors review records and existing results; they do not edit records or make final academic decisions.
- Faculty Administrators coordinate administrative/reference context; they do not automatically approve academic rules or references.
- The deterministic eligibility engine evaluates rules; the LLM explains evidence and existing results.
- Students initiate their own proposed selection and eligibility request.
- Advisors retrieve existing results; they do not initiate/rerun evaluation unless separately authorized.
- External authorities approve academic decisions, exceptions, interpretations, corrections, and publications.
- Unauthorized or automatic student-record correction is outside scope. STAFF-UC-06 applies only an already approved correction under explicitly authorized conditions.
- Unauthorized or automatic academic-reference publication is outside scope. FA-UC-06 coordinates the applicable review, approval, and publication process but does not confer approval or publication authority.
- The Faculty Administrator use case coordinates approval and publication of academic references but does not imply that it possesses academic approval or publication authority.

---

## 6. System-Level Use Case Diagram Requirements

No UML include or extend relationship is established solely by the workflow dependencies in this report. Any include or extend relationship must be supported by a detailed use-case flow and added only during later diagram design.

The final diagram should include:

### Primary actors

- Student
- Academic Advisor
- Student Affairs Staff
- Faculty Administrator

### Supporting/external actors

- Identity/Access Authority
- Official Student-Record Owner
- Regulation/Bylaw Owner
- Academic Department or Program Owner
- Study-Plan/Course-Catalog Owner
- Academic Calendar Owner (Evidence-supported in project documents; ownership remains unresolved)
- Academic Approval Authority (Proposed/Unresolved)
- Publication Authority (Proposed/Unresolved)
- Designated Human Authority (Proposed/Unresolved)

The existing university procedure is a workflow/resource, not an actor. The external human authority or organization operating the procedure is identified only when existing evidence supports it.

The Deterministic Eligibility Engine and the LLM are internal system components, not actors in the external actor list.

### Use case groups

#### Student group

- STU-UC-01
- STU-UC-02
- STU-UC-03
- STU-UC-04
- STU-UC-05
- STU-UC-06
- STU-UC-07
- STU-UC-08

#### Advisor group

- ADV-UC-01
- ADV-UC-02
- ADV-UC-03
- ADV-UC-04
- ADV-UC-05
- ADV-UC-06
- ADV-UC-07

#### Student Affairs group

- STAFF-UC-01
- STAFF-UC-02
- STAFF-UC-03
- STAFF-UC-04
- STAFF-UC-05
- STAFF-UC-06
- STAFF-UC-07

#### Faculty Administrator group

- FA-UC-01
- FA-UC-02
- FA-UC-03
- FA-UC-04
- FA-UC-05
- FA-UC-06
- FA-UC-07

### Diagram relationships to show

- Student uses general Q&A without mandatory authentication.
- Personalized Q&A depends on authorization and conditional record access.
- Student record review and eligibility evaluation share student context.
- Eligibility evaluation produces individual course and overall-load outputs.
- Advisor reviews existing eligibility results.
- Student Affairs validates records and identifies discrepancies.
- Faculty Administrator coordinates program/reference administration.
- External actors approve/publish/interpret official academic content.
- Unresolved issues route externally.

The final diagram must not imply:

- Actual course registration.
- Advising Case Management.
- Advisor initiation/rerun of eligibility evaluation.
- Automatic record correction.
- Automatic exception approval.
- Faculty Administrator as final academic authority.

---

## 7. Functional Requirement Traceability

The general FR/SR identifiers are established in `PRODUCT_REQUIREMENTS.md`.

The role-specific Functional Requirements are documented in four standalone proposed reports under `docs/analysis/functional_requirements/`:

- `STUDENT_FUNCTIONAL_REQUIREMENTS.md` — STU-FR-01 to STU-FR-07.
- `ACADEMIC_ADVISOR_FUNCTIONAL_REQUIREMENTS.md` — ADV-FR-01 to ADV-FR-07.
- `STUDENT_AFFAIRS_STAFF_FUNCTIONAL_REQUIREMENTS.md` — STAFF-FR-01 to STAFF-FR-06.
- `FACULTY_ADMINISTRATOR_FUNCTIONAL_REQUIREMENTS.md` — FA-FR-01 to FA-FR-06.

These reports are proposed analysis artifacts pending review and university validation, not formally approved requirements. STAFF-UC-07 and FA-UC-07 are deferred and have no corresponding standalone STAFF-FR-07 or FA-FR-07 definitions.

The mappings below are system-level traceability and are not necessarily complete one-to-one mappings.

| System area | Related project requirements |
|---|---|
| Student record access | FR-01, FR-07, SR-02, SR-03 |
| Academic Q&A | FR-02, FR-05, SR-01 |
| Eligibility guidance | FR-03, FR-04, FR-05, SR-02, SR-03 |
| Human review/escalation | FR-06 |
| Role access | FR-07 |
| Source/version management | SR-01 |
| Data quality | SR-02 |
| Auditability | SR-03 |

The FR/SR identifiers above are established in `PRODUCT_REQUIREMENTS.md`. The role-specific Functional Requirements are documented in the standalone proposed reports listed above. Their descriptions are available for traceability and validation, but they remain pending review and university approval.

### Role use-case traceability

- Student use cases: STU-UC-01 to STU-UC-08
- Advisor use cases: ADV-UC-01 to ADV-UC-07
- Student Affairs use cases: STAFF-UC-01 to STAFF-UC-07
- Faculty Administrator use cases: FA-UC-01 to FA-UC-07
- Functional identifiers STU-FR-01 to STU-FR-07, ADV-FR-01 to ADV-FR-07, STAFF-FR-01 to STAFF-FR-06, and FA-FR-01 to FA-FR-06 are documented in the standalone proposed Functional Requirements reports.
- STAFF-FR-07 and FA-FR-07 are legacy identifiers associated with deferred use cases and are not defined as current standalone functional requirements.

The use-case IDs above are preserved from the role analyses. Their traceability is mapped at system level without claiming a complete one-to-one mapping to repository requirements.

---

## 8. MVP Classification

| Classification | System scope |
|---|---|
| Essential MVP | Arabic Q&A, student record access, deterministic course eligibility, proposed-load evaluation, explanation of existing results |
| Essential MVP supporting | Authorization/context, proposed course selection, record validation, source/version traceability |
| Conditional MVP | Personalized Q&A, external procedure handoff, staff import/validation/correction workflows, advisor human review, administrator reference/program workflows |
| Deferred | Faculty-level reporting, broad administrative dashboards, full platform administration |
| Out of Scope | Actual course registration, Advising Case Management, final automated eligibility decisions, automated exceptions, automatic record correction/publication |

MVP essentiality does not mean that implementation is immediately possible. Rules, data, permissions, sources, and institutional authority remain unresolved.

---

## 9. Out-of-Scope Use Cases

- Actual course registration.
- Advising Case Management.
- Case assignment, tracking, closure, or notifications.
- Automated final eligibility decisions.
- Automated academic exception approval.
- Automatic student-record correction.
- Automatic GPA overwrite.
- Automatic academic interpretation.
- Automatic publication of unapproved reference data.
- Financial, HR, or unrelated institutional dashboards.
- Full all-student Advisor access.
- Full administrative portal unless separately approved.

---

## 10. Cross-System Open Questions and Dependencies

### Authority

1. Who owns official student records?
2. Who approves record corrections?
3. Who has final eligibility authority?
4. Who approves academic exceptions?
5. Who owns and approves regulations/bylaws?
6. Who owns course catalogs, study plans, prerequisites, and academic calendars?
7. Who approves reference publication?
8. Who may interpret ambiguous regulations?

### Permissions

9. What is the exact Advisor student scope?
10. What is the exact Student Affairs Staff scope?
11. What is the exact Faculty Administrator scope?
12. Which fields may each role view or edit?
13. Can Advisors initiate or rerun eligibility evaluation?
14. Can Student Affairs apply corrections?
15. Can Faculty Administrators approve or publish academic references?

### Data

16. What is the official student-record source?
17. What GPA source and calculation method apply?
18. What course-prerequisite mappings are approved?
19. What load-calculation formula applies?
20. What academic reference versions apply to each program/cohort?
21. What is the official academic-term source?

### Workflows

22. What is the record-discrepancy procedure?
23. What is the exception procedure?
24. What is the academic-interpretation procedure?
25. What external procedure handles unresolved issues?
26. How are eligibility results reevaluated after approved corrections or reference changes?
27. What staleness policy applies to prior results?
28. What retention policy applies to prior results?

---

## 11. System-Level Analysis Findings

1. The role use-case analyses are consistent on the core MVP boundary.
2. Student, Advisor, Student Affairs, and Faculty Administrator responsibilities are separated, but several authorities remain unresolved.
3. The Eligibility Engine is the only proposed deterministic evaluator.
4. The LLM may explain approved evidence but may not calculate eligibility or make decisions.
5. Advisor access is not all-student access.
6. Student Affairs record validation is separate from academic eligibility evaluation.
7. Faculty Administrator administrative authority is separate from academic approval authority.
8. The reference-data lifecycle is a candidate workflow, not an approved university process.
9. Missing data must block only dependent outputs.
10. Individual course eligibility and overall proposed-load evaluation are independent outputs.
11. Existing evaluation results require traceability metadata and a future staleness policy.
12. Actual course registration and Advising Case Management remain excluded.
13. The system must preserve external authority for corrections, interpretations, exceptions, publication, and final decisions.
14. Unauthorized or automatic student-record correction is outside scope.
15. Unauthorized or automatic academic-reference publication is outside scope.

---

## 12. Documents Inspected

- [PROJECT_VISION.md](PROJECT_VISION.md)
- [PRODUCT_REQUIREMENTS.md](PRODUCT_REQUIREMENTS.md)
- [BUSINESS_RULES.md](BUSINESS_RULES.md)
- [USER_WORKFLOWS.md](USER_WORKFLOWS.md)
- [STAKEHOLDER_ANALYSIS.md](STAKEHOLDER_ANALYSIS.md)
- [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md)
- [STUDENT_USE_CASE_ANALYSIS.md](STUDENT_USE_CASE_ANALYSIS.md)
- [ACADEMIC_ADVISOR_USE_CASE_ANALYSIS.md](ACADEMIC_ADVISOR_USE_CASE_ANALYSIS.md)
- [STUDENT_AFFAIRS_STAFF_USE_CASE_ANALYSIS.md](STUDENT_AFFAIRS_STAFF_USE_CASE_ANALYSIS.md)
- [FACULTY_ADMINISTRATOR_USE_CASE_ANALYSIS.md](FACULTY_ADMINISTRATOR_USE_CASE_ANALYSIS.md)

No existing files were modified.
