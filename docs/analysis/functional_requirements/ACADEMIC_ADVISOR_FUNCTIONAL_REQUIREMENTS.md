# Academic Advisor Functional Requirements

## 1. Document Information

- **Document Name:** Academic Advisor Functional Requirements
- **Role:** Academic Advisor
- **Status:** Proposed — Pending Review and University Validation
- **Phase:** Requirements Analysis
- **Requirement IDs:** ADV-FR-01 to ADV-FR-07
- **Related Analysis:** `ACADEMIC_ADVISOR_USE_CASE_ANALYSIS.md`

## 2. Purpose

This document defines the functional requirements for the Academic Advisor role in the AI Academic Advisor Platform.

It specifies the functions available to an authorized Academic Advisor, including:

- Establishing an authorized Advisor context.
- Viewing assigned or otherwise authorized students.
- Reviewing authorized student academic records.
- Reviewing existing course eligibility and proposed semester-load results.
- Accessing approved academic rules and supporting evidence.
- Providing evidence-based academic guidance.
- Reviewing issues requiring human judgment, where an approved university procedure assigns this responsibility.

These requirements define the expected system behavior without assuming that all proposed permissions, data sources, or university procedures have already been approved.

## 3. Role Definition and Scope

### 3.1 Academic Advisor Role

The Academic Advisor is an authorized university user who supports students by reviewing academic information, understanding existing advisory results, and providing guidance based on approved academic evidence.

### 3.2 Core Responsibilities

The system may allow an authorized Academic Advisor to:

1. Establish an authenticated and authorized Advisor context.
2. Access assigned or explicitly authorized students.
3. Review available academic records within the approved access scope.
4. Review existing deterministic course eligibility results.
5. Review existing proposed semester-load results.
6. Access approved academic regulations and supporting evidence.
7. Explain academic requirements and existing advisory results.
8. Refer unresolved issues through an approved university procedure, where applicable.

### 3.3 Role Boundaries

The Academic Advisor:

- Must not receive unrestricted access to all student records by default.
- Must not access students outside the approved authorization scope.
- Must not modify official academic records unless separately authorized.
- Must not independently calculate course eligibility or semester-load results.
- Must not initiate or rerun eligibility evaluation unless separately authorized.
- Must not approve academic exceptions or overrides unless separately authorized.
- Must not make final academic decisions unless formally authorized.
- Must not treat an advisory result as an official registration decision.
- Must not create, assign, track, or close Advising Cases within the MVP.

## 4. Functional Requirements

### ADV-FR-01 — Establish Authorized Advisor Context

**Description:**

The system shall authenticate the Academic Advisor and establish the Advisor's approved authorization context before allowing access to protected student information or Advisor-specific functions.

**The system shall:**

1. Verify the Advisor's identity and assigned role.
2. Retrieve the available approved authorization scope.
3. Apply the approved restrictions associated with the Advisor account.
4. Support the authorization scope defined by the university, which may include program, department, cohort, assigned students, or another approved responsibility model.
5. Validate authorization status and effective dates when applicable.
6. Deny access when the Advisor role or required authorization cannot be verified.
7. Prevent broad access from being granted when the authorization scope is missing, conflicting, or unavailable.
8. Distinguish authentication success from authorization success.

**Constraints:**

- Role assignment does not automatically grant access to every student.
- The system must not infer authorization from the Advisor's department or job title.
- The Advisor must not approve or expand their own access permissions.

**Priority:** Essential MVP

**Related Use Cases:** ADV-UC-01, ADV-UC-02, ADV-UC-03, ADV-UC-04, ADV-UC-05, ADV-UC-07

**Related Requirements:** FR-07, SR-02, SR-03

**Status:** Proposed — Authorization Model Requires University Validation

---

### ADV-FR-02 — View Assigned or Authorized Students

**Description:**

The system shall allow an authorized Academic Advisor to search for or access students within the Advisor's approved authorization scope.

