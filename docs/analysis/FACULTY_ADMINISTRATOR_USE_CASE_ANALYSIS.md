# Faculty Administrator Use Case Analysis

## 1. Scope and Evidence

This analysis covers the **Faculty Administrator** role only.

Evidence reviewed:

- [PRODUCT_REQUIREMENTS.md](PRODUCT_REQUIREMENTS.md)
- [USER_WORKFLOWS.md](USER_WORKFLOWS.md)
- [STAKEHOLDER_ANALYSIS.md](STAKEHOLDER_ANALYSIS.md)
- [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md)
- [BUSINESS_RULES.md](BUSINESS_RULES.md)
- [STUDENT_USE_CASE_ANALYSIS.md](STUDENT_USE_CASE_ANALYSIS.md)
- [ACADEMIC_ADVISOR_USE_CASE_ANALYSIS.md](ACADEMIC_ADVISOR_USE_CASE_ANALYSIS.md)
- [STUDENT_AFFAIRS_STAFF_USE_CASE_ANALYSIS.md](STUDENT_AFFAIRS_STAFF_USE_CASE_ANALYSIS.md)

FA-FR-01 to FA-FR-07 are identifiers from prior analysis. Their full descriptions are not present as standalone repository files. This report therefore uses them only as prior-analysis identifiers and does not claim that the repository independently verifies their full contents.

### Evidence labels

- **Evidence-supported:** directly established by the inspected repository evidence.
- **Proposed:** candidate responsibility or workflow requiring university approval.
- **Unresolved:** authority, source, permission, data ownership, or workflow is unknown.
- **Deferred:** outside the confirmed MVP or not assigned to the Faculty Administrator.

### Accepted scope

- Faculty Administrator responsibilities are proposed, not confirmed university policies.
- Administrative authority is separate from academic approval authority.
- Direct platform administration is not automatically included in the MVP.
- Faculty Administrators may not edit student records unless separately authorized.
- Faculty Administrators may not make final academic decisions unless separately authorized.
- Actual course registration is outside MVP.
- Advising Case Management is outside MVP.
- Automatic academic exception approval is outside MVP.
- Unapproved academic reference data must not become authoritative eligibility input.

---

## 2. Faculty Administrator Actor Description

### Primary actor

**Faculty Administrator**

A Faculty Administrator is a proposed administrative role that may:

- Establish an authorized administrative context.
- Manage approved users and role assignments.
- Maintain program/cohort context.
- Route or manage academic reference-data updates.
- Review source, version, applicability, and publication status.
- Access approved faculty-level operational reports.

### Actor boundaries

- Administrative authority does not automatically grant academic authority.
- A Faculty Administrator may not edit official student records unless separately authorized.
- A Faculty Administrator may not approve academic exceptions or final academic decisions unless separately authorized.
- A Faculty Administrator may not interpret ambiguous regulations unless separately authorized.
- A Faculty Administrator may not publish unapproved academic references.
- A Faculty Administrator may not access unrestricted student records or reports.
- A Faculty Administrator may not perform Student Affairs record-maintenance duties by default.
- A Faculty Administrator may not perform course eligibility evaluation.

---

## 3. Faculty Administrator Use Case Inventory

| Use Case ID | Use Case Name | Classification |
|---|---|---|
| FA-UC-01 | Establish Authorized Faculty Administrator Context | Essential MVP supporting capability |
| FA-UC-02 | Manage Authorized User Accounts and Role Assignments | Conditional MVP |
| FA-UC-03 | Maintain Program and Cohort Context | Essential MVP supporting capability |
| FA-UC-04 | Manage Academic Regulation and Bylaw Versions | Conditional MVP |
| FA-UC-05 | Manage Academic Reference Data | Conditional MVP |
| FA-UC-06 | Coordinate Approval and Publication of Academic Reference Updates | Conditional MVP |
| FA-UC-07 | Access Faculty-Level Administrative Oversight | Deferred |

---

