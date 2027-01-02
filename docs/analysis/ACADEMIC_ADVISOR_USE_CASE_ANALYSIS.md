# Academic Advisor Use Case Analysis

## 1. Scope and Evidence

This analysis covers the **Academic Advisor** role only.

Evidence reviewed:

- [PRODUCT_REQUIREMENTS.md](PRODUCT_REQUIREMENTS.md)
- [USER_WORKFLOWS.md](USER_WORKFLOWS.md)
- [STAKEHOLDER_ANALYSIS.md](STAKEHOLDER_ANALYSIS.md)
- [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md)
- [BUSINESS_RULES.md](BUSINESS_RULES.md)
- Previously analyzed Student requirements: STU-FR-01 to STU-FR-07
- Previously analyzed Academic Advisor requirements: ADV-FR-01 to ADV-FR-07
- Accepted Cross-Role Requirements Review findings

### Evidence labels

- **Evidence-supported:** directly established by project evidence.
- **Proposed:** appears in prior role analysis but requires university approval.
- **Unresolved:** source, authority, permission, or workflow is not established.

### Accepted project scope

- Advisors may access only assigned or explicitly authorized students.
- Advisors may review authorized academic records.
- Advisors may review existing deterministic eligibility results.
- Advisors may access approved academic evidence.
- Advisors may provide evidence-based academic guidance.
- Advisors may not edit official records unless separately authorized.
- Advisors may not approve exceptions or make final academic decisions unless separately authorized.
- Advisors may not initiate or rerun eligibility evaluation unless separately authorized.
- Actual course registration is outside MVP.
- Advising Case Management is outside MVP.

### Source limitation

ADV-FR-01 to ADV-FR-07 are identifiers from prior analysis. They are not independently stored in the inspected repository Markdown files.

---

## 2. Academic Advisor Actor Description

### Primary actor

**Academic Advisor**

An Academic Advisor is an authorized university user who may:

- Establish an authorized advisory context.
- View assigned or otherwise authorized students.
- Review authorized student academic records.
- Review existing course eligibility and semester-load results.
- Access approved academic rules and supporting evidence.
- Provide evidence-based academic guidance.
- Refer issues requiring human judgment through an approved university procedure.

### Actor boundaries

- Advisors do not have all-student access by default.
- Advisors do not edit official records unless separately authorized.
- Advisors do not approve exceptions or final academic decisions unless separately authorized.
- Advisors do not initiate or rerun eligibility evaluation unless separately authorized.
- Advisors may explain an existing result but may not independently calculate eligibility.
- Advisors do not create, assign, track, close, or receive notifications for Advising Cases.

---

## 3. Academic Advisor Use Case Inventory

| Use Case ID | Use Case Name | Classification |
|---|---|---|
| ADV-UC-01 | Establish Authorized Advisor Context | Essential MVP |
| ADV-UC-02 | View Assigned or Authorized Students | Essential MVP |
| ADV-UC-03 | Review an Authorized Student Academic Record | Essential MVP |
| ADV-UC-04 | Review an Existing Eligibility and Proposed-Load Result | Essential MVP |
| ADV-UC-05 | Access Academic Rules and Supporting Evidence | Essential MVP |
| ADV-UC-06 | Provide Evidence-Based Academic Guidance | Essential MVP, subject to authority |
| ADV-UC-07 | Review an Issue Requiring Human Judgment | Conditional MVP |

---

# 4. Detailed Use Case Specifications

## ADV-UC-01 — Establish Authorized Advisor Context

### Primary actor

Academic Advisor

### Supporting actors

- Identity/access authority
- Faculty Administrator or designated access owner
- University role-management process

### Goal / brief description

Authenticate the Advisor and establish the scope of students, programs, cohorts, and academic functions available to the Advisor.

### Related functional requirements

- ADV-FR-01
- FR-07
- SR-02
- SR-03
- `STAKEHOLDER_ANALYSIS.md`: Academic Advisor access boundary
- `OPEN_QUESTIONS.md`: Advisor access scope

