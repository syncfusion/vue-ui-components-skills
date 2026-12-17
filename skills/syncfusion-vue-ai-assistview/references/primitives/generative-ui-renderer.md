# Generative UI Renderer Primitive

`GenerativeUIRendererPrimitive` renders untrusted element-tree and A2UI (v1.0 and v0.9.1) payloads with the components your application registers. It ships no components: you register single components (`registerComponent`) or catalogs (`registerCatalog`), and the control does reading, validation, sanitization, data binding, actions, render states and fallbacks. It is a controlled control: you set `payload`, `data`, `streaming` and `errorText`.

> The UG has no page for this primitive; this file is derived from `src/primitives/generative-ui-renderer`. For tool-based generative UI inside the chat see [../generative-ui.md](../generative-ui.md).

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `payload` | `object \| object[] \| string` | `null` | Element tree, A2UI message(s), or JSON text of either. |
| `format` | `GenerativeUIFormat` | `Auto` | `Auto`, `Elements` or `A2UI`. |
| `data` | `object` | `null` | Data model for bindings. |
| `streaming` | `boolean` | `false` | Payload is still streaming (Partial state). |
| `errorText` | `string` | `''` | Shows the error state. |
| `a2uiSurfaceId` | `string` | `''` | A2UI surface to render. |
| `a2uiCatalogIds` | `string[]` | `[]` | Accepted catalog ids. |
| `a2uiVersions` | `string[]` | `['0.9.1', '1.0']` | Accepted A2UI versions. |
| `allowedActions` | `string[]` | `[]` | Action names a payload may trigger. |
| `validationMode` | `GenerativeUIValidationMode` | `Lenient` | `Lenient` or `Strict`. |
| `allowDataImageUrls` | `boolean` | `false` | Allows `data:` image URLs. |
| `redactionSettings` | `RedactionSettings` | `null` | Redaction. |
| `title` | `string` | `''` | Title. |
| `showIssueDetails`, `showRetry` | `boolean` | `true` | Status panel parts. |
| `limits` | `GenerativeUILimits` | — | `maxPayloadBytes` 262144, `maxNodes` 500, `maxDepth` 16, `maxChildren` 100, `maxStringLength` 4000. |

Templates: `emptyTemplate`, `loadingTemplate`, `errorTemplate`, `invalidTemplate`, `unsupportedTemplate`, `nodeErrorTemplate`.

Render states (`GenerativeUIRenderState`): `Empty`, `Loading`, `Partial`, `Ready`, `Invalid`, `Error`.

## Events

| Event | Arguments | Fires when |
|---|---|---|
| `created` | — | Rendered. |
| `action` | `action`, `eventName`, `nodeId`, `componentType`, `params` | A rendered component triggers an allowed action. |
| `dataChange` | `path`, `value`, `previousValue`, `nodeId`, `cancel` | A bound value changes. |
| `validationComplete` | `valid`, `issues`, `nodeCount` | Validation finishes. |
| `renderStateChange` | `previousState`, `state` | The render state changes. |
| `nodeError` | `nodeId`, `componentType`, `error` | A component throws. |
| `retry` | `errorText`, `cancel` | The user retries from the error panel. |

## Methods

`registerComponent(name, definition, replace?)`, `unregisterComponent(name)`, `getRegisteredComponents()`, `registerCatalog(catalog, replace?)`, `unregisterCatalog(id)`, `getRegisteredCatalogs()`, `getA2uiCapabilities(version = '1.0')`, `validate(payload?)` (returns issues), `applyPatch(ops)` (`{ op: 'add' | 'replace' | 'remove', path, value }`), `applyA2uiMessages(messages)`, `destroy()`.

Component definition: `{ props?: { [name]: { type, required?, enum?, minimum?, maximum?, kind? } }, events?: string[], acceptsChildren?: boolean, render(context) => HTMLElement }`. Component names must match `/^[A-Z][A-Za-z0-9_]{0,63}$/`. A catalog is `{ id, versions, components, functions? }`.

## Usage

```vue
<template>
  <div ref="host"></div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { GenerativeUIRendererPrimitive } from '@syncfusion/ej2-vue-interactive-chat';

const host = ref(null);
let ui = null;

onMounted(() => {
  ui = new GenerativeUIRendererPrimitive({
    payload: { root: 't', elements: { t: { type: 'Note', props: { text: 'Hello' } } } },
    allowedActions: ['open'],
    action: (args) => console.log(args.action, args.params)
  });
  ui.registerComponent('Note', {
    props: { text: { type: 'string' } },
    render: (c) => c.createElement('p', { text: c.props.text })
  });
  ui.appendTo(host.value);
});

onBeforeUnmount(() => ui.destroy());
</script>

<style>
@import '@syncfusion/ej2-tailwind3-theme/styles/primitives/index.css';
</style>
```

## Default Behavior, Edge Cases, Best Practices

- Lenient mode shows a node error boundary for a bad node; Strict rejects invalid payloads. Payloads beyond `limits` are invalid.
- Register components before setting `payload`; registering an existing name throws unless `replace` is `true`. Prototype keys (`__proto__`, `constructor`, `prototype`) are refused.
- Treat payloads as untrusted: list only needed `allowedActions`, keep `allowDataImageUrls` off, and use `streaming` while chunks arrive.

Back to [SKILL.md](../../SKILL.md).
