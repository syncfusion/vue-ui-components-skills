# Plans, Checkpoints and Tool-Call Controls

Checkpoints are restore points saved during a conversation (for example before the assistant edits a document). Plans, queued messages and tool-call controls keep the user in charge of long runs.

## Table of Contents
- [Properties](#properties)
- [Events](#events)
- [Methods](#methods)
- [Showing and Restoring Checkpoints](#showing-and-restoring-checkpoints)
- [Reviewing Proposed Changes](#reviewing-proposed-changes)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `showCheckpoints` | `boolean` | `false` | Shows checkpoints in responses with a Restore action. |
| `showPlanProgress` | `boolean` | `true` | Keeps the current plan's progress above the prompt input. |
| `allowToolArgumentEditing` | `boolean` | `true` | Lets users edit tool-call arguments before approval. |

## Events

| Event | Arguments | Fires when |
|-------|-----------|------------|
| `checkpointRestore` | `messageId`, `checkpointId`, `label`, `cancel` | Before a checkpoint is restored. Undo your own changes here; set `cancel` to keep the current state. |
| `diffDecision` | `AssistEventArgs` (payload `messageId`, `diffId`, `accepted`, file path) | The user accepts or rejects a proposed change. |
| `planChanged` | `AssistEventArgs` | A plan changes. |

## Methods

| Method | Description |
|--------|-------------|
| `restoreCheckpoint(checkpointId)` | Restores a checkpoint; returns `Promise<boolean>` that resolves `true` when restored. |

## Showing and Restoring Checkpoints

```vue
<template>
  <ejs-aiassistview
    ref="aiassist"
    :show-checkpoints="true"
    :checkpoint-restore="onCheckpointRestore"
    :diff-decision="onDiffDecision"
  />
</template>

<script setup>
import { AIAssistViewComponent as EjsAiassistview } from "@syncfusion/ej2-vue-interactive-chat";

const onCheckpointRestore = (args) => {
  // Restore your own document state for args.checkpointId here
  console.log('Restoring', args.checkpointId, args.label);
};
const onDiffDecision = (args) => console.log(args.payload);
</script>
```

Code can restore too: `await aiassist.value.ej2Instances.restoreCheckpoint('cp-1')`.

## Reviewing Proposed Changes

When the assistant proposes a file change, the user accepts or rejects it; `diffDecision` reports the decision with the file path. See [primitives/approval-card.md](./primitives/approval-card.md) for the standalone diff preview.

## Default Behavior

Checkpoints are hidden. The restore itself only brings back state you record; the component does not undo your data.

## Edge Cases and Restrictions

- Undo your own changes in `checkpointRestore` (or the provider's `restoreCheckpoint`); the component does not do it for you.
- `restoreCheckpoint` resolves `false` when the checkpoint is unknown or canceled.

## Best Practices

1. Create checkpoints before any write or destructive tool.
2. Cancel the restore in `checkpointRestore` if your state changed in the meantime.

See also [agent-and-model-settings.md](./agent-and-model-settings.md), [permission-modes.md](./permission-modes.md).
