# Tool Call Primitive

`ToolCallPrimitive` shows one tool call: name, status, input, output and approval. The application owns `status`; the control never changes it.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `toolName` / `title` | `string` | `''` | Name and display title. |
| `status` | `ToolCallStatus` | `Pending` | `Pending`, `AwaitingApproval`, `Responded`, `Running`, `Completed`, `Error`, `Denied`, `Cancelled`. |
| `input` | `object` | `null` | Shown as PARAMETERS after redaction. |
| `output` | `object \| string \| number \| boolean` | `null` | Shown when `Completed`. |
| `errorText` | `string` | `''` | Error text. |
| `approval` | `ToolCallApproval` | — | `id`, `message`, `approved` (`null`), `reason`. |
| `serverName` | `string` | `''` | Providing server. |
| `untrusted` | `boolean` | `false` | Marks the tool untrusted. |
| `resultSummary` | `string` | `''` | Short summary. |
| `progress` / `progressText` | `number` / `string` | `null` / `''` | Progress. |
| `startedAt` / `durationMs` | `number` | `null` | Timing. |
| `expanded` | `boolean` | `false` | Details visible. |
| `expandOnApproval` / `expandOnError` / `expandOnComplete` | `boolean` | `true` / `true` / `false` | Auto-expand. |
| `allowRetry` / `allowCancel` | `boolean` | `false` | Retry / Cancel actions. |
| `redactionSettings` | `RedactionSettings` | `null` | Hides sensitive values. |
| `showInput`, `showOutput`, `showApproval`, `showDuration` | `boolean` | `true` | Sections. |
| `toolIconCss`, `statusIconCss`, `retryIconCss`, `cancelIconCss` | `string` / map | — | Icons. |

Templates: `headerTemplate`, `inputTemplate`, `outputTemplate`, `errorTemplate`, `approvalTemplate`, `footerTemplate`.

## Events

`created`, `approvalResponse` (`args.approved`), `retry`, `cancel`, `expandedChange`, `statusChange`.

## Methods

`expand()`, `collapse()`, `toggle()`, `destroy()`.

## Usage

```vue
<template>
  <div ref="call"></div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { ToolCallPrimitive } from '@syncfusion/ej2-vue-interactive-chat';

const call = ref(null);
let toolCall = null;

onMounted(() => {
  toolCall = new ToolCallPrimitive({
    toolName: 'database_query',
    status: 'AwaitingApproval',
    approval: { id: 'a1', message: 'Run a query on the production database?' },
    input: { query: 'SELECT id FROM users LIMIT 3' },
    allowCancel: true,
    approvalResponse: (args) => {
      toolCall.setProperties({ approval: { approved: args.approved }, status: args.approved ? 'Running' : 'Denied' });
    },
    cancel: () => toolCall.setProperties({ status: 'Cancelled' })
  }, call.value);
});

onBeforeUnmount(() => toolCall.destroy());
</script>

<style>
@import '@syncfusion/ej2-tailwind3-theme/styles/primitives/index.css';
</style>
```

## Default Behavior, Edge Cases, Best Practices

- Starts `Pending`, collapsed; expands on approval and error. Input and output are redacted before display.
- Use [approval-card.md](./approval-card.md) for richer approvals; set `untrusted` for third-party tools.

Back to [SKILL.md](../../SKILL.md).
