# Project Vision

## Document Status

- Status: Proposed — pending university approval
- Phase: Phase 1 — Product Analysis
- Last updated: 2026-12-27

## Purpose

The AI Academic Advisor Platform is a long-term academic information and guidance platform for the Faculty of Artificial Intelligence at Menoufia University.

The platform is intended to support students and authorized university users across the faculty's four academic programs:

1. Data Science
2. Machine Intelligence
3. Cybersecurity
4. Intelligent Systems

The platform is not a single-purpose chatbot or a replacement for official university decisions.

## Product Vision

The platform will provide trusted, explainable, and source-grounded academic information and guidance.

Its long-term direction is to:

- Make approved academic information easier to find.
- Explain applicable rules in the context of a student's program, cohort, and academic year.
- Help students understand course eligibility requirements.
- Preserve source traceability and regulation versions.
- Support authorized university staff with reliable records and controlled human review.
- Separate advisory guidance from final academic decisions.

## Confirmed MVP Scope

The MVP is limited to two core capabilities.

### A. Academic Information and Regulation Q&A

- Students can ask questions about official academic bylaws.
- Answers may cover academic regulations, study plans, programs, courses, credit hours, prerequisites, and other information supported by official documents.
- Answers must be grounded in approved source documents.
- Answers must include source references and page numbers whenever possible.
- The system must not invent an answer when information is missing, ambiguous, conflicting, or unsupported.

### B. Course Eligibility and Registration Guidance

- Students can view their own academic records.
- The system identifies which courses appear eligible for registration.
- Eligibility is checked against the requirements of each individual course.
- Available approved inputs include prerequisites, previously passed courses, failed courses, GPA, credit-hour limits, and applicable academic regulations.
- Each course result explains why it is eligible or ineligible.
- Missing or inconsistent student data produces an insufficient-data or review status.
- This capability provides eligibility guidance only.
- Actual course registration is separate and is not included in the MVP.

## MVP Principles

- Official university documents are the source of truth.
- Results must preserve program, cohort, academic-year, study-plan, and regulation-version context.
- Unsupported, ambiguous, or conflicting information must not be presented as a definitive answer.
- Eligibility results are advisory unless the university explicitly authorizes a final decision.
- Human review is required for unresolved academic questions, exceptions, and record corrections.
- Student privacy and least-privilege access are required.
- The four programs may have different plans, requirements, and applicable regulation versions.

## Future Scope

The following capabilities are preserved for future analysis and approval:

- Advising case management
- Complaints and requests
- Case assignment and routing
- Case status tracking and follow-up
- Internal advisor notes
- Case-update notifications
- Full administrative dashboards and reporting
- Direct platform data import and correction
- Final automated eligibility decisions
- Automated exceptions or overrides
- Actual course registration

These items are not MVP requirements.

## Success Direction

The university must approve measurable pilot success criteria. Possible measures include:

- Valid source citations
- Correct handling of unsupported or ambiguous questions
- Expert-validated answer accuracy
- Correct eligibility explanations for approved test cases
- Correct insufficient-data behavior
- Student task completion
- Advisor and Student Affairs review efficiency
- Access-control validation

## Related Documents

- [Stakeholder Analysis](STAKEHOLDER_ANALYSIS.md)
- [User Workflows](USER_WORKFLOWS.md)
- [Product Requirements](PRODUCT_REQUIREMENTS.md)
- [Business Rules](BUSINESS_RULES.md)
- [Open Questions](OPEN_QUESTIONS.md)