### Preconditions

- Advisor account exists.
- Advisor role is assigned.

Approved authorization scope is not assumed to exist before the use case starts.

### Trigger

- Advisor signs in.
- Advisor opens a student, record, evidence, or eligibility function.
- Advisor searches for a student.

### Main success flow

1. Authenticate the Advisor.
2. Verify the assigned Advisor role.
3. Retrieve the approved authorization scope.
4. Validate scope availability and validity.
5. If applicable, validate effective dates.
6. Establish:
   - Authorized program/cohort scope
   - Authorized assigned-student scope
   - Authorized read functions
   - Authorized evidence access
7. Return the authorized context.
8. Deny operations outside scope.

### Alternative flows

- **Program-based scope:** Apply program restrictions.
- **Department-based scope:** Apply department restrictions.
- **Assigned-student scope:** Restrict access to explicitly assigned students.
- **Combined scope:** Apply all approved restrictions.
- **Temporary scope:** Validate effective dates if the approved mechanism uses them.

### Exception flows

- **Role missing:** Deny access.
- **Scope unavailable:** Do not grant broad access; return authorization-unavailable status.
- **Scope unverifiable:** Do not grant broad access.
- **Scope conflicting:** Require human review.
- **Authorization expired:** Deny access when effective dates indicate expiration.
- **Student outside scope:** Deny access.

### Postconditions

- Authorized Advisor scope is established or access is denied.
- No broad or inferred access is granted.

### Required data and evidence

- Advisor identity
- Advisor role
- Approved program/department/cohort scope
- Assigned-student scope
- Authorization effective dates, if used
- Authorization status

### Business rules and constraints

- Advisors may access only assigned or explicitly authorized students.
- Role assignment is separate from field-level access and academic approval authority.
- Advisors may not approve their own access.

### Open questions and dependencies

- Is scope program-, department-, assigned-student-, cohort-, or responsibility-based?
- Who assigns and approves Advisor scope?
- Can one Advisor have multiple scopes?
- Are temporary or delegated scopes allowed?
- Does the approved authorization mechanism use effective dates?

### MVP classification

**Essential MVP**

### Status

**Proposed**

---

## ADV-UC-02 — View Assigned or Authorized Students

### Primary actor

Academic Advisor

### Supporting actors

- Student record owner
- Authorized student-assignment or scope process
- Identity/record-linkage service

### Goal / brief description

Allow an Advisor to initiate a permitted search or lookup and view only students within the approved scope.

### Related functional requirements

- ADV-FR-02
- ADV-FR-01
- FR-07
- SR-02
- SR-03
- `USER_WORKFLOWS.md`: Academic Advisor workflows
- `OPEN_QUESTIONS.md`: Advisor access scope

### Preconditions

- ADV-UC-01 establishes an authorized Advisor context.
- Student search or lookup is permitted within that context.

The target student does not have to already be known to be within scope before the use case starts.

### Trigger

- Advisor searches for a student.
- Advisor opens an assigned-student list.
- Advisor receives a student identifier.

### Main success flow

1. Validate the Advisor authorization context.
2. Accept the permitted search or identifier.
3. Locate matching student records.
4. Validate whether the target student is within the Advisor's approved scope.
5. If authorized:
   - Display the authorized student context.
   - Display:
     - Student identifier
     - Program and cohort
     - Academic year
     - Applicable study plan
     - Applicable bylaw version
     - Record source and date
6. If outside scope:
   - Deny access without exposing protected student information.

### Alternative flows

- **Assigned-student scope:** Apply assignment scope.
- **Explicit authorization:** Apply explicit authorization.
- **Program scope:** Apply only if this scope model is approved.
- **Search without a result:** Return not-found status.
- **Incomplete context:** Display an appropriate context warning.

### Exception flows

- **Student not found:** Return not-found status.
- **Multiple matching records:** Do not expose or select a record; require review.
- **Student outside scope:** Return unauthorized-access status without protected details.
- **Scope undefined:** Do not grant broad access.
- **Record unavailable:** Return unavailable status.
- **Record stale/conflicting:** Display warning.

