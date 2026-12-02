
# 04 — End-to-End Business Scenarios

These scenarios describe the target unified workflow. Where a step is not supported by current SchoolOS code, it is labelled as target work rather than an existing feature.

## Scenario 1 — New student inquiry to first paid challan and parent portal login

**Actors:** Parent, Admissions Officer, Academic Coordinator, Principal, Accountant, Portal/Notification services.

1. Parent submits enquiry for a chosen campus, grade and academic year. Contact consent and preferred channel are recorded.
2. Admissions Officer checks possible duplicate family/student matches, assigns an owner and schedules a call or campus visit.
3. Parent attends visit; officer records visit result and sends application link.
4. Parent completes student details and guardian relationships. Required documents are uploaded to private storage and verified one by one.
5. Academic Coordinator confirms that the selected grade/section has a seat and required curriculum is available.
6. Admissions Officer recommends admission; Principal approves/rejects/waitlists with a reason. Rejected/waitlisted applications do not create an active enrolment.
7. On approval, system converts enquiry to one canonical Student record and links guardians/household. Admission number is unique within policy scope.
8. Student is enrolled in campus/year/grade/section; roll number is allocated and fee category is assigned.
9. Accountant previews the first fee schedule/challan, checks concessions and approves any exception, then issues a unique challan.
10. Parent receives a portal invitation only after contact verification and guardian relationship approval. Parent sees the linked child and challan only.
11. Parent pays online or at counter. System validates payment reference/idempotency, posts receipt and updates balance.
12. Parent portal displays receipt and remaining balance; notification confirms payment.

**Controls and exceptions:** duplicate enquiry; invalid guardian phone; missing document; no seat; rejected admission; student exists under sibling/other campus; discount requires approval; payment callback duplicated; parent link disputed. Each exception is queued and audited, not silently bypassed.

~~~mermaid
flowchart TD
  Inquiry["Parent submits enquiry"] --> Followup["Admissions follow-up / visit"]
  Followup --> Application["Complete admission application"]
  Application --> Verify["Verify documents and guardian"]
  Verify --> Capacity["Check grade/section capacity"]
  Capacity --> Decision{"Principal decision"}
  Decision -->|Reject / Waitlist| End["Notify and close/hold"]
  Decision -->|Approve| Student["Create or match student"]
  Student --> Enrol["Create enrolment and fee category"]
  Enrol --> Challan["Approve and issue first challan"]
  Challan --> Parent["Verify guardian and invite portal"]
  Parent --> Payment["Record first payment"]
  Payment --> Receipt["Receipt and portal balance"]
~~~

**Current-code reality:** SchoolOS has Enquiry/FollowUp/CampusVisit and enquiry conversion plus Student/Guardian/Household/Enrolment APIs and a Fees challan/receipt UI/API. Complete document vault, provider payment, parent portal and end-to-end admission approval evidence still require verification/build. eSchool has inquiry/Student/fee-counter code but seeds some sample enquiries and uses demo scope patterns. Education-Portal has enquiry/visit/admission/parent linking, while its .NET Invoice is SaaS billing; OpenEduCat Admission and Fees are separate Odoo packages.

## Scenario 2 — Academic year rollover: exams, results, promotions, next session and data locks

**Actors:** Academic Coordinator, Teachers, Exam Coordinator, Principal, Accountant, Registrar/Admissions.

1. Academic Coordinator defines next academic year and terms without activating them for enrolment.
2. Publish an exam calendar and subject papers for current year. Teachers enter marks only for assigned classes/subjects.
3. Each marksheet is submitted, reviewed and returned for corrections or approved. Absent/exempt is not silently treated as zero.
4. Principal publishes approved results and report cards. Parent/student portal receives a notification only after publication.
5. Promotion committee produces recommendation: promoted, retained, conditional, transferred or graduated. Exceptions include attendance shortfall, incomplete assessment, disciplinary/safeguarding hold or fee policy.
6. Authorized approver records decision and reason. Registrar creates next-year enrolment; old enrolment remains historical and is not overwritten.
7. Approved fee category/scholarship is carried forward only after validation against next-year fee schedule.
8. Accountant reconciles old-year fee receipts, reversals, arrears and opening balances for the new period.
9. Finance and Academic Coordinator confirm completeness; Principal locks marks/attendance and Registrar locks old-year enrolment changes.
10. Any retrospective correction uses a controlled unlock or correction request, reason, approver and append-only audit trail.

**Controls:** no promotion before published result unless explicit policy exception; no deletion of previous-year marks; lock is enforced by API/domain service; next-year class/section capacity is checked; migration creates a traceable new enrolment.