**The system shall:**

1. Allow the Advisor to access an assigned-student list when supported by the approved authorization model.
2. Allow student lookup using approved identification methods.
3. Validate the Advisor's authorization before displaying student information.
4. Display the available authorized student context, including:
   - Official student identifier.
   - Academic program.
   - Cohort or admission year.
   - Academic year or current academic level, when available.
   - Applicable study-plan version.
   - Applicable bylaw or regulation version.
5. Display an appropriate status when a student cannot be found.
6. Deny access to students outside the Advisor's approved scope.
7. Avoid exposing protected student information in unauthorized-access responses.
8. Distinguish between a student not found and a student found but not authorized for access.

**Constraints:**

- The system must not assume that an Advisor can access all students in a program.
- The exact scope model must be defined and approved by the university.
- Missing student context must not be inferred.

**Priority:** Essential MVP

**Related Use Cases:** ADV-UC-02, ADV-UC-03, ADV-UC-04, ADV-UC-05

**Related Requirements:** ADV-FR-01, FR-07, SR-02, SR-03

**Status:** Proposed — Authorization Scope Requires University Validation

---

### ADV-FR-03 — Review an Authorized Student Academic Record

**Description:**

The system shall allow an authorized Academic Advisor to review the available academic record of a student within the Advisor's approved scope.

**The system shall:**

1. Retrieve the authorized student's available academic information.
2. Display the applicable academic context, including program, cohort, academic year, study plan, and bylaw version when available.
3. Display available academic record information, including:
   - Course codes and official course names.
   - Course credit hours.
   - Official course results and statuses.
   - Grades or marks, where available.
   - Course attempt and repetition information, where available.
   - Earned credit hours.
   - Official cumulative GPA, when available.
   - Beginning-of-semester GPA, when available.
   - Semester GPA, when available.
4. Preserve the distinction between different GPA types and their effective academic periods.
5. Display the source and update date of available academic information.
6. Identify missing, incomplete, stale, or conflicting data when supported by an approved data-quality or staleness policy.
7. Display historical academic information using the applicable study-plan and bylaw context when available.
8. Allow the Advisor to review available information without modifying the official record.
9. Indicate when an issue requires referral to Student Affairs or another designated record owner.

**Constraints:**

- The system must not calculate or infer an official GPA when the required official value is unavailable.
- One GPA type must not be substituted for another.
- A missing course record must not be interpreted as a failed course.
- The Advisor must not modify grades, course statuses, credits, or GPA through this function unless separately authorized.
- Missing information in one field must not automatically prevent access to unrelated available record information.

**Priority:** Essential MVP

**Related Use Cases:** ADV-UC-03, ADV-UC-04, ADV-UC-06, ADV-UC-07

**Related Requirements:** ADV-FR-01, ADV-FR-02, FR-01, FR-05, FR-07, SR-02, SR-03, STU-FR-03

**Status:** Proposed — Record Access and Data Sources Require University Validation

---

### ADV-FR-04 — Review Existing Eligibility and Proposed-Load Results

**Description:**

The system shall allow an authorized Academic Advisor to retrieve and review existing deterministic course eligibility and proposed semester-load results for an authorized student.

**The system shall:**

1. Retrieve an existing eligibility result when one is available and accessible.
2. Display individual course eligibility results separately.
3. Display the overall proposed semester-load result separately from individual course results.
4. Display available explanations and supporting information, including:
   - Course-level eligibility status.
   - Overall load status.
   - Applied business-rule identifiers and versions.
   - Relevant academic source references.
   - Applicable study-plan and reference-data versions.
   - Student-record snapshot or update date.
   - Evaluation timestamp.
   - Missing-data or conflicting-data warnings.
5. Identify results that require additional evidence or human review.
6. Indicate when a result cannot be fully verified because traceability information is incomplete.
7. Distinguish between an unavailable result and a result that exists but cannot be verified.
8. Present eligibility information as advisory guidance rather than an official registration decision.
9. Preserve available individual course results when the overall load result is unavailable, and vice versa.
10. Prevent unauthorized modification of existing evaluation results.

