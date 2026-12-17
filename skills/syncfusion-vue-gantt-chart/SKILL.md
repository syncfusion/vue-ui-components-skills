---
name: syncfusion-vue-gantt-chart
description: "Implement Syncfusion Vue Gantt Chart (@syncfusion/ej2-vue-gantt) for Vue 2 and Vue 3. Use this when building project scheduling interfaces with task timelines, dependencies, and resource management. Covers data binding, task scheduling, columns, filtering, editing, Excel/PDF export, critical path, and resource allocation. Supports ejs-gantt and GanttComponent."
metadata:
  author: "Syncfusion Inc"
  version: "34.1.29"
---

# Implementing Syncfusion Vue Gantt Chart

A project management component that renders a Microsoft Project-like interface for scheduling and managing tasks, dependencies, and resources in Vue 2 and Vue 3 applications.

## When to Use This Skill

Use this skill when the user needs to:
- **Set up the Gantt Chart** in a Vue 2 (Vue CLI) or Vue 3 (Vite) project
- **Bind data** — local arrays, self-referential data, or remote DataManager sources
- **Schedule tasks** — auto/manual modes, duration units (day, hour, minute, week, month), baselines, unscheduled tasks, work calendar
- **Manage task dependencies** — FS, FF, SS, SF predecessor types with restriction control, connector lines
- **Edit tasks** — cell editing, dialog editing, taskbar drag/resize, taskbar draw for unscheduled tasks, adding/deleting rows, indent/outdent
- **Work with resources** — assign resources, resource view, multi-taskbar view
- **Configure columns** — reorder, resize, freeze, span, templates, WBS, serial number, checkbox
- **Customize the timeline** — top/bottom tiers, zooming, time units (hour to decade), infinite scrolling
- **Filter and sort** — column menu filter, Excel-like filter, toolbar search, sorting
- **Select rows or cells** — row/cell selection with hierarchy checkbox modes, selection events
- **Use the toolbar** — built-in items (Add, Edit, Delete, Search, ExpandAll…) and custom items
- **Customize taskbars and labels** — templates, data markers/indicators, tooltips (taskbar / connector line / baseline / timeline), label settings
- **Add event markers and holidays** — project milestone lines, non-working days
- **Manage calendars** — project calendar with working hours/holidays, task-specific calendars for custom scheduling
- **Export** — Excel (single/multiple Gantt, custom data) and PDF (headers, footers, custom)
- **Control layout** — splitter position, loading animation, state persistence
- **Undo / Redo** actions in the Gantt
- **Enable virtual scrolling** for large datasets
- **Configure timezone and globalization** — locale, RTL, timezone offset
- **Context menu** — right-click quick actions for rows and column headers
- **Critical path** — highlight tasks that determine the project end date
- **Advanced schedule visualization** — task non-working highlights, recurrence and inherited task calendars, rollups, S-Curve, progress line, segmented task tooltips, and multiple baselines
- **Advanced task and column features** — inactive tasks, copy/paste, stacked headers, aggregate columns, and ICS export
- **High-volume rendering** — DOM and timeline virtualization, including cross-page dependency rendering in PDF export

## Component Overview

| Feature | Module to Inject | Key Property / API |
|---|---|---|
| Editing | `Edit` | `editSettings` |
| Filtering | `Filter` | `allowFiltering` |
| Sorting | `Sort` | `allowSorting` |
| Selection | `Selection` | `selectionSettings` |
| Toolbar | `Toolbar` | `toolbar` |
| Day Markers | `DayMarkers` | `eventMarkers`, `holidays` |
| Excel Export | `ExcelExport` | `excelExport()` |
| PDF Export | `PdfExport` | `pdfExport()` |
| Virtual Scroll | `VirtualScroll` | `enableVirtualization` |
| Critical Path | `CriticalPath` | `enableCriticalPath` |
| Undo / Redo | `UndoRedo` | `enableUndoRedo`, `undoRedoStepsCount`, `undoRedoActions` |
| Column Menu | `ColumnMenu` | `showColumnMenu` |
| Context Menu | `ContextMenu` | `contextMenuItems` |
| Inactive Tasks | `InactiveTask` | `taskFields.inActiveState` |
| DOM Virtualization | `DomVirtualization` | `enableDomVirtualization`, `domVirtualizationSettings` |
| S-Curve | `SCurve` | `sCurveSettings` |
| Progress Line | `ProgressLine` | `progressLine` |
| ICS Export | `IcsExport` | `allowIcsExport`, `icsExport()` |
| Aggregate Columns | `Aggregate` | `aggregates` |

**Package:** `@syncfusion/ej2-vue-gantt`  
**Component tag:** `<ejs-gantt>`  
**Composition API import:** `GanttComponent as EjsGantt`  
**Options API component key:** `'ejs-gantt': GanttComponent`

## Navigation Guide

