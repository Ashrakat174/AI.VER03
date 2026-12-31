# AI Academic Advisor — User Workflow Analysis

## Document Status

- Analysis phase: Phase 1 — Product Analysis
- Document status: Finalized MVP workflow analysis
- Scope status: Confirmed for analysis; university approval is still required for procedures, permissions, and academic rules
- Last updated: 2026-12-27
- Repository: `Ashrakat174/AI.VER03`

This document defines proposed workflows only. It does not approve a feature, university procedure, academic policy, or authority level.

No academic rule has been invented. Any rule that is not explicitly present in an approved official university document must remain unresolved.

---

## 1. Confirmed Product Scope

The platform is intended for the entire Faculty of Artificial Intelligence at Menoufia University and covers:

1. Data Science
2. Machine Intelligence
3. Cybersecurity
4. Intelligent Systems

The MVP must focus only on two core capabilities:

### A. Academic Information and Regulation Q&A

- Students ask questions about official academic bylaws.
- Answers may cover academic regulations, study plans, programs, courses, credit hours, prerequisites, and information supported by official documents.
- Answers must be grounded in approved source documents.
- Answers must include source references and page numbers whenever possible.
- The system must not invent an answer when information is missing, ambiguous, conflicting, or unsupported.

### B. Course Eligibility and Registration Guidance

- Students can view their academic records.
- The system identifies courses that appear eligible for registration.
- Eligibility is checked against the requirements of each individual course.
- The system considers the available, approved inputs for:
  - Prerequisites
  - Previously passed courses
  - Failed courses
  - GPA
  - Credit-hour limits
  - Applicable academic regulations
- Each course result explains why it is eligible or ineligible.
- Missing or inconsistent student data produces an insufficient-data or review status.
- This capability provides eligibility guidance only.
- Actual course registration is a separate process and is not included in the MVP.

---

## 2. Scope Boundaries

### Included in the MVP

- Student access to their own academic profile and record as supporting information for the two core capabilities.
- Course eligibility guidance for the student’s own record.
- Source-grounded academic regulation Q&A.
- Source references and page numbers when available.
- Explicit uncertainty, insufficient-data, and review statuses.
- Program-, cohort-, academic-year-, and regulation-version-aware results.
- A handoff to an existing university contact or procedure when the system cannot determine an answer or decision.

Student profile and academic-record viewing is not a separate major MVP module. It is included only where required to support Q&A context or eligibility guidance.

### Not included as a direct MVP user capability

- Actual course registration.
- Final automated eligibility decisions.
- Automated academic exceptions or overrides.
- Advising case management.
- Complaints or requests.
- Case assignment or routing.
- Case status tracking and follow-up.
- Internal advisor notes related to cases.
- Notifications about case updates.
- Student-facing administrative tools.
- Faculty-wide reporting dashboards.
- Full user, role, program, and regulation administration.
- Automatic correction or publication of student records.
- User management as an automatically included platform feature.
- Regulation publication as an automatically included platform feature.
- Data correction as an automatically included platform feature.
- Full Excel import interfaces as an automatically included platform feature.

### Supporting prerequisites, not direct MVP features

The MVP depends on university-provided information and processes, but the following are not necessarily direct MVP interfaces:

- Availability of approved and reliable student academic records.
- An approved university process for providing, importing, validating, and updating those records.
- Approved regulation documents.
- Approved study plans and course catalogs.
- Program and cohort mapping.
- Regulation-version and effective-date metadata.
- Identity and access controls.
- Existing university contacts or procedures for human review.

The university must decide how reliable records are provided to the platform. Excel upload is only one possible method and is not an approved MVP method.

Administrative activities such as user management, regulation publication, data correction, and full Excel import interfaces are not automatically included in the MVP. They may be handled outside the platform or added only through separate approval.

---

## 3. Common Analysis Principles

### 3.1 Academic context

Every Q&A or eligibility result must preserve the applicable context:

- Program
- Academic cohort
- Academic year
- Semester or term, when applicable
- Applicable study plan
- Applicable regulation version
- Effective date, when supplied
- Student record source and data date

The system must not infer an applicable program, cohort, regulation, or plan when the context is uncertain.

### 3.2 Program differences

The workflows below apply to all four programs:

- Data Science
- Machine Intelligence
- Cybersecurity
- Intelligent Systems

The system must preserve program-specific:

- Study plans
- Course catalogs
- Course requirements
- Applicable regulations
- Cohort-specific rules
- Effective dates and version changes

The university must supply the official definitions. The analysis does not assume that programs share identical plans or rules.

