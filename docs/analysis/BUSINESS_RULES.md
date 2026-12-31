# Business Rules — Academic Regulation Articles

## 1. Document Information and Source References

### Document status

- Status: Draft discovery — pending academic review
- Phase: Phase 1 — Business Rules Discovery
- Scope: Academic regulation articles in PDF pages 5–23 only
- Last updated: 2026-12-28

This document records explicit academic rules found in the supplied official bylaw. It does not approve a rule, provide a final university interpretation, or authorize implementation.

### Sources inspected

- Original DOCX: `docs/reference/AI_Bylaw.docx`
- Inspection PDF: `docs/reference/inspection/AI_Bylaw_inspection.pdf`
- PDF page count: 83
- Inspected PDF range: pages 5–23

PDF page numbers are PDF page numbers, not printed page numbers.

### Evidence handling

- Arabic excerpts are taken from the original DOCX XML where the PDF extraction was incomplete or visually uncertain.
- No course-specific prerequisite rule was derived from course names, course order, course-plan tables, or course descriptions.
- No academic rule was inferred from a missing or unclear source passage.
- The original DOCX was used as a cross-check for Arabic text, but it does not provide reliable page mapping.
- Exact PDF page mapping was established through PDF page extraction.

### Rule status meanings

- **Explicit:** directly stated in the inspected source.
- **Ambiguous:** the source wording or formula needs human academic interpretation.
- **Conditional:** the rule applies only when one or more stated conditions are met.

---

## 2. Extracted Business Rules

### BR-001 — Bachelor's credit-hour requirement

- **Status:** Explicit
- **Article:** Article 6 and Article 27
- **PDF pages:** 11 and 23
- **Rule statement:** A student must successfully complete 146 credit hours to obtain a bachelor's degree.
- **Arabic evidence:** `يشترط للحصول على درجة البكالوريوس في الذكاء الاصطناعي في أحد برامج الكلية اجتياز 146 ساعة معتمدة بنجاح`
- **Operational implication:** The advisor can compare a student's completed and approved credit hours with 146 when the university confirms which credits count and how completion is represented.
- **Missing information:** The exact treatment of repeated, withdrawn, transferred, exempted, or incomplete courses is not established by this excerpt.

### BR-002 — Four levels and eight regular semesters

- **Status:** Explicit
- **Article:** Article 6
- **PDF page:** 11
- **Rule statement:** The academic program is divided into four academic levels and is normally completed over eight regular semesters, with an optional intensive summer semester.
- **Arabic evidence:** `وذلك على مدى ثمانية فصول دراسية أساسية ... مقسمة إلى أربعة مستويات دراسية ويجوز أن يكون هناك فصل دراسي صيفي مكثف اختياري`
- **Operational implication:** The platform should preserve the student's level and regular-semester context, but must not assume that the student's actual progress follows the nominal eight-semester sequence.
- **Missing information:** The exact effect of an optional summer semester on progression or maximum study duration is not stated here.

### BR-003 — Course as the basic academic unit

- **Status:** Explicit
- **Article:** Article 16
- **PDF page:** 17
- **Rule statement:** The credit-hour system uses the academic course, not the academic year, as the basic unit.
- **Arabic evidence:** `يعتمد على أن الوحدة الأساسية هي المقرر الدراسي وليس السنة`
- **Operational implication:** Eligibility and progression checks should operate at course and credit-hour level rather than assuming year-based progression.
- **Missing information:** No additional information is required for this statement.

### BR-004 — Minimum regular-semester credit load

- **Status:** Explicit
- **Article:** Article 8
- **PDF page:** 12
- **Rule statement:** The minimum credit-hour load for a regular semester is 9 credit hours.
- **Arabic evidence:** `يكون الحد الأدنى للساعات المعتمدة للتسجيل في كل فصل دراسي أساسي (9) ساعات`
- **Operational implication:** A proposed regular-semester registration below 9 credit hours may require review unless an approved exception applies.
- **Missing information:** The source does not state whether the minimum is waived for a student's final semester or under another circumstance.