### Getting Started
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- Vite (Vue 3) and Vue CLI (Vue 2) project setup
- Installing `@syncfusion/ej2-vue-gantt` and theme package
- CSS reference using Syncfusion theme packages
- Composition API and Options API registration
- Minimal working example with `taskFields`
- Module injection pattern (`provide`)
- Quasar framework setup
- Error handling with `actionFailure`

### Data Binding
📄 **Read:** [references/data-binding.md](references/data-binding.md)
- Local array data (hierarchical and self-referential/flat with `parentID`)
- Remote data with DataManager (ODataV4, WebAPI)
- Remote save persistence with `RemoteSaveAdaptor` (`batchUrl`)
- Sending extra parameters to the server via `load` + `Query.addParams()`
- Handling server exceptions using `actionFailure`
- Binding data from external Ajax requests (local binding)
- Load-on-demand (lazy load child rows)
- Immutable data mode
- Large data virtual scrolling

### Task Scheduling
📄 **Read:** [references/task-scheduling.md](references/task-scheduling.md)
- Auto, Manual, Custom scheduling modes (`taskMode`)
- `Auto` (default): dates validated against working time, holidays, weekends, predecessors
- `Manual`: all dates taken as-is from data source — no auto-adjustment
- `validateManualTasksOnLinking: true` — enforce predecessor dates even in Manual mode
- Custom mode: per-task scheduling via `taskFields.manual` boolean field (`true` = manual)
- `taskFields` mapping (id, name, startDate, endDate, duration, durationUnit, progress, parentID, dependency, work, type, notes, etc.)
- Global duration unit (`durationUnit` — `day`, `hour`, `minute`, `week`, `month`; default `day`)
- Map per-task duration unit via `taskFields.durationUnit` data field
- Inline duration unit in duration string: `'3days'`, `'12hours'`, `'1800minutes'`, `'2weeks'`, `'3months'`
- Week and month duration units with configurable days per week/month (`daysPerWeek`, `daysPerMonth`)
- Unscheduled task types: start-only, end-only, duration-only, milestone (`duration: 0`)
- `allowUnscheduledTasks: false` auto-fills missing dates with duration=1 + project start
- Working time range (`dayWorkingTime` with `from`/`to` — inject `DayMarkers`)
- Inactive tasks (`InactiveTask`, `taskFields.inActiveState`) excluded from scheduling rollups, predecessors, and critical-path calculation while remaining in the row/chart
- Per-day working hours (`weekWorkingTime` — overrides `dayWorkingTime` for listed days; unlisted days fall back to `dayWorkingTime`)
- Non-working days: `workWeek` array + `highlightWeekends`
- `includeWeekend: true` to count weekends in duration calculations

### Calendar Settings
📄 **Read:** [references/calendar-settings.md](references/calendar-settings.md)
- Project calendar (`calendarSettings.projectCalendar`) — default working hours and holidays for all tasks
- Task calendars (`calendarSettings.taskCalendar`) — custom calendars for specific tasks via `taskFields.calendarId`
- Working time configuration (from/to times per day) and calendar exceptions
- Holiday definitions and non-working day management
- Interaction with global working time settings (`dayWorkingTime`, `weekWorkingTime`)
- Impact on duration calculation, scheduling, and dependencies
- Assignment of task calendars to tasks for team-specific or region-specific scheduling
- Task-calendar inheritance through `parentId`; child values override parents, and unresolved values fall back to project/global calendar settings
- Recurring holidays/exceptions with daily, weekly, monthly, and yearly rules
- Project/task non-working time highlighting through `highlightProjectNonWorkingTime` and `highlightTaskNonWorkingTime`

### Baseline
📄 **Read:** [references/baseline.md](references/baseline.md)
- Enabling baseline visualization (`renderBaseline: true`)
- Baseline field mapping (`baselineStartDate`, `baselineEndDate`, `baselineDuration`)
- Baseline milestone creation (`baselineDuration: 0`)
- Color customization via `baselineColor` property or `.e-baseline-bar` CSS class
- **Baseline templates** — `baselineTemplate` for custom rendering, multiple baselines per task (original vs revised)
- Template API access to internal metrics (`baselineTop`, `baselineHeight`, `taskBarHeight`, `getTaskLeft()`)
- Render multiple baselines (compare original/revised/draft schedules)
- Best for: schedule variance tracking, milestone planning, phase comparisons
- Primary baseline plus up to five additional baselines (`baselineStartDate1...5`, `baselineEndDate1...5`, `baselineDuration1...5`)
- `setBaseline(index)`, `showBaseline('baselineN', visible)`, and `clearBaseline('baselineN')`

