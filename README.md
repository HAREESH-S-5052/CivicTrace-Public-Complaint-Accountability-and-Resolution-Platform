# CivicTrace

**Public Complaint Accountability and Resolution Platform**

CivicTrace is a proposed platform for helping residents report local infrastructure and public service issues, and follow each report through to a documented resolution. It connects citizens with the government departments responsible for roads, drainage, waste collection, streetlights, and other civic services.

> **Project status:** The current repository contains an EduTrack student management application. CivicTrace is the product concept described here; the complaint management features below are proposed and are not implemented in the current app.

## The problem

Citizens can report problems such as potholes, blocked drains, uncollected garbage, or broken streetlights, but often have little visibility into who received the report, what action was taken, or when the issue will be resolved. This makes follow-up difficult for residents and accountability difficult for the public.

## The proposed solution

CivicTrace provides a shared, trackable workflow from complaint submission to resolution. Citizens can report an issue with its location and supporting details, departments can triage and update assigned cases, and the public can see progress and service performance.

## Proposed features

- **GPS-based reporting:** Capture the issue location from the citizen's device, with a map pin and an option to adjust or enter the location manually.
- **Duplicate detection:** Flag likely reports about the same nearby issue so staff can review and link them while preserving each citizen's submission and updates.
- **Department assignment:** Route complaints to the responsible department based on issue category and location, with staff able to correct the assignment when needed.
- **Status tracking:** Give each complaint a reference number and a clear history of status changes, department updates, and timestamps.
- **Overdue escalation:** Track service deadlines and alert supervisors when an unresolved complaint passes its target response or resolution time.
- **Resolution evidence:** Let authorized staff attach before-and-after photos and a resolution note, creating a visible record of the work completed.
- **Public performance dashboard:** Show department-level volumes, resolution times, overdue cases, and resolution rates so residents can understand service performance.

## Example complaint lifecycle

1. A resident submits a complaint with a category, description, and location.
2. The platform checks for nearby reports that may describe the same issue.
3. The complaint is assigned to the responsible department and receives a tracking reference.
4. The resident and public status page can follow updates as staff review and work on the issue.
5. If the service deadline is missed, the complaint is escalated to a supervisor.
6. Staff record the outcome and add resolution evidence; the complaint is marked resolved and reflected in department statistics.

## User roles

| Role | Typical capabilities |
| --- | --- |
| Citizen | Submit complaints, provide location and evidence, track reports, and view public metrics. |
| Department staff | Review the assigned queue, update status, add notes, and document work completed. |
| Administrator | Manage departments, categories, service targets, staff access, routing rules, and platform-wide reporting. |
| Public | View published complaint statuses and department performance without needing to manage cases. |

## Repository status and running the current app

This repository currently implements EduTrack, a student management system using a static HTML/CSS/JavaScript frontend and a Node.js REST API backed by SQLite. It does not currently implement CivicTrace's complaint submission, GPS, duplicate detection, department workflow, escalation, evidence, or civic performance dashboard.

To run the current application, install a recent Node.js version that supports `node:sqlite`, then run from the repository root:

```powershell
node server/server.js
```

Open [http://localhost:3000](http://localhost:3000). On Windows, `start-server.bat` is also provided as a launcher. The existing app's test suite can be run with:

```powershell
node tests/api.test.js
```

These commands run the existing EduTrack app and tests; they do not enable the proposed CivicTrace features.

## Suggested CivicTrace implementation outline

An implementation could organize the service around a complaint record, a public status view, and role-based staff queues. A complaint record would typically include a public reference, category, description, coordinates or address, status, assigned department, timestamps and service deadline, duplicate links, and evidence references. Staff actions should be recorded in an audit history, while private reporter details and sensitive attachments should be access-controlled.

Possible initial milestones:

1. Define complaint categories, departments, statuses, and service targets.
2. Build citizen submission and tracking flows, including consent-aware location capture.
3. Add staff authentication, triage queues, assignment, and status history.
4. Add duplicate review, overdue escalation, and resolution evidence.
5. Publish privacy-conscious department metrics and operational reporting.

## Principles

- Make progress and ownership understandable to residents.
- Keep an auditable history of assignments and status changes.
- Collect only the personal information needed to handle a complaint.
- Distinguish confirmed duplicates from suggestions that need staff review.
- Publish aggregate performance data without exposing private reporter information.
