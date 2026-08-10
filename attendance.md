# Attendance Module

## Overview

The Attendance Module is responsible for managing and tracking the attendance of participants in events.

It helps organizers record who attended an event, view attendance records, and generate basic attendance information.

## Features

* Record participant attendance
* Mark participants as Present or Absent
* View attendance records
* Update attendance status
* Search participants by name or ID
* Track attendance for individual events
* Calculate attendance percentage
* Maintain attendance history

## Attendance Status

Each participant can have one of the following attendance statuses:

* **Present** – Participant attended the event
* **Absent** – Participant did not attend the event

## Basic Attendance Flow

1. Organizer selects an event.
2. System displays the registered participants.
3. Organizer marks each participant as **Present** or **Absent**.
4. Attendance data is saved.
5. Organizer can view or update the attendance record later.

## Example

| Participant ID | Participant Name | Event           | Status  |
| -------------- | ---------------- | --------------- | ------- |
| P001           | Participant 1    | Coding Workshop | Present |
| P002           | Participant 2    | Coding Workshop | Absent  |
| P003           | Participant 3    | Coding Workshop | Present |

## Attendance Percentage

The system can calculate attendance percentage using:

**Attendance Percentage = (Number of Events Attended / Number of Registered Events) × 100**

### Example

If a participant attended 4 out of 5 registered events:

**Attendance Percentage = (4 / 5) × 100 = 80%**

## Suggested Data Fields

An attendance record may contain:

```text
Attendance ID
Participant ID
Participant Name
Event ID
Event Name
Date
Attendance Status
Marked By
```

## Access

Attendance management should primarily be available to:

* Event Organizers
* Administrators
* Authorized Volunteers

Participants should generally be able to **view their own attendance records** but should not be able to modify them.

## Future Improvements

* QR-code based attendance
* Automatic check-in and check-out
* Attendance reports
* Export attendance to CSV/PDF
* Attendance notifications
* Real-time attendance dashboard
* Duplicate check-in prevention
  # Dashboard

## Overview

The Dashboard provides a centralized view of the user's assigned labs, schedules, and pending tasks.

## Dashboard Features

### 1. Assigned Labs

Display all labs assigned to the user.

| Lab ID | Lab Name | Date | Time | Status |
|---|---|---|---|---|
| L001 | Computer Lab | 12 Aug 2026 | 10:00 AM | Assigned |
| L002 | Physics Lab | 14 Aug 2026 | 02:00 PM | Completed |

Users should be able to:
- View assigned labs
- Check lab date and time
- View lab location
- Check lab status

### 2. Schedule

Display upcoming schedules in chronological order.

| Date | Time | Event | Location |
|---|---|---|---|
| 12 Aug 2026 | 10:00 AM | Computer Lab | Lab 1 |
| 13 Aug 2026 | 11:00 AM | Team Meeting | Room 201 |
| 14 Aug 2026 | 02:00 PM | Physics Lab | Lab 2 |

Users should be able to:
- View today's schedule
- View upcoming schedules
- Check event time and location
- Identify completed and upcoming activities

### 3. Pending Tasks

Display tasks that still need to be completed.

| Task ID | Task | Due Date | Priority | Status |
|---|---|---|---|---|
| T001 | Mark Lab Attendance | 12 Aug 2026 | High | Pending |
| T002 | Submit Lab Report | 15 Aug 2026 | Medium | Pending |
| T003 | Update Participant List | 16 Aug 2026 | Low | Pending |

Users should be able to:
- View pending tasks
- Check deadlines
- Update task status
- Identify high-priority tasks

## Dashboard Layout

```text
----------------------------------------------------
|                  USER DASHBOARD                  |
----------------------------------------------------
| Assigned Labs | Today's Schedule | Pending Tasks |
----------------------------------------------------
|              |                   |               |
| Lab 1        | 10:00 AM          | Mark          |
| Lab 2        | Computer Lab      | Attendance    |
| Lab 3        | Lab 1             |               |
|              |                   | Submit Report |
----------------------------------------------------
|              Upcoming Activities                 |
----------------------------------------------------
| Date | Activity | Location | Status              |
----------------------------------------------------


