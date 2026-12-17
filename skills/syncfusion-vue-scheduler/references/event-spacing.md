# Event Spacing

## Table of Contents
- [Feature Overview](#feature-overview)
- [When to Use Event Spacing](#when-to-use-event-spacing)
- [When Not to Use Event Spacing](#when-not-to-use-event-spacing)
- [Scheduler Properties](#scheduler-properties)
- [Per-View Override](#per-view-override)
- [Views That Apply Spacing](#views-that-apply-spacing)
- [Minimal Working Example](#minimal-working-example)
- [Constraints and Limitations](#constraints-and-limitations)
- [Validation Guidance](#validation-guidance)
- [AI Generation Guidance](#ai-generation-guidance)

## Feature Overview

Event spacing sets the gap between events that sit side by side, and the free space before and after a group of events. The values are in pixels. They apply along the stacking axis of each track:

- The columns of the Day, Week and WorkWeek views.
- The levels of the all-day row.
- The levels of the Month and Timeline views.

Spacing never moves an event on the time axis. An event still starts and ends at its time. Only the distance between neighbouring events changes.

The `eventSpacing` property has three fields:

| Field | Meaning |
|-------|---------|
| `gap` | Space between two adjacent events. It is never added before the first or after the last event. |
| `leadingSpace` | Space reserved before the first column or level of a track. |
| `trailingSpace` | Space reserved after the last column or level. It stays free when the track is full. |

A field set to `null` (the default) keeps the built-in space of the view.

## When to Use Event Spacing

Use event spacing when:

- Overlapping events in Day, Week or WorkWeek views sit too close together and the columns need air between them.
- Stacked events in Month or Timeline views need a visible separation between levels.
- The design needs a margin at the start or end of a track, for example to keep events away from a card edge.
- Each view needs its own density. Set a compact value for a Month view and a roomier value for a Week view.

## When Not to Use Event Spacing

Do not use event spacing when:

- Only the colour, border or radius of an event must change. Use CSS for those.
- The view is Agenda, Year or MonthAgenda. These views ignore the property.
- A time gap between appointments is needed. Spacing does not change time. Use the event buffer or the event times instead.

## Scheduler Properties

Set the values on the Scheduler with `eventSpacing`. Each field takes a number or `null`.

```vue
<ejs-schedule
  :eventSpacing="{ gap: 6, leadingSpace: 4, trailingSpace: 4 }"
  :eventSettings="eventSettings">
</ejs-schedule>
```

The default is `{ gap: null, leadingSpace: null, trailingSpace: null }`.

Component-level values are used only when the active view does not set its own value for the same field. The renderers resolve the value through the component API, so do not read `eventSpacing` directly in custom code.

## Per-View Override

Each view can override one or more fields through `views[i].eventSpacing`. An override applies only to its own view. Fields that the view leaves unset fall back to the component value, then to `null`.

```vue
<ejs-schedule :eventSpacing="{ gap: 4 }" :eventSettings="eventSettings">
  <e-views>
    <e-view option="Week" :eventSpacing="{ gap: 10, leadingSpace: 8 }"></e-view>
    <e-view option="Month" :eventSpacing="{ leadingSpace: 2, trailingSpace: 2 }"></e-view>
    <e-view option="TimelineWeek"></e-view>
  </e-views>
</ejs-schedule>
```

In this example:

- `Week` uses a gap of 10 px and a leading space of 8 px.
- `Month` uses a gap of 4 px from the component value, a leading space of 2 px and a trailing space of 2 px.
- `TimelineWeek` uses the component value, a gap of 4 px.

## Views That Apply Spacing

| View | Track that is spaced |
|------|----------------------|
| Day, Week, WorkWeek | Day columns (inline direction) |
| Month | Event levels in each day cell (block direction) |
| TimelineDay, TimelineWeek, TimelineWorkWeek, TimelineMonth | Event levels in each row (block direction) |
| TimelineYear | Event levels in each row (block direction) |
| Agenda, Year, MonthAgenda | Not applied |

## Minimal Working Example

```vue
<template>
  <ejs-schedule
    width="100%"
    height="550px"
    :selectedDate="selectedDate"
    currentView="Week"
    :eventSpacing="eventSpacing"
    :eventSettings="eventSettings">
    <e-views>
      <e-view option="Day"></e-view>
      <e-view option="Week"></e-view>
      <e-view option="Month"></e-view>
    </e-views>
  </ejs-schedule>
</template>

<script setup>
import { ScheduleComponent as EjsSchedule, ViewsDirective as EViews, ViewDirective as EView, Day, Week, Month } from '@syncfusion/ej2-vue-schedule';
import { provide } from 'vue';

const selectedDate = new Date(2024, 0, 15);

const eventSpacing = {
  gap: 6,
  leadingSpace: 4,
  trailingSpace: 4
};

const eventSettings = {
  dataSource: [
    { Id: 1, Subject: 'Design review', StartTime: new Date(2024, 0, 15, 9, 0), EndTime: new Date(2024, 0, 15, 10, 0) },
    { Id: 2, Subject: 'Customer call', StartTime: new Date(2024, 0, 15, 9, 30), EndTime: new Date(2024, 0, 15, 10, 30) }
  ]
};

provide('schedule', [Day, Week, Month]);
</script>
```

The two overlapping events in the Week view sit in separate columns. Each column is separated by 6 px, and the track starts and ends with 4 px of space.

## Constraints and Limitations

- The value must be `null` or a finite number greater than or equal to `0`. A numeric string that holds a non-negative number is converted to a number.
- Any other value (negative, `NaN`, infinite, or another type) is treated as `0` without an error.
- The space belongs to the cell below it. A click, tap or drop in the space acts on that cell.
- Agenda, Year and MonthAgenda ignore the property.

## Validation Guidance

- Check the view is one of the spaced views in the table above. A value set on an Agenda view has no visible effect.
- Check that the values are numbers, not strings with units. Write `gap: 6`, not `gap: '6px'`.
- Check the result in a view with overlapping events. Spacing only shows when two or more events share a track.

## AI Generation Guidance

- Set spacing with `eventSpacing` on the Scheduler, and override per view with `views[i].eventSpacing` only when a view needs its own value.
- Use `null` to keep the built-in space. Do not invent other units.
- Do not describe spacing as a time gap. It is a pixel gap between events on the stacking axis.

## Best Practices

1. Start with a small `gap` (4 to 8 px) and adjust after checking the layout at the target screen width.
2. Set `leadingSpace` and `trailingSpace` only when the track needs an edge margin. Leave them `null` otherwise.
3. Use per-view overrides for dense views such as Month, and roomier values for Week or Day views.
4. Combine spacing with `eventPlacement` when events must fill their time slots (see [event-placement.md](event-placement.md)).