### Task Constraints
📄 **Read:** [references/task-constraints.md](references/task-constraints.md)
- 8 constraint types table: ASAP (0), ALAP (1), MSO (2), MFO (3), SNET (4), SNLT (5), FNET (6), FNLT (7)
- `taskFields.constraintType` — maps numeric constraint type field from data
- `taskFields.constraintDate` — maps the constraint date field from data
- Strict constraint types that trigger violation popup: MSO, MFO, SNLT, FNLT
- `actionBegin` with `requestType === 'validateTaskViolation'` — intercept violations
- `args.validateMode.respectMustStartOn/Off` flags — silent enforcement (suppress popup)
- All four flags: `respectMustStartOn`, `respectMustFinishOn`, `respectStartNoLaterThan`, `respectFinishNoLaterThan`
- Display constraint name as right label via named slot + `data.ganttProperties.constraintType`
- Required modules: `Selection`, `Toolbar`, `DayMarkers`, `Edit`, `Filter`, `Sort`, `ContextMenu`

### Task Dependencies
📄 **Read:** [references/task-dependencies.md](references/task-dependencies.md)
- Predecessor types: FS, SS, FF, SF — format `"{ID}{Type}"` e.g. `"2FS"`, `"3SS"`
- Restrict allowed dependency types via `allowedDependencyTypes` property (array of allowed types)
- Dependency type validation during parsing, dialog editing, and taskbar editing
- Lag/lead with unit suffix: `"2FS+2days"`, `"4FF+960m"`, `"7SS+16h"`, `"3FS-1days"`
- Multiple predecessors comma-separated: `"2FS,3FF"`
- `taskFields.dependency` — maps predecessor string field
- `allowParentDependency: true` (default) — allow parent-to-parent/child links
- Connector lines render automatically when `dependency` is mapped
- Interactive drawing: drag taskbar handle — requires `Edit` module + `allowTaskbarEditing: true`
- `autoUpdatePredecessorOffset: true` — recalculates offsets on initial load to match calendar-adjusted positions
- Runtime toggle: `this.$refs.gantt.ej2Instances.autoUpdatePredecessorOffset = value`
- `updateOffsetOnTaskbarEdit: false` — disables auto offset update when dragging taskbar
- `actionBegin` with `requestType === 'validateLinkedTask'` — handle dependency validation
- `args.validateMode.respectLink` — revert edit if it violates link
- `args.validateMode.removeLink` — remove link and keep edit
- `args.validateMode.preserveLinkWithEditing` — update offset and keep both (default `true`)
- Validation dialog: shown when all modes disabled; 2 or 3 options depending on direction
- Show/hide lines: `.e-gantt-dependency-view-container` `visibility` CSS toggle
- Cross-page PDF dependency rendering: `PdfExport`/`pdfExport({ showPredecessorLines: true })`; disable with `false`

### Managing Tasks (Editing)
📄 **Read:** [references/managing-tasks.md](references/managing-tasks.md)
- Enabling editing (`editSettings`) — inject `Edit` module
- Cell editing (Auto mode), dialog editing, taskbar editing
- Cell edit types: `numericedit`, `dropdownedit`, `booleanedit`, `datepickeredit`, `datetimepickeredit`
- Cell edit template (`create`/`write`/`read`/`destroy` hooks)
- Disable editing for a specific column (`columns.allowEditing: false`)
- Read-only Gantt (`readOnly: true`)
- Adding tasks via toolbar, context menu, or `editModule.addRecord()`
- Open new task dialog with default values (`actionBegin` + `beforeOpenAddDialog`)
- Customize dialog tabs (`addDialogFields` / `editDialogFields` with `fields` and `additionalParams`)
- Customize Notes tab with RTE `inlineMode` via `additionalParams`
- Deleting tasks via toolbar or `editModule.deleteRow()`; confirm dialog with `showDeleteConfirmDialog`
- Indent and outdent — toolbar items or `indent()` / `outdent()` methods
- Splitting tasks at load time — **Hierarchical** (`taskFields.segments` with embedded `Segments` array) or **Self-referential** (`taskFields.segmentId` + `segmentData` flat collection), dynamically via context menu, dialog, or `splitTask()`
- Merging segments via context menu or drag; limitations (no parent/milestone splits)
- Taskbar editing: drag, resize, progress handle, connector points
- Prevent taskbar editing for specific tasks (`taskbarEditing` event + `args.cancel`)
- Hide taskbar edit handles via `queryTaskbarInfo` + CSS `.e-preventEdit`
- Taskbar editing tooltip (`tooltipSettings.editing` template)
- Touch interaction: double-tap, tap-and-drag, connector point tap
- Column validation rules (`columns.validationRules`)
- Custom validation (callback function in `validationRules`)
- Dependency/Resource grid validation via `actionBegin` (`beforeOpenEditDialog`)
- Server-side CRUD with `UrlAdaptor` + `batchUrl` (`added`/`changed`/`deleted` collections)
- `updateRecordByID()`, `addRecord()`, `deleteRecord()`, `indent()`, `outdent()`
- Copy/paste: `allowTaskCopyPaste: true`, row selection (`Row`/`Both`), `Multiple` selection, and `editSettings.allowAdding: true`; Ctrl/Cmd+C and Ctrl/Cmd+V
- Inactive task fields and hierarchy/dependency behavior: map `taskFields.inActiveState`, inject `InactiveTask`, and update with `updateInActiveTaskStateByID()`