**Constraints:**

- The deterministic eligibility engine is responsible for calculating eligibility and proposed-load results.
- The Advisor may review an existing result but must not independently calculate or alter it.
- The Advisor must not initiate or rerun an evaluation unless separately authorized by an approved university policy.
- The system must not assume that an incomplete traceability record means the underlying result is incorrect.
- The system must not treat an unapproved or ambiguous business rule as an approved automated decision rule.
- Human approval requirements must remain visible and must not be bypassed.

**Priority:** Essential MVP

**Related Use Cases:** ADV-UC-04, ADV-UC-06, ADV-UC-07

**Related Requirements:** ADV-FR-01, ADV-FR-02, ADV-FR-03, ADV-FR-05, FR-03, FR-04, FR-05, FR-06, SR-02, SR-03, STU-FR-05, STU-FR-06

**Status:** Proposed — Evaluation Access and Traceability Require Validation

---

### ADV-FR-05 — Access Academic Rules and Supporting Evidence

**Description:**

The system shall allow an Academic Advisor to access approved academic regulations, business rules, study-plan information, and supporting evidence relevant to the Advisor's permitted academic functions.

**The system shall:**

1. Allow access to general approved academic sources without requiring access to a specific student's record.
2. Retrieve sources relevant to the selected academic program and cohort when this context is available.
3. Display available source information, including:
   - Source document title.
   - Relevant article, section, or rule identifier.
   - Page number, when available.
   - Source version.
   - Effective date, when available.
   - Applicable program and cohort.
4. Support access to historical source versions when required for the applicable student cohort and when available.
5. Allow access to student-specific evidence only when the Advisor is authorized for that student.
6. Distinguish general academic-source access from student-specific evaluation evidence.
7. Display the readiness classification of relevant rules or sources where such classification is maintained.
8. Distinguish between:
   - Approved for automated execution.
   - Approved for explanation only.
   - Human decision required.
   - Pending clarification.
   - Source verification required.
9. Identify unavailable, conflicting, or unverified sources.
10. Prevent an unverified source from being presented as an approved basis for automated eligibility decisions.

**Constraints:**

- Source availability does not automatically establish approval for automated execution.
- Source verification and academic approval are separate activities.
- The Advisor must not modify, approve, or publish academic regulations through this function.
- Ambiguous academic rules must be referred to the designated academic authority unless the Advisor has formal interpretation authority.

**Priority:** Essential MVP

**Related Use Cases:** 	ADV-UC-04, ADV-UC-05, ADV-UC-06, ADV-UC-07

**Related Requirements:** ADV-FR-01, ADV-FR-02, FR-02, FR-05, FR-06, SR-01, SR-03, STU-FR-02

**Status:** Proposed — Source Access and Approval Responsibilities Require Validation

---

### ADV-FR-06 — Provide Evidence-Based Academic Guidance

**Description:**

The system shall support the Academic Advisor in providing academic guidance based on approved academic evidence, authorized student information, and existing deterministic evaluation results when relevant.

**The system shall:**

1. Support guidance for general academic questions without requiring student-specific record access when such access is unnecessary.
2. Support student-specific guidance only when the Advisor is authorized to access the relevant student information.
3. Allow the Advisor to review the relevant academic source and evidence.
4. Support explanation of existing eligibility and proposed-load results without independently recalculating them.
5. Distinguish between:
   - Explanation of academic rules and evidence.
   - Explanation of an existing advisory result.
   - Advisory recommendations, when permitted.
   - Official academic decisions requiring designated authority.
6. Display relevant source references and limitations supporting the guidance.
7. Identify insufficient, missing, or conflicting evidence.
8. Indicate when a question requires human interpretation or an official decision.
9. Support referral to an approved university procedure when an issue cannot be resolved through available evidence.
10. Prevent unsupported or ungrounded AI-generated statements from being presented as verified academic guidance.

