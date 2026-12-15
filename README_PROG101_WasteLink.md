# WasteLink – PROG101 Assignment

## Project
WasteLink is a proposed community waste collection reporting and monitoring system. It is a logical design for an academic assignment, not a deployed service.

## Problem addressed
Residents may have difficulty recording and tracking missed household collection or overflowing communal waste points. WasteLink provides structured reporting, reference numbers, duplicate checking, officer review, assignment and status tracking.

## Main roles
- Resident / Reporter: submit a report and check its status.
- Authorised Officer: review, prioritise, assign, update and close reports.

## Core logical process
1. Collect reporter, community, landmark, issue type and description.
2. Validate all required fields and permitted issue categories.
3. Check for an unresolved report at the same community, landmark and issue type.
4. If a duplicate exists, show the existing reference.
5. Otherwise, generate a unique reference, save the report as `RECEIVED` and add it to the officer queue.
6. An authorised officer reviews the report, sets priority and assigns a collection team if available.
7. Record status changes and the final outcome.

## Report statuses
`RECEIVED`, `UNDER_REVIEW`, `ASSIGNED`, `OPEN_NO_TEAM_AVAILABLE`, `RESOLVED`, `REJECTED`.

## Repository structure
```text
PROG101_Assignment1_StudentName_StudentID/
├── README.md
├── LICENSE
├── report/
├── flowcharts/
├── pseudocode/
└── docs/
```

## Academic note
The assignment requires logical design, not source code. No working application is claimed by this repository plan. Replace `StudentName` and `StudentID` in the repository name with your actual details. Add screenshots of the real GitHub repository and commit history after creating them.

## SDG and DPG
The primary alignment is SDG 11, especially Target 11.6 on municipal waste management. The design could have DPG potential if implemented with an approved open licence, documentation, platform independence, data export, privacy safeguards and other DPG Standard requirements. It is not currently certified or listed as a Digital Public Good.

## Suggested commit sequence
1. Initial README and project structure.
2. Add problem analysis and proposed solution.
3. Add algorithm and pseudocode.
4. Add flowchart.
5. Add logical design and test scenarios.
6. Add SDG, open-source and DPG rationale.
7. Final report review and documentation update.