### 3.3 Automated versus human actions

Automated actions may include:

- Retrieving authorized student data
- Searching approved documents
- Matching a student to an applicable program, cohort, and plan
- Validating available data fields
- Producing a source-grounded answer
- Calculating an advisory eligibility result
- Identifying missing or inconsistent data
- Directing a student or advisor to an existing university contact or procedure

Human approval or review is required for:

- Final academic decisions
- Exceptions or overrides
- Corrections to student records
- Publication or interpretation of regulations
- Resolution of conflicting official sources
- Decisions involving missing or ambiguous rules
- Any action that the university defines as authoritative

### 3.4 Result status model

The MVP should distinguish between:

- **Supported result** — the answer or eligibility result is grounded in available approved evidence.
- **Insufficient data** — required student or course data is missing.
- **Inconsistent data** — available data conflicts or cannot be reconciled.
- **Ambiguous or unsupported** — the available official evidence does not resolve the question.
- **Human review required** — a university-authorized person must decide.
- **Advisory guidance** — the result explains a possible eligibility outcome but is not a final registration decision.

The exact status labels and behavior require university approval.

### 3.5 Human review without case management

When the platform cannot determine an answer or eligibility result:

- It may direct the user to an existing university contact or procedure.
- It may preserve the question context for a human reviewer.
- It must not create an in-platform case.
- It must not provide request tracking or complaint management.
- It must not assign a case.
- It must not show case status updates.
- It must not send follow-up notifications.

Case creation, assignment, tracking, follow-up, and notifications remain Future Scope.

---

## 4. User Groups and MVP Responsibilities

## 4.1 Students

### Main goals

- Understand their own academic profile and record.
- Ask questions about official academic regulations and study plans.
- Understand whether courses appear eligible for registration.
- See the evidence and explanation behind an answer or eligibility result.
- Know when human review is required.

### MVP responsibilities

- Use the platform for their own authorized academic context.
- Provide only required information or clarification.
- Review displayed records and report discrepancies through an approved channel.
- Understand that eligibility guidance is not actual registration.
- Protect credentials and personal information.

### MVP tasks

- Sign in.
- View their own academic profile and record.
- Ask a regulation or academic-information question.
- Review source references and page numbers.
- Request an eligibility guidance check.
- Review course-by-course explanations.
- Use the approved university contact or procedure when the system cannot determine a result.

### Not in the MVP

- Create in-platform cases.
- Track case status.
- Receive case-update notifications.
- Access another student’s record.
- Edit official records.
- Register for courses through the platform.

---

## 4.2 Academic Advisors

### Main goals

- Support authorized students with source-grounded academic information.
- Review eligibility explanations.
- Identify missing or inconsistent data.
- Escalate matters that require a formal university decision.

### MVP responsibilities

- Access only the students they are explicitly authorized to view.
- Use the correct program, cohort, plan, and regulation context.
- Explain source limitations and uncertainty.
- Refer record corrections and exceptions to the authorized role.
- Avoid presenting an advisory result as a final decision.

### MVP tasks

- Search for an authorized student.
- Review the student’s record within their approved access scope.
- Review the applicable plan and regulation context.
- Review a source-grounded answer.
- Review an eligibility explanation.
- Identify missing, conflicting, or stale data.
- Escalate to Student Affairs or a designated academic authority.

### Not in the MVP

- Access all student records by default.
- Create or manage advising cases.
- Add internal case notes.
- Assign cases.
- Approve record corrections unless separately authorized.
- Approve exceptions or overrides unless separately authorized.
- Make final eligibility decisions unless separately authorized.

### Access boundary requiring university approval

The following is proposed:

- Advisors may view only assigned or explicitly authorized students.
- Advisors may not view students outside their approved scope.
- Advisors may view an authorized academic record for advising.
- Advisors may not edit official records.
- Advisors may review eligibility guidance but may not treat it as final registration authorization.
- Final authority remains with the university-defined role.

---

## 4.3 Student Affairs Staff

### Main goals

- Ensure student records are available and reliable for the MVP.
- Validate and reconcile student data.
- Resolve record discrepancies within approved authority.
- Support academic staff when a record is missing or inconsistent.

### MVP responsibilities

- Use approved data sources.
- Validate student data before it is used for eligibility guidance.
- Preserve source and change history.
- Escalate ambiguous corrections.
- Apply university-approved privacy and access rules.

### MVP tasks

- Review missing or inconsistent student data.
- Verify student identity and record linkage.
- Validate records through the approved data-preparation process; a platform interface is included only if separately approved.
- Propose or apply record corrections within approved authority.
- Confirm when a corrected record can be reused for an eligibility check.
- Refer unresolved matters to the approved university contact or authority.

