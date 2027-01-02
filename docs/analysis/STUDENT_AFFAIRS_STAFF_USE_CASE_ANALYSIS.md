# Student Affairs Staff Use Case Analysis

## 1. Scope and Evidence

This analysis covers the **Student Affairs Staff** role only.

Evidence reviewed:

- [BUSINESS_RULES.md](BUSINESS_RULES.md)
- [USER_WORKFLOWS.md](USER_WORKFLOWS.md)
- [STAKEHOLDER_ANALYSIS.md](STAKEHOLDER_ANALYSIS.md)
- [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md)
- [PRODUCT_REQUIREMENTS.md](PRODUCT_REQUIREMENTS.md)
- Previously analyzed Student Functional Requirements: STU-FR-01 to STU-FR-07
- Previously analyzed Academic Advisor Functional Requirements: ADV-FR-01 to ADV-FR-07
- Proposed Student Affairs Staff Functional Requirements: STAFF-FR-01 to STAFF-FR-06, documented in `functional_requirements/STUDENT_AFFAIRS_STAFF_FUNCTIONAL_REQUIREMENTS.md`

### Evidence labels

- **Evidence-supported:** established by existing project evidence.
- **Proposed:** supported as a candidate requirement but not formally approved.
- **Unresolved:** source, authority, permission, workflow, or data format is unknown.
- **Deferred:** not assigned to Student Affairs Staff or outside the confirmed MVP.

### Confirmed boundaries

- Student Affairs Staff support reliable student academic records.
- Staff may validate and reconcile student data.
- Staff may verify student identity and record linkage.
- Staff may identify data-quality issues and discrepancies.
- Staff may propose or apply corrections only within approved authority.
- Source and change history must be preserved.
- Excel upload is not an approved MVP method.
- Direct platform import or correction is not automatically included.
- Actual course registration is outside MVP.
- Advising Case Management is outside MVP.
- The LLM may not modify official records or make academic decisions.

### Unresolved boundaries

- Exact Student Affairs Staff permission model.
- Staff access scope.
- Official student-record source.
- Approved data-provision method.
- Direct platform import and validation interface.
- Field-level edit authority.
- GPA calculation or overwrite authority.
- Academic reference-data ownership.

---

## 2. Student Affairs Staff Actor Description

### Primary actor

**Student Affairs Staff**

Student Affairs Staff may:

- Access authorized student records.
- Validate incoming or existing academic data.
- Identify missing, duplicate, invalid, inconsistent, or mismatched data.
- Propose corrections within approved authority.
- Preserve source and change history.
- Refer unresolved issues through an approved university procedure.

### Actor boundaries

- Staff may not access all student records by default.
- Staff may not edit official records merely because they can view them.
- Staff may not approve their own sensitive changes if separation of duties applies.
- Staff may not determine course eligibility.
- Staff may not make final academic decisions.
- Staff may not approve academic exceptions unless separately authorized.
- Staff may not manage Advising Cases.

---

## 3. Student Affairs Staff Use Case Inventory

| Use Case ID | Use Case Name | Classification |
|---|---|---|
| STAFF-UC-01 | Establish Authorized Staff Context | Essential MVP |
| STAFF-UC-02 | View an Authorized Student Academic Record | Essential MVP |
| STAFF-UC-03 | Receive or Stage an Approved Academic Data Update | Conditional MVP |
| STAFF-UC-04 | Validate Incoming or Existing Academic Record Quality | Essential MVP when data validation is included |
| STAFF-UC-05 | Review a Specific Academic Data-Quality Issue | Essential MVP supporting capability |
| STAFF-UC-06 | Apply an Approved Academic Record Correction | Conditional MVP |
| STAFF-UC-07 | Maintain or Publish Academic Reference Data | Deferred |

---

# 4. Detailed Use Case Specifications

## STAFF-UC-01 — Establish Authorized Staff Context

### Primary actor

Student Affairs Staff

### Supporting actors

- Identity/access authority
- Faculty Administrator or designated access owner
- University role-management process

### Goal / brief description

Authenticate Student Affairs Staff and establish the approved scope of student records and operational permissions.

### Related functional requirements

- STAFF-FR-01
- FR-07
- SR-02
- SR-03

### Preconditions

- Staff account exists.
- Staff role is assigned.

### Trigger

- Staff signs in.
- Staff opens a record or validation function.
- Staff searches for a student.

### Main success flow

