# Requirements Validation Strategy

## 1. Document Purpose and Scope

### Purpose

This document defines the method for validating the requirements of the AI Academic Advisor Platform before acceptance criteria are written.

The strategy applies to requirements in the current project analysis and to later requirements that are traceable to approved evidence. It does not approve university policy, grant permissions, approve academic rules, authorize implementation, or replace formal university acceptance.

### Scope

The platform analysis covers the Faculty of Artificial Intelligence at Menoufia University and all four programs:

- Data Science
- Machine Intelligence
- Cybersecurity
- Intelligent Systems

The MVP scope under analysis includes:

1. Arabic academic Q&A grounded in approved official sources.
2. Student academic-record access.
3. Deterministic, advisory course eligibility guidance.
4. Proposed semester-load evaluation.
5. Explanation of existing evaluation results and supporting evidence.

The following remain outside the MVP:

- Actual course registration.
- Advising Case Management.
- Automated final eligibility decisions.
- Automated academic exceptions or overrides.
- Automatic student-record correction or publication.

The LLM may explain approved evidence and existing deterministic results. It may not calculate eligibility or make academic decisions. Automated evaluation may use only business rules explicitly approved for automated execution.

### Validation terminology

- **Project-analysis validation** confirms whether a requirement is complete, clear, consistent, feasible, verifiable, traceable, and correctly bounded for further analysis.
- **University approval** is a separate formal decision concerning policy, authority, permissions, data, procedure, or requirement adoption.
- **Implementation readiness** is a separate determination that approved requirements, dependencies, evidence, and acceptance conditions are sufficient for implementation.

Validation for analysis does not equal formal university approval or authorization for implementation.

---

## 2. Validation Objectives

Each requirement will be checked for:

1. **Completeness**
   - Required inputs, outputs, users, constraints, exceptions, and dependencies are identified.
   - Missing context is not hidden by assumptions.

2. **Clarity and unambiguity**
   - One requirement has one observable meaning.
   - Undefined terms, pronouns, and ambiguous states are identified.
   - Academic and operational terms are not invented where the university has not defined them.

3. **Consistency**
   - The requirement agrees with the product scope, workflows, use cases, business rules, and related requirements.
   - Conflicting statements are preserved and reported rather than silently reconciled.

4. **Feasibility and dependencies**
   - Required data, source evidence, permissions, authorities, integrations, and university procedures are identified.
   - External dependencies and unresolved decisions are separated from the requirement itself.

5. **Verifiability and testability**
   - The requirement can produce an observable result or a clear negative/exception outcome.
   - Missing, invalid, conflicting, unauthorized, unavailable, or ambiguous data is addressed.
   - Unsupported expected outcomes are not fabricated.

6. **Traceability**
   - The requirement links to its source document, relevant section, use case, and related business rule when applicable.
   - Role-specific identifiers are distinguished from independently established repository requirements.

7. **Scope and priority alignment**
   - The requirement is classified as MVP, conditional, deferred, or out of scope.
   - The classification agrees with the project scope and use-case classification.

8. **Authority, permissions, and data governance**
   - The requirement identifies who may view, provide, change, approve, publish, interpret, or decide.
   - Administrative authority is not merged with academic approval authority.
   - Sensitive data, audit, source provenance, and record history requirements are stated without assuming unapproved permissions.

---

## 3. Documents and Evidence to Be Reviewed

The validation baseline will use the following current documents as the evidence set:

| Document | Current evidence role |
|---|---|
| `docs/analysis/REQUIREMENTS_BASELINE.md` | Consolidated requirements baseline, status model, and unresolved dependencies. |
| `docs/analysis/PRODUCT_REQUIREMENTS.md` | General FR/SR/NFR identifiers and proposed requirement areas. |
| `docs/analysis/PROJECT_VISION.md` | Product scope, MVP direction, principles, exclusions, and success direction. |
| `docs/analysis/USER_WORKFLOWS.md` | Role workflows, scope boundaries, result statuses, and human-review boundaries. |
| `docs/analysis/OPEN_QUESTIONS.md` | Unresolved policy, authority, data, access, and operational decisions. |
| `docs/analysis/BUSINESS_RULES.md` | Draft discovery evidence for selected bylaw articles; not approved automated-execution rules. |
| `docs/analysis/SYSTEM_LEVEL_USE_CASE_ANALYSIS.md` | Unified system boundary, actors, use-case inventory, relationships, traceability, and open issues. |
| `docs/analysis/STUDENT_USE_CASE_ANALYSIS.md` | Student use cases STU-UC-01 to STU-UC-08. |
| `docs/analysis/ACADEMIC_ADVISOR_USE_CASE_ANALYSIS.md` | Advisor use cases ADV-UC-01 to ADV-UC-07. |
| `docs/analysis/STUDENT_AFFAIRS_STAFF_USE_CASE_ANALYSIS.md` | Student Affairs use cases STAFF-UC-01 to STAFF-UC-07. |
| `docs/analysis/FACULTY_ADMINISTRATOR_USE_CASE_ANALYSIS.md` | Faculty Administrator use cases FA-UC-01 to FA-UC-07. |

The validation baseline must use the latest explicitly identified and reviewed repository version of each required document. Before validation begins, the reviewer must verify the exact file path, document status, and version or last-update metadata. If multiple versions exist or the current version cannot be established, the ambiguity must be recorded rather than resolved by assumption.

### Evidence hierarchy

When documents disagree:

1. Record every relevant statement and its source.
2. Preserve the conflicting interpretations.
3. Classify the issue as a source conflict, requirement conflict, scope conflict, authority or permission conflict, data-definition conflict, terminology ambiguity, or unresolved external dependency.
4. Route it for university clarification.
5. Do not silently choose one statement or fabricate a reconciled rule.

The presence of a requirement in an analysis document does not constitute university approval.

---

## 4. Requirement Validation Dimensions

For every requirement, validation will record:

| Dimension | Questions to answer |
|---|---|
| Completeness | Are the actor, action, object, context, inputs, outputs, exceptions, and dependencies stated? |
| Clarity | Is the wording singular and unambiguous? Are all terms defined or clearly linked to evidence? |
| Consistency | Does it agree with scope, workflows, use cases, business rules, and other requirements? |
| Feasibility | Is the evidence, data, permission, authority, and process available or explicitly conditional? |
| Verifiability | Can an expected outcome or negative outcome be observed without inventing an unsupported rule? |
| Traceability | Can the requirement be linked to source evidence, use cases, and business rules? |
| Scope | Is it MVP, conditional, deferred, or out of scope? |
| Priority | Is it essential, supporting, conditional, or deferred according to current analysis? |
| Authority | Which designated authority owns, approves, interprets, publishes, or decides? |
| Permission | Which role may view, provide, edit, approve, or execute? |
| Data governance | Which source, version, record date, audit trail, privacy rule, or quality status applies? |

Where a dimension cannot be verified, the requirement is marked as not verifiable or blocked rather than given an assumed result.

---

## 5. Validation Workflow

### Step 1 — Register the requirement

Record:

- Requirement ID, or mark the ID as unavailable.
- Requirement statement.
- Source document and relevant section.
- Related use cases.
- Related business rule, if applicable.
- Current scope and priority classification.

No missing identifier or source reference will be invented.

### Step 2 — Establish evidence

Review the cited source and related use-case/workflow evidence. Distinguish:

- Direct evidence.
- Proposed interpretation.
- Conditional dependency.
- Unresolved university decision.
- Unsupported assumption.

### Step 3 — Perform validation checks

Apply the validation dimensions in Section 4. Test for:

- Missing or undefined terms.
- Conflicting scope or role permissions.
- Missing authority or approval.
- Missing data or source versions.
- Unsupported academic rules.
- Missing negative and exception scenarios.
- Conflicts with exclusions or MVP boundaries.
- Dependencies that block testability.

### Step 4 — Record issues

For each issue, record:

- The exact requirement text.
- Each conflicting or missing evidence statement.
- The source document and section.
- The issue type.
- Required clarification or evidence.
- The affected use cases and business rules.
- The impact on scope or testability.

### Step 5 — Assign a validation outcome

Use the status model in Section 6. Validation status is recorded separately from university approval status and implementation readiness.

### Step 6 — Resolve or escalate

Resolution is allowed only through:

- Clarifying evidence.
- University decision.
- Approved correction to a source document.
- Explicitly documented scope or dependency change.

A reviewer must not resolve an academic, authority, permission, or procedure question by assumption.

### Step 7 — Prepare for acceptance criteria

Only requirements with a usable validation outcome proceed to acceptance-criteria preparation. Requirements that are unresolved, blocked, inconsistent, or out of scope are not converted into fabricated acceptance conditions.

---

## 6. Validation Status Model

| Status | Meaning |
|---|---|
| **Validated for analysis** | The requirement is sufficiently complete, clear, consistent, traceable, and testable for further analysis. Any non-blocking assumptions or dependencies are explicitly documented. No unresolved issue that prevents reliable interpretation or acceptance-criteria preparation remains. This does not imply formal university approval or implementation authorization. |
| **Needs clarification** | The requirement has identifiable ambiguity, missing definition, or unclear expected behavior. |
| **Inconsistent** | The requirement conflicts with another requirement, workflow, use case, scope boundary, or authority statement. |
| **Not verifiable yet** | The requirement lacks observable outcomes or approved evidence needed to define testable acceptance conditions. |
| **Blocked by an external dependency** | Validation cannot be completed reliably until a required external input, such as university approval, official data, authority assignment, source evidence, permission, or an approved procedure, is provided. |
| **Out of scope** | The requirement is excluded from the current MVP or platform scope and will not proceed to acceptance-criteria preparation. |
| **Pending university approval** | The requirement or its authority/policy basis requires a formal university decision. |

Additional status fields must also be recorded:

- **University approval status:** approved, proposed, pending, unresolved, or not applicable.
- **Implementation readiness:** ready, conditional, blocked, or not assessed.

These fields must not be inferred from the validation status.

---

## 7. Evidence and Traceability Requirements

For each requirement, validation evidence must record:

1. **Requirement ID**
2. **Requirement statement**
3. **Source document and relevant section**
4. **Related use case**
5. **Related business rule, if applicable**
6. **Validation checks performed**
7. **Identified issues**
8. **External dependencies**
9. **Validation outcome**
10. **Reviewer notes**

### Traceability rules

- Use exact existing identifiers only.
- Do not invent missing FR, SR, NFR, use-case, or business-rule identifiers.
- Mark a source reference as unavailable or not independently verified when it cannot be found.
- Distinguish general project identifiers such as FR/SR/NFR from role-specific identifiers such as STU-FR, ADV-FR, STAFF-FR, and FA-FR.
- Role-specific FR identifiers must be traced to their corresponding role-specific Functional Requirements Analysis reports when those reports are available. If an identifier is found only as a reference in another document, its full description must be treated as unverified until the authoritative report is located and reviewed.
- Link to business rules only when the rule is directly related and correctly supported.
- Draft or ambiguous business rules must not be presented as approved automated-execution rules.
- Preserve source version, applicable program/cohort context, and record-date metadata when supplied.
- Record unresolved authority and approval questions as dependencies, not assumptions.

### Traceability minimum

A requirement is sufficiently traceable for analysis only when:

- Its source can be located.
- Its affected use cases are identified.
- Its scope and status are recorded.
- Conflicts and dependencies are visible.
- Missing evidence is explicitly identified.

A complete one-to-one mapping is not assumed where repository evidence is incomplete.

---

## 8. Acceptance Criteria Preparation Rules

Acceptance criteria will be prepared only after requirements validation is sufficiently complete.

They must:

- Be specific and observable.
- Be testable.
- Describe a clear expected outcome.
- Be supported by the validated requirement and its cited sources.
- Include relevant negative and exception scenarios.
- Explicitly cover missing, invalid, conflicting, unauthorized, unavailable, and ambiguous data where relevant.
- Preserve advisory versus official-decision boundaries.
- Preserve deterministic eligibility boundaries.
- Keep the LLM limited to explaining approved evidence and existing deterministic results.
- Avoid dependence on unapproved technical implementation choices.
- Use Given / When / Then where it improves clarity.
- Use another structured format where Given / When / Then is less clear.
- Not invent numerical thresholds, performance targets, academic rules, or expected outcomes that lack approved evidence.
- Identify unresolved university decisions as dependencies instead of fabricating acceptance conditions.

### Negative and exception coverage