### Taskbar Draw
📄 **Read:** [references/taskbar-draw.md](references/taskbar-draw.md)
- Enable taskbar draw (`allowTaskbarDraw: true` in `editSettings`) — create/schedule unscheduled tasks via timeline drag
- Automatic calculation of start date, end date, and duration from drawn taskbar
- Draw interaction respects working time, holidays, weekends, and task calendars
- Scheduling output with generated fields (StartDate, EndDate, Duration)
- Prerequisites and related settings for proper task scheduling
- Partial data handling (fully unscheduled, partially scheduled, already scheduled)
- Interaction with dependencies and task types (parent, milestones, split tasks)
- Best practices for combining with editing and calendar integration

### Resources
📄 **Read:** [references/resources.md](references/resources.md)
- Defining resource collection and `resourceFields`
- Assigning resources to tasks (`resourceInfo`)
- Resource view layout
- Multi-taskbar view
- Resource unit and work allocation

### Columns
📄 **Read:** [references/columns.md](references/columns.md)
- Column definition (`field`, `headerText`, `width`, `format`)
- `ColumnsDirective` / `e-columns` + `e-column` directives
- Column reordering, resizing, spanning
- Frozen columns
- Column menu
- Column templates
- WBS (work breakdown structure) column
- Serial number column — auto-incremented display column with behavior during sorting, filtering, virtualization, and paging
- Responsive columns
- Checkbox selection column
- Stacked headers: nested `columns: [{ headerText, columns: [...] }]`, including multiple header levels
- Aggregate columns: inject `Aggregate`; configure `aggregates[].columns[]` with `field`, `type`, `columnName`, `format`, and `footerTemplate`; built-in `Sum/Average/Min/Max/Count/Custom`

### Timeline
📄 **Read:** [references/timeline.md](references/timeline.md)
- `timelineSettings` — top tier and bottom tier units
- Time units: Hour, Day, Week, Month, Year, Decade
- Custom timeline labels / formatters
- Zooming (zoom in, zoom out, zoom to fit)
- `timelineUnitSize`
- `timelineViewMode` shortcut (set both tiers at once)
- `viewStartDate` / `viewEndDate` — fixed visible date range
- `weekStartDay` — custom first day of week (0–6)
- `updateTimescaleView` — auto-update timescale on task changes
- `showTooltip` — timeline cell tooltip on hover
- `showWeekend` — show or hide weekend columns
- `timelineTemplate` — custom cell content for timeline tiers
- `enableInfiniteTimelineScroll` — enable infinite horizontal scrolling (extends timeline dynamically as user navigates)

### Filtering and Sorting
📄 **Read:** [references/filtering-and-sorting.md](references/filtering-and-sorting.md)
- Column menu filtering (`allowFiltering`)
- Excel-like filter
- Toolbar search box
- `filterSettings` configuration
- Column sorting (`allowSorting`)
- Multi-column sorting
- `sortSettings`
- Programmatic `gantt.search(key)` method
- `searchSettings` — fields, operator, ignoreCase
- Keyboard shortcuts for sort add / remove
- Sorting events via `actionBegin` / `actionComplete` (`args.requestType === 'sorting'`)
- Touch sorting: tap column headers; multi-column sorting uses a popup

### Selection
📄 **Read:** [references/selection.md](references/selection.md)
- `allowSelection: false` — disable selection
- Selection mode: `'Row'` / `'Cell'` / `'Both'`
- Selection type: `'Single'` / `'Multiple'`
- `selectedRowIndex` — pre-select a row on initial load
- Select rows dynamically (`selectRow`, `selectRows`)
- Select rows based on condition via `dataBound`
- Cell selection — `getSelectedRowCellIndexes()`
- Multiple cell selection with Ctrl+Click
- Select cell dynamically (`selectCell`)
- Toggle selection (`enableToggle`)
- Hover highlighting (`enableHover`)
- `selectionSettings` full reference table
- Programmatic APIs (`clearSelection`, `getSelectedRecords`, `getSelectedRowIndexes`)
- Full events table (rowSelecting, rowSelected, rowDeselecting, rowDeselected, cellSelecting, cellSelected, cellDeselected)
- Prevent row selection via `rowSelecting` (`args.cancel = true`)
- Prevent cell selection via `cellSelecting` (`args.cancel = true`)
- Checkbox selection with `checkboxMode` options and hierarchy modes
- Hierarchy checkbox modes: `'Self'` (independent), `'Hierarchy'` (propagate through tree), `'FilteredHierarchy'` (propagate within filtered view)
- Selection state propagation through parent-child relationships
- Checkbox selection with collapsed/expanded records
- Touch interaction (single tap + multi-select popup)

### Toolbar
📄 **Read:** [references/toolbar.md](references/toolbar.md)
- Built-in toolbar items: Add, Edit, Update, Delete, Cancel, Search, ExpandAll, CollapseAll, ZoomIn, ZoomOut, ZoomToFit, ExcelExport, PdfExport, PrevTimeSpan, NextTimeSpan, Undo, Redo
- Custom toolbar items with `click` handler
- Toolbar events

