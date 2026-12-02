
# 03.3 — Academics, Timetable and Classroom Operations

## A. Academic management and master structure
**Purpose:** define the learning structure under which students enrol, teachers are assigned and outcomes are assessed.

**Actors:** Owner approves academic policy; Academic Coordinator configures years/terms/grades/sections/subjects/courses; Principal approves; teachers consume assignments.

**Target workflow:** create academic year and terms → configure curriculum, grade levels, classes, sections and capacity → create subjects/courses → assign qualified teachers → configure grading and attendance policy → preview duplicate codes, capacity, date and workload conflicts → approve/publish → open enrolment.

**Inputs/outputs:** year, term, curriculum, grade, section, subject/course, shift, teacher assignment, grading scale. Validate dates, unique codes, capacity, offering availability and teacher eligibility.

**Cross-module triggers:** published academic structure → admission eligibility, enrolment, attendance, timetable, fee schedules and exam setup.

~~~mermaid
flowchart TD
  Year["Create academic year and terms"] --> Structure["Configure curriculum, grades and sections"]
  Structure --> Subjects["Create subjects and courses"]
  Subjects --> Staff["Assign eligible teachers"]
  Staff --> Schedule["Build and validate timetable"]
  Schedule --> Review{"Coordinator / Principal approval"}
  Review -->|Changes| Structure
  Review -->|Publish| Active["Open academic operations"]
  Active --> Enrollment["Enrol students"]
~~~

**Repo audit**
- **SchoolOS — partial, split:** src/Modules/Organization/Domain/AcademicStructureEntities.cs and OrganizationAcademicEndpoints.cs contain academic years, grade levels and sections; src/Modules/Exams/Domain/ExamEntities.cs owns subjects/exam terms; src/Modules/Attendance/Domain/AttendanceEntities.cs owns staff/teacher-section assignment. src/Modules/Academics contains only .gitkeep. UI ExamsPage.tsx covers some subject/term setup, but no complete Academics module page was verified.
- **eSchool — basic model present:** src/Modules/Academics/AcademicEntities.cs defines AcademicSession, ClassLevel, Section and Subject. Frontend academic pages exist. A full course-enrolment/timetable backend was not verified.
- **Education-Portal .NET — implemented:** Domain/Entities/AcademicYear.cs, Term.cs, Course.cs, ClassOffering.cs, Enrolment.cs, GradingScale.cs and GradingBand.cs; Application/AcademicCalendar and Academics; Web endpoints AcademicYears.cs, Courses.cs, ClassOfferings.cs, SchoolCurricula.cs and Enrolments.cs; Angular features/academic-calendar and academics.
- **OpenEduCat — Odoo implementation:** openeducat_core/models/course.py, batch.py, subject.py, op_academic_year.py and op_academic_term.py with related views. Odoo timetable/attendance modules depend on classroom/timetable structure.

## B. Timetable and shifts
**Purpose:** create a collision-free, understandable timetable for students, teachers and rooms.

**Target workflow:** define periods, breaks and shifts → enter teacher availability, room capacity and weekly subject periods → generate/arrange schedule → resolve teacher/room/section collisions → coordinator approves → publish versions → substitutions and changes are recorded.

**Edge cases:** shared teacher, split classes, room unavailable, exam/holiday, half-day, substitute teacher, mid-week change. Outputs: student/teacher/room timetable, conflict list and history.

**Repo audit**
- SchoolOS: no timetable module found; TeacherSectionAssignment in src/Modules/Attendance/Domain/AttendanceEntities.cs is not a timetable generator.
- eSchool: no dedicated modern timetable model/API found.
- Education-Portal .NET: Domain/Entities/TimetableSlot.cs and Domain/Academics/TimetableConflicts.cs; Application/Timetable commands and conflict query; Web/Endpoints/TimetableSlots.cs; Angular features/academic-calendar. Conflict checks exist; an optimizer/generator is not established.
- OpenEduCat: openeducat_timetable/models/timetable.py and timing.py, wizard/generate_timetable.py, views/reports; attendance depends on timetable.

## C. Student and staff attendance
**Purpose:** record presence, support authorized corrections and notify the correct guardian.

**Student workflow:** teacher opens assigned section/date → system loads enrolled roster → mark Present/Absent/Late/Excused/Half-day → validate authorization and date lock → submit register → review exceptions → update summary → queue parent alert by policy. Correction requires reason and approval.

**Staff workflow:** staff clock in/out or authorized manual exception → match biometric/device record to employee and shift → calculate lateness/absence using campus calendar → approve corrections → feed leave/payroll.

**Inputs/outputs:** canonical student/staff ID, section, date/time, status, source/device, reason and approver. Do not let request-supplied names replace canonical IDs.

**Cross-module triggers:** student absence → guardian alert; staff absence → substitute search; staff attendance → payroll; attendance summary → report eligibility and analytics.