Acceptance criteria preparation must consider, as applicable:

- Missing required data.
- Invalid or duplicate data.
- Conflicting sources or record values.
- Unauthorized access.
- Missing applicable program, cohort, study-plan, or regulation version.
- Ambiguous or unsupported evidence.
- Source or record unavailability.
- Human-review or external-procedure handoff.
- Advisory-result labeling.
- Preservation of source, rule, and record context.
- Actual registration exclusion.
- Advising Case Management exclusion.

This strategy does not create any acceptance criteria.

---

## 9. Validation Responsibilities and Authority Boundaries

The project may assign review roles for workflow purposes, but this strategy does not invent stakeholder names or institutional responsibilities.

### Project-analysis review responsibilities

Project-analysis reviewers are responsible for:

- Checking completeness and internal consistency.
- Confirming traceability to repository evidence.
- Identifying missing, conflicting, or ambiguous statements.
- Recording external dependencies.
- Keeping scope and exclusions visible.
- Escalating unresolved academic and governance decisions.

### University authority boundaries

Formal decisions concerning the following remain with designated university authorities:

- Academic rules and interpretations.
- Regulation, bylaw, study-plan, course-catalog, and academic-calendar ownership.
- Program/cohort applicability.
- Student-record ownership and correction approval.
- Eligibility decision authority.
- Academic exception and override authority.
- Source approval and publication.
- Role permissions and student-access scope.
- Privacy, retention, audit, and operational procedures.
- General Q&A authentication policy.

The following must not be inferred from a validation role:

- Authority to approve academic rules.
- Authority to publish academic references.
- Authority to correct official records.
- Authority to make final academic decisions.
- Authority to approve exceptions.
- Authority to authorize role access.

Validation for analysis must not be represented as formal university acceptance.

---

## 10. Known Risks and Ambiguities

### General Q&A authentication

- `STUDENT_USE_CASE_ANALYSIS.md` states that general Q&A does not require authentication or STU-UC-01.
- `REQUIREMENTS_BASELINE.md` records general Q&A as confirmed for analysis while requiring university approval of the authentication access policy.
- `OPEN_QUESTIONS.md` asks whether general Q&A is available without authentication.

**Clarification required:** Confirm the approved access model for general Q&A and whether account/session controls apply.

### Advisor initiation or rerun of eligibility evaluation

- Advisor use-case documents and the system-level analysis state that Advisors may retrieve existing deterministic results but may not initiate or rerun evaluation unless separately authorized.
- The exact permission is unresolved.

**Clarification required:** Preserve the current analysis boundary that Advisors review existing deterministic results and do not initiate or rerun evaluations by default. Confirm whether the university authorizes any additional initiation or rerun permission, its student-access scope, and the approved triggers.

### Student Affairs correction permissions

- Student Affairs use cases allow validation and discrepancy review.
- STAFF-UC-06 applies an already approved correction only under explicitly authorized conditions.
- Exact field-level edit authority, approval authority, self-approval, and direct import permissions remain unresolved.

**Clarification required:** Confirm the exact field-level permissions granted to Student Affairs Staff, the designated approval authority, whether self-approval is prohibited or permitted, the approved data-update mechanism, and whether direct platform import is included in the MVP. Applying a correction must remain limited to an already approved correction and explicitly authorized fields.

### Faculty Administrator reference authority

- Faculty Administrator use cases distinguish administrative context preparation from academic review, approval, and publication.
- FA-UC-06 coordinates the process and does not automatically confer academic approval or publication authority.
- The exact owner, approver, publisher, and authority remain unresolved.

**Clarification required:** Identify the designated academic owner, reviewer, approval authority, and publisher for each academic reference type. Confirm the Faculty Administrator's coordination responsibilities separately from any explicitly authorized approval or publication permissions.

### Missing and conflicting academic data

- Requirements require explicit insufficient-data or review handling.
- Missing data must not be interpreted as a failed course or academic decision.
- Conflicting or stale data must be flagged and routed for review.

**Clarification required:** Define approved status labels, required fields, staleness rules, conflict resolution, and the human-review route.

### Program, cohort, study-plan, and regulation versions

- The platform must preserve program and cohort context and distinguish historical versions.
- Official mappings and applicable versions are not established.

