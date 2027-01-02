# Student Use Case Analysis

## 1. Scope and Evidence

This analysis covers the **Student role only**.

Evidence used:

- [PRODUCT_REQUIREMENTS.md](PRODUCT_REQUIREMENTS.md)
- [USER_WORKFLOWS.md](USER_WORKFLOWS.md)
- [STAKEHOLDER_ANALYSIS.md](STAKEHOLDER_ANALYSIS.md)
- [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md)
- [BUSINESS_RULES.md](BUSINESS_RULES.md)
- Previously analyzed Student Functional Requirements:
  - STU-FR-01 to STU-FR-07
- Accepted Cross-Role Requirements Review findings

### Evidence labels

- **Evidence-supported:** established by existing project evidence.
- **Proposed:** reasonable analysis result requiring university approval.
- **Unresolved:** source, authority, permission, or workflow is not established.

### Confirmed MVP scope

- Arabic academic Q&A grounded in approved academic sources.
- Student academic-record access.
- Deterministic course eligibility evaluation.
- Proposed semester-load evaluation.
- Explanation of results and supporting evidence.

### Excluded

- Actual course registration.
- Advising Case Management.
- Case creation, assignment, tracking, closure, or notifications.
- Automated final eligibility decisions.
- Automated academic exceptions or overrides.
- Automatic student-record correction.

---

## 2. Student Actor Description

### Primary actor

**Student**

The student may:

- Ask general academic questions.
- Ask personalized academic questions.
- View their own verified academic record.
- Define proposed courses and a target semester.
- Request course eligibility and proposed semester-load guidance.
- Review eligibility explanations and supporting evidence.
- Use an officially confirmed external university procedure when the platform cannot resolve an issue.

### Actor boundaries

- The student may access only their own verified record.
- The student may not edit official academic records.
- The student may not register for courses through the platform.
- The student may not create or track an Advising Case.
- The student may not approve an exception or override.
- The student may not submit a correction through an assumed platform workflow.

---

## 3. Student Use Case Inventory

| Use Case ID | Use Case Name | Classification |
|---|---|---|
| STU-UC-01 | Establish Authorized Student and Academic Context | Essential MVP |
| STU-UC-02 | Ask a General Academic Question | Essential MVP |
| STU-UC-03 | Ask a Personalized Academic Question | Conditional MVP |
| STU-UC-04 | View Own Academic Record | Essential MVP supporting capability |
| STU-UC-05 | Define Proposed Course Selection and Target Semester | Essential MVP supporting capability |
| STU-UC-06 | Evaluate Individual Course Eligibility and Proposed Semester Load | Essential MVP, implementation conditional on approved rules and data |
| STU-UC-07 | Understand Eligibility Guidance and Supporting Evidence | Essential MVP |
| STU-UC-08 | Use an Existing University Procedure for an Unresolved Issue | Conditional MVP |

---

# 4. Detailed Use Case Specifications

## STU-UC-01 — Establish Authorized Student and Academic Context

### Primary actor

Student

### Supporting actors

- Identity/account service, if available
- Official student-record owner
- Faculty administration or academic-context owner
- Existing university procedure for unresolved identity/context issues

### Goal / brief description

Verify the student's identity, link the account to the correct student record, establish authorization, and resolve the academic context needed for personalized functions.

### Related functional requirements

- STU-FR-01
- FR-05
- FR-07
- SR-02
- SR-03

### Preconditions

- The student can initiate the authentication or student-context interaction.
- An account or approved access method exists.
- The platform can determine whether identity verification is required.

The following are not required to initiate the use case:

- Immediate availability of the complete academic record.
- Immediate availability of the official student-record source.
- Immediate availability of every program/cohort/bylaw context.

### Trigger

- Student signs in.
- Student opens a personalized academic function.
- Student asks a personalized question.

### Main success flow

1. Student initiates authentication or an approved access interaction.
2. System verifies the student's identity.
3. System verifies or establishes the account-to-student linkage.
4. System verifies authorization to access the student's own record.
5. System resolves:
   - Program
   - Cohort/admission year
   - Academic year
   - Target semester, when required
   - Semester type, when required
   - Applicable study plan
   - Applicable bylaw/regulation version