### BR-005 — Maximum regular-semester credit load

- **Status:** Explicit
- **Article:** Article 8
- **PDF page:** 12
- **Rule statement:** The maximum credit-hour load for a regular semester is 18 credit hours.
- **Arabic evidence:** `والحد الأقصى (18) ساعة`
- **Operational implication:** A proposed regular-semester registration above 18 credit hours should be flagged for review.
- **Missing information:** The source does not define all circumstances under which the council may grant an exception.

### BR-006 — Graduation-related regular-semester exception

- **Status:** Conditional
- **Article:** Article 8
- **PDF page:** 12
- **Rule statement:** The college council may authorize a student to exceed the minimum or maximum regular-semester load for graduation purposes, but the regular-semester load must not exceed 21 credit hours.
- **Arabic evidence:** `ويجوز لمجلس الكلية الترخيص بتجاوز الحد الأدنى والحد الأقصى للساعات المعتمدة للتسجيل لدواعي تخرج الطالب على ألا يزيد عدد الساعات في الفصل الدراسي الأساسي عن (21) ساعة`
- **Operational implication:** The platform should not automatically apply this exception. It should return a review status unless an approved council decision is available.
- **Missing information:** The exact graduation-purpose criteria and approval record are not stated.

### BR-007 — Maximum summer-semester credit load

- **Status:** Explicit
- **Article:** Article 8
- **PDF page:** 12
- **Rule statement:** The maximum registration load for a summer semester is 6 credit hours.
- **Arabic evidence:** `بينما يكون الحد الأقصى للتسجيل بالفصل الصيفي (6) ساعات`
- **Operational implication:** A proposed summer registration above 6 credit hours should be flagged for review.
- **Missing information:** The source does not state whether a summer exception exists.

### BR-008 — GPA 2 or higher: maximum 18 hours

- **Status:** Conditional
- **Article:** Article 8
- **PDF page:** 12
- **Rule statement:** At the beginning of a regular semester, a student with a cumulative GPA of 2 or higher has a maximum load of 18 credit hours.
- **Arabic evidence:** `الحد الأقصى للساعات المسجلة للطلاب الحاصلين على معدل تراكمي (GPA) في بداية الفصل الدراسي أعلى من أو يساوى 2 هو 18 ساعة معتمدة`
- **Operational implication:** The advisor should use the student's GPA at the beginning of the semester and the applicable semester type.
- **Missing information:** The exact definition of the GPA value and how it is rounded is not stated.

### BR-009 — GPA from 1 to below 2: maximum 15 hours

- **Status:** Conditional
- **Article:** Article 8
- **PDF page:** 12
- **Rule statement:** At the beginning of a regular semester, a student with a cumulative GPA of at least 1 and less than 2 has a maximum load of 15 credit hours.
- **Arabic evidence:** `الحد الأقصى للساعات المسجلة للطلاب الحاصلين على معدل تراكمي (GPA) في بداية الفصل الدراسي أعلى من أو يساوى 1 وأقل من 2 هو 15 ساعة معتمدة`
- **Operational implication:** The platform should classify the GPA range before applying the load limit.
- **Missing information:** The source does not state how a GPA exactly at a boundary is rounded.

### BR-010 — GPA below 1: maximum 12 hours

- **Status:** Conditional
- **Article:** Article 8
- **PDF page:** 12
- **Rule statement:** At the beginning of a regular semester, a student with a cumulative GPA below 1 has a maximum load of 12 credit hours.
- **Arabic evidence:** `الحد الأقصى للساعات المسجلة للطلاب الحاصلين على معدل تراكمي (GPA) في بداية الفصل الدراسي أقل من 1 هو 12 ساعة معتمدة`
- **Operational implication:** The platform should apply this limit only when the student's beginning-of-semester GPA is available and reliable.
- **Missing information:** The exact GPA rounding or treatment of missing GPA is not stated.