1. Authenticate the staff account.
2. Verify the assigned Student Affairs role.
3. Retrieve the approved scope.
4. Validate scope availability and validity.
5. Validate effective dates when they exist and are part of the approved authorization mechanism.
6. Determine permitted:
   - Student populations
   - Record fields
   - View operations
   - Validation operations
   - Correction operations
   - Approval operations
   - Publication operations
7. Return the authorized context.
8. Deny operations outside scope.

### Alternative flows

- **Program scope:** Apply program restrictions.
- **Department scope:** Apply department restrictions.
- **Responsibility scope:** Apply only assigned responsibilities.
- **Temporary scope:** Apply only if formally approved.

### Exception flows

- **Role missing:** Deny access.
- **Scope missing:** Do not grant broad access.
- **Scope unverifiable:** Do not grant broad access.
- **Scope conflicting:** Require human review.
- **Authorization expired:** Deny access.
- **Staff attempts to approve own scope:** Deny.

### Postconditions

- Staff receives an authorized or denied context.
- No broad or inferred access is granted.

### Required data

- Staff identity
- Staff role
- Program/department/student scope
- Permitted operations
- Effective dates
- Approval authority, if separately assigned

### Business rules and constraints

- Role existence does not imply identical permissions.
- Viewing, validating, correcting, approving, and publishing are separate permissions.
- Staff may not approve their own access.

### Open questions

- What organizational model defines staff scope?
- Who assigns and approves staff permissions?
- Are temporary or delegated permissions allowed?
- Can staff have separate read, validate, correct, and approve permissions?

### MVP classification

**Essential MVP**

### Status

**Proposed**

---

## STAFF-UC-02 — View an Authorized Student Academic Record

### Primary actor

Student Affairs Staff

### Supporting actors

- Student record owner
- Identity/record-linkage process
- Existing university record-discrepancy procedure

### Goal / brief description

Allow authorized Student Affairs Staff to view a student record needed for validation or discrepancy review.

### Related functional requirements

- STAFF-FR-02
- STAFF-FR-01
- FR-01
- FR-07
- SR-02
- SR-03

### Preconditions

- STAFF-UC-01 establishes authorization.

### Trigger

- Staff searches for or opens an authorized student.
- A record discrepancy is referred through an existing university process.
- A data-quality issue is reported.

### Main success flow

1. Accept the student search or lookup.
2. Validate staff scope.
3. Locate matching student records.
4. Verify identity and record linkage.
5. Validate whether the target student is within approved staff scope.
6. If outside scope, deny access without exposing protected information.
7. Retrieve the authorized record.
8. Display only permitted fields:
   - Program/cohort
   - Course history
   - Grades/statuses
   - Credits
   - GPA, if authorized
   - Record source/date
   - Completeness/conflict warnings

### Alternative flows

- **Record source unavailable:** Display unavailable status.
- **Missing field:** Display missing-data status.
- **Historical cohort:** Use the applicable historical context.
- **Record discrepancy identified:** Refer to the approved university procedure.

### Exception flows

- **Student not found:** Return not-found status.
- **Multiple matching records:** Do not merge or select automatically.
- **Identity cannot be verified:** Hold for review.
- **Record linkage cannot be verified:** Hold for review.
- **Student outside scope:** Deny access.
- **Record conflicts:** Preserve both values and require review.

### Postconditions

- Staff views only authorized record information.
- No official record is modified.
- A discrepancy may be referred.

### Required data

- Staff authorization
- Student identifier
- Program/cohort
- Academic year/semester
- Course history
- Grades/statuses
- Credits
- GPA, if authorized
- Record source/date
- Completeness/conflict status

### Business rules and constraints

- Viewing does not grant edit authority.
- Staff may not infer missing values.
- Staff may not access outside-scope records.
- Missing course records are not failures.

### Open questions

- Which fields may Staff view?
- What is the official record source?
- How are duplicate identities handled?
- Which fields are sensitive or restricted?

### MVP classification

**Essential MVP**

### Status

**Proposed**

---

## STAFF-UC-03 — Receive or Stage an Approved Academic Data Update

### Primary actor

Student Affairs Staff

### Supporting actors

- Official data provider
- Record owner
- Approval authority
- External university process, if used

### Goal / brief description

Receive an approved academic-record update for validation and controlled processing.

### Related functional requirements

- STAFF-FR-03
- STAFF-FR-04
- SR-02
- SR-03

### Preconditions