**Constraints:**

- The LLM may explain approved evidence and existing deterministic results.
- The LLM must not independently calculate eligibility, approve exceptions, or make official academic decisions.
- The Advisor may provide recommendations only if the university formally permits this responsibility.
- The Advisor must not modify official student records through this function.
- A referral must not be presented as a completed official decision.
- The system must clearly communicate when no approved external procedure has been identified.

**Priority:** Essential MVP

**Related Use Cases:** ADV-UC-06

**Related Requirements:** ADV-FR-01, ADV-FR-03, ADV-FR-04, ADV-FR-05, FR-02, FR-03, FR-04, FR-06, SR-01, SR-02, SR-03, STU-FR-06, STU-FR-07

**Status:** Proposed — Advisor Guidance Authority Requires University Validation

---

### ADV-FR-07 — Review Issues Requiring Human Judgment

**Description:**

The system shall support the Academic Advisor in reviewing issues requiring human judgment only when an approved university procedure explicitly assigns the relevant review responsibility to the Advisor.

**The system shall:**

1. Identify issues that require human review, including:
   - Ambiguous academic rules.
   - Missing or conflicting student information.
   - Potential academic exceptions.
   - Issues requiring formal academic interpretation.
2. Verify whether the Advisor is authorized and assigned to review the specific issue.
3. Present the relevant available student information and academic evidence when access is permitted.
4. Display the existing deterministic result, when relevant and available.
5. Identify the reason human judgment is required.
6. Allow the Advisor to provide an explanation or recommendation only within formally approved responsibilities.
7. Indicate when the issue must be referred to another designated authority.
8. Preserve the distinction between Advisor review and official academic approval.
9. Prevent the Advisor from approving exceptions or overriding deterministic results unless separately authorized.
10. Avoid treating an issue review as a managed Advising Case.

**Constraints:**

- This requirement is conditional on university confirmation of Advisor human-review responsibilities.
- The Advisor must not be treated as the default decision-maker for every unresolved issue.
- The system must not grant approval or override permissions based only on the Advisor role.
- Advising Case Management is outside the MVP.
- The system must not imply that a referral has been submitted or accepted unless an approved procedure actually supports that action.

**Priority:** Conditional MVP

**Related Use Cases:** ADV-UC-07

**Related Requirements:** ADV-FR-01, ADV-FR-03, ADV-FR-04, ADV-FR-05, FR-06, SR-02, SR-03, STU-FR-07

**Status:** Unresolved — Requires University Validation

---

## 5. Role-Level Business and Permission Constraints

The following constraints apply across Academic Advisor functions:

1. Student access must be limited to the Advisor's approved authorization scope.
2. Access to student records must be read-only unless a separate authorization explicitly permits otherwise.
3. Existing deterministic evaluation results may be reviewed but must not be independently recalculated or modified by the Advisor.
4. Eligibility evaluation initiation and rerun permissions must be defined separately from result-viewing permissions.
5. General academic-source access must be separated from student-specific evidence access.
6. Academic guidance must be grounded in approved sources and available evidence.
7. Official academic decisions and exception approvals must remain with the designated university authority.
8. Missing or conflicting information must be explicitly identified.
9. Missing course records must not be interpreted as failed courses.
10. Different GPA types must remain distinct.
11. Historical student context must use the applicable bylaw and study-plan versions.
12. Human-review requirements must not be bypassed by AI-generated explanations.
13. Advising Case Management is outside the MVP.

## 6. Non-Functional Dependencies

The following non-functional concerns affect the Advisor role and must be addressed by the relevant system-level requirements:

- **Authorization and Access Control:** Enforce student-level and role-level access restrictions.
- **Privacy and Confidentiality:** Protect student academic records and prevent unauthorized disclosure.
- **Auditability:** Preserve traceability of Advisor access and relevant review activities according to approved university policy.
- **Data Integrity:** Prevent unauthorized modification of official academic records and evaluation results.
- **Traceability:** Preserve source, rule, study-plan, reference-data, record-snapshot, and evaluation-version information where available.
- **Availability:** Communicate when required academic sources or student records are unavailable.
- **Explainability:** Present evidence and limitations supporting academic explanations and advisory results.

## 7. Functional Requirement Traceability

| Requirement ID | Related Use Cases |
|---|---|
|ADV-FR-01 |	ADV-UC-01, ADV-UC-02, ADV-UC-03, ADV-UC-04, ADV-UC-05, ADV-UC-07 |
|ADV-FR-02 |    ADV-UC-02, ADV-UC-03, ADV-UC-04, ADV-UC-05 |
|ADV-FR-03 |	ADV-UC-03, ADV-UC-04, ADV-UC-06, ADV-UC-07 |
|ADV-FR-04 |	ADV-UC-04, ADV-UC-06, ADV-UC-07 |
|ADV-FR-05 |	ADV-UC-04, ADV-UC-05, ADV-UC-06, ADV-UC-07 |
|ADV-FR-06 |    ADV-UC-06 |
|ADV-FR-07 |	ADV-UC-07 |
## 8. MVP Classification

| Requirement ID | Requirement | MVP Classification |
|---|---|---|
| ADV-FR-01 | Establish Authorized Advisor Context | Essential MVP |
| ADV-FR-02 | View Assigned or Authorized Students | Essential MVP |
| ADV-FR-03 | Review an Authorized Student Academic Record | Essential MVP |
| ADV-FR-04 | Review Existing Eligibility and Proposed-Load Results | Essential MVP |
| ADV-FR-05 | Access Academic Rules and Supporting Evidence | Essential MVP |
| ADV-FR-06 | Provide Evidence-Based Academic Guidance | Essential MVP |
| ADV-FR-07 | Review Issues Requiring Human Judgment | Conditional MVP |

Essential MVP classification does not mean that implementation is immediately authorized. Each requirement remains dependent on the required data, permissions, approved rules, and university decisions.

## 9. Open Questions Requiring Validation

1. What is the officially approved Academic Advisor authorization scope?
2. Is access based on program, department, cohort, assigned students, or another responsibility model?
3. Who assigns, approves, updates, and revokes Advisor permissions?
4. Which academic record fields may Advisors view?
5. Can Advisors access historical academic records and correction history?
6. Can Advisors initiate an eligibility evaluation?
7. Can Advisors rerun an evaluation after student data or proposed courses change?
8. Can Advisors rerun an evaluation after academic reference data or rules change?
9. Which rules are approved for automated execution?
10. Which rules are approved for explanation only?
11. Which rules require human judgment?
12. Are Advisors permitted to provide advisory recommendations?
13. Which matters require referral to a designated academic authority?
14. Who has final authority over course eligibility and academic exceptions?
15. Which general and student-specific academic evidence may Advisors access?
16. Who is authorized to interpret ambiguous academic regulations?
17. Is human-review responsibility formally assigned to the Advisor role?
18. What audit and access-review policies apply?
19. What source-citation format should be displayed?
20. What policies govern result staleness and retention?

## 10. Document Status and Validation Notes

This document represents a reconstructed and proposed set of Academic Advisor Functional Requirements based on the current project scope, previously analyzed role requirements, and the Academic Advisor Use Case Analysis.

The requirements are not considered formally approved until reviewed and validated by the relevant university stakeholders.

The following matters remain subject to validation:

- Advisor authorization scope.
- Student record access permissions.
- Eligibility evaluation initiation and rerun permissions.
- Academic guidance and recommendation authority.
- Human-review responsibilities.
- Academic source access and interpretation authority.
- Audit and data-access policies.

No requirement in this document independently grants the Advisor an academic, administrative, or approval authority that has not been formally established.