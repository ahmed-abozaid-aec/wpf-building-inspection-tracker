# Building Inspection Tracker

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?style=flat-square)
![WPF / MVVM](https://img.shields.io/badge/WPF-MVVM-5C2D91?style=flat-square)

A WPF desktop app for building inspections: build a checklist of Pass, Fail and N/A items with a live pass rate, submit it, then search, filter and export the inspection history.

*Individual project. ITI BIM Automation Development Track, WPF final project (March 2026). .NET 10, no NuGet packages.*

![Choosing Structural fills a ready-made checklist; a failed item is added, the inspection is submitted, then the history is opened, filtered, searched and one inspection is deleted](evidence/screenshots/bit-demo.gif)

**[▶ Watch the 1-minute walkthrough on YouTube](https://youtu.be/sOHVyjohOjE)**: the ready-made checklists, the live pass rate, the history with its filters and search, the text report and Delete.

**[Read the full case study](https://ahmed-abozaid-aec.github.io/building-inspection-tracker/)** on the portfolio website.

*Short version: [30-second demo clip](evidence/demo/bit-demo.mp4).*

## The problem

The assignment: a small inspection tool for site engineers. An inspector records a project, an inspection type and a checklist of items, each marked Pass, Fail or N/A. The app works out the result, and a second screen lists every inspection for review. The real goal was the structure: two screens that share one list of inspections through MVVM, with no click handlers in the window's code.

## What it does

**New Inspection tab**

- Project name, inspector name, inspection type (Structural, MEP, Safety, Finishing, Electrical) and a date, today by default.
- Adds checklist items with a status and notes, and removes them. Pass shows green, Fail red, N/A grey.
- Live counts under the list: items, Pass, Fail, N/A and the pass rate.
- **Add Item** is enabled only when the item has a name. **Submit Inspection** is enabled only when the project, inspector and type are filled in and the checklist has at least one item.
- Submit adds the inspection to the history and clears the form. **Clear All** empties it without submitting.

![The New Inspection tab with five items: three Pass, one Fail with the note "5 mm low", one N/A. Rate 75.0%, Submit enabled](evidence/screenshots/bit-new-inspection.png)

**Inspection History tab**

- One row per inspection: a ☑ or ☒ icon, project, type, pass rate, date and a **Delete** button. The rate is green from 80 %, orange from 50 % and red below.
- Search by project name, and filter by type and by result. Everything applies as you type or choose.
- The selected inspection's items appear in a details panel, with **Export to TXT**.
- A summary of the rows shown: the number of inspections and their average pass rate.

![The Inspection History tab with Tower B selected: its four items in the details panel, four inspections in all, average 72.9%](evidence/screenshots/bit-history.png)

## The pass rate

```
pass rate = Pass ÷ (Pass + Fail) × 100      N/A items are left out
result    = Passed at 80 % or more, otherwise Failed
```

The 80 % line is an application rule from the assignment, not an engineering acceptance standard. With no Pass or Fail item the rate is 0 % and the result is Failed.

Worked example, the sample inspection **Tower B** (Structural):

| Item | Status | Counts as |
|---|---|---|
| Foundation depth | Pass | 1 of 3 |
| Column alignment | Fail | 1 of 3 |
| Rebar spacing | Pass | 1 of 3 |
| Waterproofing | N/A | left out |

2 Pass ÷ 3 counted items = **66.7 %**, below 80 %, so the result is **Failed ☒**.

## Ready-made checklists

Choosing a type while the checklist is empty adds its usual items, all set to Pass, so the inspector only changes what failed:

| Type | Items added |
|---|---|
| Structural | Foundation, Columns, Beams |
| MEP | HVAC Ducts, Water Pipes |
| Safety | Fire Exits, Extinguishers |
| Finishing, Electrical | none |

![The checklist after choosing Structural, MEP and Safety on an empty form](evidence/screenshots/bit-ready-made-checklists.png)

## Search and filters

The search matches the project name, ignoring case. The type and result filters work together with it, and the summary always describes the rows on screen.

![Left: Filter by Result set to Failed shows three inspections, average 63.9%. Right: searching "tower" shows one, average 66.7%](evidence/screenshots/bit-filter-search.png)

## Text report

**Export to TXT** writes the selected inspection to `Inspection_Report_<project>.txt` on the Desktop and opens it. The report of the inspection in the first screenshot:

```
=== AEC BUILDING INSPECTION REPORT ===
Project Name: Sample Site
Inspector: Inspector A
Date: 2026-12-14
Type: Structural
Final Result: Failed (75.0%)
--------------------------------------
- Foundation | Status: Pass | Notes: 
- Columns | Status: Pass | Notes: 
- Beams | Status: Pass | Notes: 
- Slab level | Status: Fail | Notes: 5 mm low
- Waterproofing | Status: N/A | Notes: Not applicable
```

Every date, on screen and in the report, is written as `yyyy-MM-dd`.

## Architecture (MVVM)

```mermaid
flowchart LR
    W["MainWindow.xaml<br/>2 tabs, bindings, DataTemplates"] -- "DataContext, tab 1" --> N["NewInspectionViewModel<br/>form, checklist, live counts,<br/>Add / Remove / Submit / Clear"]
    W -- "DataContext, tab 2" --> H["HistoryViewModel<br/>search, filters, details,<br/>summary, Delete / Export"]
    N -- "Submit adds" --> C[("ObservableCollection of Inspection<br/>shared by both")]
    H -- "reads and deletes" --> C
```

- **One shared list.** The window creates one `ObservableCollection<Inspection>` and gives it to both view models. A submitted inspection appears in the history at once, with no event wiring between the tabs.
- **View models.** `NewInspectionViewModel` and `HistoryViewModel` derive from `ViewModelBase`, whose `SetProperty` raises a change only when a value really changes.
- **Commands.** All six commands use one `RelayCommand` class. Its `CanExecute` rule is re-checked through `CommandManager.RequerySuggested`, which is how Add Item, Submit and Export turn on and off by themselves.
- **Models.** `Inspection` and `InspectionItem` raise property changes. `Inspection` works out its pass rate, result and icon, and recalculates them when items are added or removed.
- **View.** The code-behind only loads the three sample inspections, sets the two DataContexts and shows the message of a failed export. The XAML has no `Click=` handler. Three `DataTemplate`s draw the checklist, the history rows and the details, and seven styles in `Window.Resources` give the buttons and text their look.

## How it is checked

- Builds with 0 errors and 0 warnings, with nullable reference checking on.
- A small test program built against the app calls the real models and view models: **45 checks, all passing**. They cover the sample data, the rate rule (exactly 80 % passes, N/A changes nothing), the colour bands, the date format, every filter and the search, Add Item, the ready-made lists, the live counts, Submit and its guards, Clear All, Remove, Delete, the export guard and a failed export.
- An on-screen run drives the real window through UI Automation, from an empty form through Submit, the filters, Export and Delete, and every number on screen was checked against the expected one.
- Every image above was captured from the running app. The three sample inspections are the examples printed in the assignment. `Sample Site` and `Inspector A` are invented.

## Limits

- Nothing is saved. Every start shows the same three sample inspections, and new ones are lost when the window closes.
- Items cannot be edited after they are added, only removed.
- Choosing a type does not replace a checklist that already has items. Finishing and Electrical have no ready-made items.
- The search covers the project name only.
- Export covers the one selected inspection, as text. If the report cannot be saved, a message says so; characters Windows does not allow in a file name become `_`. An existing report with the same name is overwritten.
- Delete has no confirmation step.
- The side menu (Inspections, Reports, Settings) is a placeholder and does nothing.

---

[Ahmed Abozaid](https://github.com/ahmed-abozaid-aec) · BIM Developer · [Portfolio](https://ahmed-abozaid-aec.github.io/) · Project documentation only. Source code is not included.