### BR-011 — Higher course requires successful prerequisites

- **Status:** Explicit
- **Article:** Article 8
- **PDF page:** 12
- **Rule statement:** A student may not register for a higher-level course unless the student has successfully completed its prerequisites.
- **Arabic evidence:** `ولا يتم تسجيل الطالب في مقرر أعلى إلا إذا نجح في متطلباته`
- **Operational implication:** The platform must use approved course-specific prerequisite rules. This article does not identify any course-specific prerequisites.
- **Missing information:** Course-specific prerequisite mappings require later validation against course-plan tables and course descriptions.

### BR-012 — Concurrent prerequisite requires council approval

- **Status:** Conditional
- **Article:** Article 8
- **PDF page:** 12
- **Rule statement:** A student may register for a higher course while taking a prerequisite in the same term only with approval from the relevant department council and the college council.
- **Arabic evidence:** `ويجوز بناءً على موافقة مجلس القسم المعني ومجلس الكلية التجاوز عن هذا الشرط إذا كان الطالب مسجلا في المتطلب في نفس الوقت`
- **Operational implication:** Concurrent registration is not automatic. The platform should require an approved decision before treating it as eligible.
- **Missing information:** The exact approval record, scope, and expiry are not stated.

### BR-013 — Withdrawal within the allowed period produces W

- **Status:** Conditional
- **Article:** Article 9
- **PDF pages:** 13–14
- **Rule statement:** A student may withdraw from a course during the defined period while remaining above the minimum semester load; the course is recorded as withdrawn (`W`) and is not treated as a failure.
- **Arabic evidence:** `يجوز للطالب بعد تسجيل المقررات التي اختارها أن ينسحب من مقرر أو أكثر (ولا ترد له الرسوم) ... وفي هذه الحالة لا يعد الطالب راسباً في المقررات التي انسحب منها ويحتسب له تقدير "منسحب" (W)`
- **Operational implication:** The platform should distinguish `W` from failure and verify the minimum-load condition.
- **Missing information:** The exact withdrawal period and the definition of the minimum-load condition are not specified in this excerpt.

### BR-014 — Late withdrawal without accepted excuse produces F

- **Status:** Conditional
- **Article:** Article 9
- **PDF pages:** 13–14
- **Rule statement:** Withdrawal after the defined period without an accepted force-majeure excuse results in a failing grade (`F`) for the withdrawn course.
- **Arabic evidence:** `إذا انسحب الطالب من مقرر أو أكثر بعد الفترة المحددة لذلك دون عذر قهري يقبله مجلس الكلية يحتسب له تقدير "راسب" (F)`
- **Operational implication:** The platform should not classify a late withdrawal as `W` unless an accepted excuse is recorded.
- **Missing information:** The accepted-excuse process and the exact withdrawal deadline are not stated.

### BR-015 — Accepted force-majeure withdrawal produces W

- **Status:** Conditional
- **Article:** Article 9
- **PDF page:** 14
- **Rule statement:** If a force-majeure excuse is accepted by the college council, the withdrawn course is recorded as `W`.
- **Arabic evidence:** `أما إذا تقدم بعذر قهري يقبله مجلس الكلية فيحتسب له تقدير "منسحب" (W)`
- **Operational implication:** The platform should require a recorded council acceptance before treating the withdrawal as `W`.
- **Missing information:** The evidence and approval workflow are not stated.

### BR-016 — Maximum eight withdrawals

- **Status:** Explicit
- **Article:** Article 9
- **PDF page:** 14
- **Rule statement:** A student may withdraw from at most eight courses during the study period; a withdrawal above this limit is treated as a failure (`F`).
- **Arabic evidence:** `للطالب أن ينسحب بحد أقصى ثماني مقررات خلال فترة الدراسة بالكلية وما يزيد عن هذا يعتبر "راسب" (F)`
- **Operational implication:** The platform should count recorded withdrawals and flag a ninth or later withdrawal for review.
- **Missing information:** The source does not define whether all withdrawal types count toward the limit.