6. System validates that the context is complete and consistent.
7. System establishes the verified context for subsequent personalized functions.

### Alternative flows

- **General Q&A:** STU-UC-02 may proceed without this use case if the question needs no student-specific context.
- **Personalized Q&A:** Identity, authorization, and record-specific context are required.
- **Own-record viewing:** Identity, record linkage, authorization, and record availability are required.
- **Target semester not selected:** Broader academic context may be established without a target semester.
- **Academic level unavailable:** Do not infer an academic level.

### Exception flows

- **Authentication fails:** Deny access.
- **Account-to-record linkage is missing:** Return identity-review status.
- **Multiple matching records:** Do not select one; require human review.
- **Authorization fails:** Deny record access.
- **Official student-record source is unavailable:** Return unavailable status.
- **Program/cohort/bylaw context is missing:** Return context-review status.
- **Conflicting academic context:** Preserve the conflict and require review.

### Postconditions

- The student context is verified and authorized, or the interaction is blocked.
- No unauthorized record is returned.
- Academic context is preserved for later personalized functions.

### Data requirements

- Authenticated identity
- Official student identifier
- Account-to-student linkage
- Program
- Cohort/admission year
- Academic year
- Target semester, where required
- Semester type, where required
- Applicable study plan
- Applicable bylaw/regulation version
- Record source and date, where record access is required

### Business rules / constraints

- Student may access only their own verified record.
- Missing or conflicting academic context must not be inferred.
- Different programs/cohorts may have different plans and bylaw versions.
- Identity verification is separate from academic-context resolution.

### Open questions / dependencies

- Official identity source.
- Account-to-record linkage process.
- Program/cohort/bylaw mapping.
- Official target-term source.
- Authorization and access-review process.

### Classification

**Essential MVP**

---

## STU-UC-02 — Ask a General Academic Question

### Primary actor

Student

### Supporting actors

- Approved academic-source repository
- External academic authority, if clarification is required

### Goal / brief description

Ask an Arabic question about official academic regulations, study plans, programs, courses, credit hours, prerequisites, or academic procedures without requiring access to the student's academic record.

### Related functional requirements

- STU-FR-02
- FR-02
- FR-05
- FR-06
- SR-01
- SR-03

### Preconditions

- The student can initiate the interaction.
- Applicable program/cohort context is available or can be requested when needed.

Authentication, STU-UC-01, and approved-source availability are not mandatory preconditions.

### Trigger

- Student enters an Arabic academic question.

### Main success flow

1. Student enters the question.
2. System determines whether the question is general or personalized.
3. If general:
   - Use approved academic sources.
   - Request program/cohort or other context only if needed.
   - Do not access the student's academic record.
4. System validates whether an approved source is available for the applicable context.
5. Retrieve applicable evidence.
6. Produce an Arabic answer.
7. Display:
   - Answer
   - Source document
   - Article/section
   - Page number, when available
   - Regulation version
   - Effective date, when supplied
   - Limitations or uncertainty
8. Preserve official course codes and names.

### Alternative flows

- **Context already available:** Use it without another authentication or context interaction.
- **Missing context:** Ask only for context required to select the correct source.
- **Course-specific question:** Use validated course/reference data.
- **Historical cohort question:** Use the applicable historical source version.
- **Follow-up question:** Preserve prior approved context.

### Exception flows

- **Approved source is unavailable:** State that no approved answer is available.
- **No approved source is available for the applicable context:** State that no supported answer is available.
- **Multiple applicable sources:** Display all applicable sources or mark conflict.
- **Conflicting sources:** Do not choose one; require human review.
- **Formal interpretation required:** Direct to an existing university procedure.
- **Arabic text ambiguous:** Ask for clarification rather than infer a different meaning.

### Postconditions

- Student receives a source-grounded answer or an explicit unsupported/ambiguous/unavailable-source response.
- The student's academic record is not accessed.

### Data requirements

- Arabic question
- Program/cohort context, only if needed
- Academic year/semester, only if needed
- Applicable bylaw/study-plan version
- Approved source documents
- Course code/name, only if relevant

### Business rules / constraints