### Postconditions

- Advisor accesses only an authorized student context.
- Unauthorized access is denied without protected details.
- No record is modified.

### Required data and evidence

- Advisor scope
- Student search value or identifier
- Student program/cohort
- Academic year
- Applicable study plan/bylaw
- Record source and date

### Business rules and constraints

- Advisor access must be assigned or explicitly authorized.
- Advisors may not view all students by default.
- Not-found and unauthorized-access outcomes must remain distinct.
- Missing or conflicting context must not be inferred.

### Open questions and dependencies

- What defines an assigned student?
- Is scope program-, department-, cohort-, or student-based?
- Can Advisors search by identifier?
- How is scope revoked or updated?

### MVP classification

**Essential MVP**

### Status

**Proposed**

---

## ADV-UC-03 — Review an Authorized Student Academic Record

### Primary actor

Academic Advisor

### Supporting actors

- Student record owner
- Student Affairs Staff, for record discrepancies
- Existing university record-correction procedure

### Goal / brief description

Allow an authorized Advisor to review an authorized student's academic record for advising purposes.

### Related functional requirements

- ADV-FR-03
- ADV-FR-01
- ADV-FR-02
- FR-01
- FR-05
- FR-07
- SR-02
- SR-03
- STU-FR-03

### Preconditions

- ADV-UC-01 establishes Advisor authorization.
- ADV-UC-02 confirms that the target student is authorized.

The relevant record source and complete academic context do not need to be available before the use case starts.

### Trigger

- Advisor opens an authorized student.
- Advisor reviews academic status or course history.
- Advisor investigates missing or conflicting record data.

### Main success flow

1. Retrieve the authorized student context.
2. Validate availability and consistency of the relevant record path.
3. Identify the applicable:
   - Program
   - Cohort
   - Academic year
   - Study plan
   - Bylaw/regulation version
4. Display available:
   - Academic profile
   - Course history
   - Official course codes/names
   - Course credits
   - Official grades/statuses
   - Earned credits
   - Official cumulative GPA
   - Beginning-of-semester GPA, when relevant
   - Semester GPA, when relevant
   - Applicable study plan
   - Record source and update date
5. Flag missing, stale, conflicting, or incomplete data.
6. Preserve official course codes and names.
7. Do not edit the record.

### Alternative flows

- **Specific field unavailable:** Display missing-data status for that field only.
- **Historical cohort:** Use the applicable historical plan/bylaw.
- **Record discrepancy identified:** Refer to the approved Student Affairs or university procedure.
- **Official GPA unavailable:** Do not calculate or infer GPA.
- **Target semester not required:** Review the record without a target-semester filter.

### Exception flows

- **Advisor lacks authorization:** Deny access.
- **Record source unavailable:** Return unavailable status for the affected record path.
- **Multiple records:** Do not select one; require review.
- **Conflicting values:** Preserve conflict and require review.
- **Record correction required:** Do not edit in-platform.
- **Missing course record:** Do not interpret it as failure.
- **Missing GPA:** Do not block unrelated academic-record information.

### Postconditions

- Advisor reviews the authorized record information available.
- Record remains unchanged.
- Missing/conflicting data is identified.
- A discrepancy may be referred through an existing procedure.

### Required data and evidence

- Authorized student context
- Program/cohort
- Academic year
- Course history
- Course codes/names
- Credits
- Grades/statuses
- Earned credits
- Official GPA values, where relevant
- Applicable study plan/bylaw
- Record source and update date

### Business rules and constraints

- Advisors may view only authorized students.
- Advisors may not edit official records.
- Advisors may not correct grades, statuses, GPA, or credits unless separately authorized.
- GPA values must not be inferred from one another.
- Missing course records must not be interpreted as failures.

### Open questions and dependencies

- Which fields may Advisors view?
- Can Advisors view internal notes or correction history?
- Who approves record corrections?
- What is the official record source?
- What are the official GPA definitions?