# 4. Detailed Use Case Specifications

## FA-UC-01 — Establish Authorized Faculty Administrator Context

### Primary actor

Faculty Administrator

### Supporting actors

- Identity/access authority
- University role-management process
- Faculty or department authority

### Goal / brief description

Authenticate a Faculty Administrator and establish the exact administrative scope, permissions, and responsibility assigned to that administrator.

### Related functional requirements

- FA-FR-01
- FR-07
- SR-02
- SR-03
- `STAKEHOLDER_ANALYSIS.md`: Faculty Administrator proposed access
- `OPEN_QUESTIONS.md`: Faculty Administrator authority questions

### Preconditions

- Administrator account exists.
- Administrator role is assigned.

Approved scope and effective authorization are validated during execution.

### Trigger

- Administrator signs in.
- Administrator opens an administrative function.
- Administrator attempts to view or change a program, user, reference, or report.

### Main success flow

1. Authenticate the administrator.
2. Verify the assigned Faculty Administrator role.
3. Retrieve the approved administrative scope.
4. Validate scope availability and validity.
5. Validate effective dates when used by the approved authorization mechanism.
6. Determine separately:
   - View permission
   - Create permission
   - Edit permission
   - Approve permission
   - Publish permission
   - Role-assignment permission
7. Return the authorized context.
8. Deny operations outside scope.

### Alternative flows

- **Faculty-wide scope:** Apply only if formally approved.
- **Program-based scope:** Restrict operations to approved programs.
- **Department-based scope:** Restrict operations to approved departments.
- **Responsibility-based scope:** Restrict operations to approved functions.
- **Temporary scope:** Apply only if formally approved.

### Exception flows

- **Role missing:** Deny access.
- **Scope missing:** Do not grant broad access.
- **Scope unverifiable:** Deny the operation.
- **Scope conflicting:** Require human review.
- **Administrator attempts to approve own access:** Deny.
- **Administrator attempts an academic decision:** Refer to the designated authority.

### Postconditions

- Administrator receives an authorized or denied context.
- No broad or inferred access is granted.

### Required data

- Administrator identity
- Administrative role
- Faculty/program/department scope
- Responsibility scope
- Permitted operations
- Effective dates, when used
- Approval authority, if separately assigned

### Business rules and constraints

- Administrative authority is separate from academic authority.
- Viewing, creating, editing, approving, publishing, and assigning permissions are separate permissions.
- Administrator may not approve own access.
- Administrator may not make academic decisions unless separately authorized.

### Open questions

- Is authority faculty-wide, program-based, department-based, or responsibility-based?
- Who assigns and approves administrator roles?
- Can one administrator have multiple scopes?
- Are temporary or delegated permissions allowed?
- Which permissions are independently assigned?

### MVP classification

**Essential MVP supporting capability**

### Status

**Proposed**

---

## FA-UC-02 — Manage User Accounts and Role Assignments

### Primary actor

Faculty Administrator

### Supporting actors

- Identity/access authority
- University role-management process
- Authorized approver

### Goal / brief description

Manage approved user accounts and role assignments within the Faculty Administrator's authorized scope.

### Related functional requirements

- FA-FR-02
- FA-FR-01
- FR-07
- SR-03
- `USER_WORKFLOWS.md`, Faculty Administrator workflow
- `OPEN_QUESTIONS.md`, Role and Access Questions

### Preconditions

- FA-UC-01 establishes the administrator's authorized context.
- The requested role and scope are available for validation.

### Trigger

- Approved access request received.
- Role or responsibility changes.
- Account activation/deactivation required.
- Access review initiated.

### Main success flow

1. Receive or open an approved access request.
2. Verify the user identity.
3. Verify the requested role and scope.
4. Validate that the request is within the administrator's authority.
5. Route to the required approver.
6. Apply only an approved role assignment.
7. Record:
   - Requester
   - Approver
   - Role
   - Scope
   - Effective date
   - Change reason
