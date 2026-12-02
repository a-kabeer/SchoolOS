
# 01 — Executive Domain Overview

## 1. Product vision

The unified School Management System is a multi-tenant platform that helps a school operate its full annual cycle: attract prospective families, admit students, deliver teaching, record attendance and assessment, collect fees, pay staff, communicate with families, and close the year with controlled promotions and financial reconciliation.

**SchoolOS is the architectural base.** eSchool supplies valuable Pakistani private-school business workflows, especially billing, accounting, leave, data locks, library circulation and inventory custody. Education-Portal supplies patterns for school registration, tenant-safe clean architecture, parent-child links, academic setup, subscriptions, notifications, reviews and public school pages. The separately bundled OpenEduCat package supplies education-specific patterns for exams, attendance, facilities, library, fees, timetable and assignments.

## 2. High-level business domain map

~~~mermaid
flowchart TD
  SaaS["Platform owner / SaaS"] --> Tenant["Tenant onboarding and subscription"]
  Tenant --> School["School, campuses and access policy"]
  School --> Masters["Academic year, classes, sections, subjects and fee masters"]
  Masters --> Lead["Admission inquiry and campus visit"]
  Lead --> Admission["Application, verification and decision"]
  Admission --> Student["Canonical student and guardian profile"]
  Student --> Enrol["Class and section enrolment"]
  Enrol --> Teaching["Timetable, teacher assignment and classroom delivery"]
  Teaching --> Attendance["Attendance, correction and alerts"]
  Teaching --> Homework["Assignments, activities and learning evidence"]
  Teaching --> Exams["Assessments, marks, approval and report card"]
  Exams --> Promotion["Promotion, detention or repeat decision"]
  Promotion --> NextYear["Next academic year enrolment"]
  Student --> Fees["Fee category, schedule, challan and receipt"]
  Fees --> Ledger["Accounting ledger and bank reconciliation"]
  School --> HR["Staff recruitment, contracts and HR"]
  HR --> StaffAttendance["Staff attendance, leave and substitute cover"]
  StaffAttendance --> Payroll["Payroll and salary posting"]
  Student --> Parent["Parent and student portal"]
  Attendance --> Notify["Notification service"]
  Fees --> Notify
  Exams --> Notify
  Homework --> Parent
  Ledger --> Close["Period close and data locks"]
  Payroll --> Close
  Close --> NextYear
  School --> Services["Library, inventory, facilities and campus services"]
  School --> Governance["Audit, document control, privacy and reporting"]
  Governance --> Close
~~~

## 3. Business domains and ownership

| Domain | Owns | Main business records |
|---|---|---|
| Platform | SaaS customer lifecycle | Tenant, plan, subscription, module entitlement, licence lease |
| Organization | School and campus hierarchy | School, campus, academic year, grade, section, shift |
| Identity and Access | User identity and scoped rights | User, role, role permission, campus assignment, session |
| Admissions | Prospective family to accepted applicant | Enquiry, follow-up, visit, application, decision |
| Student Information | Canonical learner record | Student, guardian link, household, enrolment, status history |
| Academics | Curriculum and teaching structure | Subject, course, class offering, teacher assignment, timetable |
| Attendance | Student and staff presence | Register, mark, correction, absence notification |
| Assessment | Exam and learning outcomes | Assessment, exam term, marksheet, grade, report card |
| Fees | School-to-family charges and collections | Fee head, schedule, challan, payment, receipt, concession |
| Accounting | School financial books | Account, journal, voucher, ledger, bank statement, reconciliation |
| HR | Employment lifecycle | Employee, contract, qualification, leave, appraisal, payroll |
| Communication | Messages and self-service | Notification, delivery record, parent link, portal inbox |
| Campus Services | Shared physical resources | Book/copy, asset, custody, facility, service request |
| Governance | Trust, traceability and period control | Audit entry, data lock, document access, retention decision |

A business module may be implemented as more than one technical project. Conversely, a technical project such as SharedKernel is not a business module.

## 4. Personas and responsibilities

### 4.1 Platform and school governance

| Persona | Scope | Typical responsibilities |
|---|---|---|
| **Super Admin (SaaS / Platform)** | All tenants, platform only | Approve school onboarding, configure plans and entitlements, issue/revoke licence leases, monitor platform health and tenant lifecycle. Cannot browse school learner/financial records by default. |
| **School / Tenant Owner** | Entire tenant, all authorized schools/campuses | Own school setup, choose plan, appoint tenant admins, approve high-risk policy changes, review group-level performance and financial summaries. |
| **Campus Principal / Admin** | Assigned campus | Manage campus operation, approve admissions/withdrawals, authorize attendance corrections, approve results, manage campus staff and period close. |

### 4.2 Front-office, academics and finance

| Persona | Scope | Typical responsibilities |
|---|---|---|
| **Admissions / Front Desk Officer** | Assigned campus enquiries | Capture leads, schedule visits, collect applications, chase missing documents and prepare decisions. Cannot approve their own exception or alter an admitted student's locked record without permission. |
| **Academic Coordinator** | Assigned school/campus/year | Configure classes, subjects, timetable, exam calendar, grading rules, promotions and academic reports. |
| **Accountant / Finance Officer** | Assigned campus or tenant finance scope | Configure fee schedules, generate challans, collect/allocate payments, prepare vouchers and reconcile cash/bank. Approval of refunds, write-offs and journals should be separated where possible. |
| **HR Manager** | Assigned tenant/campus staff | Recruit, onboard, maintain employee records, contracts, leave policy, attendance, appraisal, payroll preparation and exit clearance. Sensitive salary/bank details are restricted. |