- Answers must be grounded in approved evidence.
- Missing or ambiguous evidence must not receive an invented answer.
- General Q&A must not access student academic records.
- Course-specific prerequisites must not be derived from course names or course order.
- BR-001–BR-039 may be explained only when supported by approved source evidence.

### Open questions / dependencies

- Whether general Q&A is available without authentication.
- Authoritative source hierarchy.
- Source-citation format.
- Page-number availability.
- Formal interpretation authority.
- Approved-source availability for each program/cohort/context.

### Classification

**Essential MVP**

---

## STU-UC-03 — Ask a Personalized Academic Question

### Primary actor

Student

### Supporting actors

- Official student-record owner
- External academic authority, if interpretation is required
- Existing university procedure, if human review is required

### Goal / brief description

Ask a question whose answer requires the student's own academic information.

### Related functional requirements

- STU-FR-01
- STU-FR-02
- STU-FR-03
- FR-02
- FR-03
- FR-07
- SR-02
- SR-03
- STU-FR-07

### Preconditions

- Student identity is verified.
- Academic context is established.
- Student is authorized to access their own record.
- Record access is necessary for the question.

The use case may begin even when not all relevant approved sources or student data are available. Required sources and data are validated during execution.

### Trigger

- Student asks a question depending on:
  - Course history
  - GPA
  - Earned credits
  - Academic level
  - Registration/load context
  - Passed/failed/withdrawn course history
  - Personalized eligibility context

### Main success flow

1. Student enters the personalized question.
2. System verifies identity, academic context, and authorization.
3. System determines whether record-specific information is required.
4. If record access is required:
   - Retrieve only the necessary authorized student data.
5. Validate the approved sources and required student data for the requested explanation.
6. Apply the applicable approved source and student context.
7. Produce a personalized Arabic explanation.
8. Display source, record context, limitations, and evidence status.
9. If the question requires an eligibility evaluation:
   - Use an existing deterministic evaluation result or direct the student to the eligibility use case.

### Alternative flows

- **Question can be answered from general references:** Do not access the academic record.
- **Record data is available but incomplete:** Explain the limitation.
- **Question requires an existing eligibility result:** Use STU-UC-06/STU-UC-07.
- **Question requires formal interpretation:** Direct to an existing university procedure.

### Exception flows

- **Identity not verified:** Deny personalized access.
- **Record access unauthorized:** Deny.
- **Record unavailable:** Return insufficient-data status.
- **Record conflicts:** Preserve conflict and require review.
- **Missing GPA/prerequisite mapping:** Produce a limited response or insufficient-data status rather than inferring it.
- **No approved source:** State that no supported answer is available.

### Postconditions

- Student receives a source-grounded personalized explanation or an explicit insufficient-data/unsupported status.
- The academic record is not modified.

### Data requirements

- Verified student identity
- Program/cohort
- Academic year/semester
- Applicable bylaw/study-plan version
- Only record fields required by the question
- Record source/date
- Approved source documents

### Business rules / constraints

- Personalized Q&A requires verified identity, context, and authorization.
- Record access is conditional on record-specific need.
- The LLM may explain approved evidence but may not determine eligibility.
- Missing course records must not be treated as failed.

### Open questions / dependencies

- Exact data fields needed for personalized Q&A.
- Record owner and availability.
- External human-review procedure.
- Formal interpretation authority.

### Classification

**Conditional MVP**

Personalized record-dependent functionality requires approved student-record access and data availability.

---

## STU-UC-04 — View Own Academic Record

### Primary actor

Student

### Supporting actors

- Official student-record owner
- Existing university record-discrepancy procedure

### Goal / brief description

Allow the student to view their own authorized academic profile and course history.

### Related functional requirements

- STU-FR-01
- STU-FR-03
- FR-01
- FR-05
- FR-07
- SR-02
- SR-03
- STU-FR-07

### Preconditions

- Student identity and record linkage are verified.
- Student is authorized to access their own record.
- The official record source is available.

### Trigger

- Student opens academic-record review.
- Student requests a record-based explanation.
- Eligibility evaluation requires record review.

### Main success flow

1. Verify identity and authorization.
2. Retrieve the student's own record.
3. Display:
   - Program
   - Cohort
   - Academic year
   - Academic level/status
   - Course history
   - Official course codes/names
   - Course credits
   - Official grades/statuses
   - Earned credits
   - Official GPA, if available
   - Applicable study plan
   - Record source and update date