~~~mermaid
flowchart TD
  Year["Prepare next academic year"] --> Exam["Complete exams and mark entry"]
  Exam --> Review["Review and approve marksheets"]
  Review --> Publish["Publish report cards"]
  Publish --> Promotion["Committee promotion recommendation"]
  Promotion --> Approval["Principal decision"]
  Approval --> Enrol["Create next-year enrolment"]
  Enrol --> Fee["Carry forward approved fee mapping"]
  Fee --> Reconcile["Reconcile old-year finance"]
  Reconcile --> Lock["Lock old academic and finance periods"]
  Lock --> Next["Open next-year operations"]
~~~

**Current-code reality:** SchoolOS has exam/marksheet approval and academic year/grade structures but no complete promotion committee/rollover or unified period lock manager found. eSchool exposes data locks and has an Exams UI/audit design, but no modern dedicated exam backend was verified. Education-Portal has academic year, course, assessment, score, grading and report-card code; Odoo OpenEduCat Exam/Timetable is separate. Rollover policy is target design.

## Scenario 3 — Monthly fee generation, partial payment, scholarship, late fine and accounting reconciliation

**Actors:** Accountant, Principal/Owner, Cashier, Parent, Bank/payment provider, Finance reviewer.

1. Accountant selects campus, billing period, active fee-schedule version and enrolled cohort.
2. System previews tuition and optional fee lines, arrears, approved scholarship/sibling concession and late-fine rules.
3. System validates that each student/period has no existing active challan. Duplicate attempts are idempotent.
4. Accountant submits batch; Principal approves configured exceptions/discounts; challans and barcodes are issued.
5. Parent pays part of the amount. System allocates it to the challan and issues a receipt with amount paid and remaining balance.
6. Payment creates journal posting under configured policy (e.g. debit cash/bank, credit student receivable). Fee income recognition must follow the school's accounting policy.
7. At due date, late-fine policy calculates eligible fine only once and respects approved waivers/caps. Parent sees a revised balance and due reminder.
8. Parent makes remaining payment. New receipt is linked; no duplicate settlement is created.
9. Cashier closes counter: opening float + collections − refunds/payouts = counted cash. Accountant imports bank statement and matches bank references to gateway/counter receipts.
10. Mismatches go to exception queue; authorized reviewer corrects/reverses with reason. Bank and ledger periods are reconciled and locked.

**Controls:** concession approval; partial payments; duplicate barcode scan; gateway callback retry; overpayment; returned cheque; refund; late-fine cap; cancelled challan; bank mismatch; closed period.

~~~mermaid
flowchart TD
  Schedule["Select approved fee schedule"] --> Batch["Preview monthly charges"]
  Batch --> Approve["Approve exceptions and discounts"]
  Approve --> Challans["Generate challans"]
  Challans --> Partial["Record partial payment"]
  Partial --> Receipt1["Issue receipt and update balance"]
  Receipt1 --> Fine["Calculate eligible late fine"]
  Fine --> Final["Record remaining payment"]
  Final --> Receipt2["Issue final receipt"]
  Receipt2 --> Journal["Post accounting entries"]
  Journal --> Bank["Reconcile bank/cash"]
  Bank --> Close["Approve and lock period"]
~~~

**Current-code reality:** SchoolOS FeeHead/FeeSchedule/Challan/Receipt endpoints and UI exist, but Finance/Reconciliation modules are placeholders. eSchool BillingEntities and BillingController support fee invoices/barcodes/payments; its invoice worker hard-codes 8,500 and must not be treated as policy-ready. eSchool Accounting has debit/credit checks but scope/period/transaction hardening is needed. OpenEduCat Fees depends on Odoo account. Education-Portal .NET Invoice is SaaS billing, not family fees.

## Scenario 4 — Teaching and non-teaching staff onboarding to attendance, leave, substitute and payroll

**Actors:** HR Manager, Principal, Academic Coordinator, department supervisor, staff member, Accountant.

1. HR creates employee record and determines Teaching vs Non-Teaching category.
2. Shared identity, contract, contact, emergency contact, campus and required documents are verified.
3. Teaching profile records qualifications, subjects, eligible grades, weekly workload and substitute eligibility. Non-teaching profile records department, shift, zone, licences, safety checks and custody items.
4. HR activates employee identity and least-privilege access. Academic Coordinator assigns teacher to classes/subjects; department supervisor assigns non-teaching shift/duty.
5. Employee clocks in/out or approved biometric event is imported. Exceptions require correction request and supervisor approval.
6. Employee submits leave request; supervisor/Principal approves/rejects. If a teacher is absent, coordinator chooses eligible substitute and records coverage.
7. At payroll cutoff, HR validates contracts, attendance, leave, allowances, deductions and salary version.
8. Payroll engine produces payslip previews and anomaly list. Finance validates statutory deductions and journal mapping.
9. Approver authorizes the payroll batch; bank file/payment references are recorded; payroll journal is posted and bank disbursement reconciled.
10. Payslips are released privately; period is locked; exit later triggers final pay and access/custody clearance.