### MVP boundary

Student Affairs staff are supporting roles for the MVP. Their responsibilities are separated into:

- **Record availability:** ensuring that approved and reliable student academic records are available for the two core capabilities.
- **Data preparation:** the university-approved process used to provide, import, validate, and update those records.

The MVP does not automatically require a direct platform upload, import, or correction interface. Excel upload is not an approved method. The university must decide whether data preparation occurs outside the platform or through a separately approved limited interface.

### Not in the MVP

- Advising case management.
- Complaint or request handling.
- Case assignment or follow-up.
- Final academic exception approval unless separately authorized.
- Broad administrative reporting.

---

## 4.4 Faculty Administrators

### Main goals

- Ensure approved source documents and academic contexts are available.
- Maintain access and role boundaries.
- Manage program, cohort, and regulation metadata where the university authorizes platform administration.
- Monitor source quality and unresolved issues.

### Proposed supporting responsibilities

- Apply university-approved governance.
- Approve or route source publication where authorized.
- Maintain program/cohort context and applicable document metadata.
- Review access and audit requirements.
- Coordinate with academic owners and Student Affairs.

### Proposed supporting tasks

- Manage approved users and roles, if platform administration is included.
- Configure or confirm program and cohort mappings.
- Review regulation document metadata.
- Confirm which document version applies to a context.
- Route unresolved source conflicts to the designated authority.
- Review data-quality or access issues.

### Proposed administrative boundary

The MVP may depend on administrative preparation outside the platform. Any direct platform workflow for user management, regulation publication, data correction, or Excel import is not automatically included.

The university must decide whether any limited administrative capability is required in the MVP and which authority approves it.

### Not in the MVP

- General administrative dashboards.
- Broad report generation.
- Advising case management.
- Direct student-record corrections unless separately authorized.
- Final academic decisions.
- Automatic user management.
- Automatic regulation publication.
- Automatic data correction.
- Full Excel import interfaces.

---

## 5. Student Workflows

## 5.1 View Own Academic Profile and Record

### Main goal

See an authorized view of the student’s own academic profile and record.

### Step-by-step workflow

1. Student signs in.
2. System verifies the student identity and account linkage.
3. System retrieves the student’s authorized record.
4. Student selects academic profile or academic record.
5. System identifies:
   - Program
   - Cohort
   - Academic year
   - Applicable study plan
   - Applicable regulation context
   - Record source and data date
6. System displays available academic information.
7. System displays a warning if data is missing, stale, conflicting, or incomplete.
8. Student reviews the displayed record.
9. If the student sees a discrepancy:
   - The platform directs the student to the approved university process.
   - The platform does not silently correct the record.

### Required inputs

- Student identity
- Student record
- Program
- Cohort
- Academic year
- Applicable study plan
- Applicable regulation version
- Record source and update date

### Expected outputs

- Authorized profile summary
- Academic record
- Applicable plan context
- Data-source and update information
- Missing-data or inconsistency warning
- Approved route for reporting a discrepancy

### Exceptions

- Account is not linked to a student record.
- Multiple records match the identity.
- Record is unavailable.
- Record is stale.
- Record contains conflicting values.
- Program or cohort cannot be identified.
- Student does not have permission for the requested information.

### Human dependencies

- Student Affairs or the official record owner
- Student identity linkage
- Record correction process
- University-approved privacy rules

---

## 5.2 Ask an Academic Regulation or Information Question

### Main goal

Receive an answer grounded in approved official documents.

### Step-by-step workflow

1. Student enters a question.
2. System asks for missing context where necessary:
   - Program
   - Cohort
   - Academic year
   - Semester or term
   - Relevant course, if applicable
3. System identifies the applicable approved documents and versions.
4. System searches only the approved evidence for that context.
5. System prepares an answer.
6. System displays:
   - Answer
   - Source document
   - Section or page number whenever available
   - Regulation version
   - Effective date, when supplied
   - Limitations or uncertainty
7. Student can ask a follow-up question.
8. If evidence is missing, conflicting, or unsupported:
   - System does not invent an answer.
   - System states that it cannot determine the answer.
   - System explains what evidence is missing or conflicting.
   - System offers the approved existing university contact or procedure.

### Required inputs

- Question
- Program
- Cohort
- Academic year
- Semester or term
- Applicable regulation version
- Approved source documents
- Course or plan context, when relevant

### Expected outputs

- Grounded answer
- Exact source reference
- Page number when available
- Regulation version and effective date
- Evidence status
- Explicit unsupported or ambiguous response
- Human-review option