- Staff authorization is verified.

### Trigger

- An approved university process supplies an update.
- Staff initiate an approved import only if a platform import interface is separately approved.

### Main success flow

1. Receive an approved source.
2. Verify staff authorization.
3. Validate source authorization, source format, and data-provision method during execution.
4. Stage data for validation.
5. Preserve the original source.
6. Produce a validation request.
7. Do not publish or overwrite official records.

### Alternative flows

- **External process provides data:** Record source and handoff.
- **Platform staging is available:** Stage without publication.
- **Partial update:** Keep partial status explicitly.

### Exception flows

- **Source unapproved:** Reject or hold.
- **Source authorization unverifiable:** Hold.
- **Data-provision method unavailable:** Hold or return unsupported status.
- **Field definitions unavailable:** Mark affected validation path incomplete.
- **Program/cohort mapping unavailable:** Hold affected records.
- **Unreadable source:** Return source-processing error.
- **Unexpected fields:** Reject or flag.
- **Duplicate student identity:** Hold.
- **Partial update:** Do not silently publish.
- **Source conflicts:** Hold.
- **GPA supplied:** Preserve source value; do not recalculate or overwrite.

### Postconditions

- Data is staged or rejected.
- Original source is preserved.
- No official record is automatically changed.

### Required data

- Source identifier
- Source date
- Program/cohort
- Academic year/term
- Student identifiers
- Course codes
- Course terms
- Grades/statuses
- Credits
- GPA, if supplied
- Field definitions
- Importing actor

### Business rules and constraints

- Uploading or receiving data does not make it official.
- Excel is not an approved MVP method.
- Staff may not publish or overwrite automatically.
- GPA must not be calculated or overwritten unless separately authorized.

### Open questions

- Is Excel, another format, or an external process approved?
- Who owns the source?
- What fields are required?
- Who approves publication?
- How are partial updates handled?

### MVP classification

**Conditional MVP**

### Status

**Unresolved**

---

## STAFF-UC-04 — Validate Incoming or Existing Academic Record Quality

### Primary actor

Student Affairs Staff

### Supporting actors

- Official student-record owner
- Academic reference-data owner
- Authorized reviewer

### Goal / brief description

Validate technical structure and academic data quality for:

- Incoming or staged data.
- Existing academic records.

### Related functional requirements

- STAFF-FR-04
- STAFF-FR-02
- SR-02
- SR-03

### Preconditions

- Staff authorization is verified.
- Validation scope is known.

### Trigger

- Incoming or staged data is received.
- A record discrepancy is identified.
- Existing record-quality review is initiated.

### Main success flow

#### Technical validation

1. Validate structure and required fields.
2. Validate data types/formats.
3. Detect duplicate records.
4. Detect missing identifiers.
5. Detect invalid term or code formats.
6. Detect mismatched identities.

#### Comparison Against Approved Academic Definitions

7. Compare supplied values with approved academic definitions.
8. Validate program/cohort applicability.
9. Validate course-code and term relationships.
10. Validate grade/status values.
11. Validate credit values where approved reference data is available.
12. Flag values that cannot be academically verified.
13. Do not infer pass/failure from missing data.
14. Do not calculate or overwrite GPA unless authorized.

### Alternative flows

- **Incoming data only:** Run technical and academic validation.
- **Existing record only:** Validate record quality without an import.
- **Reference unavailable:** Mark affected values unverifiable.
- **Existing official record unavailable:** Continue independent technical checks and mark comparison unavailable.
- **Existing record conflicts:** Preserve both values.

### Exception flows

- **Schema mismatch:** Reject or hold.
- **Duplicate identity:** Hold.
- **Unknown course code:** Hold.
- **Unknown grade/status:** Hold.
- **Unknown program/cohort:** Hold.
- **Invalid credit value:** Hold.
- **GPA cannot be verified:** Preserve source value; do not recalculate.
- **Missing course result:** Mark missing, not failed.

### Postconditions

- Data is classified as:
  - Valid
  - Missing
  - Invalid
  - Duplicate
  - Inconsistent
  - Requires academic verification
  - Requires human review

### Required data

- Staged or existing records
- Approved schema
- Required fields
- Program/cohort mapping
- Student identifiers
- Course codes
- Terms
- Grade/status definitions
- Credit values
- GPA, if supplied
- Existing official records
- Source/update date

### Business rules and constraints