8. Activate or deactivate access according to the approved request.

### Alternative flows

- **Existing role update:** Apply only approved changes.
- **Temporary access:** Apply only if approved.
- **Delegated scope:** Apply only if approved.
- **Access review:** Record review outcome.

### Exception flows

- **Identity not verified:** Hold request.
- **Role/scope conflict:** Require review.
- **Requested scope too broad:** Reduce or refer.
- **Approver unavailable:** Hold.
- **Administrator approves own request:** Deny.
- **Temporary access expires:** Revoke according to approved policy.

### Postconditions

- Approved role assignment is applied or held.
- Approval trace is preserved.
- Access is activated, changed, or deactivated according to authorization.

### Required data

- User identity
- Requested role
- Program/department/student scope
- Effective date
- Expiration date
- Requester
- Approver
- Change reason
- Existing role assignments

### Business rules and constraints

- Role assignment is separate from field-level data access and academic approval authority.
- Administrator may not grant own access.
- Administrator may not grant permissions outside approved scope.

### Open questions

- Is user and role management included in the MVP?
- Who creates accounts?
- Who approves role assignments?
- Who manages temporary or delegated access?
- Are roles assigned by program, department, responsibility, or another model?
- Is SSO or institutional identity management available?

### MVP classification

**Conditional MVP**

### Status

**Proposed**

---

## FA-UC-03 — Maintain Program and Cohort Context

### Primary actor

Faculty Administrator

### Supporting actors

- Program coordinator
- Department head
- Academic authority
- Study-plan owner
- Regulation/bylaw owner

### Goal / brief description

Maintain administrative program, cohort, academic-year, study-plan, and bylaw context used to associate students with the correct academic references.

This use case does not authorize the Faculty Administrator to approve academic study plans or regulations, determine academic applicability independently, or publish academic reference updates.

### Related functional requirements

- FA-FR-03
- FR-05
- SR-01
- FA-FR-01
- `USER_WORKFLOWS.md`, Faculty Administrator workflows
- `OPEN_QUESTIONS.md`, program/cohort/bylaw applicability

### Preconditions

- Administrative context is authorized.
- Official program/cohort source is available or can be validated during execution.

### Trigger

- Program or cohort is created or changed.
- Academic year or applicable reference version changes.
- Student or program context requires correction.

### Main success flow

1. Receive a proposed program/cohort change.
2. Verify source and authority.
3. Validate:
   - Program name/code
   - Department/faculty ownership
   - Cohort/admission year
   - Academic year structure
   - Applicable study-plan version
   - Applicable bylaw/regulation version
   - Effective date
4. Route for academic-owner approval.
5. Record the academic approval status.
6. Route the approved update to the designated publication authority.
7. Record publication status only after the approved version is published.
8. Preserve prior version and change history.
9. Associate the approved version with the program/cohort only through an authorized process.

### Alternative flows

- **Historical cohort:** Preserve prior plan/bylaw versions.
- **Program context only:** Update program metadata.
- **Cohort context only:** Update cohort/admission-year mapping.

### Exception flows

- **Program code conflict:** Hold.
- **Cohort already exists:** Require controlled update.
- **No approved study plan:** Mark context incomplete.
- **Bylaw applicability unclear:** Hold.
- **Source not authoritative:** Do not publish.

### Postconditions

- Program/cohort context is validated and approved or held.
- Applicable references are versioned and mapped.
- Previous versions remain traceable.

### Required data

- Program name/code
- Department/faculty ownership
- Cohort/admission year
- Academic year structure
- Study-plan version
- Bylaw/regulation version
- Effective date
- Superseded version
- Approval authority

### Business rules and constraints

- One bylaw or plan must not be assumed for every student.
- Program/cohort context must preserve historical applicability.
- Administrative configuration does not constitute academic approval.
- Academic study-plan and regulation approval remains with formally designated academic authorities.
- Publication of academic reference updates remains with formally designated publishers.

### Open questions