### Exceptions

- Question is ambiguous.
- Context is missing.
- No approved source is available.
- Multiple documents apply.
- Documents conflict.
- The selected regulation version is not applicable.
- A personal decision requires information not in the source.
- The question requires a formal interpretation.

### Human dependencies

- Regulation owners
- Approved document repository
- Document version and effective-date management
- Academic interpretation authority
- Approved escalation route

---

## 5.3 Request Course Eligibility Guidance

### Main goal

Understand whether a course appears eligible for registration and why.

### Step-by-step workflow

1. Student selects the eligibility-guidance area.
2. Student selects or searches for a course.
3. System verifies:
   - Student identity
   - Program
   - Cohort
   - Academic year
   - Semester or term
   - Applicable study plan
   - Applicable regulation version
4. System retrieves the student’s authorized academic record.
5. System validates the required student and course inputs.
6. System evaluates the available formal rules for the individual course.
7. System produces a course-level result:
   - Appears eligible
   - Appears ineligible
   - Insufficient data
   - Inconsistent data
   - Human review required
8. System explains:
   - Which prerequisite or requirement was met
   - Which requirement was not met
   - Which course was passed or failed, when available
   - GPA information, if required and available
   - Credit-hour limit information, if required and available
   - Applicable regulation source
9. System displays that the result is advisory guidance.
10. System identifies actual registration as a separate process.
11. If data or rules are missing:
   - System does not assume a result.
   - System marks the result for review.

### Required inputs

- Student record
- Requested course
- Program
- Cohort
- Academic year
- Semester or term
- Applicable study plan
- Applicable regulation version
- Course prerequisites
- Passed and failed course records
- GPA data, if required
- Credit-hour limit rules, if required
- Official eligibility rules

### Expected outputs

- Course-by-course eligibility status
- Explanation for each requirement
- Source reference for each applicable rule
- Missing or inconsistent data warning
- Advisory-guidance notice
- Rule version and record date
- Existing university human-review handoff

### Exceptions

- Student record is missing.
- Required grade or course status is missing.
- GPA cannot be calculated from available data.
- Credit-hour limit cannot be determined.
- A prerequisite is ambiguous.
- The course is not in the applicable plan.
- The course is not present in the approved course catalog.
- The course has a rule not supplied by the university.
- The applicable regulation conflicts or is unavailable.
- The student’s cohort or program is uncertain.
- A rule requires an exception or override.

### Important boundary

The system may calculate and explain advisory eligibility.

It must not:

- Register the student for the course.
- Assume a missing requirement is satisfied.
- Assume a missing requirement is not satisfied.
- Treat an advisory result as final authorization.
- Approve an exception or override.

---

## 5.4 Report a Record Discrepancy

### Main goal

Direct a student to the approved process for correcting a record discrepancy.

### Step-by-step workflow

1. Student identifies a discrepancy.
2. Student selects the affected record item, if the platform provides this supporting view.
3. System confirms the record context.
4. System does not edit the record.
5. The platform provides the approved existing university contact or procedure.

### Important boundary

The MVP does not include complaint, request, or case management. A discrepancy route may be a simple handoff to an existing university process. The platform must not create or track a request unless a separate, approved feature is introduced.

---

## 6. Academic Advisor Workflows

## 6.1 Review an Authorized Student Context

### Step-by-step workflow

1. Advisor signs in.
2. Advisor searches for a student.
3. System verifies whether the advisor is authorized for that student.
4. If authorized:
   - System displays the student’s approved context.
   - System identifies program, cohort, plan, regulation, record source, and data date.
5. Advisor reviews the record.
6. Advisor identifies missing, inconsistent, or stale data.
7. Advisor refers unresolved issues to Student Affairs or the authorized academic authority.

### Exceptions

- Advisor is not authorized for the student.
- Student cannot be found.
- Student has multiple records.
- Record is incomplete.
- Program or cohort is uncertain.
- Advisor scope is not defined.

### Permission boundary requiring university approval

- Advisor access must be assignment-based or explicitly authorized.
- Advisors must not receive all-student access by default.
- The university must define whether advisor scope is by program, cohort, assigned group, or another rule.

---

## 6.2 Review a Source-Grounded Answer

### Step-by-step workflow

1. Advisor opens a student question or enters it for review.
2. Advisor verifies the applicable program, cohort, year, term, and course context.
3. System searches approved documents.
4. Advisor reviews:
   - Answer
   - Source document
   - Section or page
   - Regulation version
   - Effective date
   - Limitations
