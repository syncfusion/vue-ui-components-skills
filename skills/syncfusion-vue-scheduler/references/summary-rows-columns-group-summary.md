# Summary Rows, Summary Columns and Group Summary

## Table of Contents
- [Feature Overview](#feature-overview)
- [When to Use Summaries](#when-to-use-summaries)
- [When Not to Use Summaries](#when-not-to-use-summaries)
- [Module Injection](#module-injection)
- [Summary Properties](#summary-properties)
- [Cell Unit Values](#cell-unit-values)
- [Filling Cells with renderSummaryCell](#filling-cells-with-rendersummarycell)
- [Templates](#templates)
- [Group Summary](#group-summary)
- [Click Events and Public Methods](#click-events-and-public-methods)
- [Minimal Working Example](#minimal-working-example)
- [Constraints and Limitations](#constraints-and-limitations)
- [Validation Guidance](#validation-guidance)
- [AI Generation Guidance](#ai-generation-guidance)

## Feature Overview

Summaries add computed cells to the Scheduler. The Scheduler decides where each cell goes, which time range and resources it covers, and when it renders. Your code decides what the cell shows.

There are three kinds of summary:

| Summary | Property | Where the cells appear |
|---------|----------|------------------------|
| Summary row | `summaryRow` | A row at the bottom of the content area, one cell per time unit. |
| Summary column | `summaryColumn` | A column at the trailing edge, one cell per resource row. |
| Group summary | `groupSummary` | The parent resource row of a group, one cell per time unit. |

The summary row and the summary column meet in a grand total cell. The grand total appears only when both are enabled.

## When to Use Summaries

Use summaries when:

- Users need totals per time unit, for example booked hours per day across all rooms.
- Users need a per-resource total at the end of each row, for example hours booked per person in a week.
- A parent resource row should show what its children hold, for example the bookings of a department.

## When Not to Use Summaries

Do not use summaries when:

- A plain list or a report is enough. Use the Grid or a chart.
- The numbers must be exact and come from a server. Compute them in the application and fill the cells from that data.
- The view is Agenda, Month or Year. The summary properties are for the timeline and time-grid views described in the typings.

## Module Injection

Inject the `Summary` module, with the view services for the views you use. In Vue, add them to the `provide` list.

For a timeline layout, inject the timeline views:

```javascript
import { provide } from 'vue';
import { TimelineViews, TimelineMonth, TimelineYear, Resize, DragAndDrop, Summary } from '@syncfusion/ej2-vue-schedule';

provide('schedule', [TimelineViews, TimelineMonth, TimelineYear, Resize, DragAndDrop, Summary]);
```

For a vertical layout, inject the calendar views instead:

```javascript
import { provide } from 'vue';
import { Day, Week, WorkWeek, Month, Resize, DragAndDrop, Summary } from '@syncfusion/ej2-vue-schedule';

provide('schedule', [Day, Week, WorkWeek, Month, Resize, DragAndDrop, Summary]);
```

## Summary Properties

```vue
<ejs-schedule
  currentView="TimelineWeek"
  :summaryRow="{ enable: true, cellUnit: 'Date' }"
  :summaryColumn="{ enable: true, cellUnit: 'Slot' }"
  :groupSummary="{ enable: true, resources: ['Teams'] }">
</ejs-schedule>
```

| Property | Field | Default | Notes |
|----------|-------|---------|-------|
| `summaryRow` | `enable` | `false` | Turns the row on. |
| `summaryRow` | `cellUnit` | `null` | Time unit per cell. See the table below. |
| `summaryRow` | `template` | `null` | Template for each cell. |
| `summaryRow` | `labelTemplate` | `null` | Template for the label cell. |
| `summaryRow` | `totalTemplate` | `null` | Template for the grand total cell. Shown only with the summary column. |
| `summaryColumn` | `enable` | `false` | Turns the column on. |
| `summaryColumn` | `cellUnit` | `'Slot'` | `'Slot'` or `'MajorSlot'`. |
| `summaryColumn` | `template` | `null` | Template for each cell. |
| `summaryColumn` | `labelTemplate` | `null` | Template for the label cell. |
| `groupSummary` | `enable` | `false` | Turns group summary on. |
| `groupSummary` | `resources` | `null` | Names of the grouped resource levels whose parent rows show the summary. |
| `groupSummary` | `cellUnit` | `null` | Time unit per cell. |
| `groupSummary` | `template` | `null` | Template for each cell. |

## Cell Unit Values

`summaryRow.cellUnit` and `groupSummary.cellUnit` accept these values:

| Value | Cell covers |
|-------|-------------|
| `'Slot'` | One time slot. |
| `'Hour'` | One hour. |
| `'Date'` | One day. |
| `'Week'` | One week. |
| `'Month'` | One month. |
| `'Year'` | One year. |

When the value is not allowed in the active view, the default applies. The default is one cell per bottom header tier of the view.

`summaryColumn.cellUnit` accepts `'Slot'` or `'MajorSlot'`. It sets how many time axis rows one cell covers in the Day, Week and Work Week views.

## Filling Cells with renderSummaryCell

The `renderSummaryCell` event fires for each summary cell, label cell and grand total. It fires in two passes:

- `mode: 'Initial'`: the layout is drawn and the cells are blank.
- `mode: 'Refresh'`: the events are drawn, so the cells can show values.

Set `args.text` to write plain text into the cell. Use `args.element` to add custom content.

| Argument | Meaning |
|----------|---------|
| `renderType` | `SummaryRow`, `SummaryColumn`, `SummaryTotal`, `SummaryRowLabel`, `SummaryColumnLabel` or `GroupSummary`. |
| `startTime`, `endTime` | The time range of the cell. The end is exclusive. |
| `resourceData` | The resource record of the cell. |
| `eventData` | The raw event records in the cell range and resource scope. Empty in `Initial` mode. |
| `shownDates` | Dates inside the cell. Hidden days are excluded. |
| `visibleHours` | The visible hours of the view, so a cell can count only working time. |

```vue
<ejs-schedule
  currentView="TimelineWeek"
  :summaryRow="{ enable: true, cellUnit: 'Date' }"
  :renderSummaryCell="onRenderSummaryCell">
</ejs-schedule>
```

```javascript
function onRenderSummaryCell(args) {
  if (args.renderType === 'SummaryRow' && args.mode === 'Refresh') {
    args.text = `${args.eventData.length} bookings`;
  }
}
```

## Templates

Each summary has a `template` option (and `labelTemplate` or `totalTemplate` for the label and grand total cells). Use a template for static markup, such as an icon or a unit label.

For text that depends on the cell range or the events in it, use the `renderSummaryCell` event. Its args give the time range and the event records, and the event is the same for every summary type.

## Group Summary

Group summary turns the parent resource row of one level into the summary of its group. The cells of that parent row add up the rows beneath it.

- `resources` lists the `name` of each grouped resource level whose parent rows show the summary.
- Each named parent row summarizes all of its descendants at every depth.
- When `resources` is empty, every grouped level that has child levels is used.
- Unknown names, and the name of the last level, are ignored.

Group summary applies to timeline views grouped by two or more levels of resources.

```vue
<ejs-schedule
  currentView="TimelineWeek"
  :group="{ resources: ['Departments', 'Teams'] }"
  :groupSummary="{ enable: true, resources: ['Departments'], cellUnit: 'Date' }"
  :renderSummaryCell="onRenderSummaryCell">
</ejs-schedule>
```

In the event, `args.renderType` is `'GroupSummary'`. The args also give `groupLevel`, `resourceName`, `isCollapsed` and `childResourceData` for the parent row.

## Click Events and Public Methods

| Member | Purpose |
|--------|---------|
| `summaryCellClick` | Fires when a summary cell or label is clicked, tapped, or activated with Enter. |
| `refreshSummary(cell?)` | Redraws summary cells. Fires `renderSummaryCell` in `Refresh` mode for the given cell, or for all summary cells when no cell is passed. |
| `getSummaryCellDetails(element)` | Returns the render type, time range and resource scope of a summary element. Returns `null` for other elements. |

```javascript
function onSummaryCellClick(args) {
  console.log(args.renderType, args.startTime, args.endTime);
}

scheduleRef.value.ej2Instances.refreshSummary();
```

## Minimal Working Example

```vue
<template>
  <ejs-schedule
    width="100%"
    height="550px"
    currentView="TimelineWeek"
    :selectedDate="selectedDate"
    :eventSettings="eventSettings"
    :summaryRow="{ enable: true, cellUnit: 'Date' }"
    :summaryColumn="{ enable: true }"
    :renderSummaryCell="onRenderSummaryCell">
    <e-resources>
      <e-resource field="RoomId" title="Room" name="Rooms" :dataSource="rooms" textField="Text" idField="Id"></e-resource>
    </e-resources>
  </ejs-schedule>
</template>

<script setup>
import { ScheduleComponent as EjsSchedule, ResourcesDirective as EResources, ResourceDirective as EResource, TimelineViews } from '@syncfusion/ej2-vue-schedule';
import { provide } from 'vue';

const selectedDate = new Date(2024, 0, 15);
const rooms = [{ Id: 1, Text: 'Room A' }, { Id: 2, Text: 'Room B' }];
const eventSettings = {
  dataSource: [
    { Id: 1, Subject: 'Interview', RoomId: 1, StartTime: new Date(2024, 0, 15, 10, 0), EndTime: new Date(2024, 0, 15, 11, 0) },
    { Id: 2, Subject: 'Training', RoomId: 2, StartTime: new Date(2024, 0, 15, 13, 0), EndTime: new Date(2024, 0, 15, 15, 0) }
  ]
};

function onRenderSummaryCell(args) {
  if (args.mode !== 'Refresh') return;
  if (args.renderType === 'SummaryRow') args.text = `${args.eventData.length}`;
  if (args.renderType === 'SummaryColumn') args.text = `${args.eventData.length}`;
}

provide('schedule', [TimelineViews]);
</script>
```

The summary row shows the number of bookings for each day. The summary column shows the number of bookings for each room. The grand total sits where both meet.

## Constraints and Limitations

- The property comments describe the summary row and summary column for timeline views. The `summaryColumn.cellUnit` comment describes the Day, Week and Work Week views. Check the layout in the view you ship.
- Group summary needs at least two grouped resource levels.
- `summaryRow.totalTemplate` renders only when the summary column is also enabled.
- The Scheduler computes the time range and the resource scope of each cell. Your code only fills the content.

## Validation Guidance

- Confirm the active view is one the summary applies to. Check the layout after each view change.
- For group summary, confirm `group.resources` has two or more levels and that each name in `groupSummary.resources` matches a level `name`.
- If the cells stay blank, check that `renderSummaryCell` sets `args.text` in the `Refresh` pass, not only the `Initial` pass.
- Confirm a `template` name matches its slot name exactly.

## AI Generation Guidance

- Enable summaries with `summaryRow`, `summaryColumn` or `groupSummary`. Do not inject the `Summary` module.
- Fill values in `renderSummaryCell`, using the event args for time range and event data.
- Use `refreshSummary()` after data changes that do not refresh the Scheduler.
- Do not describe a summary as a footer or a report. It is a cell layer drawn inside the Scheduler.

## Best Practices

1. Keep the cell unit coarse (`Date` or `Week`) for the summary row, so cells stay readable.
2. Count only the events that matter, using `eventData`, and filter in the event handler rather than in the template.
3. Use `summaryCellClick` to open a detail view for the clicked time range.
4. Call `refreshSummary()` after you change data outside the Scheduler API.
