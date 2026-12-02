
# 03.5 — HR and Staff Management

## Shared HR foundation
**Purpose:** manage every employee from recruitment to exit while respecting distinct teaching and non-teaching duties.

**Actors:** HR Manager maintains personnel files; Principal approves campus staffing/leave; Academic Coordinator assigns teaching staff; department supervisor manages non-teaching rosters; Payroll Officer prepares pay; employee views own profile and requests.

## A. Shared employee lifecycle
**Target workflow**
1. Create vacancy/job requirements; record applicant and recruitment status.
2. Verify identity, references and role-specific qualifications.
3. Approve offer and contract with dates, campus, employment type and salary version.
4. Onboard employee record, emergency contact, document checklist, bank/payroll data and custody items.
5. Assign teaching or non-teaching profile, department, campus, supervisor and system identity/role.
6. Configure attendance method, roster, leave types and compensation.
7. Maintain qualification/training expiry, appraisal and authorized changes.
8. Exit: notice, handover, asset/library/IT clearance, final attendance/payroll, account revocation and retention archive.

**Inputs/outputs:** employee number, identity/contact, staff category, contract, qualification, role, bank/payroll, shift, supervisor and documents. Validate unique employee number, contract date order, campus, salary effective dates and scoped permissions.

**Cross-module triggers:** onboarding → Identity, attendance, timetable or duty roster, assets and payroll; resignation → substitute capacity, final payroll, custody clearance and account deactivation.

~~~mermaid
flowchart TD
  Applicant["Recruit and verify"] --> Offer["Approve offer and contract"]
  Offer --> Onboard["Create employee and HR file"]
  Onboard --> Type{"Staff category"}
  Type -->|Teaching| Teaching["Qualifications, subjects, grades and workload"]
  Type -->|Non-teaching| NonTeaching["Department, shift, zone and clearance"]
  Teaching --> Active["Activate account and roster"]
  NonTeaching --> Active
  Active --> Attendance["Attendance and leave"]
  Attendance --> Payroll["Payroll calculation and approval"]
  Active --> Exit["Exit and clearance"]
  Exit --> Revoke["Revoke access and archive"]
~~~

## B. Teaching staff profile
Fields: academic qualification, teaching certificate, subject specialization, grade eligibility, professional registration where required, homeroom/class teacher eligibility, maximum weekly periods, course assignments, substitute subject/grade eligibility, timetable availability, homework permissions and marks permissions.

**Workflow:** HR verifies qualifications → Academic Coordinator confirms subject/grade eligibility → assign academic year/class/subjects → preview workload → approve timetable → enable attendance/homework/marks for assigned classes → review performance → renew/end contract.

**Edge cases:** multi-campus teacher, visiting teacher with date limits, expired qualification, subject mismatch, mid-term resignation, substitute overload.

## C. Non-teaching staff profile
Functions include Admin, Accounts, Front Desk, Library, Lab, IT, Transport Driver/Conductor, Hostel Warden, Security, Maintenance and Janitorial.

Fields: function/job title, shift, work zone, supervisor, asset custody, required licence, safety training, police verification where lawful, emergency escalation rights and operational permissions.

**Workflow:** HR verifies role-specific clearances → department head assigns shift/zone → IT grants minimum permissions → assets issued with custody receipt → supervisor records duty/incident → training/licence renewals tracked → exit closes custody/access.

## D. Staff attendance, leave and substitution
**Target workflow:** staff clock in/out or authorized manual exception → system applies shift/campus calendar → employee requests leave with dates/type/reason/evidence → supervisor/Principal approves/rejects → leave ledger updates → coordinator finds eligible substitute by subject/grade/workload → timetable/class coverage updated.

**Validations:** no duplicate punches; campus timezone; approved device; correct half-day/late rules; approval required for corrections. A leave application must not auto-approve just because the API received it.

**Repo audit**
- **SchoolOS:** src/Modules/Attendance/Domain/AttendanceEntities.cs defines StaffMember, StaffRoleType and TeacherSectionAssignment; src/Modules/Attendance/Endpoints/AttendanceEndpoints.cs provides staff/assignment operations; frontend/schoolos-web/src/pages/schoolos/AttendancePage.tsx has a staff tab. This is a limited staff attendance/assignment slice, not a full HR system.
- **eSchool:** src/Modules/Attendance/AttendanceEntities.cs defines StaffAttendanceRecord; src/Shared/eSchool.Infrastructure/OperationsEntities.cs defines LeaveType and StaffLeaveApplication with sandwich-day calculation; src/eSchool.WebAPI/Controllers/OperationsController.cs exposes leave requests. It directly sets leave Status to Approved and hard-codes approver label; do not port as a real approval workflow. GrossSalary comes from request data in this path and must not become payroll source of truth.
- **OpenEduCat Core:** openeducat_core/__manifest__.py depends on Odoo hr; models/faculty.py and hr.py; wizard/faculty_create_employee_wizard.py provide faculty-to-employee/user flows.
- **Education-Portal .NET:** UserDetails, roles and Course teacher ownership exist, but employment contracts, leave balances and HR lifecycle were not identified.

## E. Payroll and salary disbursement
**Purpose:** calculate and authorize staff pay from effective contracts, attendance, leave, allowances, deductions, advances and statutory rules.

**Target workflow:** lock payroll period → load active contracts/salary versions → calculate gross/net and statutory components using versioned jurisdiction/year rules → show anomaly preview → HR verifies staff/leave → Finance validates deductions/budget → authorized approver signs batch → create bank advice/payment instructions → post payroll journal → reconcile disbursement → publish private payslips → lock period; corrections use supplementary payroll/reversal.

**Repo audit**
- SchoolOS: no payroll entity, endpoint or screen found; build from scratch.
- eSchool: src/eSchool.Client/src/pages/hr/PayrollPage.tsx exists but initializes employee data with hard-coded sample salaries, CNIC and bank examples; no dedicated payroll API/domain/service was found. Treat as UI prototype/sample, not a production payroll engine.
- OpenEduCat: HR integration exists but a complete payroll engine, configured salary rules and Pakistan tax-year implementation were not verified in listed education add-ons.
- Education-Portal .NET: no payroll domain or API found; teacher/course assignment is not employment/payroll management.

## F. HR privacy and controls
- Restrict salary, CNIC, bank data, medical leave evidence and disciplinary files to authorized HR/payroll roles.
- Never ship realistic seeded personal identifiers in production UI.
- Version contracts and salary changes with effective dates.
- Separate leave/overtime approval from payroll calculation.
- Block payroll release for unresolved critical anomalies.
- Deactivate access at exit while retaining legally required records under retention policy.