5. Advisor determines whether the evidence is sufficient.
6. Advisor explains the result or escalates it.
7. Advisor does not publish a new interpretation unless authorized.

### Exceptions

- Evidence is missing.
- Documents conflict.
- The question requires formal interpretation.
- The advisor’s authority is insufficient.
- The applicable regulation version is uncertain.

---

## 6.3 Review Eligibility Guidance

### Step-by-step workflow

1. Advisor selects an authorized student.
2. Advisor selects a course or course list.
3. System verifies the applicable context.
4. System calculates or retrieves the advisory eligibility result.
5. Advisor reviews:
   - Course requirements
   - Passed and failed courses
   - GPA, if required
   - Credit-hour limits
   - Applicable regulation
   - Missing or inconsistent data
6. Advisor identifies whether:
   - The result is sufficiently supported
   - Student Affairs must verify the record
   - A formal authority must decide
   - An exception or override is required
7. Advisor explains the result as guidance only.

### Exceptions

- Advisor lacks student access.
- Record is missing or inconsistent.
- Required rule is unavailable.
- Rule requires an exception.
- The student’s cohort uses a different plan.
- A final decision is required.

---

## 7. Student Affairs Staff Workflows

## 7.1 Prepare and Validate Student Records for Eligibility Guidance

### Step-by-step workflow

1. Student Affairs staff receives or identifies an approved student-record update through the university-approved data-provision process.
2. Staff confirms the intended program, cohort, and academic period.
3. The existing university process or a separately approved platform process validates required fields.
4. Staff reviews:
   - Missing fields
   - Duplicate records
   - Invalid values
   - Conflicting values
   - Unknown program or cohort
5. Staff resolves issues within approved authority.
6. Staff confirms which records are approved for use.
7. The approved process preserves source and change history.
8. Eligibility guidance is rerun only after approved data changes.

### Required inputs

- Approved data schema or record format
- Program and cohort mapping
- Student identity rules
- Grade and status definitions
- Academic-year and term definitions
- Existing record source
- Approved data-provision method
- Correction authority

### Expected outputs

- Validation report
- Valid, rejected, and warning counts, if the approved process provides them
- Duplicate or conflict report
- Approved record changes
- Source and change history
- Reusable record status

### Exceptions

- Data format or schema is not approved.
- Student identity is ambiguous.
- Grade or status is unknown.
- Program or cohort cannot be mapped.
- Existing and provided records conflict.
- A partial update is proposed.
- Required reviewer is unavailable.

### Human approval

- Publication or use of corrected records.
- Resolution of ambiguous identities.
- Resolution of conflicting values.
- Any correction that affects academic decisions.

The workflow above does not assume Excel upload. The university must define the approved data-provision method.

---

## 7.2 Review a Record Discrepancy Referred by the Existing Process

### Step-by-step workflow

1. Student Affairs staff receives an authorized referral through the existing university process.
2. Staff verifies the student identity.
3. Staff compares the existing record with the approved source.
4. Staff identifies whether the request is supported.
5. Staff proposes or applies a correction within authority.
6. Required reviewer approves or rejects.
7. System preserves the original and corrected values.
8. Student Affairs confirms whether the eligibility check can be rerun.

### Exceptions

- Identity cannot be verified.
- Evidence is insufficient.
- Source records conflict.
- Correction is outside staff authority.
- A higher academic authority must decide.

---

## 8. Faculty Administrator Workflows

The workflows below are proposed role workflows only. They are not automatically included as MVP platform features. User management, regulation publication, and direct platform administration require separate university approval.

## 8.1 Confirm Program and Regulation Context

### Step-by-step workflow

1. Administrator receives an approved program, cohort, or document change.
2. Administrator verifies the official source and authority.
3. Administrator confirms:
   - Program
   - Cohort
   - Academic year
   - Regulation version
   - Effective date
   - Applicable study plan
4. Administrator submits the change for required approval.
5. Authorized academic owner approves or rejects.
6. The approved process publishes or updates the context.
7. The approved process preserves the previous version and change history.

### Exceptions

- Source is not authoritative.
- Applicability is unclear.
- Two documents conflict.
- A cohort or academic year is missing.
- A previous version must remain available.

### Human approval

- Document authenticity
- Document applicability
- Regulation interpretation
- Publication or withdrawal
- Conflict resolution

---

## 8.2 Manage Users and Access Scope

### Step-by-step workflow

1. Administrator receives an approved access request.
2. Administrator verifies the user identity and required role.
3. Administrator verifies the required program or student scope.
4. Administrator submits the assignment for approval.
5. Authorized approver approves or rejects.
6. The approved process provisions the access, if a platform interface is included.
7. The approved process records the approver, scope, effective date, and change reason.