- Technical validation is separate from academic verification and academic interpretation.
- Staff may compare supplied values with approved definitions and flag discrepancies.
- Staff may not independently determine academic correctness or meaning beyond the approved definitions.
- Missing records are not failures.
- GPA must not be recalculated or overwritten unless authorized.
- Data used for eligibility must be approved and traceable.

### Open questions

- What validation rules are officially approved?
- What grade/status values are official?
- How are duplicate identities matched?
- Which academic values are authoritative?
- Who approves validation outcomes?

### MVP classification

**Essential MVP supporting capability**

### Status

**Proposed**

---

## STAFF-UC-05 — Review a Specific Academic Data-Quality Issue

### Primary actor

Student Affairs Staff

### Supporting actors

- Record owner
- Authorized reviewer
- External academic authority, if interpretation is required

### Goal / brief description

Review a specific academic data-quality issue, document its outcome, or refer it through an existing approved procedure.

### Related functional requirements

- STAFF-FR-05
- STAFF-FR-02
- STAFF-FR-04
- SR-02
- SR-03
- STU-FR-07
- ADV-FR-07

### Preconditions

- A specific validation issue exists.
- Staff authorization is verified.

### Trigger

- Validation identifies a missing, invalid, duplicate, inconsistent, or mismatched value.
- A record discrepancy is referred through an existing process.
- Existing and staged records conflict.

### Main success flow

1. Review the specific issue.
2. Validate source-evidence availability.
3. If evidence is unavailable, preserve the issue as unresolved or refer through an approved procedure.
4. Compare source data with existing official records.
5. Classify the issue:
   - Technical
   - Identity mismatch
   - Missing field
   - Invalid value
   - Duplicate record
   - Academic value inconsistency
   - Requires higher authority
6. Validate correction authority during execution.
7. Determine whether it can be resolved within approved authority.
8. Document the validation outcome.
9. Refer through an approved university procedure when required.
10. Preserve original and proposed values.
11. Do not create or track an in-platform case.

### Alternative flows

- **Issue resolved within authority:** Record outcome.
- **Issue requires another reviewer:** Refer.
- **Issue requires academic interpretation:** Refer to designated authority.
- **Issue affects eligibility:** Mark for revalidation after approved correction.

### Exception flows

- **Identity ambiguous:** Hold.
- **Evidence insufficient:** Request approved evidence or refer.
- **Correction authority unavailable:** Preserve the issue as unresolved or refer.
- **Conflict with official record:** Preserve both values.
- **Correction outside authority:** Refer.
- **No approved procedure:** State that no route is currently available.

### Postconditions

- Issue outcome is documented or referred.
- Source and change history is preserved.
- No case lifecycle is created.

### Required data

- Validation report
- Original source
- Existing official record
- Proposed value
- Missing/conflicting field
- Student identity/context
- Source date
- Required reviewer
- Correction history

### Business rules and constraints

- Advising Case Management remains excluded.
- Staff may not make academic interpretations.
- Staff may not approve their own sensitive correction if separation of duties applies.
- This use case does not assign, track, close, or notify about cases.

### Open questions

- Which issues may staff resolve directly?
- Which issues require another reviewer?
- What evidence is required?
- How are conflicts resolved?
- Does Student Affairs have correction approval authority?

### MVP classification

**Essential MVP supporting capability**

### Status

**Proposed**

---

## STAFF-UC-06 — Apply an Approved Academic Record Correction

### Primary actor

Student Affairs Staff

### Supporting actors

- Record owner
- Approved correction authority
- Existing university correction procedure

### Goal / brief description

Apply an approved correction to an official academic record within explicitly assigned authority.

### Related functional requirements

- STAFF-FR-06
- STAFF-FR-02
- STAFF-FR-05
- SR-02
- SR-03
- STU-FR-03
- STU-FR-05
- ADV-FR-03
- ADV-FR-04

### Preconditions

- Staff authority is verified.

### Trigger

- A correction request is received after approval by the designated authority.
- A record discrepancy is resolved through an approved university process and the correction is ready for application.

### Main success flow

1. Verify that an approved correction request exists.
2. Verify that an authorized approver approved the correction.
3. Verify that the approved fields and values match the requested update.
4. Verify that Staff is authorized to apply the specific change.
5. Validate source evidence and traceability availability.
6. Apply only the approved field-level change.
7. Preserve:
   - Source
   - Responsible actor
   - Timestamp
   - Previous value
   - New value
   - Approval authority
   - Approval date
   - Effective date