4. Display missing, stale, conflicting, or incomplete warnings.
5. Preserve official course codes and names.

### Alternative flows

- **Record source unavailable:** Display unavailable status.
- **Missing field:** Display missing-data status.
- **Stale record:** Display record date and warning.
- **Historical cohort:** Use the applicable historical plan/bylaw.
- **Student identifies discrepancy:** Direct to the existing university procedure.

### Exception flows

- **Unauthorized access:** Deny.
- **Multiple matching records:** Require human review.
- **Conflicting record values:** Preserve conflict and require review.
- **Missing course record:** Do not interpret as failure.
- **Record correction required:** Do not edit the record in-platform.

### Postconditions

- Student views only their authorized record.
- No official record is modified.

### Data requirements

- Student identifier
- Program/cohort
- Academic year
- Course history
- Course codes/names
- Credits
- Grades/statuses
- Earned credits
- Official GPA
- Study plan/bylaw context
- Record source/date
- Completeness/conflict status

### Business rules / constraints

- Own-record access only.
- Missing data must not be interpreted negatively.
- GPA must be used only as an official supplied value unless an approved calculation process exists.
- Relevant rules may include BR-001, BR-002, BR-023–BR-035, and BR-038–BR-039.

### Open questions / dependencies

- Official record source.
- Required fields.
- Official grade/status values.
- GPA source and calculation.
- Record-update frequency.
- Record-correction procedure.

### Classification

**Essential MVP supporting capability**

---

## STU-UC-05 — Define Proposed Course Selection and Target Semester

### Primary actor

Student

### Supporting actors

- Official course catalog
- Academic calendar or approved term definitions
- Official study plan
- Existing student record, if current registration data is available

### Goal / brief description

Define and validate a proposed course selection and target semester for later eligibility evaluation.

### Related functional requirements

- STU-FR-04
- STU-FR-01
- FR-03
- FR-05
- FR-07
- SR-02

### Preconditions

- Student context is established.
- The use case does not require all student academic data to begin.

Target-semester validation depends on approved term definitions. Course-catalog validation depends on approved course/reference data.

### Trigger

- Student requests course eligibility guidance.
- Student changes the proposed course list or target semester.

### Main success flow

1. Student selects a target semester.
2. System validates the target semester against the official academic calendar or approved term definitions.
3. Student selects newly proposed courses.
4. System separates:
   - Existing registered courses
   - Newly proposed courses
   - Withdrawn courses
   - Historical passed/failed courses
5. Retrieve official course codes/names and credit hours.
6. Validate proposed course codes against the approved course catalog.
7. Display the normalized proposed selection and relevant warnings.

This use case does not calculate or evaluate the proposed semester load.

### Alternative flows

- **Existing registered-course data unavailable:** Show the available selection but do not calculate a complete load.
- **Course offering unavailable:** Do not assume the course is offered.
- **Historical course selected:** Preserve historical status.
- **Previously withdrawn course selected:** Preserve withdrawal status.
- **Course appears in both existing and proposed lists:** Flag duplicate selection.

### Exception flows

- **Invalid/unsupported target semester:** Reject or require a valid official term.
- **Course code not found:** Mark unrecognized.
- **Course credit missing:** Mark insufficient data.
- **Course belongs to multiple plans:** Require applicable-plan context.
- **Official course/reference data unavailable:** Block only course operations requiring that data.
- **Term definitions unavailable:** Block only target-semester validation and operations requiring a valid term.

### Postconditions

- A validated proposed course selection exists, or the use case returns insufficient/inconsistent data.
- No actual registration occurs.
- Overall semester-load calculation is deferred to STU-UC-06.

### Data requirements

- Target semester
- Semester type
- Existing registered courses
- Existing registered-course credits
- Newly proposed courses
- Proposed course credit hours
- Withdrawn-course history
- Historical passed/failed courses
- Official academic calendar
- Official course catalog
- Applicable study plan, where required

### Business rules / constraints

- Existing registered courses must not be double-counted.
- Historical passed/failed courses are not current registered courses.
- Withdrawn courses are not newly proposed courses.
- Target term must be officially valid.
- Actual registration is excluded.