### Exceptions

- User identity is not verified.
- Requested role conflicts with another role.
- Advisor scope is too broad.
- Required approver is unavailable.
- Temporary access has expired.

### Proposed permission boundary — requires university approval

- Administrator access must be limited to the approved scope.
- Advisors must not receive all-student access by default.
- Role changes require an approved authority.
- Access removal and review procedures require university definition.

---

## 9. Cross-Role Workflows

## 9.1 Q&A Answer Requiring Human Review

1. Student asks a question.
2. System cannot find sufficient approved evidence.
3. System returns an explicit unsupported or ambiguous status.
4. Student uses the approved existing university contact or procedure.
5. An authorized advisor or designated authority reviews the question.
6. The authority determines whether:
   - A source exists but was not found
   - The sources conflict
   - A formal interpretation is required
   - The question is outside the platform’s scope
7. The authority provides an approved outcome.
8. The platform does not create or track a case.

This workflow provides a handoff only. It does not create an in-platform case, assign a request, show status updates, or send follow-up notifications.

---

## 9.2 Eligibility Check with Missing or Inconsistent Data

1. Student requests eligibility guidance.
2. System identifies missing or inconsistent data.
3. System returns an insufficient-data or review status.
4. Student uses the approved existing university contact or procedure for a record discrepancy.
5. Student Affairs verifies the record.
6. Student Affairs proposes or applies a correction within authority.
7. Required reviewer approves the correction.
8. The corrected record is reused for eligibility guidance.
9. Student reruns the check.
10. Advisor reviews the explanation only if authorized.

The platform does not create or track a request for the discrepancy.

Actual registration remains separate.

---

## 9.3 Eligibility Check Requiring a Formal Exception

1. Student or authorized advisor requests eligibility guidance.
2. System evaluates available formal rules.
3. The result indicates that a formal exception or override may be required.
4. System does not approve the exception.
5. The matter is referred to the university-defined authority.
6. The authority decides according to the approved process.
7. The platform may display the approved outcome only if the university authorizes it.

The MVP must not invent or automate an exception process.

---

## 9.4 Regulation Update Affecting an Existing Result

1. Authorized academic owner supplies a new regulation document or version.
2. Administrator or designated owner confirms applicability.
3. Authorized authority approves publication.
4. The new version becomes applicable for the correct program/cohort context.
5. Previous versions remain available for historical contexts.
6. Existing results are not silently changed.
7. A new check uses the applicable version.
8. Historical decisions are reconsidered only through an approved university process.

---

## 10. User Stories

## Students

- As a student, I want to view my own academic record, so that I understand my current academic status.
- As a student, I want to ask a question about the official academic bylaws, so that I receive grounded information.
- As a student, I want to see source references and page numbers, so that I can verify an answer.
- As a student, I want to know when evidence is missing or ambiguous, so that I do not rely on an invented answer.
- As a student, I want to check whether a course appears eligible for registration, so that I understand possible requirements.
- As a student, I want to see why a course is eligible or ineligible, so that I understand the result.
- As a student, I want missing or inconsistent data to be flagged, so that I do not receive an assumed decision.
- As a student, I want to understand that eligibility guidance is separate from registration, so that I do not assume the platform registered me.
- As a student, I want to know the applicable program, cohort, and regulation version, so that I can trust the context of a result.
- As a student, I want to use an approved route for record discrepancies, so that my concern can be reviewed.

## Academic Advisors

- As an academic advisor, I want to review only students I am authorized to access, so that student privacy is protected.
- As an academic advisor, I want to review a student’s applicable academic context, so that I can provide relevant guidance.
- As an academic advisor, I want to review a source-grounded answer, so that I can verify the evidence.
- As an academic advisor, I want to review eligibility explanations, so that I can identify missing or conflicting data.
- As an academic advisor, I want to know when a result requires formal authority, so that I do not make an unauthorized decision.
- As an academic advisor, I want to refer record issues to Student Affairs, so that the approved record owner can investigate.

## Student Affairs Staff

- As Student Affairs staff, I want to validate student data, so that eligibility guidance uses reliable inputs.
- As Student Affairs staff, I want to identify missing or conflicting fields, so that they can be reviewed before use.
- As Student Affairs staff, I want to preserve source and change history, so that record corrections remain traceable.
- As Student Affairs staff, I want to verify student identity and record linkage, so that records are not incorrectly matched.
- As Student Affairs staff, I want to confirm when a corrected record can be reused, so that eligibility checks are rerun with approved data.

