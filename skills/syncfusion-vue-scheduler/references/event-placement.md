# Event Placement

## Table of Contents
- [Feature Overview](#feature-overview)
- [When to Use Event Placement](#when-to-use-event-placement)
- [When Not to Use Event Placement](#when-not-to-use-event-placement)
- [Placement Modes](#placement-modes)
- [Scheduler Properties](#scheduler-properties)
- [Per-View Override](#per-view-override)
- [Spanned Events](#spanned-events)
- [Minimal Working Example](#minimal-working-example)
- [Constraints and Limitations](#constraints-and-limitations)
- [Validation Guidance](#validation-guidance)
- [AI Generation Guidance](#ai-generation-guidance)

## Feature Overview

Event placement decides how an event is positioned inside its day cell or time track. There are two modes:

- **Exact**: the event starts and ends at its true start and end time. Its height or width matches its duration.
- **Slot**: the event fills every time slot it touches. A short event that starts at 9:10 and ends at 9:40 fills the whole 9:00 to 10:00 slot when the slot is one hour long.

The mode is set with `placement` on `eventSettings`. A view can override it with `eventPlacement`. Spanned events have their own setting, `spannedEventPlacement`, described in [Spanned Events](#spanned-events).

## When to Use Event Placement

Use `Exact` when:

- Users must read the true start and end times from the layout, for example in a timeline of rooms or staff shifts.
- Short events must not look longer than they are.

Use `Slot` when:

- Events should snap to the grid, for example in a simple day plan with fixed appointment blocks.
- The layout must stay visually aligned with the time scale.

## When Not to Use Event Placement

Do not use event placement when:

- Only the colour or label of an event must change. Use event templates or CSS.
- The goal is to add space between events. Use `eventSpacing` for that (see [event-spacing.md](event-spacing.md)).
- The view has no time axis, such as Agenda or Year. Placement does not apply there.

## Placement Modes

| Mode | Event position | Event size |
|------|----------------|------------|
| `Exact` | Starts at the true start time | Matches the true duration |
| `Slot` | Starts at the start of the first slot it touches | Covers every slot it touches |

When `placement` is not set, the default depends on the view:

- Timeline Day, Timeline Week and Timeline Work Week views with a time scale use `Exact`.
- All other applicable views use `Slot`.

## Scheduler Properties

| Property | Location | Values | Default |
|----------|----------|--------|---------|
| `placement` | `eventSettings` | `'Exact'` or `'Slot'` | `null` (view default) |
| `eventPlacement` | `views[i]` | `'Exact'` or `'Slot'` | not set |
| `spannedEventPlacement` | `eventSettings` | `'AllDayRow'` or `'TimeSlot'` | `'AllDayRow'` |

```vue
<ejs-schedule
  currentView="TimelineWeek"
  :eventSettings="{ placement: 'Exact', dataSource: events }">
</ejs-schedule>
```

## Per-View Override

`views[i].eventPlacement` overrides `eventSettings.placement` for one view. The view value always wins.

```vue
<ejs-schedule :eventSettings="{ placement: 'Slot', dataSource: events }">
  <e-views>
    <e-view option="Day"></e-view>
    <e-view option="Week" eventPlacement="Exact"></e-view>
    <e-view option="TimelineDay" eventPlacement="Exact"></e-view>
  </e-views>
</ejs-schedule>
```

Here `Day` uses `Slot` from `eventSettings`. `Week` and `TimelineDay` use `Exact`.

## Spanned Events

`spannedEventPlacement` controls events that last longer than 24 hours. It applies only to the Day, Week and WorkWeek views.

- `AllDayRow`: the spanned event is drawn in the all-day row. This is the default.
- `TimeSlot`: the spanned event is drawn in the time slots, like a normal event.

```vue
<ejs-schedule :eventSettings="{ spannedEventPlacement: 'TimeSlot', dataSource: events }">
</ejs-schedule>
```

## Minimal Working Example

```vue
<template>
  <ejs-schedule
    width="100%"
    height="550px"
    :selectedDate="selectedDate"
    currentView="TimelineDay"
    :eventSettings="eventSettings"
    :group="group">
    <e-views>
      <e-view option="Day"></e-view>
      <e-view option="TimelineDay" eventPlacement="Exact"></e-view>
    </e-views>
    <e-resources>
      <e-resource
        field="RoomId"
        title="Room"
        name="Rooms"
        :dataSource="rooms"
        textField="Text"
        idField="Id"
        colorField="Color">
      </e-resource>
    </e-resources>
  </ejs-schedule>
</template>

<script setup>
import { ScheduleComponent as EjsSchedule, ViewsDirective as EViews, ViewDirective as EView, ResourcesDirective as EResources, ResourceDirective as EResource, Day, TimelineViews } from '@syncfusion/ej2-vue-schedule';
import { provide } from 'vue';

const selectedDate = new Date(2024, 0, 15);

const eventSettings = {
  placement: 'Exact',
  dataSource: [
    { Id: 1, Subject: 'Standup', RoomId: 1, StartTime: new Date(2024, 0, 15, 9, 10), EndTime: new Date(2024, 0, 15, 9, 40) }
  ]
};

const group = { resources: ['Rooms'] };
const rooms = [{ Id: 1, Text: 'Room A', Color: '#357cd2' }];

provide('schedule', [Day, TimelineViews]);
</script>
```

With `Exact`, the 30-minute standup starts at 9:10 and ends at 9:40 on the time axis. With `Slot`, the same event would fill the 9:00 to 10:00 slot.

## Constraints and Limitations

- `placement` and `eventPlacement` accept only `'Exact'` and `'Slot'`. Any other value is invalid and the view default is used.
- `spannedEventPlacement` applies only to Day, Week and WorkWeek views.

## Validation Guidance

- Check that the value is the exact string `'Exact'` or `'Slot'`. Matching is case-sensitive.
- If the layout does not change between modes, confirm the view is a time-based view and that the events overlap a time axis.
- If a spanned event sits in the all-day row when a time-slot layout is expected, check `spannedEventPlacement`.

## AI Generation Guidance

- Put the component default in `eventSettings.placement`, and override with `eventPlacement` on the view when one view differs.
- Use `spannedEventPlacement` only for long events in Day, Week and WorkWeek views.
- Do not use `Exact` and `Slot` as CSS values or class names.

## Best Practices

1. Choose the mode once per application and override only the views that need a different mode.
2. Use `Exact` in timeline views that show rooms or staff, where durations must be readable.
3. Use `Slot` for grid-based planners where events must snap to the time scale.
4. Test with events that start between slot boundaries, for example 9:10, so the difference between the two modes is visible.