### Open questions / dependencies

- Official term source.
- Current registration data source.
- Course offering source.
- Course catalog and course-credit authority.

### Classification

**Essential MVP supporting capability**

---

## STU-UC-06 — Evaluate Individual Course Eligibility and Proposed Semester Load

### Primary actor

Student

### Supporting actors

- Deterministic eligibility engine
- Official student-record owner
- Academic reference owner
- External academic authority, if exception or human judgment is required

### Goal / brief description

Evaluate:

1. Individual course eligibility.
2. Overall proposed semester-load acceptability.

These outputs are independent and may be available separately.

### Related functional requirements

- STU-FR-05
- STU-FR-01
- STU-FR-03
- STU-FR-04
- FR-03
- FR-04
- FR-05
- FR-06
- SR-02
- SR-03
- STU-FR-07

### Preconditions

- Student context is verified.
- Student record is authorized.
- Proposed course selection is available.

Applicable bylaw, study-plan, and reference data are validated independently within each evaluation path.

### Trigger

- Student requests eligibility for one or more proposed courses.
- Student changes the proposed course selection, which initiates a new evaluation rather than modifying a previous result.
- An approved record correction is reflected in authoritative data and reevaluation is required.
- An approved rule/reference update requires reevaluation or staleness handling.

### Main success flow

#### Individual course eligibility

1. Validate the student context.
2. Validate each proposed course.
3. Identify the applicable bylaw and study plan.
4. Validate the target semester only if the selected course eligibility path requires it.
5. Evaluate approved prerequisites.
6. Evaluate passed/failed/repeat conditions.
7. Evaluate approved course or plan restrictions.
8. Produce course-level eligibility statuses.

Prerequisite checks require:

- Approved prerequisite mappings.
- Course-history data showing the required prior course status.
- Applicable program, cohort, study-plan, and bylaw context.

#### Overall proposed semester load

9. When required data and the official load formula are available:
   - Validate the target semester and semester type.
   - Identify existing registered-course load.
   - Add newly proposed courses once.
   - Evaluate the combined proposed load.
10. Produce an overall load status.

GPA-based load rules require, only where applicable:

- The official GPA value required by the rule.
- The applicable GPA type.
- The applicable semester type.
- The official GPA boundary or rounding rule.

Overall semester-load evaluation requires:

- Existing registered-course data.
- Newly proposed-course data.
- Course credit values.
- Valid target semester and semester type.
- Official load formula.
- Applicable GPA-based load rule.
- Any approved exception or human-review condition.

#### Combined result

11. Display individual course eligibility and overall load separately.
12. Preserve rule, plan, record, and reference versions.
13. Preserve the evaluation timestamp.
14. Mark advisory status.

### Alternative flows

- **Individual course result available; load unavailable:** Return individual course results and insufficient-data status for load.
- **Load result available; course result unavailable:** Return load result and insufficient-data status for course eligibility.
- **Target semester missing or invalid:** Block only evaluation outputs that require a valid target semester.
- **Proposed courses change:** Initiate a new evaluation.
- **Approved correction is reflected:** Reevaluate only after authoritative data is updated.
- **Approved rule/reference update occurs:** Reevaluate or mark prior result stale according to an approved policy.

### Exception flows

- **Missing course history:** Do not assume pass or failure.
- **Missing prerequisite mapping:** Do not evaluate prerequisites.
- **Missing GPA:** Do not block a prerequisite evaluation that does not require GPA.
- **Missing GPA:** Block or mark incomplete only the GPA-dependent load rule.
- **Missing current-registration data:** Do not calculate a complete load.
- **Missing official load formula:** Do not invent a formula.
- **Missing or invalid target semester:** Block only evaluation outputs that require target-semester validation.
- **Course not in plan:** Return review status.
- **Ambiguous/unapproved rule:** Return human-review status.
- **Council exception required:** Do not approve automatically.
- **Conflicting data:** Return inconsistent-data status.

### Postconditions

- Individual course result and/or overall load result exists.
- The result is advisory.
- Traceability metadata is preserved.
- No registration occurs.
- Previous results remain traceable subject to approved retention.

### Data requirements

#### For prerequisite/course eligibility checks