## Faculty Administrators

- As a faculty administrator, I want to confirm the applicable program and cohort context, so that results use the correct academic configuration.
- As a faculty administrator, I want to verify regulation-document metadata, so that the correct version is applied.
- As a faculty administrator, I want to route source conflicts to an authorized academic owner, so that ambiguity is resolved by the university.
- As a faculty administrator, I want to manage approved access scope, so that users receive only the permissions they require.
- As a faculty administrator, I want to preserve version history, so that historical cohorts continue to use the correct source context.

---

## 11. Important Use Cases

### UC-01 — Ask a regulation question

Actors: Student, optionally Academic Advisor  
Outcome: A source-grounded answer or explicit unsupported/ambiguous status.

### UC-02 — View an own academic record

Actors: Student  
Outcome: An authorized record view with context and data-quality warnings.

### UC-03 — Check course eligibility guidance

Actors: Student  
Outcome: A course-by-course advisory result with explanation and source references.

### UC-04 — Review eligibility guidance

Actors: Academic Advisor, authorized student  
Outcome: Advisor explains or escalates the result without making an unauthorized decision.

### UC-05 — Validate student data

Actors: Student Affairs Staff  
Outcome: Data is accepted, rejected, or held for review before use.

### UC-06 — Resolve a record discrepancy

Actors: Student, Student Affairs Staff, authorized reviewer  
Outcome: A verified correction is approved and traceable, or the issue is escalated.

### UC-07 — Resolve a missing or conflicting regulation source

Actors: Student, Advisor, Faculty Administrator, Academic Authority  
Outcome: A university-authorized resolution is documented.

### UC-08 — Confirm program, cohort, and regulation context

Actors: Faculty Administrator, Academic Authority  
Outcome: The correct applicable source context is published or confirmed.

### UC-09 — Manage approved access scope

Actors: Faculty Administrator, authorized approver  
Outcome: A user receives only the approved role and scope.

---

## 12. Future Scope

The following ideas remain future scope and must not be treated as MVP requirements.

### Advising and case management

- Advising case management
- Student complaints and requests
- Case assignment to advisors or Student Affairs
- Case status tracking and follow-up
- Internal advisor notes related to cases
- Notifications about case updates
- Case reassignment
- Case closure and outcome history
- Escalation queues

### Additional administration

- Full user, role, program, and regulation management
- Faculty-wide administrative dashboards
- Operational and academic reports
- Bulk exports
- Announcement management
- Full audit-reporting interfaces

### Additional record and integration capabilities

- Direct student Excel import as a platform feature
- Automatic record correction
- Automatic record publication
- Integration with an existing student system
- Automated synchronization
- Historical-data migration
- Bulk student data processing

### Additional academic decision capabilities

- Final automated eligibility decisions
- Automated registration eligibility authorization
- Automated exceptions or overrides
- Automated academic interpretation
- Actual course registration
- Automatic course enrollment
- Registration-period or seat-availability handling

### Additional portal capabilities

- Full advisor portal
- Full Student Affairs portal
- Full faculty administrator portal
- Public or applicant-facing access
- Advisor case queues
- Student complaint and request portal

These future ideas remain preserved here but require separate approval and analysis.

---

## 13. Assumptions Requiring Confirmation

- The university will provide approved official academic bylaws.
- The university will identify authoritative sources and document hierarchy.
- The university will define program-, cohort-, and academic-year applicability.
- The university will provide course catalogs and approved study plans.
- The university will provide or authorize access to student records.
- The university will define the minimum required fields for eligibility checks.
- The university will define whether eligibility guidance is advisory only.
- The university will define the human-review and escalation process.
- The university will define which users may view which students.
- The university will define the approved method for providing, importing, validating, and updating student records.
- The university will decide whether a direct platform data-validation interface is required for the MVP.
- The university will define how a student is directed to the approved record-discrepancy process.
- The university will define the expected source citation format.
- The university will define whether page numbers are always available.

These assumptions must not be converted into requirements without university approval.

---

## 14. Remaining Questions for University Stakeholders

### MVP scope

1. Which program is the first pilot, or will all four programs begin together?
2. Which cohort and academic year are included in the pilot?
3. Is the MVP intended for all students in the selected scope?
4. Must the platform show only eligibility guidance, or may it also show course details?

### Academic sources

5. Which documents are the official academic bylaws?
6. Which document is authoritative if documents conflict?
7. How are documents separated by program, cohort, and academic year?
8. Which documents contain course, prerequisite, credit-hour, and GPA rules?
9. Which document versions are active for which cohorts?
10. How are superseded documents retained?
11. Who may publish or withdraw a regulation document?
12. Who may provide an official interpretation?
13. What is the required source citation format?
14. Are page numbers always available?