### MVP classification

**Essential MVP**

### Status

**Proposed**

---

## ADV-UC-04 — Review an Existing Eligibility and Proposed-Load Result

### Primary actor

Academic Advisor

### Supporting actors

- Deterministic eligibility engine
- Student record owner
- Academic reference owner
- External academic authority, if an exception or formal decision is required

### Goal / brief description

Allow an authorized Advisor to review an existing deterministic course eligibility and proposed semester-load result.

The Advisor retrieves and reviews the result. The use case does not generate or rerun a new evaluation.

### Related functional requirements

- ADV-FR-04
- ADV-FR-01
- ADV-FR-02
- ADV-FR-03
- ADV-FR-05
- FR-03
- FR-04
- FR-05
- FR-06
- SR-02
- SR-03
- STU-FR-05
- STU-FR-06

### Preconditions

- Advisor is authorized for the student.

The use case may start before the Advisor knows whether an existing result is available.

Complete traceability metadata is not required before starting.

### Trigger

- Advisor initiates a request to retrieve an existing eligibility result.
- Student requests Advisor review of an existing result.
- An existing result is referenced in an academic guidance interaction.

### Main success flow

1. Validate Advisor authorization.
2. Retrieve the authorized student context.
3. Retrieve an existing deterministic eligibility result.
4. Validate available traceability metadata:
   - Applied business-rule IDs/versions
   - Study-plan version
   - Reference-data versions
   - Student-record snapshot/update date
   - Evaluation timestamp
5. Display available:
   - Individual course eligibility results
   - Overall proposed-load result
   - Applied rules and source references
   - Missing/conflicting-data warnings
   - Advisory status
6. Identify whether:
   - Evidence is sufficient
   - Student data requires correction
   - Human review is required
   - A formal authority must decide
7. Explain the result as advisory guidance.
8. Do not modify or recalculate the result.

### Alternative flows

- **Only individual course result exists:** Display it.
- **Only overall load result exists:** Display it.
- **Multiple course results exist:** Display each separately.
- **Historical result:** Explain the versions used and whether staleness cannot be determined.
- **Traceability incomplete:** Mark the result unverifiable rather than assuming the calculation is incorrect.
- **Result unavailable:** Explain that no existing result is available and do not generate or rerun one.

### Exception flows

- **Advisor lacks student authorization:** Deny access.
- **Existing result unavailable:** Return no-existing-result status.
- **Advisor initiation/rerun permission absent:** Do not initiate or rerun.
- **Record missing/inconsistent:** Mark the result unusable or limited.
- **Rule ambiguous/unapproved:** Require human review.
- **Council exception required:** Do not approve automatically.
- **Final decision required:** Refer to the designated authority.

### Postconditions

- Advisor reviews an existing advisory result or receives an explicit no-result/unverifiable status.
- No result is recalculated or modified.
- Missing data or required human review is identified.
- No official registration decision is produced.

### Required data and evidence

- Authorized student context
- Existing individual course results
- Existing overall load result
- Applied business-rule IDs/versions
- Study-plan version
- Reference-data versions
- Student-record snapshot/update date
- Evaluation timestamp
- Source references
- Missing/conflicting-data status
- Advisory-status label

### Business rules and constraints

- The deterministic engine calculates eligibility.
- Advisor may retrieve and review an existing result.
- Advisor may not modify or approve the result.
- Advisor may not initiate or rerun evaluation unless separately authorized.
- Individual course eligibility and overall load remain separate.
- Missing load-result data does not invalidate an otherwise available individual course result.

### Open questions and dependencies

- Can Advisors initiate eligibility evaluation?
- Can Advisors rerun evaluation after course or record changes?
- Can Advisors rerun evaluation after rule/reference updates?
- Which rules/reference versions are approved?
- What is the final eligibility authority?
- What staleness policy applies?

### MVP classification

**Essential MVP**

### Status

**Proposed**

---

## ADV-UC-05 — Access Academic Rules and Supporting Evidence