### BR-017 — Minimum attendance for final-exam entry

- **Status:** Explicit
- **Article:** Article 10
- **PDF page:** 14
- **Rule statement:** A student must achieve at least 75% attendance in lectures, tutorials, and practical classes for each course to enter the final exam.
- **Arabic evidence:** `يتطلب دخول الطالب الامتحان النهائي تحقيق نسبة حضور لا تقل عن 75% من المحاضرات والتمارين والدروس العملية في كل مقرر دراسي`
- **Operational implication:** The advisor should flag a course as not meeting final-exam entry when attendance is below 75%, if attendance data is available.
- **Missing information:** The source does not define how attendance is calculated or rounded.

### BR-018 — Absence above 25% may cause exam exclusion and failure

- **Status:** Ambiguous
- **Article:** Article 10
- **PDF page:** 14
- **Rule statement:** Without an accepted excuse, absence above 25% may allow the college council to bar the student from the final exam; the student receives zero for the final exam and is recorded as failing (`F`).
- **Arabic evidence:** `إذا تجاوزت نسبة غياب الطالب – دون عذر مقبول – في أحد المقررات 25% يكون لمجلس الكلية الحق في حرمانه من دخول الامتحان النهائي بعد إنذاره`
- **Operational implication:** The platform should not automatically infer a final failure from absence alone. It should return a review status unless the council decision is recorded.
- **Missing information:** The source says the council has a right to bar the student, but it does not define the exact decision trigger or the required warning procedure.

### BR-019 — Accepted absence excuse produces W

- **Status:** Conditional
- **Article:** Article 10
- **PDF page:** 14
- **Rule statement:** If the student presents an accepted excuse for absence, the course is recorded as `W` and the student does not receive a refund of the course fees.
- **Arabic evidence:** `أما إذا تقدم الطالب بعذر يقبله مجلس الكلية يحتسب له تقدير "منسحب" (W) في المقرر الذي قدم عنه العذر مع عدم استرداد الطالب المصروفات`
- **Operational implication:** The platform should require a recorded accepted excuse before returning `W`.
- **Missing information:** The evidence and approval process are not stated.

### BR-020 — Missing the final exam without an accepted excuse

- **Status:** Explicit
- **Article:** Article 10
- **PDF page:** 14
- **Rule statement:** A student who misses the final exam without an accepted excuse receives zero for that exam and is recorded as failing (`F`) with an absence record.
- **Arabic evidence:** `الطالب الذي يتغيب عن الامتحان النهائي لأي مقرر – دون عذر مقبول – يعطي درجة "صفر" في ذلك الامتحان ويعتبر راسباً (F) ويسجل غياب`
- **Operational implication:** The platform should distinguish an absence-related failure from an ordinary failing grade when the record supports it.
- **Missing information:** The source does not state how the absence is represented in the student record.

### BR-021 — Accepted excuse for a missed final exam produces I

- **Status:** Conditional
- **Article:** Article 10
- **PDF pages:** 14–15
- **Rule statement:** If an accepted force-majeure excuse is submitted within one week of the final exam, the student receives `I` only if the student earned at least 60% of coursework marks and was not barred from the final exam.
- **Arabic evidence:** `إذا تقدم الطالب بعذر قهري يقبله مجلس الكلية عن عدم حضور الامتحان النهائي لأي مقرر خلال أسبوع من إجراء الامتحان يحتسب له تقدير "غير مكتمل" (I) ... بشرط أن يكون حاصلاً على 60% على الأقل من درجات الأعمال الفصلية، وألا يكون قد تم حرمانه`
- **Operational implication:** The platform should require an accepted excuse, the one-week timing, coursework marks of at least 60%, and a non-barred status before treating the result as `I`.
- **Missing information:** The approved evidence and the exact submission process are not stated.