### Taskbar and Labels
📄 **Read:** [references/taskbar-and-labels.md](references/taskbar-and-labels.md)
- Taskbar customization (height, color, template)
- `labelSettings` — left, right, taskLabel
- Data markers / indicators
- Task tooltips
- Connector line tooltip
- Baseline tooltip
- Timeline tooltip
- Progress bar customization
- Parent and milestone taskbar appearance
- Segmented task tooltip (`tooltipSettings.showSegmentTooltip: true`) for split-task segments and task-level gap hover
- Rollups (`showRollups: true`, `taskFields.isRollup`) on parent taskbars
- Progress line (`progressLine.statusDate`, `lineColor`, `lineWidth`; inject `ProgressLine`)
- S-Curve (`sCurveSettings.visible`, `dataSet[]`, inject `SCurve`)

### Event Markers and Holidays
📄 **Read:** [references/event-markers-and-holidays.md](references/event-markers-and-holidays.md)
- `eventMarkers` — vertical lines with labels on key dates
- `holidays` — non-working day highlights
- Working time configuration
- Weekend highlights (`highlightWeekends`)
- Inject `DayMarkers` module

### Export (Excel and PDF)
📄 **Read:** [references/export.md](references/export.md)
- Excel export (basic, custom data source, multiple Gantt charts)
- PDF export (basic, header/footer, customization)
- Export properties and callbacks
- ICS export (`IcsExport`, `allowIcsExport`, `IcsExport` toolbar item, `icsExport()`), including summary, milestone, unscheduled-task filters and timezone
- PDF cross-page predecessor rendering; control with `showPredecessorLines` in `pdfExport()` options

### Rows and Scrolling
📄 **Read:** [references/rows-and-scrolling.md](references/rows-and-scrolling.md)
- `rowHeight` — uniform row height in pixels (default `46px`)
- `collapseAllParentTasks: true` — start all parents collapsed
- `taskFields.expandState` — map a boolean data field to per-task expand/collapse state
- `expanding` / `collapsing` events — `args.cancel = true` to block specific rows
- `expanded` / `collapsed` events — fire after action (no cancel)
- `rowDataBound` — style entire rows; `queryCellInfo` — style individual cells
- Alternate row styling: `.e-altrow` (grid) + `tr.e-chart-row:nth-child(even)` (chart)
- Row spanning via `queryCellInfo` `args.rowSpan`
- `columns.clipMode` — `Clip` | `Ellipsis` | `EllipsisWithTooltip` (default)
- Row drag and drop — inject `RowDD`, `Edit`; `allowRowDragAndDrop: true`
- `allowTaskbarDragAndDrop` — taskbar position drag between rows
- `rowDragStartHelper` — prevent drag conditionally via `args.cancel`
- `rowDrop` — validate/cancel drop; `args.dropPosition` = `'above'|'below'|'child'`
- `reorderRows(fromIndexes, toIndex, position)` — programmatic row reorder
- `scrollToDate('MM/DD/YYYY')` — scroll timeline to a date
- `scrollToTask('id')` — scroll chart to a task's taskbar
- `setScrollTop(px)` — vertical scroll; also via `ganttChartModule.scrollObject.setScrollTop()`
- Responsive container: `height: '100%'`, `width: '100%'` (parent needs explicit height)
- Virtual scrolling: `enableVirtualization: true`, inject `VirtualScroll`
- `enableTimelineVirtualization` — render only visible timeline columns
- DOM virtualization: `enableDomVirtualization: true`, inject `DomVirtualization`, configure `domVirtualizationSettings.rowBuffer` (default `20`)

### Layout and Splitter
📄 **Read:** [references/layout-and-splitter.md](references/layout-and-splitter.md)
- `splitterSettings` — column index or position
- Loading animation
- State persistence (`enablePersistence`)
- localStorage key format (`'gantt' + componentId`)
- Get / set persisted state manually
- Prevent specific properties from persisting (`addOnPersist` override)
- Restore header templates after reload (`getPersistData` + `treeGrid.setProperties`)
- What does NOT persist (column template, headerText, headerTemplate, formatter, valueAccessor)
- Global and local context configuration
- Height, width, and responsive layout

### Undo / Redo
📄 **Read:** [references/undo-redo.md](references/undo-redo.md)
- Enabling undo/redo (`enableUndoRedo: true`, inject `UndoRedo`)
- `undoRedoStepsCount` — history depth
- `undoRedoActions` — restrict which actions are tracked
- Full supported actions table (19 action types including ZoomIn/Out, ColumnResize, etc.)
- Toolbar Undo/Redo items
- Programmatic `undo()` / `redo()`
- `getUndoActions()` / `getRedoActions()`
- `clearUndoCollection()` / `clearRedoCollection()`