### Primary actor

Academic Advisor

### Supporting actors

- Regulation owner
- Academic department or study-plan owner
- Faculty Administrator, only if assigned
- External academic authority, for interpretation

### Goal / brief description

Allow an Advisor to access approved academic sources and evidence, separated into:

- General academic-source access.
- Student-specific evidence access linked to an authorized student or existing evaluation.

### Related functional requirements

- ADV-FR-05
- ADV-FR-01
- ADV-FR-02
- FR-02
- FR-05
- FR-06
- SR-01
- SR-03
- STU-FR-02

### Preconditions

#### General academic-source access

- Advisor is authenticated.
- Applicable program/cohort context is known or can be selected.

General source access does not require authorization for a specific student.

#### Student-specific evidence access

- Advisor is authenticated.
- Advisor is authorized for the specific student.

The requested source does not need to be available before the use case starts.

### Trigger

- Advisor reviews an academic question.
- Advisor verifies an eligibility explanation.
- Advisor investigates ambiguous or conflicting evidence.

### Main success flow

#### General source access

1. Identify the academic topic.
2. Validate applicable program/cohort context.
3. Retrieve the requested approved source.
4. Validate source availability, applicability, version, and approval status.
5. Display:
   - Source document
   - Article/section
   - Page number, when available
   - Rule version
   - Effective date
   - Applicable program/cohort
   - Source limitations

#### Student-specific evidence access

6. Verify Advisor authorization for the specific student.
7. Retrieve evidence linked to the student's record or existing evaluation.
8. Validate the availability of the required student record or evaluation evidence.
9. If unavailable, return an appropriate unavailable status.
10. If available, display:
    - Applicable rule version
    - Study-plan/reference versions
    - Student-record snapshot/update date
    - Evaluation timestamp
    - Source evidence used
11. Do not grant student-specific evidence access merely because general source access is allowed.

#### Readiness classification

12. Identify whether the relevant rule/source is:
    - Approved for automated execution
    - Approved for explanation only
    - Human decision required
    - Pending clarification
    - Source verification required
13. Do not treat source availability or verification as proof of automated-execution approval.

### Alternative flows

- **Historical source required:** Retrieve the applicable historical version.
- **Multiple sources apply:** Display all sources and applicability.
- **Student-specific evidence unavailable:** Display unavailable status.
- **General source available:** Do not expose student-specific evidence.

### Exception flows

- **No approved source:** Return unavailable or unsupported status.
- **Advisor lacks student scope:** Deny student-specific evidence access.
- **Conflicting sources:** Require authorized interpretation.
- **Advisor lacks interpretation authority:** Refer.
- **Prerequisite source not validated:** Do not present it as approved.

### Postconditions

- Advisor receives approved evidence or an explicit unavailable/conflict status.
- Student-specific access remains scoped.
- No regulation is modified or published.

### Required data and evidence

- Academic topic
- Program/cohort
- Rule/bylaw version
- Study-plan/reference versions
- Source document and page
- Effective date
- Student-record snapshot/update date
- Evaluation timestamp
- Source-readiness classification

### Business rules and constraints

- General source access is separate from student-specific evidence access.
- Source verification is separate from implementation readiness.
- Advisor may not publish or alter regulations.
- Advisor may not interpret ambiguous rules unless authorized.
- Relevant rule categories include:
  - BR-004–BR-012
  - BR-013–BR-022
  - BR-023–BR-030
  - BR-031–BR-039
  - with specific rule IDs used where supported

### Open questions and dependencies

- Which general sources may Advisors view?
- Which student-specific evidence may Advisors view?
- Can Advisors view historical regulation versions?
- Who may interpret ambiguous sources?
- What source-citation format is required?
- Which rules are formally approved for execution or explanation?

### MVP classification

**Essential MVP**

### Status

**Proposed**

---

## ADV-UC-06 — Provide Evidence-Based Academic Guidance

### Primary actor

Academic Advisor

### Supporting actors