**Clarification required:** Provide authoritative program/cohort/year/semester/study-plan/regulation mappings and effective-date rules.

### Eligibility rules approved for automated execution

- `BUSINESS_RULES.md` contains draft discovery evidence for selected bylaw articles.
- It explicitly states that the rules are not approved for automated execution.
- Course-plan tables and course-specific prerequisites have not been extracted or validated.

**Clarification required:** Identify each rule approved for deterministic execution, its approved source, and its applicable context.

### GPA and proposed semester-load calculations

- GPA formula, denominator, rounding, grade/status treatment, and applicable GPA type remain unresolved.
- Proposed-load formula and applicable limits/conditions remain unresolved.
- `BUSINESS_RULES.md` records ambiguities and missing information.

**Clarification required:** Provide authoritative formulas, inputs, rounding rules, exceptions, and source evidence.

### Human review and external escalation

- The platform must route unresolved questions and decisions to an approved university contact or procedure.
- The specific procedure, responsible authority, response process, and evidence requirements are unresolved.

**Clarification required:** Identify the approved human-review and external-escalation route for each issue category, including academic interpretation, eligibility exceptions, student-record discrepancies, and conflicting official sources. Define the responsible authority and the evidence required for each route.

### Role-specific functional requirement identifiers

- `REQUIREMENTS_BASELINE.md`, the system-level analysis, and role use-case documents reference STU-FR, ADV-FR, STAFF-FR, and FA-FR identifiers.
- Their full standalone descriptions are not independently stored in the inspected Markdown documents.

**Clarification required:** Locate or approve the authoritative descriptions for these identifiers, or clearly retain them as prior-analysis references without independent verification.

### Additional risks

- Result staleness and reevaluation after approved corrections or reference updates are unresolved.
- Source citation format and page-number availability are unresolved.
- Student-record source, schema, privacy, audit, retention, and export requirements are unresolved.
- Direct import or Excel import is not approved as an MVP method.
- Acceptance criteria cannot be finalized until critical evidence and authority dependencies are resolved.

---

## 11. Entry and Exit Conditions

### Entry conditions

The validation phase may begin when:

- The current requirements baseline and supporting documents are available.
- The requirement has an identifiable statement or is explicitly recorded as unavailable.
- Existing source references can be located or marked unavailable.
- Current use-case and scope classifications are available.
- Conflicts and unresolved decisions are visible.

### Exit conditions

A requirement may exit validation when one of the following is true:

- It is marked **Validated for analysis** with complete traceability and no blocking dependency.
- It is marked **Out of scope** with an evidence-backed scope exclusion.
- It is marked **Pending university approval**, **Needs clarification**, **Inconsistent**, **Not verifiable yet**, or **Blocked by an external dependency** with a documented issue and required action.

The validation phase is complete only when:

- All requirements in scope have a validation outcome.
- Conflicts and dependencies are listed.
- Traceability gaps are recorded.
- The result is suitable for stakeholder review.
- No unresolved requirement is silently converted into an assumed acceptance condition.

---

## 12. Validation Outputs and Deliverables

The validation phase will produce:

- A requirement validation register.
- Requirement-to-source traceability records.
- Requirement-to-use-case traceability records.
- Requirement-to-business-rule traceability records where applicable.
- A list of ambiguous, inconsistent, unverified, blocked, and out-of-scope requirements.
- A dependency and university-decision list.
- Validation notes and reviewer notes.
- A readiness statement for acceptance-criteria preparation.

This strategy itself is a method document. It does not create acceptance criteria or implement technical validation.

---

## 13. Limitations and Open Dependencies

- The inspected documents establish analysis scope, not formal university approval.
- No university authority or permission is assigned by this strategy.
- No academic rule is approved for automated execution unless explicitly evidenced.
- No missing requirement ID or source reference will be invented.
- No numerical performance, availability, security, or retention target is established.
- No technology, architecture, database, API, or implementation choice is selected.
- Official regulation, course-plan, GPA, load, and record-source evidence remains incomplete or unresolved.
- General Q&A authentication, role permissions, correction authority, reference publication authority, human-review routes, and external procedures require university clarification.
- Stakeholder review is required before this strategy can be considered accepted for use.
