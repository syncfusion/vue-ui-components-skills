# Agent Activity Primitive

`AgentActivityPrimitive` shows the live status of an agent run: status, wait reason, steps, progress and pause/stop/retry controls. The application owns status and steps.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `agentName` / `runId` | `string` | `''` | Identity. |
| `status` | `ExecutionStatus` | `Queued` | `Queued`, `Running`, `Waiting`, `Paused`, `Failed`, `Completed`, `Cancelled`. |
| `waitReason` | `WaitReason` | `null` | Why it waits. |
| `waitMessage`, `activity`, `errorText` | `string` | `''` | Texts. |
| `queuePosition` / `queueLength` | `number` | `null` | Queue info. |
| `startedAt`, `pausedAt`, `durationMs` | `number` | `null` | Timing (ms). |
| `pausedTotalMs` | `number` | `0` | Total paused time. |
| `progress` / `progressText` | `number` / `string` | `null` / `''` | Progress. |
| `layout` | `AgentActivityLayout` | `Card` | Layout. |
| `expanded` | `boolean` | `null` | Expanded. |
| `allowPause`, `allowStop`, `allowRetry` | `boolean` | `false` | Controls. |
| `showSteps`, `showStepDurations` | `boolean` | `true` | Steps. |
| `showProgress` | `boolean` | `false` | Progress bar. |
| `popupMode` / `popupContainer` | `FloatingMode` / `string \| HTMLElement` | `Auto` / `null` | Popup. |
| `agentIconCss`, `statusIconCss`, `stepIconCss` | `string` / map | — | Icons. |

Collection `steps`: `id`, `label`, `detail`, `status` (`Pending`, `Active`, `Completed`, `Failed`, `Skipped`, `Cancelled`), `durationMs`.

Templates: `headerTemplate`, `activityTemplate`, `stepTemplate`, `attentionTemplate`, `compactTemplate`, `footerTemplate`.

## Events

`created`, `pause`, `resume`, `stop`, `retry`, `review`, `statusChange`, `expandedChange`, `opened`, `closed`.

## Methods

`open()`, `close()`, `expand()`, `collapse()`, `elapsedMs()`, `progressBarValue()`, `destroy()`.

## Usage

```vue
<template>
  <div ref="host"></div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { AgentActivityPrimitive } from '@syncfusion/ej2-vue-interactive-chat';

const host = ref(null);
let activity = null;

onMounted(() => {
  activity = new AgentActivityPrimitive({
    agentName: 'Support agent',
    status: 'Running',
    startedAt: Date.now(),
    allowPause: true,
    allowStop: true,
    steps: [{ label: 'Search', status: 'Completed' }, { label: 'Draft the reply', status: 'Active' }],
    pause: () => activity.setProperties({ status: 'Paused' }),
    resume: () => activity.setProperties({ status: 'Running' }),
    stop: () => activity.setProperties({ status: 'Cancelled' })
  }, host.value);
});

onBeforeUnmount(() => activity.destroy());
</script>

<style>
@import '@syncfusion/ej2-tailwind3-theme/styles/primitives/index.css';
</style>
```

## Default Behavior, Edge Cases, Best Practices

- Starts `Queued`. Controls only raise events; update `status` yourself and set `startedAt` so elapsed time works.
- Feed it from the component's `agentActivity` event; use [agent-trace.md](./agent-trace.md) for post-run inspection.

Back to [SKILL.md](../../SKILL.md).
