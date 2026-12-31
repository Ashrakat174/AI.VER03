# Open Questions and Assumptions

## Document Status

- Status: Active — university decisions required
- Phase: Phase 1 — Product Analysis
- Last updated: 2026-12-27

This document records unresolved decisions and assumptions. It does not approve a requirement or university procedure.

## Confirmed Scope

The following scope is confirmed for analysis:

- The platform serves the Faculty of Artificial Intelligence at Menoufia University.
- The four programs are:
  - Data Science
  - Machine Intelligence
  - Cybersecurity
  - Intelligent Systems
- The MVP contains two core capabilities:
  - Academic Information and Regulation Q&A
  - Course Eligibility and Registration Guidance
- Eligibility guidance is separate from actual course registration.
- Advising case management and related notifications are future scope.

## Assumptions Requiring Confirmation

- Official academic bylaws will be supplied by the university.
- The university will identify authoritative sources and document hierarchy.
- Program-, cohort-, and academic-year applicability will be supplied.
- Approved course catalogs and study plans will be supplied.
- Authorized student records will be available for the MVP.
- The university will define the minimum required student-record fields.
- Eligibility guidance will remain advisory.
- The university will define the approved human-review route.
- The university will define advisor student-access scope.
- The university will define Student Affairs and Faculty Administrator authority.
- The university will define privacy, retention, and audit requirements.

These assumptions must not become requirements without approval.

## Product Scope Questions

1. Is the MVP limited to the two confirmed capabilities?
2. Which program is the first pilot, or will all four programs begin together?
3. Which cohort and academic year are included in the pilot?
4. Is the MVP intended for all students in the selected scope?
5. Is eligibility guidance strictly advisory?
6. Must the platform show course details in addition to eligibility guidance?
7. Is actual registration explicitly excluded from the MVP?

## Academic Source Questions

1. Which documents are the official academic bylaws?
2. Which document is authoritative if documents conflict?
3. How are documents separated by program, cohort, and academic year?
4. Which documents contain course, prerequisite, credit-hour, and GPA rules?
5. Which regulation versions apply to which cohorts?
6. How are superseded documents retained?
7. Who may publish or withdraw a document?
8. Who may provide an official interpretation?
9. What is the required source citation format?
10. Are page numbers always available?

## Eligibility Rule Questions

1. Which requirements determine eligibility for an individual course?
2. How are prerequisites and co-requisites represented?
3. How are previously passed and failed courses handled?
4. How is GPA calculated and which GPA type applies?
5. Which credit-hour limits apply?
6. Are limits based on semester, academic year, student status, or another factor?
7. How are repeated courses handled?
8. How are withdrawals handled?
9. Are exceptions or overrides included in the MVP?
10. What status is returned for missing or inconsistent data?
11. Which rule or data gaps require human review?
12. Who may make a final eligibility decision?

## Student Record Questions

1. What is the official source of student academic records?
2. Which fields are required for eligibility guidance?
3. How are student identities linked?
4. What are the official grade and status values?
5. How are course completions and failures represented?
6. How is GPA calculated?
7. What historical data is available?
8. How are record discrepancies corrected?
9. Who approves record corrections?
10. Which student data is sensitive or restricted?

## Role and Access Questions

1. Which students may an advisor access?
2. Is advisor access assigned by program, cohort, student group, or another rule?
3. Can advisors view all records in a program?
4. What is the exact Student Affairs role?
5. What can Student Affairs edit or approve?
6. What can Faculty Administrators publish or configure?
7. Is SSO or institutional identity management available?
8. Are temporary or delegated roles required?
9. What is the approved access-review process?

## Data Readiness Questions

1. What Excel or data formats are currently used?
2. Which fields are mandatory?
3. How are duplicate student records identified?
4. How are partial imports handled?
5. Who approves a record for use?
6. Is a direct platform import or validation workflow required for the MVP?
7. How frequently will records change?

## Human Review Questions

1. What is the approved route for an unsupported Q&A question?
2. What is the approved route for a record discrepancy?
3. Who reviews an ambiguous regulation?
4. Who reviews an eligibility result with missing data?
5. What is the expected response process?
6. What evidence is required for a formal decision?

## Privacy and Operations Questions

1. What retention periods apply?
2. What audit logs are required?
3. Which reports or exports are required?
4. What availability or support model is required?
5. Which incidents require escalation?
6. Who owns the platform after launch?

## Decision Log

No decisions are recorded here. Confirmed decisions should be recorded in `docs/decisions/` and linked from the relevant analysis document.