- Student program/cohort
- Applicable study plan/bylaw
- Proposed course
- Approved prerequisite mapping
- Historical course statuses
- Relevant course/plan restrictions
- Target semester, where required

#### For GPA-based rules

- Official GPA value required by the rule
- Applicable GPA type
- GPA as-of date
- Applicable semester type
- Approved GPA boundary/rounding rule

#### For overall proposed semester-load evaluation

- Existing registered courses
- Newly proposed courses
- Course credit values
- Valid target semester
- Current/target semester type
- Official load formula
- Applicable GPA-based load rule, if required
- Approved exception/human-review condition, if applicable

#### Common traceability data

- Applicable bylaw/study-plan/reference versions
- Student-record snapshot/update date
- Evaluation timestamp
- Result traceability metadata

### Business rules / constraints

- Deterministic rules engine required.
- LLM must not calculate eligibility.
- BR-004–BR-012 are relevant subject to source and approval status.
- BR-030 is not a direct eligibility rule without validated study-plan restrictions.
- BR-033 remains unresolved.
- BR-006 and BR-012 require human approval.
- BR-034–BR-036 are relevant only after approved definitions and mappings.
- Individual course eligibility and overall load remain independent outputs.
- Missing data must not be interpreted negatively.

### Open questions / dependencies

- Approved execution-ready rules.
- Course-prerequisite mappings.
- GPA source/calculation.
- Official load formula.
- Course/plan restrictions.
- Exception procedure.
- Re-evaluation permissions.
- Exact staleness policy.
- Retention policy for previous results.
- Official target-semester source and validation rules.

### Classification

**Essential MVP**, implementation conditional on approved rules and data.

---

## STU-UC-07 — Understand Eligibility Guidance and Supporting Evidence

### Primary actor

Student

### Supporting actors

- Deterministic eligibility engine
- Approved academic-source repository
- External academic authority, if human review is required

### Goal / brief description

Understand an existing deterministic eligibility result, its reasons, sources, limitations, and advisory boundary.

### Related functional requirements

- STU-FR-06
- STU-FR-05
- FR-02
- FR-03
- FR-04
- FR-06
- SR-01
- SR-03
- STU-FR-07

### Preconditions

- An existing deterministic evaluation result exists.

During execution, the system validates:

- Applicable source references.
- Rule/version traceability.
- Study-plan/reference versions.
- Student-record snapshot/update date.
- Evaluation timestamp.

Incomplete traceability produces an unverifiable-result warning/status rather than inventing missing metadata.

### Trigger

- Eligibility evaluation completes.
- Student opens or requests explanation of an existing result.
- Student asks why a course is eligible or ineligible.

### Main success flow

1. Retrieve the existing deterministic result.
2. Validate available traceability metadata.
3. Explain:
   - Individual course status
   - Overall load status, if available
   - Requirement-by-requirement reasoning
   - Applied source
   - Rule version
   - Study-plan/reference version
   - Student-record snapshot/update date
   - Evaluation timestamp
4. Preserve official course codes/names.
5. Display advisory status.
6. State that actual registration is separate.
7. Show missing-data or human-review limitations.

### Alternative flows

- **Only course result exists:** Explain the available result.
- **Only load result exists:** Explain the available result.
- **Multiple sources apply:** Display all applicable sources.
- **Historical result:** Explain the versions used and whether it may be stale.

### Exception flows

- **No existing deterministic result:** Do not create an eligibility conclusion.
- **Traceability metadata incomplete:** Show an unverifiable-result warning/status.
- **Source reference incomplete:** Do not invent missing source information.
- **Result may be stale:** State that staleness cannot be determined without an approved policy.
- **Approved staleness trigger exists:** Follow the approved policy and require reevaluation.
- **Rule ambiguous:** Direct to an existing university procedure.
- **LLM cannot ground explanation:** Return unsupported explanation status.

### Postconditions

- Student receives an Arabic explanation of an existing deterministic result.
- The result is not recalculated or modified.
- Advisory and actual-registration boundaries are clear.

### Data requirements

- Existing individual course result
- Existing overall load result
- Applied rule IDs/versions
- Study-plan/reference versions
- Bylaw version
- Student-record snapshot/update date
- Evaluation timestamp
- Source references
- Missing/conflicting-data status
- Advisory-status label

