# Timeline Zoom

## Table of Contents
- [Feature Overview](#feature-overview)
- [When to Use Timeline Zoom](#when-to-use-timeline-zoom)
- [When Not to Use Timeline Zoom](#when-not-to-use-timeline-zoom)
- [Scheduler Properties](#scheduler-properties)
- [Defining Zoom Presets](#defining-zoom-presets)
- [Changing the Zoom Level](#changing-the-zoom-level)
- [User Gestures](#user-gestures)
- [Zoom Events](#zoom-events)
- [Module Injection](#module-injection)
- [Minimal Working Example](#minimal-working-example)
- [Constraints and Limitations](#constraints-and-limitations)
- [Validation Guidance](#validation-guidance)
- [AI Generation Guidance](#ai-generation-guidance)

## Feature Overview

Timeline zoom lets users change the time scale of a timeline view while they keep the same date in view. A set of **zoom presets** defines the scales. Each preset is one timeline view configuration with a stable `key`.

- `zoomLevels` is the ordered list of presets.
- `zoomLevel` is the key of the preset in use.

The list is ordered from the broadest preset to the finest. `zoomLevels[0]` is the broadest, and the last entry is the finest. Ctrl + mouse wheel and the pinch gesture move one step along this list.

When the zoom changes, the Scheduler keeps the date under the pointer, or the centre of the viewport, in place. The user does not lose their place.

Timeline zoom is enabled when `zoomLevels` is not empty.

## When to Use Timeline Zoom

Use timeline zoom when:

- Users plan across very different time spans, such as a day of bookings and a quarter of bookings, in one screen.
- The application offers a zoom control, for example a slider or two buttons, next to the Scheduler.
- Touch users need a pinch gesture to change the scale.

## When Not to Use Timeline Zoom

Do not use timeline zoom when:

- The view is not a timeline view. Presets must be timeline views (see the `TimelineView` values below).
- The application needs one fixed scale. Set one timeline view with `currentView` and a fixed `timeScale`.
- Users only need to move between dates. Use the navigation controls, not zoom.

## Scheduler Properties

| Property | Type | Default | Purpose |
|----------|------|---------|---------|
| `zoomLevels` | `ZoomLevel[]` | `[]` | The ordered presets. Empty disables zoom. |
| `zoomLevel` | `string` or `null` | `null` | The key of the active preset. |

When `zoomLevel` is not set, the first valid preset is used. When `zoomLevel` is set to a key that matches no preset, the first valid preset is used and a warning is logged.

Each preset is a `ZoomLevel`. It takes every field of a view and adds a required `key`.

| Field | Required | Meaning |
|-------|----------|---------|
| `key` | Yes | Stable identifier that `zoomLevel` refers to. |
| `option` | Yes | One of `TimelineDay`, `TimelineWeek`, `TimelineWorkWeek`, `TimelineMonth`, `TimelineYear`. |
| `interval` | No | Number of days or weeks the view shows. |
| `timeScale` | No | Time scale for the preset, such as `{ enable: true, interval: 60, slotCount: 1 }`. |

`TimelineYear` is accepted only with `orientation: 'Vertical'`. A preset with an unsupported `option` is rejected when the Scheduler starts, and a warning is logged.

## Defining Zoom Presets

```javascript
const zoomLevels = [
  { key: 'month', option: 'TimelineMonth' },
  { key: 'week', option: 'TimelineWeek', timeScale: { enable: true, interval: 60, slotCount: 1 } },
  { key: 'day', option: 'TimelineDay', timeScale: { enable: true, interval: 60, slotCount: 2 } }
];
```

The list above runs from the broadest scale (a month) to the finest (a day with two slots per hour). Ctrl + wheel up moves towards `day`. Ctrl + wheel down moves towards `month`.

## Changing the Zoom Level

Set `zoomLevel` to a key to switch preset. Bind it to a ref to change the zoom from your own controls.

```vue
<template>
  <div>
    <button @click="zoomLevel = 'day'">Day</button>
    <button @click="zoomLevel = 'week'">Week</button>
    <button @click="zoomLevel = 'month'">Month</button>
  </div>

  <ejs-schedule
    width="100%"
    height="550px"
    :selectedDate="selectedDate"
    :zoomLevels="zoomLevels"
    :zoomLevel="zoomLevel"
    :eventSettings="eventSettings">
  </ejs-schedule>
</template>

<script setup>
import { ref, provide } from 'vue';
import { ScheduleComponent as EjsSchedule, TimelineViews, TimelineMonth } from '@syncfusion/ej2-vue-schedule';

const selectedDate = new Date(2024, 0, 15);
const zoomLevel = ref('week');
const zoomLevels = [
  { key: 'month', option: 'TimelineMonth' },
  { key: 'week', option: 'TimelineWeek' },
  { key: 'day', option: 'TimelineDay' }
];
const eventSettings = { dataSource: [] };

provide('schedule', [TimelineViews, TimelineMonth]);
</script>
```

Changing `zoomLevel` runs the same transition as a user gesture. The Scheduler keeps the anchor date in view.

## User Gestures

| Gesture | Effect |
|---------|--------|
| Ctrl + mouse wheel up | Moves one preset towards the finest scale. |
| Ctrl + mouse wheel down | Moves one preset towards the broadest scale. |
| Two-finger pinch out | Moves towards the finest scale. |
| Two-finger pinch in | Moves towards the broadest scale. |

At the first or last preset, the gesture does nothing and no zoom events fire.

When zoom is active, the Scheduler sets `touch-action` on the timeline so the pinch reaches the component. When zoom is disabled, the original `touch-action` is restored.

## Zoom Events

Zoom uses the same `actionBegin` and `actionComplete` events as other Scheduler actions. The `requestType` is `zoomChange`.

| Argument | Meaning |
|----------|---------|
| `previousLevel` | The key of the preset before the change. |
| `currentLevel` | The key of the preset after the change. |

```vue
<ejs-schedule
  :zoomLevels="zoomLevels"
  :zoomLevel="zoomLevel"
  :actionComplete="onActionComplete">
</ejs-schedule>
```

```javascript
function onActionComplete(args) {
  if (args.requestType === 'zoomChange') {
    console.log(`Zoom changed from ${args.previousLevel} to ${args.currentLevel}`);
  }
}
```

## Module Injection

Timeline zoom uses the Scheduler's own zoom module, which the Scheduler creates by itself. You do not inject it.

The presets still render through timeline views. Inject the view modules that your presets use:

- `TimelineViews` for `TimelineDay`, `TimelineWeek` and `TimelineWorkWeek`.
- `TimelineMonth` for `TimelineMonth`.
- `TimelineYear` for `TimelineYear`.

## Minimal Working Example

```vue
<template>
  <ejs-schedule
    width="100%"
    height="550px"
    :selectedDate="selectedDate"
    :zoomLevels="zoomLevels"
    zoomLevel="week"
    :eventSettings="eventSettings">
  </ejs-schedule>
</template>

<script setup>
import { provide } from 'vue';
import { ScheduleComponent as EjsSchedule, TimelineViews, TimelineMonth } from '@syncfusion/ej2-vue-schedule';

const selectedDate = new Date(2024, 0, 15);

const zoomLevels = [
  { key: 'month', option: 'TimelineMonth' },
  { key: 'week', option: 'TimelineWeek' },
  { key: 'day', option: 'TimelineDay', timeScale: { enable: true, interval: 60, slotCount: 2 } }
];

const eventSettings = {
  dataSource: [
    { Id: 1, Subject: 'Site visit', StartTime: new Date(2024, 0, 15, 9, 0), EndTime: new Date(2024, 0, 15, 11, 0) }
  ]
};

provide('schedule', [TimelineViews, TimelineMonth]);
</script>
```

The Scheduler opens on the `week` preset. Ctrl + wheel moves to `day` or `month`, and the visible date stays under the pointer.

## Constraints and Limitations

- Each preset `option` must be a timeline view. A non-timeline value is rejected with a warning.
- `TimelineYear` works only with `orientation: 'Vertical'`.
- Keys must be unique. A key that matches no preset falls back to the first valid preset.
- Changing `zoomLevels` at runtime re-validates the list and resets the active preset when the old key is no longer valid.

## Validation Guidance

- Confirm each preset has a `key` and an `option` from the timeline list.
- Confirm the views the presets use are injected.
- Check for a warning in the console when `zoomLevel` is set to an unknown key.
- Test the gesture on a trackpad and on a touch device, because the two use different inputs.

## AI Generation Guidance

- Define zoom with `zoomLevels` and select the preset with `zoomLevel`. Do not invent a separate zoom property.
- Order the presets from broadest to finest.
- Use `actionComplete` with `requestType === 'zoomChange'` to react to a zoom.
- Do not inject a zoom module. Inject the timeline view modules that the presets use.

## Best Practices

1. Keep three or four presets. Each extra preset is one more step the user must take.
2. Put the most common scale in the default `zoomLevel` value.
3. Pair the presets with a visible control, so users who do not know the gesture can still zoom.
4. Use `actionComplete` to save the chosen preset key, and restore it with `zoomLevel` on the next visit.