### Eligibility rules

15. Which requirements determine eligibility for an individual course?
16. How are prerequisites and co-requisites represented?
17. How are previously passed and failed courses handled?
18. How is GPA calculated and which GPA type applies?
19. Which credit-hour limits apply?
20. Are limits based on semester, academic year, student status, or another factor?
21. How are repeated courses handled?
22. How are withdrawals handled?
23. Are special cases or exceptions included in the MVP?
24. What is the exact behavior for missing or inconsistent data?
25. Which rule or data gaps require human review?
26. Who may make a final eligibility decision?

### Student records

27. What is the official source of student academic records?
28. Which fields are required for eligibility guidance?
29. How are student identities linked?
30. What are the official grade and status values?
31. How are course completions and failures represented?
32. How is GPA calculated?
33. What historical data is available?
34. How are record discrepancies corrected?
35. Who approves record corrections?
36. Which student data is sensitive or restricted?

### Roles and access

37. Which students may an advisor access?
38. Is advisor access assigned by program, cohort, student group, or another rule?
39. Can advisors view all records in a program?
40. What is the exact Student Affairs role?
41. What can Student Affairs edit or approve?
42. What can Faculty Administrators publish or configure?
43. Is SSO or institutional identity management available?
44. Are temporary or delegated roles required?
45. What is the approved access-review process?

### Data readiness

46. What is the approved method for providing student academic records to the platform?
47. What Excel or other data formats are currently used, if any?
48. Which fields are mandatory?
49. How are duplicate student records identified?
50. How are partial updates handled?
51. Who approves a record for use?
52. Is any direct platform data-validation interface required for the MVP?
53. How frequently will records change?

### Human review

54. What existing university contact or procedure is used for an unsupported Q&A question?
55. What existing university contact or procedure is used for a record discrepancy?
56. Who reviews an ambiguous regulation?
57. Who reviews an eligibility result with missing data?
58. What is the expected response process outside the platform?
59. What evidence is required for a formal decision?

### Privacy and operations

60. What retention periods apply?
61. What audit logs are required?
62. What is the required availability or support model?
63. Which incidents require escalation?
64. Who owns the platform after launch?

---

## 15. Potential MVP Pilot Boundary

### Recommended pilot approach

The university should select:

- One program or a controlled subset of the four programs
- One cohort
- One academic year or active term
- A limited set of approved bylaws and study plans
- A controlled set of authorized student records
- A controlled group of students and advisors

The university must decide whether all four programs begin together or whether the pilot is staged.

### Candidate MVP pilot capabilities

- Supporting student profile and academic-record view
- Source-grounded Q&A
- Source references and page numbers
- Course eligibility guidance
- Course-by-course explanation
- Insufficient-data and review statuses
- Existing university human-review handoff

### Candidate pilot exclusions

- Actual registration
- Final eligibility authorization
- Exceptions or overrides
- Advising case management
- Complaints and requests
- Notifications
- Full data import interface
- Direct platform user-management interface
- Direct platform regulation-publication interface
- Direct platform data-correction interface
- Full administrative portal
- Faculty-wide dashboards
- Public access
- Automatic record correction
- Automatic regulation interpretation

### Possible success measures

The university must approve actual thresholds. Possible measures include:

- Valid source citation rate
- Percentage of questions answered from approved evidence
- Number of unsupported or conflicting questions
- Expert validation of answers
- Correct eligibility explanation for approved test cases
- Correct handling of missing and inconsistent data
- Advisor and Student Affairs review time
- Student task completion
- Access-control validation
- User satisfaction

---

## 16. Required Decisions Before Implementation

1. Confirm the MVP scope exactly.
2. Select the pilot program or programs.
3. Select the pilot cohort and academic year.
4. Identify authoritative bylaws and supporting documents.
5. Define program-, cohort-, and regulation-version applicability.
6. Define the minimum student-record fields for eligibility guidance.
7. Define the official eligibility rules.
8. Define the insufficient-data and review behavior.
9. Define whether the advisor access scope is assignment-based.
10. Define the Student Affairs and Faculty Administrator responsibilities.
11. Define the approved existing university contact or procedure for human review.
12. Define privacy, access, retention, and audit requirements.
13. Decide whether any direct platform data-validation interface is required in the MVP.
14. Approve the pilot success measures.

No implementation activity should begin until these decisions are made or explicitly delegated.