~~~mermaid
flowchart TD
  Roster["Load assigned roster and date"] --> Mark["Record attendance"]
  Mark --> Check{"Date unlocked and user authorized?"}
  Check -->|No| Block["Reject with reason"]
  Check -->|Yes| Save["Save register with actor/time"]
  Save --> Alert["Queue parent notice if permitted"]
  Save --> Summary["Update attendance summary"]
  Correction["Request correction with reason"] --> Approve["Authorized review"]
  Approve -->|Approve| Save
  Approve -->|Reject| Block
~~~

**Repo audit**
- **SchoolOS — implemented:** src/Modules/Attendance/Domain/AttendanceEntities.cs defines StaffMember, StaffRoleType and TeacherSectionAssignment; Endpoints/AttendanceEndpoints.cs exposes staff, assignment, section register, mark, summary and correction-list routes; persistence/migrations exist; UI frontend/schoolos-web/src/pages/schoolos/AttendancePage.tsx has rollcall/staff/summary. This is not a full HR system.
- **eSchool — implemented slice, hardening required:** src/Modules/Attendance/AttendanceEntities.cs; src/eSchool.WebAPI/Controllers/AttendanceController.cs marks daily attendance, queues notifications and broadcasts SignalR. Controller uses request SchoolId/default demo scope patterns; NotificationDispatchWorker simulates delivery instead of proving a provider integration.
- **Education-Portal .NET — not found:** no student attendance domain/API was identified in the .NET application. Separate OpenEduCat package has openeducat_attendance/models/attendance_register.py, attendance_sheet.py, attendance_line.py, attendance_session.py, views, wizard and reports.

## D. Assignments and homework
**Purpose:** teachers issue work, students submit, teachers provide feedback/marks.

**Target workflow:** teacher creates task for assigned course/class with instructions, files, issue/due dates, max mark and rubric → students receive notice → submit work → teacher grades or returns for correction → late/missing status recorded → approved grade feeds learning record without silently altering examination marks.

**Validation:** teacher assigned to course; safe attachments; due date/timezone; maximum marks; valid submission state.

**Repo audit:** no assignment domain identified in SchoolOS or Education-Portal .NET. eSchool modern backend has no verified homework API/domain. OpenEduCat has openeducat_assignment/models/assignment.py, assignment_sub_line.py and assignment_type.py with views/security/menu. Treat Odoo as separate reference implementation.

## E. Examinations, assessments, grading and report cards
**Purpose:** create assessment cycles, enter/review marks, publish reports and support promotion.

**Target workflow:** coordinator defines exam term/papers/date/max marks/weighting → teacher enters scores against authorized roster → validate max marks, absent/exempt status, ownership and lock → submit marksheet → coordinator reviews or returns corrections → Principal approves publication → system produces report card → parent/student see published result → promotion committee recommends progression/detention and Principal approves.

**Outputs:** timetable, marksheets, grade totals, report card, transcript, promotion decision and audit trail.

**Repo audit**
- **SchoolOS — implemented:** src/Modules/Exams/Domain/ExamEntities.cs has term/marksheet statuses and grading; src/Modules/Exams/Endpoints/ExamsEndpoints.cs exposes subject, term, paper, marksheet, save/submit/review and report-card APIs; persistence/migrations; UI frontend/schoolos-web/src/pages/schoolos/ExamsPage.tsx.
- **eSchool — UI/audit scope:** src/eSchool.Client/src/pages/academic/ExaminationsPage.tsx exists; Academics model has subjects/pass marks but a dedicated modern Exam/Marksheet API/controller was not found. Legacy audit docs describe workflows, not modern implementation.
- **Education-Portal .NET — implemented:** Domain/Entities/Assessment.cs, Score.cs, GradingScale.cs, GradingBand.cs and Domain/Academics/ReportCard.cs; Application/Academics; Web/Endpoints/Assessments.cs, Scores.cs, GradingScales.cs, ReportCards.cs; Angular features/exams.
- **OpenEduCat — Odoo implementation:** openeducat_exam/models/exam.py, exam_session.py, exam_attendees.py, exam_room.py, grade_configuration.py, marksheet_register.py, marksheet_line.py, result_line.py and result_template.py with views/wizards/reports.

## F. Activities, calendar and year rollover
**Purpose:** coordinate co-curricular activities, holidays, events and promotion/rollover.

**Activity workflow:** coordinator creates event/activity with campus, audience, schedule, capacity, consent/fee needs and owner → Principal approves → publish to calendar → notify parent/student → record participation → close with report/evidence.

**Rollover workflow:** freeze marks → approve/publish results → promotion recommendation → committee exception review → promote/retain/graduate/transfer → create next-year enrolment without overwriting old record → carry approved guardian/fee mappings → lock previous year.

**Repo audit:** SchoolOS no Activities/Event module found. Education-Portal Domain/Entities/CalendarEvent.cs, Holiday.cs, SchoolEvent.cs and Application/AcademicCalendar/Calendar; Web endpoints SchoolCalendar.cs and SchoolEvents.cs. OpenEduCat openeducat_activity/models/activity.py and activity_type.py. eSchool legacy audit describes calendar operations, but modern dedicated activities domain not verified. Complete promotion committee and rollover workflow is target design, not confirmed as implemented across repositories.
