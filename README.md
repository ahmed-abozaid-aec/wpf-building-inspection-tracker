# Building Inspection Tracker

**C# and WPF · MVVM and commands · Observable collections**

## Overview

An AEC-themed WPF dashboard for preparing inspection checklists and reviewing inspection history during an application session.

Individual ITI WPF graduation project.

## What It Does

- Captures project, inspector, inspection type, date, checklist items, statuses and notes.
- Adds/removes checklist items and calculates Pass, Fail, N/A and pass-rate summaries.
- Supplies initial checklist entries for selected inspection types.
- Filters history by type, result and project-name search and displays a selected inspection's details.
- Exports a selected inspection as a plain-text report.

## How It Works

1. Create an inspection and prepare its checklist.
2. Submit it to the shared in-memory history.
3. Filter/select a record to inspect, delete or export its details.

## Technical Highlights

- C# and WPF
- MVVM and commands
- Observable collections
- Data binding
- Filtering and report output

## Scope and Limitations

- History is in memory and is recreated from demo records at launch; there is no persistent database.
- Pass/fail thresholds are application rules rather than asserted engineering acceptance standards.
- Export is one selected inspection's TXT report; the sidebar labels are not implemented navigation features.

**Model or data impact:** Maintains session data and can write a local inspection report.

## Validation and Evidence

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
