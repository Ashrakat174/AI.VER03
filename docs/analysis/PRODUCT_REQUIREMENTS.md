# Product Requirements

## Document Status

- Status: Proposed — pending university approval
- Phase: Phase 1 — Product Analysis
- Last updated: 2026-12-27

This document lists proposed requirement areas. It does not approve a requirement, policy, procedure, or technology.

## MVP Functional Requirements

### FR-01 — Student Academic Record View

- The system must allow a student to view their own authorized academic profile and record.
- The system must show the applicable program, cohort, academic year, and study-plan context when available.
- The system must show record source and update date when available.
- The system must warn when data is missing, stale, incomplete, or inconsistent.
- The system must not edit official records.

### FR-02 — Academic Information and Regulation Q&A

- The system must accept student questions about official academic bylaws and supported academic information.
- Answers must be grounded in approved source documents.
- Answers must include source references and page numbers whenever possible.
- Answers must identify the applicable regulation version and effective date when supplied.
- The system must return an explicit unsupported, ambiguous, or insufficient-evidence status when evidence is missing or conflicting.
- The system must not invent or infer a university rule.

### FR-03 — Course Eligibility Guidance

- The system must evaluate course eligibility for the student's own authorized record.
- Eligibility must be evaluated for each individual course.
- The system must consider available approved inputs for prerequisites, passed courses, failed courses, GPA, credit-hour limits, and applicable regulations.
- The system must explain why a course is eligible or ineligible.
- Missing or inconsistent data must produce an insufficient-data or review status.
- The system must not assume a missing requirement is satisfied or unsatisfied.

### FR-04 — Advisory Result Boundary

- Eligibility guidance must be clearly identified as advisory.
- The system must state that actual registration is a separate process.
- The system must not register a student.
- The system must not approve an exception or override.
- A final decision must remain with the university-authorized authority.

### FR-05 — Program and Cohort Context

- The system must preserve program-specific and cohort-specific context.
- The system must distinguish the four programs:
  - Data Science
  - Machine Intelligence
  - Cybersecurity
  - Intelligent Systems
- The system must not infer an applicable plan or regulation when context is uncertain.
- Historical regulation and study-plan versions must remain distinguishable.

### FR-06 — Human Review and Escalation

- The system must provide an approved route for unsupported questions and unresolved eligibility data.
- The system must identify when human review is required.
- The system must not create advising cases in the MVP unless separately approved.
- The system must preserve the context needed for a human reviewer.

### FR-07 — Role-Based Access

- The system must restrict access according to approved roles and scope.
- Students must access only their own authorized data.
- Advisors must access only explicitly authorized students.
- Student Affairs and Faculty Administrator access must follow university-approved authority.
- The system must deny unauthorized access.

## Supporting Requirements

### SR-01 — Source and Version Management

- Approved documents must have source metadata.
- Applicable program, cohort, academic year, regulation version, and effective date must be preserved when supplied.
- Superseded documents must remain distinguishable from active documents.
- Conflicting sources must be flagged for human review.

### SR-02 — Data Quality

- Required student fields must be identified by the university.
- Missing, invalid, duplicate, or conflicting values must be flagged.
- Record corrections must preserve source and change history.
- Data used for eligibility guidance must be approved for use.

### SR-03 — Auditability

- The system must preserve enough information to explain:
  - Which source was used
  - Which regulation version was applied
  - Which student record date was used
  - Which status was returned
- Access to sensitive student data must be auditable.

## Non-Functional Requirement Areas

### NFR-01 — Accuracy and Trust

- Answers and eligibility explanations must be reproducible from approved evidence.
- Source citations must be visible.
- Uncertainty and limitations must be explicit.
- Academic rules must not be invented.

### NFR-02 — Security and Privacy

- Least-privilege access is required.
- Student academic data must be protected.
- Authentication and session controls require university approval.
- Sensitive data access must be logged.
- Export and download behavior requires explicit approval.

### NFR-03 — Reliability

- Record and source failures must not produce a definitive result.
- Eligibility checks must preserve the exact context used.
- The system must recover safely from unavailable or incomplete data.

### NFR-04 — Usability and Accessibility

- Users must understand whether a result is final, advisory, or unresolved.
- Required languages and accessibility targets require university approval.
- A user must be able to identify missing context and required next steps.

### NFR-05 — Maintainability

- Regulation and study-plan versions must be separately identifiable.
- Source metadata and academic context must be maintainable.
- Requirements and academic rules must remain traceable to approved evidence.

### NFR-06 — Availability and Performance

- Availability targets, response-time targets, concurrency levels, and support hours require university approval.
- Performance requirements must be measured against approved pilot usage.

## Acceptance Expectations

Acceptance criteria must be approved for each requirement. At minimum, they should verify:

- Correct program and cohort context
- Correct source citation
- Correct handling of missing evidence
- Correct insufficient-data behavior
- Correct permission denial
- Correct separation of advisory guidance from registration
- Correct preservation of source and record dates
- Correct handling of conflicting or ambiguous rules

## Deferred Requirements

The following are future scope:

- Advising case management
- Complaints and requests
- Case assignment and status tracking
- Internal advisor notes
- Case-update notifications
- Actual course registration
- Final automated eligibility decisions
- Automated exceptions or overrides
- Full dashboards and reporting
- Direct platform data import and correction

## Related Documents

- [Project Vision](PROJECT_VISION.md)
- [Stakeholder Analysis](STAKEHOLDER_ANALYSIS.md)
- [User Workflows](USER_WORKFLOWS.md)
- [Business Rules](BUSINESS_RULES.md)
- [Open Questions](OPEN_QUESTIONS.md)