- Who owns program/cohort definitions?
- Who approves program/cohort context?
- How are historical cohorts mapped?
- Can one program have multiple plan/bylaw versions?

### MVP classification

**Essential MVP supporting capability**

### Status

**Proposed**

---

## FA-UC-04 — Manage Academic Regulations and Their Versions

### Primary actor

Faculty Administrator

### Supporting actors

- Regulation owner
- Academic authority
- External university approver
- Publication authority

### Goal / brief description

Manage the lifecycle of approved academic regulations and bylaw documents.

### Related functional requirements

- FA-FR-04
- SR-01
- FA-FR-01
- `USER_WORKFLOWS.md`, Faculty Administrator workflows
- `OPEN_QUESTIONS.md`, Academic Source Questions

### Preconditions

- Administrative context is authorized.
- Official source and issuing authority can be validated during execution.

### Trigger

- An authoritative regulation document is received.
- A regulation version becomes effective or is superseded.
- A source conflict is identified.

### Main success flow

1. Receive or identify an authoritative source.
2. Record source and metadata.
3. Validate format and required metadata.
4. Create a staged/draft version.
5. Route to designated academic authority.
6. Record approval or rejection.
7. Route the approved version to the designated publication authority.
8. Record publication status only after the approved version is published.
9. Preserve prior versions.
10. Associate the approved version with programs/cohorts only through an authorized process.

### Alternative flows

- **Historical version required:** Preserve prior version.
- **Source conflict:** Preserve both and escalate.
- **Withdrawal:** Apply approved withdrawal/rollback process.

### Exception flows

- **Source lacks authority:** Do not publish.
- **Applicability unclear:** Hold.
- **Required metadata missing:** Block publication.
- **Academic interpretation required:** Refer.
- **Conflicting sources:** Do not select one by assumption.

### Postconditions

- Regulation version is staged, rejected, approved, or withdrawn according to authority.
- The designated publication authority records publication status after publication.
- Version/effective-date history is preserved.

### Required data

- Official document
- Issuing authority
- Document version
- Effective date
- Superseded document
- Applicable program/cohort/year
- Source/page metadata
- Approval authority
- Publication status

### Business rules and constraints

- Receiving or uploading is not approval.
- Extracting content is not academic validation.
- Validating structure is not academic approval.
- Faculty Administrator may not independently interpret ambiguous regulations.

### Open questions

- Who owns the official bylaw?
- Who approves publication or withdrawal?
- Who may interpret conflicts?
- What source-citation format is required?
- How are prior versions retained?

### MVP classification

**Conditional MVP**

### Status

**Proposed**

---

## FA-UC-05 — Manage Academic Reference Data

### Primary actor

Faculty Administrator

### Supporting actors

- Academic department
- Course-catalog owner
- Study-plan owner
- Academic calendar owner
- External academic authority

### Goal / brief description

Maintain or route approved academic reference data used by Q&A and eligibility evaluation.

### Related functional requirements

- FA-FR-05
- SR-01
- SR-02
- FR-05
- FA-FR-01
- `USER_WORKFLOWS.md`, Faculty Administrator workflows

### Preconditions

- Administrative context is authorized.
- Responsibility for the requested reference data is assigned or can be validated.

### Trigger

- Course catalog or study-plan update is supplied.
- Reference data is missing or outdated.
- Validation requires reference verification.

### Main success flow

1. Verify responsible owner.
2. Receive or identify an approved source.
3. Validate required metadata.
4. Prepare proposed update.
5. Route to designated academic owner.
6. Record required academic approval.
7. Route the approved update to the designated publication authority.
8. Record publication status only after the approved version is published.
9. Preserve prior and new versions.
10. Associate approved versions with programs/cohorts only through an authorized process.

### Alternative flows

- **Student Affairs is source provider:** Accept source for validation only.
- **Academic department owns data:** Route to department.
- **Reference is read-only:** Display approved reference without modification.

### Exception flows