### BR-022 — Completing an incomplete final exam

- **Status:** Conditional
- **Article:** Article 10
- **PDF page:** 15
- **Rule statement:** A student with `I` may take the final exam at the next opportunity when the course is offered. The final grade combines the final-exam result with prior coursework marks, and the student pays a re-examination fee.
- **Arabic evidence:** `يتاح للطالب الحاصل على تقدير "غير مكتمل" فرصة أداء الامتحان النهائي في أقرب فرصة يعرض فيها المقرر للتسجيل، وتحتسب الدرجة النهائية ... إضافة إلى الدرجة السابق الحصول عليها في الأعمال الفصلية مع دفع الطالب مصروفات إعادة الامتحان`
- **Operational implication:** The platform should preserve `I` until the next approved exam opportunity and should not assume an automatic final grade.
- **Missing information:** The exact fee amount and the approved scheduling process are not stated.

### BR-023 — Academic probation below GPA 2

- **Status:** Explicit
- **Article:** Article 12
- **PDF page:** 15
- **Rule statement:** A student whose cumulative GPA falls below 2 in any semester receives an academic warning and must raise the cumulative GPA to at least 2.
- **Arabic evidence:** `إذا انخفض المعدل التراكمي للطالب إلى أقل من 2 في أي فصل دراسي، يوجه له إنذار أكاديمي`
- **Operational implication:** The platform can flag a student as academically warned when a reliable cumulative GPA below 2 is available.
- **Missing information:** The source does not specify the warning notification process.

### BR-024 — Consecutive low-GPA dismissal thresholds

- **Status:** Ambiguous
- **Article:** Article 12
- **PDF pages:** 15–16
- **Rule statement:** A warned student may be dismissed after a stated number of consecutive semesters with a cumulative GPA below 2, using a table based on earned credit hours: 4 semesters for fewer than 33 hours, 6 semesters for fewer than 69 hours, 8 semesters for fewer than 105 hours, and 8 semesters at 105 hours or more.
- **Arabic evidence:** `إذا تكرر انخفاض معدله التراكمي عن (2) لفصول دراسية متتابعة بيانها بالجدول التالي وفقا لعدد الساعات الأكاديمية التي اجتازها الطالب`
- **Operational implication:** The platform should not automatically dismiss a student. It should return a review status and show the applicable table row, earned-hour band, and consecutive-semester count.
- **Missing information:** The source uses `معدل فصلي أقل من 2` in the table while the introduction refers to cumulative GPA, creating a terminology ambiguity.

### BR-025 — Maximum eight-year study period

- **Status:** Explicit
- **Article:** Article 12
- **PDF page:** 15
- **Rule statement:** A student who does not meet graduation requirements within eight years is subject to dismissal.
- **Arabic evidence:** `إذا لم يحقق الطالب شروط التخرج خلال الحد الأقصى للدراسة وهو ثماني سنوات`
- **Operational implication:** The platform should compare the student's study period with eight years only when the official start date and approved pauses are available.
- **Missing information:** The exact counting method for pauses, transfer periods, or summer semesters is not stated.

### BR-026 — Academic interruption

- **Status:** Explicit
- **Article:** Article 11
- **PDF page:** 15
- **Rule statement:** A student is considered interrupted if the student does not register in a semester or withdraws from all courses without an accepted excuse.
- **Arabic evidence:** `يعتبر الطالب منقطعاً عن الدراسة إذا لم يسجل في فصل دراسي أو انسحب من جميع مقررات الفصل الدراسي بدون عذر مقبول`
- **Operational implication:** The platform should identify interruption events from registration and withdrawal records.
- **Missing information:** The exact accepted-excuse process is not stated.

### BR-027 — Long interruption dismissal