8. Record the correction as applied and preserve its approval and application status.
9. Confirm that the authoritative record has been updated.
10. Identify whether an existing eligibility result may be affected.
11. Do not trigger eligibility reevaluation unless an approved reevaluation policy and authorized trigger exist.

### Alternative flows

- **Correction proposed but not approved:** Keep pending.
- **Correction requires different authority:** Refer.

### Exception flows

- **Approval missing:** Do not apply.
- **Approval unverifiable:** Do not apply.
- **Approval outside authority:** Do not apply.
- **Approved fields/values do not match:** Do not apply.
- **Staff lacks field-level update authority:** Do not apply.
- **Evidence missing:** Hold.
- **Affected field outside authority:** Refer.
- **GPA, grade, course result, credit, identity, or status affected:** Require separately approved authority.
- **Update conflicts:** Hold.
- **Existing eligibility result may be affected:** Mark potentially stale according to an approved policy.

### Postconditions

- Approved correction is applied or held.
- Source and approval trace is preserved.
- Eligibility reevaluation is not automatic.
- Reevaluate only under an approved reevaluation policy and authorized trigger.

The use case does not state that an approved correction automatically triggers eligibility reevaluation.

### Required data

- Student identifier
- Affected field
- Previous value
- Proposed/new value
- Source evidence
- Approval authority
- Approval date
- Actor
- Timestamp
- Effective date
- Program/cohort context

### Business rules and constraints

- Staff may not directly modify official records merely because they identified or proposed a correction.
- GPA, grades, course results, credits, and identity require separately confirmed authority.
- Staff may not approve academic exceptions.

### Open questions

- Which fields may Staff edit?
- Who approves each correction type?
- Can Staff apply corrections directly or only propose them?
- What approval separation is required?

### MVP classification

**Conditional MVP**

### Status

**Unresolved**

---

## STAFF-UC-07 — Manage Academic Reference Data

### Primary actor

Student Affairs Staff

### Supporting actors

- Academic department
- Faculty Administrator
- Regulation/program/study-plan owner
- External academic authority

### Goal / brief description

Potentially maintain or validate academic reference data used for record validation and eligibility.

### Related functional requirements

- FA-FR-05
- FA-FR-06
- SR-01
- SR-02

### Preconditions

- University assigns responsibility to Student Affairs.

### Trigger

- Reference data is missing or outdated.
- Course catalog or study-plan update is supplied.
- Validation requires reference-data verification.

### Main success flow

1. Verify Student Affairs ownership or assignment.
2. Receive or identify an approved source.
3. Validate required metadata.
4. Prepare proposed update.
5. Route for approval.
6. Publish only if authorized.
7. Preserve versions and effective dates.
8. Associate approved versions with programs/cohorts.

### Alternative flows

- **Student Affairs is not owner:** Redirect to the academic owner.
- **Reference data is only for validation:** Use read-only or proposed validation scope.

### Exception flows

- **Source not authoritative:** Do not publish.
- **Applicability unclear:** Hold.
- **Reference conflict:** Escalate.
- **Academic interpretation required:** Refer.

### Postconditions

- Reference data is validated, held, referred, or approved/published according to authority.

### Required data

- Course catalog
- Course codes/names
- Course credits
- Study plans
- Prerequisites
- Mandatory/elective classification
- Academic calendar
- Regulation versions
- Program/cohort applicability
- Effective dates
- Approval source

### Business rules and constraints

- Student Affairs does not automatically own reference data.
- Staff may not publish academic rules.
- Staff may not infer prerequisites.
- Approval and publication authority remain separate.

### Open questions

- Does Student Affairs own any reference data?
- Which data belongs to academic departments or Faculty Administration?
- Who approves course catalogs, study plans, prerequisites, calendars, or bylaws?

### MVP classification

**Deferred**

### Status

**Deferred**

---

# 5. Use Case Relationships and Dependencies

| Use case | Dependencies | Produces input for |
|---|---|---|
| STAFF-UC-01 | Identity/role scope | STAFF-UC-02 to STAFF-UC-07 |
| STAFF-UC-02 | STAFF-UC-01; official record | STAFF-UC-04/STAFF-UC-05 |
| STAFF-UC-03 | Approved data-provision process | STAFF-UC-04 |
| STAFF-UC-04 | STAFF-UC-02/STAFF-UC-03; approved reference data | STAFF-UC-05 |
| STAFF-UC-05 | STAFF-UC-04 | STAFF-UC-06 or external procedure |
| STAFF-UC-06 | STAFF-UC-05; approved correction authority | Authoritative record update; possible eligibility reevaluation only under an approved trigger |
| STAFF-UC-07 | Academic reference owners | Record validation and eligibility reference data |

