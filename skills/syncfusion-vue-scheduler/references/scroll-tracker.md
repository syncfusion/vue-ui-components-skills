# ScrollTracker and Partner Schedulers

## Table of Contents

- [ScrollTracker and Partner Schedulers](#scrolltracker-and-partner-schedulers)
  - [Table of Contents](#table-of-contents)
  - [When to Use](#when-to-use)
  - [Required Configuration](#required-configuration)
  - [Reading and Setting the Scroll Position](#reading-and-setting-the-scroll-position)
  - [Scrolling to a Target](#scrolling-to-a-target)
  - [The scrollChange Event](#the-scrollchange-event)
  - [Minimal Working Sample: Two Synchronized Schedulers](#minimal-working-sample-two-synchronized-schedulers)
  - [Generation Rules](#generation-rules)
  - [Behavior and Constraints](#behavior-and-constraints)

The ScrollTracker reports the scroll position of the Scheduler and lets the application set it. Use it to keep two Schedulers in step, for example a partner view that shows the same resources and dates. It can also jump the view to a date, a resource, or an event.

## When to Use

Suggest the ScrollTracker when the user needs to:
- Keep two or more timeline views scrolled to the same position.
- Scroll a Scheduler to a given date, resource, or event from a button or a list.
- Save and restore the scroll position of a Scheduler.

## Required Configuration

Inject the `ScrollTracker` module with the view services. In Vue, add it to the `provide` list:

```javascript
import { provide } from 'vue';
import { TimelineViews, TimelineMonth, TimelineYear, Resize, DragAndDrop, ScrollTracker } from '@syncfusion/ej2-vue-schedule';

provide('schedule', [TimelineViews, TimelineMonth, TimelineYear, Resize, DragAndDrop, ScrollTracker]);
```

## Reading and Setting the Scroll Position

| Method | Purpose |
|--------|---------|
| `getScrollPosition(region?)` | Returns `{ top, left }` in CSS pixels. The default region is `Content`. |
| `setScrollPosition({ top, left, region })` | Sets the offset of a region. Omit `top` or `left` to keep the current value. |

```javascript
const schedule = scheduleRef.value.ej2Instances;

const pos = schedule.getScrollPosition();
schedule.setScrollPosition({ top: 0, left: 0 });
schedule.setScrollPosition({ top: 120, region: 'Fixed' });
```

Offsets are measured from the start edge, so `left` also works in RTL.

Regions:

| Region | Meaning |
|--------|---------|
| `Content` | The main scrollable content area. |
| `Fixed` | The fixed-rows region of the timeline views. See [fixed-rows.md](fixed-rows.md). |
| `AgendaList` | The event list under the grid in Month Agenda. |

## Scrolling to a Target

`scrollToTarget(options)` scrolls to the first match of these options. The checks run in this order: `eventId`, then `resourceId`, then `date`.

| Option | Meaning |
|--------|---------|
| `date` | Scrolls to the column or row that contains the date. |
| `resourceId` | Scrolls to the resource with this ID. |
| `groupName` | The group name of the resource, used with `resourceId`. |
| `eventId` | Scrolls to the event with this ID. |
| `eventStart` | Helps locate an event that is not loaded yet. |
| `navigate` | When `true` (the default), navigates to the date if it is outside the current range. |

```javascript
schedule.scrollToTarget({ date: new Date(2026, 2, 25, 9, 0) });
schedule.scrollToTarget({ resourceId: 3 });
schedule.scrollToTarget({ eventId: 12, eventStart: new Date(2026, 2, 25, 14, 0) });
```

## The scrollChange Event

`scrollChange` is raised at most once per frame while the content scrolls. It is raised once more with `isSettled: true` when scrolling stops.

| Arg | Meaning |
|-----|---------|
| `position` | The current `{ top, left }`. |
| `previousPosition` | The previous `{ top, left }`. |
| `region` | The region that changed: `Content`, `Fixed`, or `AgendaList`. |
| `isSettled` | `true` when the position has stopped changing. |
| `cause` | Why it changed: `User`, `Programmatic`, `Navigation`, or `Layout`. |

```vue
<ejs-schedule :scrollChange="onScrollChange"></ejs-schedule>
```

Check `cause` before you react. A `Programmatic` change came from your own call to `setScrollPosition` or `scrollToTarget`.

## Minimal Working Sample: Two Synchronized Schedulers

Each Scheduler forwards its scroll position to the other one. A flag stops the forwarded change from being sent back. The handlers read the refs when the event fires, so the refs are set by then:

```vue
<template>
  <div style="display: grid; gap: 16px;">
    <button type="button" @click="scrollBothTo9Am">Scroll both to 9 AM</button>
    <ejs-schedule
      ref="firstRef"
      height="350px"
      :selectedDate="selectedDate"
      currentView="TimelineDay"
      :group="group"
      :eventSettings="eventSettings"
      :scrollChange="onFirstScroll">
      <e-views>
        <e-view option="TimelineDay"></e-view>
        <e-view option="TimelineWeek"></e-view>
      </e-views>
      <e-resources>
        <e-resource field="RoomId" title="Room" name="Rooms" :dataSource="rooms" textField="Text" idField="Id"></e-resource>
      </e-resources>
    </ejs-schedule>
    <ejs-schedule
      ref="secondRef"
      height="350px"
      :selectedDate="selectedDate"
      currentView="TimelineDay"
      :group="group"
      :eventSettings="eventSettings"
      :scrollChange="onSecondScroll">
      <e-views>
        <e-view option="TimelineDay"></e-view>
        <e-view option="TimelineWeek"></e-view>
      </e-views>
      <e-resources>
        <e-resource field="RoomId" title="Room" name="Rooms" :dataSource="rooms" textField="Text" idField="Id"></e-resource>
      </e-resources>
    </ejs-schedule>
  </div>
</template>

<script setup>
import { ref, provide } from 'vue';
import {
  ScheduleComponent as EjsSchedule,
  ViewsDirective as EViews,
  ViewDirective as EView,
  ResourcesDirective as EResources,
  ResourceDirective as EResource,
  TimelineViews,
  Resize,
  DragAndDrop,
  ScrollTracker
} from '@syncfusion/ej2-vue-schedule';

const firstRef = ref(null);
const secondRef = ref(null);
let syncing = false;
const selectedDate = new Date(2026, 2, 25);
const group = { resources: ['Rooms'] };
const rooms = [
  { Id: 1, Text: 'Room A' },
  { Id: 2, Text: 'Room B' }
];
const eventSettings = {
  dataSource: [
    { Id: 1, Subject: 'Shift', StartTime: new Date(2026, 2, 25, 9, 0), EndTime: new Date(2026, 2, 25, 17, 0), RoomId: 1 }
  ]
};

function scrollBothTo9Am() {
  const target = { date: new Date(2026, 2, 25, 9, 0) };
  firstRef.value.ej2Instances.scrollToTarget(target);
  secondRef.value.ej2Instances.scrollToTarget(target);
}

function forward(target, args) {
  if (syncing) {
    return;
  }
  syncing = true;
  target.value.ej2Instances.setScrollPosition({ top: args.position.top, left: args.position.left });
  requestAnimationFrame(() => { syncing = false; });
}

function onFirstScroll(args) {
  forward(secondRef, args);
}

function onSecondScroll(args) {
  forward(firstRef, args);
}

provide('schedule', [TimelineViews, Resize, DragAndDrop, ScrollTracker]);
</script>
```

## Generation Rules

When generating a ScrollTracker sample:
1. Inject `ScrollTracker` with the view services.
2. Use only the documented methods (`getScrollPosition`, `setScrollPosition`, `scrollToTarget`) and the `scrollChange` event.
3. Use only the documented regions: `Content`, `Fixed`, and `AgendaList`.
4. Guard the forwarding handler with a flag, so that two Schedulers do not call each other forever.
5. Do not add scroll arguments that are not in the documented interfaces.

## Behavior and Constraints

- `scrollChange` is raised during scrolling. Keep its handler short, because it runs often.
- The `setScrollPosition` call on the other Scheduler can raise its own `scrollChange`. The flag stops that echo.
- Positions are in CSS pixels. Do not pass a column index or a time value to `setScrollPosition`.
- `scrollToTarget` with an `eventId` needs the event to be loaded, or an `eventStart` that lets the Scheduler find it.