### Business rules / constraints

- LLM explains an existing result only.
- LLM may not recalculate, modify, approve, or override eligibility.
- Individual course eligibility and overall load remain separate.
- No official registration decision is produced.
- Missing traceability metadata produces a warning/status, not invented information.
- The platform must not independently determine or enforce staleness while no approved policy exists.

### Open questions / dependencies

- Result staleness policy.
- Source-citation format.
- Arabic terminology.
- Status labels.
- Reference-update impact.
- Previous-result retention policy.
- Approved reevaluation triggers.

### Classification

**Essential MVP**

---

## STU-UC-08 — Use an Existing University Procedure for an Unresolved Issue

### Primary actor

Student

### Supporting actors

- Existing university procedure
- Student Affairs or record owner
- Academic authority or designated interpreter
- Advisor, if an approved procedure assigns responsibility

### Goal / brief description

Direct the student to an existing university procedure when the platform cannot resolve an academic question, eligibility issue, or record discrepancy.

### Related functional requirements

- STU-FR-07
- FR-06
- SR-02
- SR-03
- STU-FR-02
- STU-FR-03
- STU-FR-05
- STU-FR-06

### Preconditions

- The issue is identified as unresolved.
- Relevant context is available.
- An approved existing university procedure or contact is officially confirmed.

### Trigger

- Unsupported or conflicting source.
- Missing or conflicting student data.
- Record discrepancy.
- Ambiguous or unapproved rule.
- Exception or council decision required.
- Formal academic interpretation required.

### Main success flow

1. System identifies the issue category.
2. System explains why the platform cannot determine the result.
3. System preserves:
   - Student context
   - Relevant course/rule
   - Applicable source
   - Missing/conflicting evidence
   - Record source/date
4. System displays the officially confirmed university procedure or contact.
5. No in-platform case is created.

### Alternative flows

- **Academic interpretation or eligibility review:** Direct to the appropriate academic authority.
- **Student-record discrepancy:** Direct to the approved record-correction procedure.
- **Missing record data:** Direct to the record owner or Student Affairs procedure.
- **Rule/reference conflict:** Direct to the designated academic authority.

### Exception flows

- **No approved procedure is known:** State that the route is unavailable.
- **External procedure is unknown:** Do not invent a contact or workflow.
- **Issue is outside scope:** Explain the limitation.
- **Case tracking requested:** Explain that Advising Case Management is outside MVP.

### Postconditions

- Student receives an officially confirmed procedure or explicit unavailable-route status.
- No in-platform case or request is created.
- No official decision is implied.

### Data requirements

- Issue category
- Student context
- Relevant course/rule
- Source document/version
- Missing/conflicting evidence
- Record source/date
- Official external procedure reference

### Business rules / constraints

- No case creation or tracking.
- No automatic data transmission unless officially approved.
- No automatic request submission.
- No automated exception or official decision.
- No automatic record correction.
- Advising Case Management remains excluded.

### Open questions / dependencies

- Exact university procedures.
- Responsible academic authority.
- Record-correction authority.
- Required evidence.
- Expected external response process.
- Whether any procedure is available in the MVP.

### Classification

**Conditional MVP**

The platform may display a procedure only if it is officially confirmed and available.

---

# 5. Use Case Relationships and Dependencies

| Use case | Dependencies | Produces input for |
|---|---|---|
| STU-UC-01 | Identity/account source and academic-context source | Personalized Q&A, record viewing, eligibility |
| STU-UC-02 | Approved academic sources; optional academic context | STU-UC-08 |
| STU-UC-03 | STU-UC-01; record access conditional on record-specific need | STU-UC-07/STU-UC-08 |
| STU-UC-04 | STU-UC-01; official student record | STU-UC-05/STU-UC-06 |
| STU-UC-05 | STU-UC-01; official course catalog; term definitions | STU-UC-06 |
| STU-UC-06 | STU-UC-01; STU-UC-04; STU-UC-05; approved rules/reference data | STU-UC-07 |
| STU-UC-07 | Existing deterministic result | STU-UC-08 |
| STU-UC-08 | Unsupported/unresolved issue | External university procedure |

