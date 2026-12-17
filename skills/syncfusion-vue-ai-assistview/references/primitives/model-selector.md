# Model Selector Primitive

`ModelSelectorPrimitive` lets users pick an AI model, a thinking level and a profile, with provider grouping and locked models.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `value` / `thinking` / `profile` | `string` | `''` | Selected model id, thinking level, profile id. |
| `restrictedModels` | `RestrictedModelsMode` | `Disable` | Locked model handling. |
| `searchable`, `groupByProvider`, `showProviderFilter` | `boolean` | `false` | Search, grouping, filter. |
| `showDescription`, `showMeta`, `showCapabilities`, `showThinking`, `showThinkingOnTrigger` | `boolean` | `true` | Item parts. |
| `placeholder` | `string` | `''` | Trigger placeholder. |
| `disabled` | `boolean` | `false` | Disabled. |
| `popupMode`, `popupContainer`, `popupWidth` | — | `Auto`, `null`, `''` | Popup. |

Collections: `models` (`id`, `name`, `provider`, `iconUrl`, `description`, `info`, `contextWindow`, `price`, `meta`, `capabilities`, `thinkingLevels`, `defaultThinking`, `lockedReason`, `hidden`, `keywords`), `providers` (`id`, `name`, `iconUrl`), `profiles` (`id`, `name`, `description`, `model`, `thinking`).

Templates: `triggerTemplate`, `itemTemplate`, `profileTemplate`, `emptyTemplate`.

## Events

`created`, `change`, `thinkingChange`, `lockedSelect`, `beforeOpen`, `opened`, `closed`.

## Methods

`open()`, `close()`, `getSelectedModel()`, `destroy()`.

## Usage

```vue
<template>
  <div ref="selector"></div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { ModelSelectorPrimitive } from '@syncfusion/ej2-vue-interactive-chat';

const selector = ref(null);
let picker = null;

onMounted(() => {
  picker = new ModelSelectorPrimitive({
    models: [
      { id: 'claude-opus', name: 'Claude Opus', provider: 'anthropic', info: 'Most capable', thinkingLevels: ['Low', 'Med', 'High'], defaultThinking: 'Med' },
      { id: 'claude-haiku', name: 'Claude Haiku', provider: 'anthropic', info: 'Fastest' }
    ],
    providers: [{ id: 'anthropic', name: 'Anthropic' }],
    value: 'claude-opus',
    thinking: 'High'
  });
  picker.appendTo(selector.value);
});

onBeforeUnmount(() => picker.destroy());
</script>

<style>
@import '@syncfusion/ej2-tailwind3-theme/styles/primitives/index.css';
</style>
```

## Default Behavior, Edge Cases, Best Practices

- Here `contextWindow` and `price` are display strings; the component's own `models` uses a numeric `contextWindow` and a `pricing` object.
- Locked models raise `lockedSelect` instead of `change`. Update `value`/`thinking` from `change`/`thinkingChange`; use `profiles` for presets.

Back to [SKILL.md](../../SKILL.md).