### Accessibility
📄 **Read:** [references/accessibility.md](references/accessibility.md)
- WCAG 2.1 Level AA compliance
- Keyboard navigation (grid, toolbar, context menu shortcuts)
- ARIA roles and attributes (treegrid, row, gridcell, columnheader, dialog)
- Theme support (tailwind3, material, material3, bootstrap5, fluent, fabric, highcontrast) via npm theme packages
- Screen reader support (NVDA, JAWS, VoiceOver) — taskbarAriaLabel customization via queryTaskbarInfo
- Focus management and autoFocusTasks

### Programmatic Methods
📄 **Read:** [references/gantt-methods.md](references/gantt-methods.md)
- Access instance via `this.$refs.gantt` (Options API) — `ref="gantt"` on `<ejs-gantt>`
- **Column:** `autoFitColumns(fieldNames?)`, `getGanttColumns()`, `getGridColumns()`, `refreshColumns()`, `reorderColumns(from, to)`
- **Task editing:** `cancelEdit()`, `changeTaskMode(data)`, `convertToMilestone(id)`, `deleteRecord(taskDetail)`, `updateRecordByIndex(index, data)`, `updateTaskId(currentId, newId)`
- **Row expand/collapse:** `expandByID()`, `expandByIndex()`, `collapseByID()`, `collapseByIndex()`
- **Split/Merge:** `splitTask(taskId, splitDate)`, `mergeTask(taskId, segmentIndexes)`
- **Predecessor:** `removePredecessor(id)`
- **Querying:** `getRecordByID(id)`, `getRecordByIndex()`, `getTaskByUniqueID(id)`, `getTaskInfo(taskId)`, `getCurrentViewData()`, `getExpandedRecords(records)`, `getCriticalTasks()`
- **DOM access:** `getRowByID(id)`, `getRowByIndex(index)`, `getTaskbarHeight()`
- **Formatting helpers:** `getDurationString(duration, unit)`, `getWorkString(work, unit)`
- **Scroll:** `scrollToTask(taskId)`, `setScrollTop(scrollTop)`, `updateChartScrollOffset(left, top)`
- **Data:** `updateDataSource(dataSource, args)`
- **Sort:** `removeSortColumn(columnName)`
- **Selection:** `selectCells(rowCellIndexes)` — requires `selectionSettings.mode: 'Cell'`

### Context Menu
📄 **Read:** [references/context-menu.md](references/context-menu.md)
- Inject `ContextMenu`, `Edit`, `Sort`, `Resize`, `Selection` modules
- Enable: `enableContextMenu: true`, `allowSorting: true`, `allowResizing: true`
- Default built-in items table: `AutoFit`, `AutoFitAll`, `SortAscending`, `SortDescending`, `TaskInformation`, `Add`, `Indent`, `Outdent`, `DeleteTask`, `Save`, `Cancel`, `DeleteDependency`, `Convert`
- Custom items: mix built-in strings + descriptor objects `{ text, id, target, iconCss }`
- `target: '.e-content'` restricts item to row right-click; `target: '.e-gridheader'` to header
- `contextMenuClick` event — handle custom actions via `args.item.id`
- `contextMenuOpen` event — hide items dynamically via `args.hideItems`; check `args.type !== 'Header'`
- Touch: long press on a row to open context menu

### Critical Path
📄 **Read:** [references/critical-path.md](references/critical-path.md)
- Enabling critical path (`enableCriticalPath`, inject `CriticalPath`)
- Toolbar toggle button (`'CriticalPath'`)
- Customizing critical taskbar colors via `queryTaskbarInfo`
- `data.isCritical` and `data.slack` properties
- Near-critical task detection using slack time

### Timezone and Globalization
📄 **Read:** [references/timezone-and-globalization.md](references/timezone-and-globalization.md)
- `timezone` — IANA string (e.g. `'UTC'`, `'America/New_York'`) applied at render time
- `timezone: 'UTC'` — display same times for all users regardless of local clock
- Hourly timeline: combine `timezone` + `durationUnit: 'Hour'` + `dateFormat: 'hh:mm a'` + bottom tier `unit: 'Hour'`
- CRUD with timezone: edits operate in configured timezone; `actionComplete` receives local-time-reversed date for DB persistence
- `args.data.ganttProperties.endDate` in `actionComplete` — post-edit value already converted back to local time
- `Timezone` class (`@syncfusion/ej2-base`) — manual timezone arithmetic
- `timezone.offset(date, tz)` → offset in minutes from UTC
- `timezone.convert(date, fromOffset, toOffset)` → date in target timezone (IANA or numeric)
- `timezone.remove(date, tz)` → strips offset, returns wall-clock time as plain date
- Locale and globalization (`locale`, `L10n.load()`)
- RTL support (`enableRtl: true` + locale strings)
- Date format configuration on columns (`format: 'dd/MM/yyyy'` or `'yMd'`)
- `currencyCode` — set currency for monetary columns

---

## Advanced Feature Index

Use the category reference above, plus the following implementation surface:

### 1. Task Non-Working Highlight