### 4.3 Teaching and non-teaching staff

| Persona | Scope | Typical responsibilities |
|---|---|---|
| **Teaching Staff** | Assigned classes, sections and subjects | View timetable and assigned learners, mark attendance, set homework, assess work, enter marks, view approved reports and request leave. Must not access unrelated classes or payroll records. |
| **Non-Teaching Staff — Admin / Accounts / Front Desk** | Assigned department and functions | Perform permitted office, reception or finance operations; no default access to academic marks or clinical details. |
| **Non-Teaching Staff — Lab / IT** | Assigned rooms, equipment and assets | Manage lab/equipment custody, service tickets, stock/asset records and access logs. |
| **Non-Teaching Staff — Library** | Library only | Catalogue, issue/return/reserve books, record fines and manage borrower eligibility. |
| **Non-Teaching Staff — Transport** | Assigned vehicles/routes/students | Maintain driver/conductor qualifications, vehicle checks, route rosters and pickup/drop records. Target design; not evidenced in inspected repositories. |
| **Non-Teaching Staff — Hostel** | Assigned hostel/building | Manage rooms, occupancy, wardens, leave-outs, visitor and safety logs. Target design; not evidenced. |
| **Non-Teaching Staff — Security / Maintenance / Support** | Assigned campus zones and service queues | Log visitors, gate passes, incidents and maintenance requests. Target design; no general visitor/gate-pass module was verified. |

### 4.4 Family and learner

| Persona | Scope | Typical responsibilities |
|---|---|---|
| **Parent / Guardian** | Only linked children and delegated actions | View attendance, timetable, homework, approved results, challans, receipts, notices and teacher communications; submit leave/consent requests. |
| **Student** | Own profile and learning records | View personal timetable, homework, attendance, assignments, approved results, notices and library loans; submit permitted work. |

## 5. Role-based access model

Permissions are not granted solely by role name. Effective access is the intersection of role permissions, tenant, school/campus, academic year, record ownership, enabled module, user state and temporary delegation.

| Capability | Super Admin | Owner | Principal | Admissions | Academic | Accountant | HR | Teacher | Non-teaching | Parent | Student |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Tenant/plan/licence | Platform | Own tenant | — | — | — | Billing view | — | — | — | — | — |
| School/campus setup | Platform policy | Manage | Campus-limited | View | View | View | View | View | View | Public view | Public view |
| Admissions | No routine PII | Oversight | Approve | Create/manage | View | Fee mapping | — | Assigned view | Front desk view | Own application | Own status |
| Student record | No routine access | Oversight | Campus manage | Intake fields | Academic fields | Billing fields | Limited | Assigned learners | Minimum needed | Linked child | Own allowed fields |
| Attendance | No routine access | Oversight | Approve correction | — | Configure/report | — | Staff attendance | Assigned class | Assigned staff | Linked child view | Own view |
| Exams/results | No routine access | Oversight | Approve/publish | — | Manage | — | — | Assigned subjects | — | Published view | Published own |
| Fees/ledger | No routine access | Oversight/approve | Campus view/approve | Fee status only | — | Operational | Payroll-only | — | Cashier if delegated | Own challans | Own view |
| HR/payroll | No routine access | Approve policy | Campus-limited | — | — | Cost summary only | Full HR | Own profile/leave | Own profile/roster | — | — |
| Library/assets | No routine access | Oversight | Campus manage | — | Borrower view | Fine/asset ledger | Staff eligibility | Borrow/issue | Service-specific | Child loans | Own loans |
| Audit/data locks | Platform security metadata | Review | Campus approve | Own history | Academic period | Financial period | HR period | Own activity | Own activity | Own requests | Own requests |

**Access rules**
- Platform support access must be time-limited, ticket-linked, approved and audited.
- Parent-child links require verification and support multiple parents/guardians per child.
- A teacher may see only assigned classes/courses; report-card visibility follows subject/class scope.
- A cashier can receive payments but cannot silently edit fee schedules, waive fees or reverse their own posted receipts.
- Staff may see their own personal information; access to other staff bank and payroll details is HR/payroll-only.
- Health, discipline and safeguarding records require separate restricted permissions and audit.
- CSV/PDF export is a permission in its own right, not an automatic consequence of read access.

## 6. Core lifecycle and period boundaries

The school year is a controlled academic and financial period, not merely a date range. A new year should copy approved master data forward but should not rewrite old attendance, fees, grades or enrolments. The old year is closed only after exams/results, promotions, fee balances, payroll, bank reconciliation and data-lock approvals are complete.

## 7. Current reality versus target

- SchoolOS has an operational foundation for identity/RBAC, organization, admissions, students, attendance, exams and fees, plus platform tenants, subscriptions and licensing.
- SchoolOS Academics, Finance and Reconciliation folders are empty placeholders at the inspected branch; academic master data partly lives in Organization and subject/exam structure partly in Exams.
- eSchool contains valuable operational code, but several UI/API paths seed sample records or use fixed amounts and must be hardened before reuse.
- Education-Portal provides a separate .NET school SaaS application plus an Odoo ERP package. Do not merge their invoice domains or treat all components as one deployed system.
