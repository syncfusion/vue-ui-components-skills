# Drag Restriction with Grouped Resources

## Table of Contents
- [Feature Overview](#feature-overview)
- [When to Use Drag Restriction](#when-to-use-drag-restriction)
- [When Not to Use Drag Restriction](#when-not-to-use-drag-restriction)
- [Scheduler Property](#scheduler-property)
- [Restriction Modes](#restriction-modes)
- [When the Restriction Applies](#when-the-restriction-applies)
- [Minimal Working Example](#minimal-working-example)
- [Constraints and Limitations](#constraints-and-limitations)
- [Validation Guidance](#validation-guidance)
- [AI Generation Guidance](#ai-generation-guidance)

## Feature Overview

When appointments are grouped by resource, a drag can change two things: the time, and the resource. `eventDragRestriction` limits which of the two a drag may change.

| Value | Appointment can move in time | Appointment can move to another resource |
|-------|------------------------------|------------------------------------------|
| `None` (default) | Yes | Yes |
| `Resource` | No, the start and end time stay | Yes |
| `Time` | Yes | No, it stays in its own resource |

The setting does nothing when the resources are not grouped. It also does nothing in the adaptive grouped layout on small screens.

## When to Use Drag Restriction

Use drag restriction when:

- Staff rosters must keep each shift at its time, and users only reassign shifts to another person. Use `Resource`.
- Each room or person has fixed working hours, and users may only move a booking within that resource's own timeline. Use `Time`.
- Users should not be able to change two things at once, so a drop is always an intentional change.

## When Not to Use Drag Restriction

Do not use drag restriction when:

- The resources are not grouped. The property has no effect then.
- You need to block a specific drop, such as a double booking. Use `actionBegin` to cancel the change, or the overlap rules in [appointment-behavior-and-validation.md](appointment-behavior-and-validation.md).
- You need to limit drags by a custom rule. The property only supports the three modes above.

## Scheduler Property

`eventDragRestriction` is a Scheduler property. It is not set per view.

```vue
<ejs-schedule
  currentView="TimelineWeek"
  :group="{ resources: ['Teams'] }"
  eventDragRestriction="Resource"
  :eventSettings="eventSettings">
</ejs-schedule>
```

The default is `'None'`. Any other value is not allowed by the typings.

## Restriction Modes

**Resource.** The drag keeps the dragged start and end time. The cursor only chooses the resource row. A dropped appointment keeps its time and moves to the row under the cursor.

**Time.** The drag keeps the resource row. The cursor only chooses the time. A dropped appointment stays in its own row and moves along the time axis.

Both modes change the drop target while the drag is in progress. The appointment snaps to the axis the mode allows, so the user sees the restriction during the drag and not only after the drop.

## When the Restriction Applies

The Scheduler applies the restriction only when all of these are true:

- `eventDragRestriction` is `Resource` or `Time`.
- The active view has at least one resource group.
- The layout is not the adaptive grouped layout for small screens.

Otherwise the drag runs as `None`.

## Minimal Working Example

```vue
<template>
  <ejs-schedule
    width="100%"
    height="550px"
    currentView="TimelineWeek"
    :selectedDate="selectedDate"
    :group="group"
    eventDragRestriction="Time"
    :eventSettings="eventSettings">
    <e-resources>
      <e-resource
        field="TeamId"
        title="Team"
        name="Teams"
        :dataSource="teams"
        textField="Text"
        idField="Id">
      </e-resource>
    </e-resources>
  </ejs-schedule>
</template>

<script setup>
import { provide } from 'vue';
import { ScheduleComponent as EjsSchedule, ResourcesDirective as EResources, ResourceDirective as EResource, TimelineViews, DragAndDrop, Resize } from '@syncfusion/ej2-vue-schedule';

const selectedDate = new Date(2024, 0, 15);
const group = { resources: ['Teams'] };
const teams = [{ Id: 1, Text: 'Design' }, { Id: 2, Text: 'Engineering' }];

const eventSettings = {
  dataSource: [
    { Id: 1, Subject: 'Sprint review', TeamId: 1, StartTime: new Date(2024, 0, 15, 10, 0), EndTime: new Date(2024, 0, 15, 11, 0) }
  ]
};

provide('schedule', [TimelineViews, DragAndDrop, Resize]);
</script>
```

With `Time`, the sprint review can move to another hour on the Design row. It cannot move to the Engineering row.

## Constraints and Limitations

- The property applies only to grouped resources.
- The adaptive grouped layout on small screens ignores the restriction.
- The property has three values only. Use `actionBegin` for any other rule.
- The restriction does not change data. It only limits the drop position.

## Validation Guidance

- Confirm `group.resources` names at least one resource level for the active view.
- Confirm the value is exactly `'Resource'`, `'Time'` or `'None'`. Matching is case-sensitive.
- Drag an appointment in each direction and confirm the axis that the mode should lock stays fixed.

## AI Generation Guidance

- Use `eventDragRestriction` only with grouped resources.
- Use `Resource` for "move between owners, keep the time", and `Time` for "move in time, keep the owner".
- Do not describe it as a permission setting. It limits the drag axis, and it does not block data edits made in code.

## Best Practices

1. Choose one mode per application. Changing it on the fly confuses users.
2. Combine the mode with `actionBegin` checks for business rules, such as a booking that must not overlap.
3. Explain the mode in the UI, because users cannot see why a drop lands where it does.