- Student
- Deterministic eligibility engine
- Approved academic-source repository
- External academic authority, if final decision or exception is required
- Student Affairs or record owner, for record discrepancies

### Goal / brief description

Allow an Advisor to provide academic guidance using approved evidence, authorized student context, and an existing deterministic result where relevant.

The use case distinguishes:

- Explanation of system results and evidence.
- Advisory recommendation, only if officially permitted.
- Official academic decision by the designated authority.

### Related functional requirements

- ADV-FR-06
- ADV-FR-03
- ADV-FR-04
- ADV-FR-05
- FR-02
- FR-03
- FR-04
- FR-06
- SR-01
- SR-02
- SR-03
- STU-FR-06
- STU-FR-07

### Preconditions

- Advisor is authorized for the student when guidance concerns a specific student.
- Required evidence is validated within the specific guidance path.
- Student-record data is required only for record-related guidance.
- Existing deterministic eligibility result is required only for eligibility-related guidance.

### Trigger

- Advisor reviews a student question.
- Advisor reviews an eligibility result.
- Advisor identifies a record or rule issue.
- Advisor needs to explain an academic requirement.

### Main success flow

1. Determine whether guidance is general, record-related, or eligibility-related.
2. Review applicable authorized context.
3. Review approved evidence.
4. For record-related guidance:
   - Retrieve only required authorized record data.
5. For eligibility guidance:
   - Retrieve an existing usable deterministic result.
6. Identify whether evidence is sufficient.
7. Explain the applicable rule or result.
8. Clearly distinguish:
   - Evidence explanation
   - Advisory recommendation, if permitted
   - Official academic decision requiring authority
9. Refer unresolved matters through an approved external procedure.
10. Do not edit the record or approve an exception.

### Alternative flows

- **General regulation explanation:** Use approved sources without student-record access.
- **Record-related guidance:** Use only required authorized record data.
- **Eligibility-related guidance:** Use an existing deterministic result.
- **Advisor is permitted to recommend:** Provide a clearly labeled advisory recommendation.
- **Advisor is not permitted to recommend:** Provide explanation and referral only.

### Exception flows

- **Evidence insufficient:** Explain the limitation.
- **Rule ambiguous:** Refer.
- **Record missing/conflicting:** Refer.
- **Council exception required:** Do not approve.
- **Advisor lacks authority:** Restrict guidance and refer.
- **LLM output is not grounded:** Do not present it as advice.
- **No approved external procedure is available:** State that no confirmed route is available.

### Postconditions

- Advisor provides evidence-based guidance or referral.
- No official decision is implied.
- No record or exception is approved.
- No case is created or tracked.

### Required data and evidence

- Authorized student context, when required
- Academic question or issue
- Applicable source evidence
- Existing deterministic result, when required
- Missing/conflicting-data warning
- Applicable rule/version
- Human-review requirement

### Business rules and constraints

- Advisor may explain approved evidence.
- Advisor may provide an advisory recommendation only if officially permitted.
- Advisor may not make an official academic decision unless separately authorized.
- Advisor may not recalculate eligibility.
- Advisor may not approve exceptions.
- Advisor may not edit records.

### Open questions and dependencies

- What guidance may Advisors provide?
- Are Advisors permitted to make advisory recommendations?
- Which decisions require formal authority?
- Can Advisors record guidance?
- What external procedure handles unresolved issues?

### MVP classification

**Essential MVP**

### Status

**Proposed**

---

## ADV-UC-07 — Review an Issue Requiring Human Judgment

### Primary actor

Academic Advisor

### Supporting actors

- External academic authority
- Student Affairs or record owner
- Existing university procedure
- Deterministic eligibility engine, for existing result context

### Goal / brief description

Allow an Advisor to review an issue only where an approved university procedure assigns human-review responsibility to Advisors.

This use case does not create or manage Advising Cases.

### Related functional requirements

- ADV-FR-07
- ADV-FR-01
- ADV-FR-03
- ADV-FR-04
- ADV-FR-05
- FR-06
- SR-02
- SR-03
- STU-FR-07

