# Math Equations

The AI AssistView renders LaTeX math in responses with KaTeX, so equations appear as formatted mathematics.

## Table of Contents
- [Properties](#properties)
- [Events](#events)
- [Usage](#usage)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `libraryLoaders` | `Loaders` (`{ katex?: () => Promise<KatexLike>; mermaid?: () => Promise<MermaidLike> }`) | `null` | How KaTeX and Mermaid are loaded. By default: AMD `require`, or the global `katex` / `mermaid` when on the page. |

## Events

`assistEvent` (`AssistEventArgs`) reports a `renderError` with the library name when the library fails to load.

## Usage

```vue
<script setup>
import { ref } from "vue";
import { AIAssistViewComponent as EjsAiassistview } from "@syncfusion/ej2-vue-interactive-chat";

const aiassist = ref(null);
const onPromptRequest = () => {
  aiassist.value.addPromptResponse('Inline: $E = mc^2$\n\n$$\\int_0^1 x^2\\,dx = \\tfrac{1}{3}$$');
};
</script>
```

Supply KaTeX yourself (for example when bundled):

```javascript
const libraryLoaders = { katex: () => import('katex') };
```

## Default Behavior

LaTeX written in the response is rendered; no property enables it.

## Edge Cases and Restrictions

- If the library fails to load the response shows the raw text and `assistEvent` reports `renderError`.
- Rendered MathML is sanitized to an allow-list of tags and attributes.

## Best Practices

1. Bundle KaTeX through `libraryLoaders` in apps without AMD or a CDN.
2. Escape backslashes in JS strings.

See also [mermaid-diagrams.md](./mermaid-diagrams.md), [markdown-and-responses.md](./markdown-and-responses.md).