**Controls:** expired teaching certificate; unqualified substitute; overlapping shifts; leave auto-approval; staff-requested salary values; expired driving licence; payroll bank change; unauthorized payslip export.

**Current-code reality:** SchoolOS has basic StaffMember/TeacherSectionAssignment in Attendance only. eSchool has StaffAttendanceRecord and leave code, but OperationsController directly sets leave approved; PayrollPage is seeded UI data with no verified payroll backend. OpenEduCat Core integrates with Odoo HR/faculty, but complete payroll rules were not verified. Education-Portal .NET has Teacher identity/course association but not employment lifecycle. Full HR and payroll remain target work.

## Scenario 5 — Daily classroom loop: timetable, attendance, parent alert, homework, marks and report card

**Actors:** Teacher, Student, Parent, Academic Coordinator, Exam Coordinator, Principal.

1. Teacher signs in and receives assigned class timetable for the campus-local date.
2. Teacher opens a class register. Roster is loaded from active enrolments, not manually keyed names.
3. Teacher records student attendance; system checks permissions, date locks and duplicate register.
4. Absence notification is queued for verified guardian using consented channel. Delivery state is visible to staff.
5. Teacher posts homework against the assigned course, due date and files; students receive notification.
6. Students submit work; teacher provides feedback and optional formative score.
7. During exam cycle, teacher records marks in a separate assessment/marksheet workflow; coordinator reviews and Principal publishes.
8. Report card combines approved assessment and configured attendance/learning policy; only published version is exposed to parent/student.
9. Corrections create versioned audit history; previously published report is withdrawn/reissued only through controlled action.

**Current-code reality:** SchoolOS has Attendance and Exams workflows, but a full timetable, assignment module and notification provider are not found. eSchool has attendance/SignalR and simulated notification, plus an Examinations UI but no verified exam backend. Education-Portal .NET has timetable slots, assessments and report cards; OpenEduCat has attendance, timetable and assignments as Odoo modules. Cross-stack integration does not exist merely because these source folders share a repository.

## Scenario 6 — Offline campus operation and conflict-safe synchronization

**Actors:** Campus Administrator, Local Node, Cloud Platform, IT/Support, Accountant and Sync Conflict Reviewer.

1. While online, local node authenticates tenant/campus and receives signed licence lease, permitted modules, reference data, user/role snapshot and sync cursor.
2. Connection fails. Local node enters explicit Offline mode and records outage start, node identity and allowed operations.
3. Only configured offline-safe workflows operate. Each change stores local record ID, tenant/campus, actor, device sequence, base version, occurred-at time, idempotency key and pending-sync state.
4. Financial receipt, exam mark, admission number and permission changes follow a stricter rule. Either use preallocated unique IDs and bounded offline actions with provisional status, or require online authorization; they must never silently overwrite cloud state.
5. Connection returns. Node pushes ordered batches; server validates signature, tenant/campus, user entitlement, schema version, locks and referenced records.
6. Duplicate idempotency keys are acknowledged without double-posting. Non-conflicting changes are committed; stale/conflicting records enter a reviewer queue.
7. Reviewer compares cloud/local versions, chooses allowed resolution with reason, or rejects/quarantines an invalid event.
8. Node receives acknowledgement/checkpoint and updates its local snapshot; unresolved events remain visible until resolved.
9. Finance/accounting reconciles provisional offline collections against receipts/bank records. Audit shows outage interval, queue depth, accepted/rejected/conflicted events and operator.
10. Licence expiry or revoked tenant/module puts local app into configured restricted mode; export/restore actions follow policy.

**Conflict examples**
- Attendance update to a record already corrected in cloud: preserve both versions and ask authorized reviewer.
- Payment event replay: idempotency key prevents a second receipt.
- Student enrolled at another campus while offline: reject or queue for student registrar; do not create duplicate canonical student.
- Licence expires offline: enforce signed lease grace/restricted policy; never fabricate renewal.
- A period is locked in cloud while campus is offline: reject backdated posting on reconnect and preserve it for exception handling.

**Current-code reality:** SchoolOS has Cloud/Local API separation, offline licence verification and SyncHub placeholder only; no full outbox/conflict engine verified. eSchool and Education-Portal show no conflict-safe sync implementation. This entire scenario is target architecture and must be delivered/tested before claiming offline-ready operations.

## Cross-scenario non-functional acceptance checks
- Every write validates tenant/campus and object ownership server-side.
- Critical writes use database transactions and idempotency.
- Approval, reversal, publication, unlock and export are separately permissioned.
- Audit records capture actor, timestamp, reason and correlation ID.
- User-visible errors explain corrective action without leaking another tenant's data.
- All dates/times respect the campus timezone and academic/financial period.
- Sample/demo seed paths are disabled for production and tests prove they cannot run accidentally.