Inject `DayMarkers` and set `highlightProjectNonWorkingTime` and/or `highlightTaskNonWorkingTime`. Project highlights use project-calendar holidays/weekends/ranges; task highlights use the selected task calendar. These flags change visualization, not duration or scheduling.

### 2. Cross-Page Dependency Rendering

PDF export preserves predecessor lines across exported PDF pages. Enable/disable with `pdfExport({ showPredecessorLines: true })`. Both endpoints must be included by the exported view/data and must use valid `taskFields.dependency` values. Pagination, filtering, inactive tasks, and unscheduled endpoints affect visible connectors.

### 3. S-Curve

Inject `SCurve`, set `sCurveSettings.visible: true`, and supply `dataSet: [{ field: 'Progress'|'Duration', color }]`. It uses scheduled child tasks with valid start/duration values and supports `tooltipSettings.sCurve`.

### 4. Recurrence and Task-Calendar Inheritance

Map `taskFields.calendarId` and configure `calendarSettings.taskCalendars`. Set `parentId` on a task calendar to inherit `workWeek`, `workingTime`, `weekWorkingTime`, holidays, and exceptions. Set `recurrence` on holidays/exceptions with `frequency`, optional interval/selectors, and `count` or `until`.

### 5. Rollup Support

Map `taskFields.isRollup` and set `showRollups: true`. Child records with `IsRollup: true` display on the parent taskbar and follow schedule edits. Collapsed MultiTaskbar parents do not display rollups; expand the parent.

### 6. Inactive Task Support

Inject `InactiveTask` and map `taskFields.inActiveState`. `true` excludes a task from active scheduling, parent roll-up, dependencies-as-successor behavior, and critical path while preserving its row and dates. Use `updateInActiveTaskStateByID([{ id, isInActive }, ...])` for batch updates.

### 7. Copy-Paste Support

Set `allowTaskCopyPaste: true`, `allowSelection: true`, row/Both selection mode, and Multiple selection for multi-task copy. Inject `Edit`, set `editSettings.allowAdding: true`, and use Ctrl/Cmd+C and Ctrl/Cmd+V. There is no touch gesture or toolbar item.

### 8. Stacked Header Support

Create nested `columns` objects with `{ headerText, columns: [...] }`. Child columns retain sorting, filtering, resize, reorder, format, editing, freeze, and visibility behavior. Multiple nested levels are supported.

### 9. Multiple Baseline Support

Enable `renderBaseline: true` and map primary baseline fields plus `baselineStartDate1...5`, `baselineEndDate1...5`, and `baselineDuration1...5`. Capture plans with `setBaseline(index)` (`0`–`5`), toggle with `showBaseline('baselineN', visible)`, and clear with `clearBaseline('baselineN')`.

### 10. ICS Export Support

Inject `IcsExport`, set `allowIcsExport: true`, and call `icsExport(options)`. Options are `fileName`, `includeSummaryTasks`, `includeMilestones`, `includeUnscheduledTasks`, and `timezone`.

### 11. Aggregate Column Support

Inject `Aggregate` and configure `aggregates[].columns[]`. Types are `Sum`, `Average`, `Min`, `Max`, `Count`, and `Custom`. Use `showChildSummary` to control parent summary rows and `customAggregate` for application-specific values.

### 12. Progress Line Visualization

Inject `ProgressLine` and set `progressLine.statusDate`, `lineColor`, and `lineWidth`. The status date determines the status/assessment reference; missing or invalid status dates do not render a line.

### 13. Segmented Tooltip

Set `tooltipSettings.showTooltip: true` and `tooltipSettings.showSegmentTooltip: true` for split-task segment hover data. A taskbar template remains available through `tooltipSettings.taskbar`; gap hover represents task-level information.

### 14. DOM Virtualization

Set `enableDomVirtualization: true`, inject `DomVirtualization`, and optionally set `domVirtualizationSettings.rowBuffer` (default `20`). A single virtual scrollbar serves grid/chart rows. Combine with `enableTimelineVirtualization: true` for long date ranges.

## Quick Start (Vue 3 — Composition API)

```bash
npm install @syncfusion/ej2-vue-gantt --save
```

```vue
<template>
  <ejs-gantt
    id="gantt"
    :dataSource="data"
    :taskFields="taskFields"
    height="450px"
  ></ejs-gantt>
</template>

<script setup>
import { GanttComponent as EjsGantt } from '@syncfusion/ej2-vue-gantt';

const data = [
  { TaskID: 1, TaskName: 'Planning', StartDate: new Date('04/02/2019'), EndDate: new Date('04/06/2019'), ParentID: null },
  { TaskID: 2, TaskName: 'Identify location', StartDate: new Date('04/02/2019'), Duration: 4, Progress: 50, ParentID: 1 },
  { TaskID: 3, TaskName: 'Perform soil test', StartDate: new Date('04/02/2019'), Duration: 4, Progress: 50, ParentID: 1 },
];

const taskFields = {
  id: 'TaskID',
  name: 'TaskName',
  startDate: 'StartDate',
  endDate: 'EndDate',
  duration: 'Duration',
  progress: 'Progress',
  parentID: 'ParentID'
};
</script>

<style>
@import "../node_modules/@syncfusion/ej2-tailwind3-theme/styles/gantt/index.css";
</style>
```

