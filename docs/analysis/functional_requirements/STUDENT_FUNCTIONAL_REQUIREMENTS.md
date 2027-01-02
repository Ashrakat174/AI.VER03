# Student Functional Requirements

## 1. Document Information

- **Document Name:** Student Functional Requirements
- **Role:** Student
- **Status:** Proposed — Pending Review and University Validation
- **Phase:** Requirements Analysis
- **Requirement IDs:** STU-FR-01 to STU-FR-07

## 2. Purpose

This document defines the functional requirements for the Student role in the AI Academic Advisor Platform.

It describes the functions the system should provide to students, including academic context establishment, academic Q&A, academic record viewing, proposed course selection, eligibility guidance, and handling unresolved academic issues.

These requirements are proposed analysis outputs. They do not constitute university approval of academic policies, data sources, or operational procedures.

## 3. Scope

The Student role is expected to support:

- Establishing an authorized student identity and academic context.
- Asking general academic questions.
- Asking personalized academic questions when student-specific information is required.
- Viewing the student's own authorized academic record.
- Defining proposed courses and a target semester.
- Reviewing individual course eligibility and proposed semester-load results.
- Understanding the reasons and evidence behind advisory results.
- Identifying existing university procedures for unresolved issues.

The Student role must not be able to modify official academic records, perform actual course registration, or approve academic exceptions through the platform.

## 4. Functional Requirements

### STU-FR-01 — Establish Authorized Student and Academic Context

**Description:**

The system shall establish and verify the student's identity, account-to-record linkage, authorization, and applicable academic context before providing student-specific functions.

**Detailed Requirements:**

- The system shall verify the student's identity using an approved authentication or identity-verification mechanism.
- The system shall establish or verify the relationship between the student's account and official student record.
- The system shall ensure that the student can access only their own authorized academic record.
- The system shall identify the student's academic program and cohort or admission year when available.
- The system shall identify the student's current academic context separately from the target academic semester selected for a proposed evaluation.
- The system shall identify the applicable academic year and semester type when required by the requested function.
- The system shall identify the applicable study plan and academic regulation version.
- The system shall validate that the available identity and academic-context information is sufficiently complete and consistent.
- The system shall not infer missing identity or academic-context information.
- The system shall prevent unauthorized access when identity verification, record linkage, or authorization fails.

**Constraints and Exceptions:**

- General academic Q&A shall not require student-record access when the question does not depend on personal academic information.
- Missing or conflicting academic context shall block only the functions that depend on that context.
- Multiple matching student records shall require resolution rather than automatic selection.

**Related Use Cases:**

- STU-UC-01
- STU-UC-03
- STU-UC-04
- STU-UC-05
- STU-UC-06

### STU-FR-02 — Ask Academic Questions and Receive Source-Grounded Answers

**Description:**

The system shall allow students to ask academic questions in Arabic and receive answers grounded in approved academic sources.

**Detailed Requirements:**

- The system shall accept questions about academic regulations, study plans, academic programs, courses, credit hours, prerequisites, and supported academic procedures.
- The system shall distinguish between general questions and questions requiring student-specific academic information.
- The system shall retrieve relevant evidence from approved academic sources.
- The system shall provide answers in Arabic.
- The system shall preserve official course names, course codes, and academic terminology.
- The system shall provide source references, including document name, article or section, page number, regulation version, and effective date whenever available.
- The system shall explicitly identify unsupported, ambiguous, conflicting, or insufficient-evidence situations.
- The system shall not invent academic rules or present unsupported interpretations as official university policy.
- The system shall use the applicable program, cohort, and regulation context when these are necessary to answer the question.

**Constraints and Exceptions:**

- General Q&A shall not access the student's academic record unless the question requires personalized information.
- Conflicting approved sources shall be identified and referred for appropriate human review.
- The LLM may explain retrieved evidence but shall not independently establish or approve academic rules.

**Related Use Cases:**

- STU-UC-02
- STU-UC-03
- STU-UC-07

### STU-FR-03 — View Own Academic Record

**Description:**

The system shall allow a student to view their own verified and authorized academic record.

**Detailed Requirements:**

- The system shall display the student's available academic profile and program information.
- The system shall display the applicable cohort, academic year, academic level, study plan, and regulation context when available.
- The system shall display the student's academic course history.
- Course history shall include available official course codes, course names, credit hours, grades, and official course statuses.
- The system shall display earned credit hours when available from an authoritative source.
- The system shall display official GPA information when supplied by an authoritative source.
- The system shall distinguish cumulative GPA, semester GPA, and beginning-of-semester GPA when these values are available.
- The system shall display the source and last update date of academic-record data whenever available.
- The system shall identify missing, incomplete, stale, or conflicting record information.
- The system shall not treat the absence of a course from the available record as evidence that the student failed that course.
- The system shall not allow the student to modify official academic-record data.
- The system shall identify the academic period and effective date associated with each displayed GPA value whenever available.
- The system shall not present one GPA type as a substitute for another.