- **Source not authoritative:** Do not publish.
- **Applicability unclear:** Hold.
- **Reference conflict:** Escalate.
- **Prerequisite source unvalidated:** Do not use for eligibility evaluation.
- **Course/credit conflict:** Hold.

### Postconditions

- Reference data is validated, held, referred, approved, or published according to authority.
- The Faculty Administrator records coordination status but does not assume approval or publication authority.

### Required data

- Course catalog
- Course codes/names
- Course credit hours
- Mandatory/elective classification
- Study plans
- Semester plans
- Course prerequisites
- Academic calendar
- Semester definitions
- Program/cohort applicability
- Effective dates
- Source/approval metadata

### Business rules and constraints

- Faculty Administrator may manage reference data only if assigned.
- Receiving, extracting, validating, approving, and publishing are separate activities.
- Administrator may not infer prerequisites.
- Unapproved reference data may not become authoritative eligibility input.

### Open questions

- Which reference data belongs to Faculty Administrators?
- Which belongs to academic departments or councils?
- Who approves prerequisites, credits, study plans, and academic calendars?

### MVP classification

**Conditional MVP**

### Status

**Proposed**

---

## FA-UC-06 — Coordinate Approval and Publication of Academic Reference Updates

### Primary actor

Faculty Administrator

### Supporting actors

- Academic owner
- External academic approver
- Publication authority
- Program/cohort owner

### Goal / brief description

Coordinate the approved review, approval, and publication process for academic reference updates.

The Faculty Administrator coordinates the process but is not automatically the academic reviewer, approver, or publisher.

### Related functional requirements

- FA-FR-06
- FA-FR-04
- FA-FR-05
- SR-01
- SR-02
- FA-FR-01

### Preconditions

- A proposed update exists.

The use case does not assume the Faculty Administrator is the academic reviewer, approver, or publisher.

### Trigger

- Proposed reference update is ready.
- Regulation or course-plan version requires review.
- Source conflict is identified.

### Main success flow

1. Receive or identify a proposed update.
2. Validate source evidence and applicable program/cohort context during execution.
3. If evidence or applicability is missing, conflicting, or unverifiable, hold the update or refer it to the appropriate authority.
4. Route the update to the designated academic reviewer.
5. Record the academic approval status.
6. Route the approved update to the designated publication authority.
7. Record publication status only after the approved version is published.
8. Preserve version/effective-date history.
9. Coordinate or record the association of the approved version with the correct programs/cohorts, while the actual association is performed only through the formally authorized process by the designated responsible authority.
10. Mark affected records/evaluations for review if required.

### Alternative flows

- **Administrator reviews only:** Route academic approval externally.
- **Administrator receives source only:** Do not approve or publish.
- **Evidence or applicability missing:** Hold or refer.
- **Historical version required:** Preserve prior version.

### Exception flows

- **Source not authoritative:** Reject.
- **Evidence or applicability missing:** Hold or refer.
- **Extracted content differs from source:** Hold.
- **Academic validation incomplete:** Hold.
- **Approver missing:** Hold.
- **Publication authority separate:** Do not publish.
- **Conflict exists:** Preserve both and escalate.

### Postconditions

- Update is rejected, held, approved, or published according to authority.
- Version/effective-date history is preserved.

### Required data

- Proposed update
- Original source
- Extracted/validated content
- Program/cohort applicability
- Effective date
- Superseded version
- Reviewer
- Approver
- Publication authority
- Approval/publication status

### Business rules and constraints

- Receiving, extracting, validating, approving, and publishing are separate activities.
- Faculty Administrator may not independently approve ambiguous academic rules.
- Unapproved reference data may not become authoritative.
- FA-UC-06 coordinates the applicable stages but does not duplicate or replace FA-UC-04 or FA-UC-05.

### Open questions

- Are review, approval, and publication separate roles?
- Who is the academic approver?
- Who is the publisher?
- Can the Faculty Administrator approve and publish?
- How are conflicts resolved?