---

# 6. Functional Requirement Traceability Matrix

| Use case | Related requirements |
|---|---|
| STAFF-UC-01 | STAFF-FR-01; FR-07; SR-02; SR-03 |
| STAFF-UC-02 | STAFF-FR-02; STAFF-FR-01; FR-01; FR-07; SR-02; SR-03 |
| STAFF-UC-03 | STAFF-FR-03; STAFF-FR-04; SR-02; SR-03 |
| STAFF-UC-04 | STAFF-FR-04; STAFF-FR-02; SR-02; SR-03 |
| STAFF-UC-05 | STAFF-FR-05; STAFF-FR-02; STAFF-FR-04; SR-02; SR-03 |
| STAFF-UC-06 | STAFF-FR-06; STAFF-FR-02; STAFF-FR-05; SR-02; SR-03 |
| STAFF-UC-07 | SR-01; SR-02 |

STAFF-FR-01 to STAFF-FR-06 are documented in the standalone proposed Student Affairs Staff Functional Requirements report. They remain pending review and university validation.

STAFF-UC-07 is deferred and has no corresponding standalone STAFF-FR-07 definition in the current Functional Requirements report.

---

# 7. MVP Classification

| Classification | Use cases |
|---|---|
| Essential MVP supporting | STAFF-UC-01, STAFF-UC-02, STAFF-UC-04, STAFF-UC-05 |
| Conditional MVP | STAFF-UC-03, STAFF-UC-06 |
| Deferred | STAFF-UC-07 |
| Out of Scope | Actual course registration, Advising Case Management, automatic GPA overwrite, automatic exception approval, LLM record modification |

---

# 8. Out-of-Scope Use Cases

## STAFF-UC-EX-01 — Automatically Publish Imported Records

**Exclusion rationale:** Uploading or receiving data does not make it official.

## STAFF-UC-EX-02 — Automatically Calculate or Overwrite GPA

**Exclusion rationale:** GPA calculation and overwrite authority are unresolved.

## STAFF-UC-EX-03 — Approve Academic Exceptions

**Exclusion rationale:** Staff may not approve exceptions unless separately authorized.

## STAFF-UC-EX-04 — Manage Advising Cases

**Exclusion rationale:** Advising Case Management is outside MVP.

---

# 9. Unresolved Questions and Dependencies

1. What is the exact Student Affairs Staff role?
2. What organizational scope applies to each staff member?
3. Which student populations may Staff access?
4. Which record fields may Staff view?
5. Which fields may Staff edit?
6. May Staff edit grades, course results, credits, GPA, or identity fields?
7. Who approves corrections?
8. Is self-approval permitted?
9. What is the official student-record source?
10. Is Excel import approved?
11. What other data sources or formats are approved?
12. What is the approved data schema?
13. How are duplicate identities matched?
14. How are partial updates handled?
15. Who approves publication or use of staged records?
16. What are official grade/status values?
17. How is GPA calculated and sourced?
18. How are missing course records distinguished from failed courses?
19. What technical validations are required?
20. What academic validations are required?
21. What reference data is required for validation?
22. Does Student Affairs maintain course catalog or study-plan data?
23. Who owns course prerequisites and academic calendars?
24. What traceability is required for changes?
25. What privacy, retention, and audit requirements apply?
26. How are records corrected after a discrepancy?
27. How is an eligibility evaluation rerun after an approved correction?

---

# 10. Analysis Findings

1. Student Affairs Staff are evidence-supported as a record-validation and record-support role.
2. Direct platform import is not confirmed for MVP.
3. Excel is not an approved MVP input method.
4. Technical validation is separate from academic data verification.
5. Missing course records must not be treated as failures.
6. Staff may not automatically calculate or overwrite GPA.
7. Staff correction authority is unresolved.
8. Staff may identify and propose corrections only within approved authority.
9. Reference-data ownership is not assigned to Student Affairs.
10. Eligibility evaluation remains the responsibility of the deterministic engine.
11. Advising Case Management remains excluded.
12. Record corrections require approval and authoritative application before eligibility reevaluation.