### Preconditions

- Advisor is authorized for the student.

The use case verifies whether an approved procedure assigns responsibility to the Advisor.

Required source and student context are validated only within paths that depend on them.

### Trigger

- A rule is ambiguous.
- A student record is missing or inconsistent.
- A council exception may be required.
- A formal academic interpretation is needed.
- An approved procedure directs the issue to the Advisor.

### Main success flow

1. Verify Advisor authorization.
2. Verify whether an approved procedure assigns the issue to the Advisor.
3. If responsibility is assigned:
   - Review source evidence.
   - Review student record, if required.
   - Review existing deterministic result, if required.
   - Review missing/conflicting data.
4. Determine whether the issue can be explained or referred.
5. Refer unresolved matters to the approved authority.
6. Do not create or track a case.

### Alternative flows

- **Advisor may explain:** Provide evidence-based explanation.
- **Advisor may recommend:** Provide a clearly labeled recommendation only if permitted.
- **Advisor cannot decide:** Refer.
- **Record discrepancy:** Refer to Student Affairs or record owner.

### Exception flows

- **No approved procedure assigns the issue:** Do not treat the Advisor as responsible.
- **Advisor lacks authority:** Do not make a decision.
- **Source conflict:** Preserve all sources and refer.
- **Record conflict:** Refer.
- **Council exception required:** Do not approve.
- **No external procedure confirmed:** State that no confirmed route is available.

### Postconditions

- Issue is explained, referred, or left for authorized human judgment.
- No official decision is implied.
- No case is created or tracked.

### Required data and evidence

- Issue category
- Authorized student context
- Relevant course/rule
- Source document/version
- Missing/conflicting evidence
- Existing deterministic result, if relevant
- Record source/date
- Approved external procedure, if assigned

### Business rules and constraints

- Advisor may review only where responsibility is officially assigned.
- Advisor may not create, assign, track, close, or notify about cases.
- Advisor may not approve exceptions.
- Advisor may not edit records.
- Advisor may not make an official academic decision unless separately authorized.

### Open questions and dependencies

- Is Advisor human-review responsibility officially assigned?
- Which issues may Advisors review?
- Which issues must be referred?
- Can Advisors make recommendations?
- Who has final authority?
- What external procedure is used?

### MVP classification

**Conditional MVP**

### Status

**Unresolved**

---

# 5. Use Case Relationships and Dependencies

| Use case | Dependencies | Produces input for |
|---|---|---|
| ADV-UC-01 | Identity/role scope | ADV-UC-02 to ADV-UC-07 |
| ADV-UC-02 | ADV-UC-01 | ADV-UC-03/ADV-UC-04 |
| ADV-UC-03 | ADV-UC-01/ADV-UC-02 | ADV-UC-04/ADV-UC-06/ADV-UC-07 |
| ADV-UC-04 | ADV-UC-01/ADV-UC-02; existing deterministic result | ADV-UC-06/ADV-UC-07 |
| ADV-UC-05 | Approved sources; student scope for student-specific evidence | ADV-UC-04/ADV-UC-06/ADV-UC-07 |
| ADV-UC-06 | Applicable context; evidence; existing result only when relevant | External human-review procedure |
| ADV-UC-07 | Assigned responsibility; applicable context; external procedure when confirmed | External university authority |

---

# 6. Functional Requirement Traceability Matrix

| Use case | Related requirements |
|---|---|
| ADV-UC-01 | ADV-FR-01; FR-07; SR-02; SR-03 |
| ADV-UC-02 | ADV-FR-02; ADV-FR-01; FR-07 |
| ADV-UC-03 | ADV-FR-03; ADV-FR-01; ADV-FR-02; FR-01; FR-05; FR-07; SR-02; SR-03 |
| ADV-UC-04 | ADV-FR-04; ADV-FR-01; ADV-FR-02; ADV-FR-03; FR-03; FR-04; SR-02; SR-03 |
| ADV-UC-05 | ADV-FR-05; ADV-FR-01; FR-02; FR-05; SR-01 |
| ADV-UC-06 | ADV-FR-06; ADV-FR-03; ADV-FR-04; ADV-FR-05; FR-02; FR-03; FR-04; FR-06 |
| ADV-UC-07 | ADV-FR-07; ADV-FR-01; ADV-FR-03; ADV-FR-04; ADV-FR-05; FR-06 |