### MVP classification

**Conditional MVP**

### Status

**Proposed**

---

## FA-UC-07 — Access Faculty-Level Administrative Oversight

### Primary actor

Faculty Administrator

### Supporting actors

- Data owner
- Academic authority
- Reporting or operational data source

### Goal / brief description

Access authorized aggregate operational information for faculty-level oversight.

### Related functional requirements

- SR-03
- `USER_WORKFLOWS.md`, future administrative reporting
- `PRODUCT_REQUIREMENTS.md`, deferred dashboards/reporting

### Preconditions

- Administrator scope is authorized.

### Trigger

- Administrator requests an approved operational summary.
- Administrative oversight is required.
- Data-quality or reference-version status requires review.

### Main success flow

1. Validate administrator scope.
2. Validate report-definition approval.
3. Validate report data-source reliability.
4. Validate authorization for any identifiable-student reporting.
5. Select an approved report.
6. Apply authorized program/cohort filters.
7. Retrieve approved aggregate data.
8. Display:
   - Platform usage
   - Q&A activity
   - Eligibility evaluation activity
   - Data-quality issues
   - Reference-data version status
   - Operational summaries
9. Restrict identifiable student details.
10. Record report access.
11. Do not make academic decisions.

### Alternative flows

- **Aggregate report only:** Display aggregate results.
- **Data quality report:** Display unresolved issue counts.
- **Reference status report:** Display version/coverage status.

### Exception flows

- **Scope exceeds permission:** Deny.
- **Report definition not approved:** Do not display the report.
- **Data source unreliable:** Do not display affected report data.
- **Identifiable-student reporting not authorized:** Do not display identifiable student data.
- **Data stale:** Display warning.
- **Metric unapproved:** Do not publish.
- **Identifiable student data requested:** Require separate authorization.
- **Sensitive data exposed:** Deny or aggregate.

### Postconditions

- Authorized report is displayed or denied.
- Access is auditable.
- No academic decision is made.

### Required data

- Approved report definition
- Report period
- Program/cohort scope
- Platform usage metrics
- Q&A activity
- Eligibility evaluation activity
- Data-quality issue counts
- Reference-data version status
- Data-source date
- Privacy classification

### Business rules and constraints

- Reports are operational, not academic decisions.
- Identifiable student data requires separate authorization.
- Financial, HR, and unrelated dashboards are out of scope.

### Open questions

- Are reports required in MVP?
- Which metrics are approved?
- Can administrators view identifiable student data?
- What exports are permitted?
- What privacy, audit, and retention rules apply?

### MVP classification

**Deferred**

### Status

**Proposed**

---

# 5. Use Case Relationships and Dependencies

| Use case | Dependencies | Produces input for |
|---|---|---|
| FA-UC-01 | Identity/role scope | FA-UC-02 to FA-UC-07 |
| FA-UC-02 | FA-UC-01 | Role/access authorization |
| FA-UC-03 | FA-UC-01; academic owner | Program/cohort context for students and staff |
| FA-UC-04 | FA-UC-01; regulation owner | Approved bylaw versions |
| FA-UC-05 | FA-UC-01; academic reference owners | Reference data for Q&A and eligibility |
| FA-UC-06 | FA-UC-04/FA-UC-05; academic approver/publisher | Approved published versions |
| FA-UC-07 | FA-UC-01; approved reports | Operational oversight |

### Cross-role dependencies

- Student uses program/cohort and bylaw context established by approved configuration.
- Academic Advisor uses approved study-plan/reference and bylaw versions.
- Student Affairs validates records against approved reference data.
- Eligibility Engine uses only approved, published reference data and rules.
- External academic owners approve academic content.
- External approvers/publishers may be separate from Faculty Administrators.

---

# 6. Functional Requirement Traceability Matrix