- **Status:** Conditional
- **Article:** Article 12
- **PDF page:** 15
- **Rule statement:** A student may be dismissed after four consecutive main semesters or six nonconsecutive main semesters of interruption without an accepted excuse.
- **Arabic evidence:** `انقطع عن الدراسة لمدة أطول من أربع فصول دراسية رئيسية متتالية. أو ستة فصول دراسية رئيسية غير متتالية دون عذر يقبله مجلس القسم أو مجلس إدارة البرنامج ومجلس الكلية`
- **Operational implication:** The platform should count interruption periods only when the approved excuse and semester sequence are available.
- **Missing information:** The exact counting and approval process is not stated.

### BR-028 — Summer GPA may break the low-GPA sequence

- **Status:** Conditional
- **Article:** Article 12
- **PDF page:** 16
- **Rule statement:** If the cumulative GPA rises above 2 in the summer semester, that summer semester is treated as a break in the consecutive low-GPA sequence.
- **Arabic evidence:** `إذا ارتفع المعدل التراكمي للطالب عن 2 في الفصل الصيفي يعتد بذلك كفاصل بين تتابع الفصول`
- **Operational implication:** The platform should recalculate consecutive low-GPA periods when a qualifying summer result is available.
- **Missing information:** The exact summer GPA record and whether the rule applies to all students are not stated.

### BR-029 — Exceptional final two semesters

- **Status:** Conditional
- **Article:** Article 12
- **PDF page:** 16
- **Rule statement:** The college council may grant a final two-semester opportunity to raise the cumulative GPA to 2 and complete graduation requirements if the student has successfully completed at least 70% of required credits.
- **Arabic evidence:** `يجوز لمجلس الكلية منح الطالب فرصة استثنائية وأخيرة مدتها فصلين دراسيين لرفع معدله التراكمي إلى "2" وتحقيق متطلبات التخرج إذا كان قد أتم بنجاح دراسة 70% على الأقل`
- **Operational implication:** The platform should not grant this opportunity automatically. It should require an approved council decision and reliable completed-credit data.
- **Missing information:** The exact approval and expiration process is not stated.

### BR-030 — Level progression by earned credits

- **Status:** Explicit
- **Article:** Article 13
- **PDF page:** 16
- **Rule statement:** A student progresses from Level 1 to Level 2 at 33 earned credit hours, from Level 2 to Level 3 at 69 earned credit hours, and from Level 3 to Level 4 at 105 earned credit hours.
- **Arabic evidence:** `ينتقل الطالب من المستوى الأول للمستوى الثاني عند اجتياز 33 ساعة معتمده على الأقل ... ومن المستوى الثاني إلى الثالث عند اجتياز 69 ساعة على الأقل ومن المستوى الثالث إلى المستوى الرابع عند اجتياز 105 ساعة على الأقل`
- **Operational implication:** The platform should calculate the student's level from approved earned credits and identify the level at the start of each semester.
- **Missing information:** The exact treatment of transferred or repeated credits is not stated.

### BR-031 — Passing score and written-exam minimum

- **Status:** Explicit
- **Article:** Article 15
- **PDF page:** 16
- **Rule statement:** A course's maximum score is 100. A student passes with at least 50% overall and at least 30% in the written exam; otherwise the student is recorded as `WF`.
- **Arabic evidence:** `الحد الأدنى للنجاح في المقرر الدراسي هو 50% من مجموع درجات المقرر، و30% على الأقل من درجات الامتحان التحريري وإلا يعتبر الطالب "راسب لائحة" (WF)`
- **Operational implication:** The advisor should evaluate both the overall score and the written-exam component before assigning a pass/failure result.
- **Missing information:** The source does not state how the rule applies to courses with a special examination format.

### BR-032 — Course grading scale

