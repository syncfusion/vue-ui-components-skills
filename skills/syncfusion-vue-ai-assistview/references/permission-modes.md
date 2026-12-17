# Human-in-the-Loop Approval and Permission Modes

The assistant can ask the user for input, and users decide when a tool may run, whether they can change tool arguments first, and how much the assistant may do without asking (Auto, Manual and Bypass modes).

## Table of Contents
- [Properties](#properties)
- [Events](#events)
- [Permission Modes (Auto, Manual, Bypass)](#permission-modes-auto-manual-bypass)
- [Tool Approval](#tool-approval)
- [Clarifying Questions](#clarifying-questions)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `enablePermissionMode` | `boolean` | `false` | Shows the permission-mode button (Auto / Manual / Bypass). |
| `allowToolArgumentEditing` | `boolean` | `true` | Lets users edit the arguments of a tool call before approving it. |
| `askUser` | `boolean` | `null` | Lets the model ask the user questions with choices. `null` uses the provider's `askUser` option; a value here overrides it. |

## Events

| Event | Arguments | Fires when |
|-------|-----------|------------|
| `toolApproval` | `AssistEventArgs` (`eventName`, `payload`) | An approval decision is made for a tool call. |
| `questionAnswered` | `AssistEventArgs`; payload has `questionId`, `selected`, `labels`, `text`, `skipped` | The user answers or skips a question. |

## Permission Modes (Auto, Manual, Bypass)

| Mode | Runs without asking | Asks before |
|---|---|---|
| Auto | Read and write actions | Destructive actions |
| Manual | Read actions | Write and destructive actions |
| Bypass | Read, write and destructive actions | Nothing |

Each tool has one effect: `read`, `write` or `destructive`. The mode is applied to the effect of each tool call. A per-tool permission (`allow`, `ask`, `block`, set in the Skills & connectors view) takes effect before the mode (see [skills-and-connectors.md](./skills-and-connectors.md)).

```vue
<template>
  <ejs-aiassistview
    ref="aiassist"
    :enable-permission-mode="true"
    :tool-approval="onToolApproval"
    :prompt-request="onPromptRequest"
  />
</template>

<script setup>
import { AIAssistViewComponent as EjsAiassistview } from "@syncfusion/ej2-vue-interactive-chat";

const onToolApproval = (args) => {
  console.log(args.eventName, args.payload);
};
const onPromptRequest = () => {};
</script>
```

## Tool Approval

When a tool call needs approval, the user approves it before it runs. `toolApproval` fires for every decision so your app can record it. With `allowToolArgumentEditing` the user can change the arguments first. Destructive tools (`destructive: true`, host-set) open a modal confirmation.

## Clarifying Questions

With `askUser` the model can ask a question with choices; the answer is returned to the model. Handle `questionAnswered` to record answers.

## Default Behavior

- The permission button is hidden (`enablePermissionMode = false`).
- Argument editing is on.

## Edge Cases and Restrictions

- Source conflict: the property comment in source names the three modes `Auto`, `Manual`, `Plan`, but the source type (`PermissionMode`) and strings define `auto`, `manual`, `bypass`; the UG matches the latter. This file follows the source types.
- Source places the button at the right end of the disclaimer row; UG says the composer toolbar. Position depends on the theme/layout.
- `destructive` is host-set and never inferred from the tool name or effect.

## Best Practices

1. Set the right `effect` on each tool; the mode depends on it.
2. Log `toolApproval` for auditing.
3. Avoid Bypass for tools that change real data.

See also [agent-and-model-settings.md](./agent-and-model-settings.md), [checkpoints.md](./checkpoints.md), [primitives/approval-card.md](./primitives/approval-card.md), [primitives/tool-call.md](./primitives/tool-call.md).