| Use case | Related requirements |
|---|---|
| FA-UC-01 | FA-FR-01; FR-07; SR-02; SR-03 |
| FA-UC-02 | FA-FR-02; FA-FR-01; FR-07 |
| FA-UC-03 | FA-FR-03; FA-FR-01; FR-05; SR-01 |
| FA-UC-04 | FA-FR-04; FA-FR-01; SR-01 |
| FA-UC-05 | FA-FR-05; FA-FR-01; FR-05; SR-01; SR-02 |
| FA-UC-06 | FA-FR-06; FA-FR-01; FA-FR-04; FA-FR-05; SR-01; SR-02 |
| FA-UC-07 | SR-01; SR-02 |

FA-FR-01 to FA-FR-06 are documented in the standalone proposed Faculty Administrator Functional Requirements report. They remain pending review and university validation.

FA-UC-07 is deferred and has no corresponding standalone FA-FR-07 definition in the current Functional Requirements report.

---

# 7. MVP Classification

| Classification | Use cases |
|---|---|
| Essential MVP supporting capability | FA-UC-01, FA-UC-03 |
| Conditional MVP | FA-UC-02, FA-UC-04, FA-UC-05, FA-UC-06 |
| Deferred | FA-UC-07 |
| Out of Scope | Final academic decisions, academic exception approval, direct student-record correction, actual course registration, Advising Case Management, financial/HR dashboards |

A capability may be essential to system operation while the Faculty Administrator's responsibility for performing it remains unconfirmed.

---

# 8. Out-of-Scope Use Cases

## FA-UC-EX-01 — Make a Final Academic Decision

**Status:** Out of Scope unless separately authorized.

## FA-UC-EX-02 — Approve an Academic Exception

**Status:** Out of Scope unless separately authorized.

## FA-UC-EX-03 — Directly Modify Student Academic Records

**Status:** Out of Scope unless field-level authority is separately confirmed.

## FA-UC-EX-04 — Perform Course-Eligibility Evaluation

**Status:** Out of Scope.

The deterministic eligibility engine performs evaluation.

## FA-UC-EX-05 — Automatically Publish Unapproved Academic References

**Status:** Out of Scope.

## FA-UC-EX-06 — Actual Course Registration

**Status:** Out of Scope.

## FA-UC-EX-07 — Advising Case Management

**Status:** Out of Scope.

## FA-UC-EX-08 — Treat Administrative Access as Unrestricted Faculty Access

**Status:** Out of Scope.

---

# 9. Unresolved Questions and Dependencies

1. What is the exact Faculty Administrator role definition?
2. Is authority faculty-wide, program-based, department-based, or responsibility-based?
3. Who assigns and approves administrator roles?
4. Can an administrator approve their own access?
5. Who manages user accounts and role assignments?
6. Who owns program/cohort definitions?
7. Who owns academic regulations/bylaws?
8. Who approves and publishes regulations?
9. Who may interpret ambiguous regulations?
10. Who owns course catalogs and study plans?
11. Who approves prerequisites and course credit values?
12. Who owns academic calendars and semester definitions?
13. Are review, approval, and publication separate roles?
14. Who owns student academic records?
15. Which records or fields may administrators access?
16. Which reports are required?
17. Can reports include identifiable student data?
18. What audit, privacy, and retention rules apply?
19. What external processes govern academic approval and publication?
20. Who owns the platform after launch?

---

# 10. Analysis Findings

1. Faculty Administrator is a proposed administrative role, not a confirmed academic authority.
2. Administrative authority is separate from academic approval authority.
3. Program/cohort context is potentially essential for the MVP.
4. Direct platform user management, regulation publication, and reference-data publication are not automatically included.
5. Academic reference updates require separate source, review, approval, publication, and applicability steps.
6. Faculty Administrators may not edit student records or approve academic exceptions unless separately authorized.
7. Faculty-level reporting is deferred.
8. Course eligibility remains the responsibility of the deterministic engine.
9. Actual course registration and Advising Case Management remain excluded.
10. The exact owner, approver, publisher, and authority for academic references remain unresolved.