STU-UC-01 is not a mandatory prerequisite for general Q&A.

---

# 6. Functional Requirement Traceability Matrix

| Use case | Project requirements |
|---|---|
| STU-UC-01 | STU-FR-01; FR-05; FR-07; SR-02; SR-03 |
| STU-UC-02 | STU-FR-02; FR-02; FR-05; SR-01 |
| STU-UC-03 | STU-FR-01; STU-FR-02; STU-FR-03; FR-02; FR-07; SR-02; SR-03 |
| STU-UC-04 | STU-FR-01; STU-FR-03; STU-FR-07; FR-01; FR-05; SR-02; SR-03 |
| STU-UC-05 | STU-FR-01; STU-FR-04; FR-03; FR-05; SR-02 |
| STU-UC-06 | STU-FR-01; STU-FR-03; STU-FR-04; STU-FR-05; FR-03; FR-04; FR-05; FR-06; SR-02; SR-03 |
| STU-UC-07 | STU-FR-06; FR-02; FR-03; FR-04; FR-06; SR-01; SR-03 |
| STU-UC-08 | STU-FR-07; FR-06 |

STU-FR-01 to STU-FR-07 are identifiers established in the prior Student Functional Requirements analysis. They are not separately listed in the inspected repository Markdown files, so they remain prior-analysis requirement identifiers rather than independently verified repository requirements.

---

# 7. MVP Classification

| Classification | Use cases |
|---|---|
| Essential MVP | STU-UC-01, STU-UC-02, STU-UC-04, STU-UC-05, STU-UC-06, STU-UC-07 |
| Conditional MVP | STU-UC-03, STU-UC-08 |
| Future Scope | None of the listed use cases requires Advising Case Management or full administrative modules |
| Excluded | STU-UC-EX-01, STU-UC-EX-02 |

---

# 8. Out-of-Scope Use Cases

## STU-UC-EX-01 — Register for a Course

**Exclusion rationale:** Actual course registration is outside the MVP.

The platform may provide advisory eligibility guidance but may not register the student.

## STU-UC-EX-02 — Create or Track an Advising Case

**Exclusion rationale:** Advising Case Management is outside the MVP.

The platform may direct the student to an existing university procedure but may not create, assign, track, close, or notify about a case.

---

# 9. Unresolved Questions and Dependencies

1. What is the official student-record source?
2. How is account-to-student linkage verified?
3. Is general Q&A available without authentication?
4. What is the official program/cohort/bylaw mapping?
5. What source-citation format is required?
6. Are page numbers always available?
7. What is the official course catalog and course-credit source?
8. What course prerequisites and restrictions are approved?
9. What is the official GPA source/calculation?
10. What is the official proposed-load calculation method?
11. What is the official academic-term source?
12. Which rules are approved for deterministic execution?
13. Which rules require human judgment?
14. What staleness policy applies to existing eligibility results?
15. What retention policy applies to previous results?
16. What external university procedure handles unresolved issues?
17. Who approves record corrections?
18. Who makes final academic decisions?
19. What is the official record-correction procedure?
20. What is the exact student-data privacy and access policy?

---

# 10. Analysis Findings

1. General Q&A does not require authentication or STU-UC-01.
2. Personalized Q&A requires verified identity, context, authorization, and record access only when record-specific information is needed.
3. STU-UC-05 defines and validates proposed selection and target semester; it does not calculate or evaluate overall load.
4. STU-UC-06 owns individual course eligibility and overall proposed-load evaluation.
5. Individual course eligibility and overall load are independent outputs.
6. Changing proposed courses creates a new evaluation rather than modifying a prior result.
7. Post-correction reevaluation requires an approved correction reflected in authoritative data.
8. Rule/reference updates require an approved reevaluation or staleness policy.
9. STU-UC-08 is Conditional MVP and must not assume any external procedure is available.
10. Missing data blocks only the operation that depends on it.
11. Missing GPA does not automatically block prerequisite evaluation.
12. LLM output may explain an existing deterministic result but may not calculate, modify, approve, or override eligibility.
13. Actual course registration and Advising Case Management remain excluded.
14. The Student use cases remain conditional on unresolved source, data, rule, permission, and authority dependencies.