## Quick Start (Vue 3 — Options API)

```vue
<script>
import { GanttComponent, Edit, Filter, Sort, Toolbar, Selection, DayMarkers } from '@syncfusion/ej2-vue-gantt';

export default {
  name: 'App',
  components: { 'ejs-gantt': GanttComponent },
  data() {
    return {
      data: [...],
      taskFields: { id: 'TaskID', name: 'TaskName', startDate: 'StartDate', duration: 'Duration', progress: 'Progress', parentID: 'ParentID' },
      toolbar: ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'ExpandAll', 'CollapseAll'],
      editSettings: { allowAdding: true, allowEditing: true, allowDeleting: true, allowTaskbarEditing: true }
    };
  },
  provide: {
    gantt: [Edit, Filter, Sort, Toolbar, Selection, DayMarkers]
  }
};
</script>
```

## Common Patterns

### Pattern 1 — Inject Only What You Use

Features in the Gantt Chart require explicit module injection. Only inject modules for features you enable to keep bundle size lean:

```js
// Composition API (Vue 3)
import { provide } from 'vue';
import { Edit, Filter, Sort, Toolbar } from '@syncfusion/ej2-vue-gantt';
provide('gantt', [Edit, Filter, Sort, Toolbar]);

// Options API
provide: { gantt: [Edit, Filter, Sort, Toolbar] }
```

### Pattern 2 — Self-Referential vs Hierarchical Data

```js
// Self-referential (flat array with ParentID — recommended for CRUD)
taskFields: { id: 'TaskID', name: 'TaskName', startDate: 'StartDate', duration: 'Duration', parentID: 'ParentID' }

// Hierarchical (nested subtasks array)
taskFields: { id: 'TaskID', name: 'TaskName', startDate: 'StartDate', duration: 'Duration', child: 'subtasks' }
```

### Pattern 3 — Full-Featured Gantt

```vue
<ejs-gantt
  :dataSource="data"
  :taskFields="taskFields"
  :editSettings="editSettings"
  :toolbar="toolbar"
  :allowFiltering="true"
  :allowSorting="true"
  :splitterSettings="{ columnIndex: 2 }"
  :timelineSettings="{ topTier: { unit: 'Week' }, bottomTier: { unit: 'Day' } }"
  height="500px"
></ejs-gantt>
```

## Key Props Reference

| Prop | Type | Purpose |
|---|---|---|
| `dataSource` | Array / DataManager | Task data |
| `taskFields` | Object | Maps data fields to Gantt fields |
| `height` | String | Component height (e.g., `'450px'`) |
| `toolbar` | Array | Toolbar item names or custom item objects |
| `editSettings` | Object | Controls which edit operations are allowed |
| `allowFiltering` | Boolean | Enables column filter menu |
| `allowSorting` | Boolean | Enables column header sorting |
| `timelineSettings` | Object | Top/bottom tier units and format |
| `splitterSettings` | Object | Grid/chart panel width split |
| `labelSettings` | Object | Left, right, and task label fields |
| `resources` | Array | Resource collection |
| `resourceFields` | Object | Maps resource id/name fields |
| `eventMarkers` | Array | Vertical marker lines with labels |
| `holidays` | Array | Non-working day definitions |
| `projectStartDate` | Date | Explicit project start |
| `projectEndDate` | Date | Explicit project end |
| `enableVirtualization` | Boolean | Virtual row rendering for large data |
| `enableCriticalPath` | Boolean | Highlights critical path tasks |
| `baselineTemplate` | function/string | Custom baseline rendering for planned schedules and advanced baseline layouts |
| `enableInfiniteTimelineScroll` | boolean | Enable infinite horizontal timeline scrolling by extending the visible range as the user navigates |
| `enableDomVirtualization` | boolean | Render only viewport rows plus a DOM buffer |
| `domVirtualizationSettings` | Object | DOM row buffer settings (`rowBuffer`, default `20`) |
| `allowTaskCopyPaste` | boolean | Enable keyboard copy/paste with row-based selection |
| `highlightProjectNonWorkingTime` | boolean | Highlight project calendar non-working periods |
| `highlightTaskNonWorkingTime` | boolean | Highlight task-calendar non-working periods |
| `showRollups` | boolean | Render child rollups on parent taskbars |
| `progressLine` | Object | Status date and line appearance |
| `sCurveSettings` | Object | S-Curve visibility and `Progress`/`Duration` datasets |
| `tooltipSettings.showSegmentTooltip` | boolean | Segment-specific tooltip for split tasks |
| `aggregates` | Array | Summary/aggregate column definitions |
| `allowIcsExport` | boolean | Enables ICS export support |

