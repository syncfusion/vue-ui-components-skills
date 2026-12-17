# Agent Trace Primitive

`AgentTracePrimitive` shows a trace of spans (agent runs, model calls, tools, approvals, handoffs) as a tree with timeline, tokens, cost and detail.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `traceId` / `title` | `string` | `''` | Identity. |
| `spans` | `AgentTraceSpan[]` | `[]` | The spans. |
| `live` / `loading` | `boolean` | `false` | Live / loading. |
| `currency` | `string` | `USD` | Cost currency. |
| `selectedSpanId` | `string` | `''` | Selection. |
| `expandedSpanIds` | `string[]` | `null` | Expanded spans. |
| `kindFilter` | `AgentTraceSpanKind[]` | `null` | Kind filter. |
| `statusFilter` | `ExecutionStatus[]` | `null` | Status filter. |
| `followLive` | `boolean` | `true` | Follow new spans. |
| `virtualizationThreshold` | `number` | `200` | Virtualize above this many spans. |
| `redactionSettings` | `RedactionSettings` | `null` | Redaction. |
| `showHeader`, `showToolbar`, `expanded`, `showTimeline`, `showDetail`, `showTokens`, `showCost` | `boolean` | `true` | Sections. |

Span fields: `id`, `parentId`, `name`, `kind` (default `Custom`; also `Agent`, `Model`, `Tool`, `Approval`, `Handoff`), `status` (default `Completed`), `startTime`, `endTime` (ms from start), `input`, `output`, `errorText`, `model`, `provider`, `inputTokens`, `outputTokens`, `cost`, `agentName`, `targetAgentName`, `approval`, `approvedBy`, `attributes`.

Templates: `headerTemplate`, `spanTemplate`, `detailTemplate`, `emptyTemplate`.

## Events

`created`, `spanSelect`, `spanExpand`, `filterChange`, `traceStatusChange`.

## Methods

`upsertSpans(spans)`, `selectSpan(id)`, `expandAll()`, `collapseAll()`, `nextError()`, `scrollToSpan(id)`, `destroy()`.

## Usage

```vue
<template>
  <div ref="host"></div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { AgentTracePrimitive } from '@syncfusion/ej2-vue-interactive-chat';

const host = ref(null);
let trace = null;

onMounted(() => {
  trace = new AgentTracePrimitive({
    traceId: 'support-1',
    title: 'Support agent run',
    spans: [
      { id: 'run', name: 'Support agent', kind: 'Agent', startTime: 0, endTime: 9200 },
      { id: 'lookup', parentId: 'run', name: 'lookup_order', kind: 'Tool', startTime: 1950, endTime: 3100,
        input: { orderId: 1042 }, output: { status: 'delayed' } }
    ]
  }, host.value);
});

onBeforeUnmount(() => trace.destroy());
</script>

<style>
@import '@syncfusion/ej2-tailwind3-theme/styles/primitives/index.css';
</style>
```

## Default Behavior, Edge Cases, Best Practices

- All sections visible; follows live spans. `upsertSpans` merges by `id` (use for streaming). Keep one time origin per trace.
- Set `live` while the run is active; redact inputs with `redactionSettings`.

Back to [SKILL.md](../../SKILL.md).