- **Status:** Explicit
- **Article:** Article 16
- **PDF pages:** 17–18
- **Rule statement:** The bylaw defines the course grade scale and point values from `A+` at 4.0 through `F` at 0.
- **Arabic evidence:** `ويكون نظام التقييم على أساس التقدير في كل مقرر دراسي بنظام النقاط والذي يحدد طبقاً للجدول التالي`
- **Operational implication:** The platform should preserve the source grade-to-point mapping for course and GPA calculations.
- **Missing information:** The source's complete grade table is available, but the table must be visually verified before implementation.

### BR-033 — GPA calculation method

- **Status:** Ambiguous
- **Article:** Article 16
- **PDF page:** 18
- **Rule statement:** The bylaw directs the student to multiply each course grade value by the course credit hours, sum the points, and divide by the total registered credit hours for completed courses.
- **Arabic evidence:** `يتم ضرب قيمة تقدير كل مقرر دراسي (النقاط الموضحة في الجدول) في عدد الساعات المعتمدة لهذا المقرر ... يتم قسمة مجموع النقاط على إجمالي الساعات المسجلة`
- **Operational implication:** The platform should not calculate GPA until the exact denominator and treatment of failed, repeated, withdrawn, and incomplete courses are confirmed.
- **Missing information:** The PDF and DOCX formula text are incomplete or visually ambiguous, and the bylaw's treatment of repeated or withdrawn courses is not fully defined in this excerpt.

### BR-034 — Failed course must be repeated

- **Status:** Explicit
- **Article:** Article 17
- **PDF page:** 18
- **Rule statement:** A student who fails a mandatory or elective course must repeat the course and take its exam again.
- **Arabic evidence:** `إذا رسب الطالب في مقرر إجباري أو اختياري فعليه إعادة دراسته والامتحان فيه مرة أخرى`
- **Operational implication:** The platform should mark a failed mandatory or elective course as requiring a repeat unless an approved elective replacement applies.
- **Missing information:** The source does not state the maximum repeat count.

### BR-035 — Repeated failed course grade cap

- **Status:** Explicit
- **Article:** Article 17
- **PDF page:** 18
- **Rule statement:** When a failed course is repeated and passed, the new grade is capped at `D+`, and the cumulative GPA is calculated on that basis.
- **Arabic evidence:** `تحتسب له الدرجات التي حصل عليها بتقدير لا يزيد عن D+ ويحسب معدله التراكمي على هذا الأساس`
- **Operational implication:** The platform should preserve both the original failure and the repeat result, and apply the stated repeat grade cap.
- **Missing information:** The exact method for replacing the original course result in the GPA is not fully stated.

### BR-036 — Failed elective may be replaced

- **Status:** Conditional
- **Article:** Article 17
- **PDF page:** 18
- **Rule statement:** For a failed elective course, the student may register a different elective, and the new elective's grade and result are retained.
- **Arabic evidence:** `ويجوز للطالب في حالة المقرر الاختياري تسجيل مقرر آخر بديل ويحتفظ الطالب في هذه الحالة بالدرجة والتقدير الحاصل عليها في المقرر الاختياري الجديد`
- **Operational implication:** The platform should not assume automatic replacement. It should require the approved elective replacement context.
- **Missing information:** The source does not state whether the failed elective remains in the record or how it affects the GPA.

### BR-037 — Repeated-course fee in fee-paying programs

- **Status:** Conditional
- **Article:** Article 17
- **PDF page:** 18
- **Rule statement:** A student in a fee-paying program must pay the credit-hour fees for a repeated course.
- **Arabic evidence:** `يلتزم الطالب بسداد رسوم الساعات المعتمدة للمقرر المعاد في حالة البرامج المميزة (بمصروفات)`
- **Operational implication:** The platform should identify fee-paying program status before applying this condition.
- **Missing information:** The fee amount and payment process are not stated.

### BR-038 — Graduation project registration threshold