**Constraints and Exceptions:**

- Only the student's own authorized record may be displayed.
- Missing GPA or course information shall not be inferred.
- Record discrepancies shall be directed to an existing university procedure rather than automatically corrected by the platform.

**Related Use Cases:**

- STU-UC-04
- STU-UC-03
- STU-UC-06

### STU-FR-04 — Define Proposed Course Selection and Target Semester

**Description:**

The system shall allow a student to define a proposed course selection and target semester as inputs for academic eligibility and proposed-load evaluation.

**Detailed Requirements:**

- The system shall allow the student to identify the target academic semester.
- The system shall validate the target semester against approved academic-term definitions when available.
- The system shall allow the student to select courses from the applicable approved course catalog.
- The system shall distinguish between currently registered courses and newly proposed courses.
- The system shall preserve the distinction between historical passed, failed, withdrawn, incomplete, and repeated courses.
- The system shall retrieve official course codes, names, and credit hours from approved reference data.
- The system shall detect duplicate course selections when sufficient information is available.
- The system shall display the normalized proposed course selection before evaluation.
- The system shall identify missing or unrecognized course information.

**Constraints and Exceptions:**

- The system shall not assume that a course is offered in a target semester unless approved offering information is available.
- Missing course-catalog or term information shall be identified rather than inferred.
- Defining a proposed course selection shall not register the student for any course.
- This requirement does not itself calculate course eligibility or semester load.

**Related Use Cases:**

- STU-UC-05
- STU-UC-06

### STU-FR-05 — Evaluate Individual Course Eligibility and Proposed Semester Load

**Description:**

The system shall provide advisory evaluation of individual course eligibility and the overall proposed semester load using approved academic rules and validated student data.

**Detailed Requirements:**

- The system shall evaluate each proposed course independently.
- The system shall evaluate the overall proposed semester load separately from individual course eligibility.
- The system shall use a deterministic rules engine for eligibility and load evaluation.
- The system shall use only approved academic rules and validated data inputs.
- The system shall consider applicable prerequisites and course restrictions when approved mappings are available.
- The system shall consider relevant academic history and official course statuses.
- The system shall consider applicable credit-hour limits and GPA conditions only when the required rules and authoritative inputs are approved and available.
- The system shall identify missing, inconsistent, or unavailable inputs that affect an evaluation.
- The system shall return an explicit status for each course.
- The system shall return a separate status for the proposed overall semester load.
- The system shall preserve the academic context, rule versions, and data snapshot used for evaluation.
- The system shall allow an individual course eligibility result to be returned even when the overall proposed semester-load result cannot be determined, and vice versa.

**Individual Course Statuses:**

- Appears Eligible
- Appears Ineligible
- Insufficient Data
- Inconsistent Data
- Human Review Required

**Proposed Semester-Load Statuses:**

- Acceptable
- Not Acceptable
- Insufficient Data
- Human Review Required

**Constraints and Exceptions:**

- The system shall not assume that missing prerequisites have been satisfied or not satisfied.
- A missing course record shall not be interpreted as a failed course.
- The system shall not execute rules that have not been approved for automated execution.
- Rules requiring discretionary human approval shall not be automatically approved by the system.
- Unresolved GPA calculations shall not be independently calculated or inferred.
- Course eligibility and overall load results shall remain separate.
- The evaluation is advisory and does not constitute official registration approval.

**Related Use Cases:**

- STU-UC-06
- STU-UC-07

### STU-FR-06 — Explain Eligibility Guidance and Supporting Evidence

**Description:**

The system shall provide students with understandable explanations of existing eligibility and proposed-load results, supported by the evidence and rules used to produce those results.

**Detailed Requirements:**

- The system shall explain the result for each evaluated course.
- The system shall explain the overall proposed semester-load result separately.
- The system shall identify the relevant academic rules and rule identifiers.
- The system shall provide supporting source references whenever available.
- The system shall explain missing or conflicting information that affected the result.
- The system shall distinguish advisory guidance from an official academic decision.
- The system shall clearly state that actual course registration is a separate university process.
- The LLM shall explain approved evidence and existing deterministic evaluation results.
- The LLM shall not independently calculate eligibility, modify engine results, approve exceptions, or override academic rules.
- The system shall identify when a result requires human review.
- The system shall identify when the available evaluation result may be outdated, but shall not independently determine result staleness without an approved staleness policy.

**Constraints and Exceptions:**

