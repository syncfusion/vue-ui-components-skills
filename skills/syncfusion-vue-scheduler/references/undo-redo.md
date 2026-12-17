# Undo and Redo

## Table of Contents
- [Feature Overview](#feature-overview)
- [When to Use Undo and Redo](#when-to-use-undo-and-redo)
- [When Not to Use Undo and Redo](#when-not-to-use-undo-and-redo)
- [Module Injection](#module-injection)
- [Settings](#settings)
- [Recorded Actions](#recorded-actions)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Methods](#methods)
- [Reading the History](#reading-the-history)
- [Action Events](#action-events)
- [Minimal Working Example](#minimal-working-example)
- [Constraints and Limitations](#constraints-and-limitations)
- [Validation Guidance](#validation-guidance)
- [AI Generation Guidance](#ai-generation-guidance)

## Feature Overview

Undo and redo let users reverse and re-apply changes made to appointments. The Scheduler keeps two stacks:

- The **undo stack** holds the actions that can be reverted. The most recent action is the last item.
- The **redo stack** holds the actions that were reverted and can be re-applied. A new change clears the redo stack.

Each history entry is a transaction. A transaction lists the records that were added, changed (with the state before and after) and deleted by one action.

The feature is off by default. Turn it on with `undoRedoSettings.enable`.

## When to Use Undo and Redo

Use undo and redo when:

- Users edit a schedule by hand, for example by dragging many appointments, and need a safe way to back out of a mistake.
- The application has no server round trip for each change, so the Scheduler's local data is the working copy.
- Users expect Ctrl + Z and Ctrl + Y in a planning tool.

## When Not to Use Undo and Redo

Do not use undo and redo when:

- Each change is saved to a server immediately and the server must stay the only source of truth. Reverting a local transaction does not undo the server write unless your code also does it.
- The schedule is read-only. There is nothing to revert.
- A business process needs an audit trail. The history is kept in memory for the current session only, and it is lost on page reload.

## Module Injection

Inject the `UndoRedo` module with the other Scheduler modules. In Vue, add it to the `provide` list:

```javascript
import { provide } from 'vue';
import { Day, Week, Month, Resize, DragAndDrop, UndoRedo } from '@syncfusion/ej2-vue-schedule';

provide('schedule', [Day, Week, Month, Resize, DragAndDrop, UndoRedo]);
```

The module is created only when `undoRedoSettings.enable` is `true` at render time. The `undo`, `redo` and history methods do nothing when the setting is `false` or the module is not injected.

## Settings

`undoRedoSettings` is a complex property with two fields.

| Field | Default | Meaning |
|-------|---------|---------|
| `enable` | `false` | Turns the feature on. |
| `historyLimit` | `100` | Maximum number of entries in the undo history. The oldest entries are removed first. `0` keeps an unlimited history. |

```vue
<ejs-schedule
  currentView="Week"
  :undoRedoSettings="{ enable: true, historyLimit: 50 }"
  :eventSettings="eventSettings">
</ejs-schedule>
```

## Recorded Actions

The following actions are recorded:

- Add, edit and delete of appointments, including recurring appointments.
- Drag and resize of appointments.
- Paste and cut from the clipboard.

## Keyboard Shortcuts

The shortcuts work when `allowKeyboardInteraction` is `true` (the default) and the undo feature is enabled.

| Shortcut | Action |
|----------|--------|
| `Ctrl + Z` | Undo the last action. |
| `Ctrl + Y` or `Ctrl + Shift + Z` | Redo the last reverted action. |

## Methods

| Method | Effect |
|--------|--------|
| `undo()` | Reverts the last action. |
| `redo()` | Re-applies the last reverted action. |
| `undoAll()` | Reverts every action in the undo stack. |
| `redoAll()` | Re-applies every action in the redo stack. |
| `clearUndoRedoHistory()` | Empties both stacks. |
| `getUndoRedoHistory()` | Returns `{ undoStack, redoStack }` for reading the history. |

All of these methods require `undoRedoSettings.enable` to be `true` and the `UndoRedo` module to be injected. Otherwise they do nothing.

```javascript
scheduleRef.value.ej2Instances.undo();
scheduleRef.value.ej2Instances.clearUndoRedoHistory();
```

## Reading the History

`getUndoRedoHistory()` returns the stacks. Each item is a transaction with three arrays:

| Array | Item shape |
|-------|------------|
| `addedRecords` | The appointment records that the action added. |
| `changedRecords` | `{ before, after }` for each record the action changed. |
| `deletedRecords` | The appointment records that the action deleted. |

```javascript
const { undoStack, redoStack } = scheduleRef.value.ej2Instances.getUndoRedoHistory();
console.log(undoStack.length, redoStack.length);
```

The most recent action is the last item of `undoStack`. The next action to redo is the last item of `redoStack`.

## Action Events

Undo and redo raise `actionComplete` with these `requestType` values:

- `undoAction` after an undo.
- `redoAction` after a redo.

Add, edit and delete raise `actionComplete` with `eventCreated`, `eventChanged` and `eventRemoved`. The history is updated before `actionComplete` runs, so you can read `getUndoRedoHistory()` inside the handler.

```vue
<ejs-schedule
  :undoRedoSettings="{ enable: true }"
  :actionComplete="onActionComplete">
</ejs-schedule>
```

```javascript
function onActionComplete(args) {
  if (['eventCreated', 'eventChanged', 'eventRemoved', 'undoAction', 'redoAction'].includes(args.requestType)) {
    const { undoStack, redoStack } = scheduleRef.value.ej2Instances.getUndoRedoHistory();
    undoCount.value = undoStack.length;
    redoCount.value = redoStack.length;
  }
}
```

## Minimal Working Example

```vue
<template>
  <div>
    <button :disabled="undoCount === 0" @click="scheduleRef.ej2Instances.undo()">Undo</button>
    <button :disabled="redoCount === 0" @click="scheduleRef.ej2Instances.redo()">Redo</button>
    <button @click="scheduleRef.ej2Instances.clearUndoRedoHistory()">Clear history</button>

    <ejs-schedule
      ref="scheduleRef"
      width="100%"
      height="550px"
      currentView="Week"
      :selectedDate="selectedDate"
      :undoRedoSettings="{ enable: true, historyLimit: 100 }"
      :eventSettings="eventSettings"
      :actionComplete="onActionComplete">
    </ejs-schedule>
  </div>
</template>

<script setup>
import { ref, provide } from 'vue';
import { ScheduleComponent as EjsSchedule, Week, Month, Resize, DragAndDrop, UndoRedo } from '@syncfusion/ej2-vue-schedule';

const scheduleRef = ref(null);
const selectedDate = new Date(2024, 0, 15);
const eventSettings = {
  dataSource: [
    { Id: 1, Subject: 'Planning', StartTime: new Date(2024, 0, 15, 10, 0), EndTime: new Date(2024, 0, 15, 11, 0) },
    { Id: 2, Subject: 'Review', StartTime: new Date(2024, 0, 16, 13, 0), EndTime: new Date(2024, 0, 16, 14, 0) }
  ]
};

const undoCount = ref(0);
const redoCount = ref(0);

function onActionComplete(args) {
  if (['eventCreated', 'eventChanged', 'eventRemoved', 'undoAction', 'redoAction'].includes(args.requestType)) {
    const { undoStack, redoStack } = scheduleRef.value.ej2Instances.getUndoRedoHistory();
    undoCount.value = undoStack.length;
    redoCount.value = redoStack.length;
  }
}

provide('schedule', [Week, Month, Resize, DragAndDrop, UndoRedo]);
</script>
```

Drag an appointment, then press Undo. The appointment returns to its original time. Press Redo to apply the move again.

## Constraints and Limitations

- The history is kept in memory. It is lost on page reload.
- The `UndoRedo` module must be injected. The setting alone does nothing.
- A new recorded change after an undo clears the redo stack.

## Validation Guidance

- Confirm `undoRedoSettings.enable` is `true` before the Scheduler renders. Changing it later does not create the module.
- Confirm `UndoRedo` appears in the `provide` list.
- Check `getUndoRedoHistory()` after one edit. The undo stack should hold one transaction.

## AI Generation Guidance

- Turn the feature on with `undoRedoSettings.enable`, and inject `UndoRedo`. Use `historyLimit` for the size.
- Call the public methods on the component instance (`ej2Instances`), not on the `undoRedoModule`.
- Do not describe the history as persistent. It exists only for the current session.

## Best Practices

1. Keep `historyLimit` at a value that fits your memory budget. `0` is unlimited.
2. Refresh your own undo and redo buttons from `actionComplete`, using `getUndoRedoHistory()`.
3. If each change also writes to a server, handle the server side in `actionComplete` for `undoAction` and `redoAction`.
4. Call `clearUndoRedoHistory()` after a full save, so users cannot undo past a saved state.
