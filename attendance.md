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