- An explanation shall not convert an unresolved or insufficient-data result into a definitive eligibility decision.
- The explanation shall remain consistent with the underlying deterministic result and supporting evidence.
- Unsupported academic interpretations shall not be presented as official decisions.

**Related Use Cases:**

- STU-UC-07
- STU-UC-03
- STU-UC-06

### STU-FR-07 — Direct Unresolved Issues to Existing University Procedures

**Description:**

The system shall identify unresolved academic questions or student-record issues and direct students to an existing, officially confirmed university procedure when available.

**Detailed Requirements:**

- The system shall identify when a question cannot be resolved using available approved evidence.
- The system shall identify when missing or conflicting student-record data prevents a reliable result.
- The system shall distinguish between academic interpretation issues, eligibility issues, and student-record discrepancies.
- The system shall provide information about the relevant existing university procedure when officially confirmed.
- The system shall explain what information or documentation the student may need to provide, when supported by the confirmed procedure.
- The system shall not claim that a request has been submitted unless an approved submission integration exists.
- The system shall not automatically modify student records or academic rules.
- The system shall not approve academic exceptions or overrides.
- The system shall not create or track advising cases within the MVP.

**Constraints and Exceptions:**

- The platform shall not invent university contacts, procedures, deadlines, or approval authorities.
- If the relevant procedure is unknown or unconfirmed, the system shall state that the official route requires confirmation.
- Any future case-management workflow shall require separate scope and approval.

**Related Use Cases:**

- STU-UC-08
- STU-UC-03
- STU-UC-07
- STU-UC-04

## 5. Cross-Requirement Constraints

The following constraints apply across the Student Functional Requirements:

1. Student access shall be restricted to the student's own verified and authorized academic record.
2. General academic Q&A shall remain separate from personalized record-dependent functions.
3. Academic answers shall be grounded in approved sources.
4. Historical program, cohort, study-plan, and regulation contexts shall remain distinguishable.
5. Missing or conflicting data shall not be silently inferred.
6. Course eligibility and overall semester-load evaluation shall remain separate.
7. Deterministic rules shall produce eligibility and load results.
8. The LLM shall explain approved evidence and existing results only.
9. Eligibility guidance shall remain advisory.
10. Actual course registration, official academic decisions, exception approval, and automatic record correction are outside the Student role's MVP capabilities.

## 6. Related Business Rules

The following draft business-rule areas may affect Student functions. Their inclusion here does not mean they are approved for automated execution.

- BR-001 to BR-003: Graduation, academic structure, and course-unit context.
- BR-004 to BR-012: Credit-hour limits, GPA conditions, prerequisites, and approvals.
- BR-013 to BR-022: Withdrawal, attendance, absence, and incomplete-course conditions.
- BR-023 to BR-030: GPA warnings, progression, interruption, and study duration.
- BR-031 to BR-036: Passing, grading, GPA, and repeated-course conditions.
- BR-037: Repeated-course fees in fee-paying programs, where relevant to supported academic Q&A.
- BR-038 to BR-039: Graduation project and training conditions.

The applicable rule must be selected according to the student's approved program, cohort, study plan, and regulation version.

## 7. Open Issues and Dependencies

The following issues remain unresolved and must not be treated as approved assumptions:

1. Official student identity and authentication source.
2. Account-to-student-record linkage mechanism.
3. Official student-record owner and access method.
4. Required student-record fields and their authoritative sources.
5. Program, cohort, study-plan, and regulation-version mapping.
6. Official academic-term and semester definitions.
7. Approved course catalog and course-offering data sources.
8. Approved prerequisite and course-restriction mappings.
9. Official GPA source and calculation method.
10. Approved proposed semester-load formula and rule precedence.
11. Which academic rules are approved for deterministic execution.
12. Official procedures for record discrepancies and unresolved academic questions.
13. Official authority for academic interpretation, eligibility decisions, and exceptions.
14. Whether general Q&A is available without authentication.

## 8. Related Analysis Documents

- `PROJECT_VISION.md`
- `PRODUCT_REQUIREMENTS.md`
- `USER_WORKFLOWS.md`
- `STAKEHOLDER_ANALYSIS.md`
- `BUSINESS_RULES.md`
- `OPEN_QUESTIONS.md`
- `STUDENT_USE_CASE_ANALYSIS.md`
- `REQUIREMENTS_BASELINE.md`
- `REQUIREMENTS_VALIDATION_REGISTER.md`

## 9. Document Readiness

This document is a proposed role-specific functional-requirements analysis.

It is suitable for continued requirements review and traceability analysis. It is not a final implementation baseline until the relevant university authorities, data sources, permissions, academic rules, and acceptance criteria have been confirmed.

Academic rules requiring clarification, source verification, or human approval must remain subject to their respective validation status.