- **Status:** Conditional
- **Article:** Article 18
- **PDF page:** 19
- **Rule statement:** Graduation-project registration is determined after the student has completed 99 credit hours, or according to a decision by the college council.
- **Arabic evidence:** `ويحدد مجلس الكلية قواعد تسجيل مشروع التخرج وذلك بعد اجتياز 99 ساعة معتمدة أو وفقاً لما يراه مجلس الكلية`
- **Operational implication:** The platform should not automatically authorize graduation-project registration at 99 hours without confirming the council's applicable decision.
- **Missing information:** The exact council decision process and any lower or higher threshold are not stated.

### BR-039 — Summer training threshold

- **Status:** Conditional
- **Article:** Article 19
- **PDF page:** 19
- **Rule statement:** Level 3 students, or students who have completed at least 75% of total credit hours, must complete mandatory summer practical and field training.
- **Arabic evidence:** `يلتزم طلاب المستوى الثالث (أو بعد اجتياز 75% من اجمالي عدد الساعات المعتمدة) بتدريب عملي وميداني إجباري`
- **Operational implication:** The platform should identify the applicable condition and require a reliable earned-credit total before applying the rule.
- **Missing information:** The exact interpretation of “or” and the treatment of students who meet both conditions are not stated.

---

## 3. Ambiguous Rules Requiring Academic Clarification

### AMB-01 — Absence above 25%

- **Related rule:** BR-018
- **Issue:** The source says the council has the right to bar the student, but it does not define whether the decision is mandatory or discretionary in every case.
- **Required clarification:** What exact event, notice, or council decision makes the student barred and failing?

### AMB-02 — Consecutive low-GPA dismissal table

- **Related rule:** BR-024
- **Issue:** The introduction refers to cumulative GPA, while the table's wording refers to a semester GPA below 2.
- **Required clarification:** Does the table use cumulative GPA, semester GPA, or a combination? How are consecutive semesters counted?

### AMB-03 — GPA formula and denominator

- **Related rule:** BR-033
- **Issue:** The PDF and DOCX formula text are incomplete or visually ambiguous. The source does not fully define the treatment of failed, repeated, withdrawn, and incomplete courses.
- **Required clarification:** What exact courses and credit hours enter the numerator and denominator?

---

## 4. Missing Information and Unresolved Questions

1. What is the official academic-year or cohort applicability of the inspected bylaw?
2. Which course or record fields are required to apply the GPA and credit-load rules?
3. How are repeated, withdrawn, incomplete, transferred, and exempted courses counted in GPA?
4. What exact rounding method applies to GPA and percentage thresholds?
5. What is the approved process for council exceptions and decisions?
6. What is the exact withdrawal deadline and minimum-load condition?
7. What evidence is accepted for a force-majeure excuse?
8. What is the exact attendance-calculation method?
9. What are the approved meanings and record representations for `W`, `F`, `WF`, and `I`?
10. How is an incomplete course finalized after the next exam opportunity?
11. How are consecutive low-GPA semesters counted across summer semesters and approved pauses?
12. How is the eight-year study period counted?
13. How are transfer and repeated credits counted for level progression?
14. What exact council decision applies to the 99-hour graduation-project threshold?
15. What exact process applies to the 75% summer-training condition?

---

## 5. Rules Requiring Validation Against Course-Plan Tables

The following rule areas are intentionally not extracted from course-plan tables in this phase:

- Course-specific prerequisite relationships
- Co-requisite relationships
- Course-specific passing or failure requirements
- Course-specific credit-hour values
- Course-specific study-plan placement
- Program-specific course requirements

These topics require a later phase using the PDF course-plan tables and the original DOCX tables. No course-specific prerequisite rule has been inferred from this phase.

---

## 6. Scope Boundary

This document covers only academic regulation articles in PDF pages 5–23.

It does not cover:

- Course-plan tables
- Semester study plans
- Course descriptions
- Course-specific prerequisites
- Academic rules outside pages 5–23