ADV-FR-01 to ADV-FR-07 are prior-analysis identifiers. They are not independently stored in the inspected repository Markdown files.

---

# 7. MVP Classification

| Classification | Use cases |
|---|---|
| Essential MVP | ADV-UC-01, ADV-UC-02, ADV-UC-03, ADV-UC-04, ADV-UC-05, ADV-UC-06 |
| Conditional MVP | ADV-UC-07 |
| Proposed | Permission-sensitive Advisor capabilities remain proposed |
| Deferred | Broad all-student access, full Advisor portal, internal case management |
| Out of Scope | Actual course registration, Advising Case Management, final academic decisions, automated exceptions |

---

# 8. Out-of-Scope Use Cases

## ADV-UC-EX-01 — Initiate or Rerun Eligibility Evaluation

**Status:** Out of Scope unless separately approved.

The Advisor may retrieve an existing deterministic result.

## ADV-UC-EX-02 — Modify Student Academic Records

**Status:** Out of Scope.

Advisors may not edit grades, credits, GPA, course results, or identity fields unless separately authorized.

## ADV-UC-EX-03 — Approve Academic Exceptions

**Status:** Out of Scope unless separately authorized.

## ADV-UC-EX-04 — Make a Final Academic Decision

**Status:** Out of Scope unless separately authorized.

## ADV-UC-EX-05 — Manage Advising Cases

**Status:** Out of Scope.

No case creation, assignment, tracking, closure, or notification is included.

---

# 9. Unresolved Questions and Dependencies

1. What is the exact Advisor student scope?
2. Is scope program-, department-, assigned-student-, cohort-, or responsibility-based?
3. Who assigns and approves Advisor scope?
4. Can Advisors view all students in a program?
5. Which student fields may Advisors view?
6. Can Advisors view internal notes or correction history?
7. Can Advisors initiate eligibility evaluation?
8. Can Advisors rerun eligibility evaluation after course or record changes?
9. Can Advisors rerun evaluation after rule/reference updates?
10. Which rules are approved for deterministic execution?
11. Which rules are approved for explanation only?
12. Which rules require human judgment?
13. Can Advisors provide advisory recommendations?
14. Can Advisors make official academic decisions?
15. Who approves exceptions or overrides?
16. Who has final eligibility authority?
17. Which academic evidence may Advisors view?
18. Can Advisors view historical bylaw versions?
19. Who may formally interpret ambiguous regulations?
20. Is Advisor human-review responsibility officially assigned?
21. What external procedure handles unresolved issues?
22. What audit and access-review requirements apply?
23. What source-citation format is required?
24. What result staleness and retention policies apply?

---

# 10. Analysis Findings

1. Advisor access must remain scoped; all-student access is not established.
2. Advisor use cases are primarily read-only review and evidence-based guidance.
3. Advisors may retrieve existing deterministic eligibility results but may not initiate or rerun them unless separately approved.
4. Advisor academic guidance must be distinguished from recommendation and official decision-making.
5. General source access is separate from student-specific evidence access.
6. Student record access and eligibility-result review depend on authorized scope.
7. Missing or conflicting data must produce insufficient-data or human-review status.
8. Advisor human-review responsibility is conditional and not confirmed for MVP.
9. Advising Case Management remains excluded.
10. Final academic decisions, exceptions, record corrections, and official interpretation remain external to the Advisor role unless separately authorized.
11. Result traceability must preserve rule, study-plan, reference, record snapshot, and evaluation timestamp.
12. Essential MVP classification does not mean implementation is immediately possible without approved rules, data, permissions, and institutional decisions.

