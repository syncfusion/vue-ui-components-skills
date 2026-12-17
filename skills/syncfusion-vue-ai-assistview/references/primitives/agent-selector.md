# Agent Selector Primitive

`AgentSelectorPrimitive` lets users pick an agent, see its role, model, availability and capabilities, and delegate a task. The application stores the selection.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `value` | `string` | `''` | Selected agent id. |
| `mode` | `AgentSelectorMode` | `Select` | Select or delegate. |
| `display` | `AgentSelectorDisplay` | `Dropdown` | Display style. |
| `unavailableAgents` | `UnavailableAgentsMode` | `Disable` | Unavailable agent handling. |
| `searchable` / `groupByCategory` / `showDetails` | `boolean` | `false` | Search, grouping, details panel. |
| `showRole`, `showAvailability`, `showModel`, `showCapabilities` | `boolean` | `true` | Item parts. |
| `maxCapabilities` | `number` | `3` | Capabilities per item. |
| `task` / `taskPlaceholder` | `string` | `''` | Delegated task. |
| `requireTask` | `boolean` | `true` | Task needed to delegate. |
| `placeholder` | `string` | `''` | Trigger placeholder. |
| `disabled` | `boolean` | `false` | Disabled. |
| `popupMode`, `popupContainer`, `popupWidth` | — | `Auto`, `null`, `''` | Popup. |

Collections: `agents` (`id`, `name`, `role`, `description`, `instructions`, `model`, `iconUrl`, `category`, `capabilities`, `availability` default `Available`, `availabilityText`, `lockedReason`, `hidden`, `keywords`), `tools` (`name`, `description`).

Templates: `triggerTemplate`, `itemTemplate`, `detailsTemplate`, `emptyTemplate`.

## Events

`created`, `change` (`args.agent` = id), `delegate`, `unavailableSelect`, `beforeOpen`, `opened`, `closed`.

## Methods

`open()`, `close()`, `getSelectedAgent()`, `delegateTask(task?)`, `destroy()`.

## Usage

```vue
<template>
  <div ref="host"></div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { AgentSelectorPrimitive } from '@syncfusion/ej2-vue-interactive-chat';

const host = ref(null);
let selector = null;

onMounted(() => {
  selector = new AgentSelectorPrimitive({
    agents: [
      { id: 'general', name: 'General assistant', role: 'Answers everyday questions', model: 'Claude Sonnet' },
      { id: 'code', name: 'Code reviewer', role: 'Reviews pull requests', availability: 'Busy', availabilityText: '3 tasks queued' }
    ],
    value: 'general',
    change: (args) => { selector.value = args.agent; }
  }, host.value);
});

onBeforeUnmount(() => selector.destroy());
</script>

<style>
@import '@syncfusion/ej2-tailwind3-theme/styles/primitives/index.css';
</style>
```

## Default Behavior, Edge Cases, Best Practices

- Unavailable agents are disabled. Set `value` inside `change`, otherwise the selection does not stick. `hidden` agents are not listed.
- Give each agent a short `role`; use `lockedReason` to explain disabled items.

Back to [SKILL.md](../../SKILL.md).
