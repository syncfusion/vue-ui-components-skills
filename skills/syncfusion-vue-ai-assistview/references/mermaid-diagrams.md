# Mermaid Diagrams

A fenced code block with the language `mermaid` in a response renders as a diagram card. Users can view the diagram, see the source, copy it, or open it in the canvas.

## Table of Contents
- [Properties](#properties)
- [Events](#events)
- [Diagram Format](#diagram-format)
- [Diagram Cards](#diagram-cards)
- [Usage](#usage)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `libraryLoaders` | `Loaders` | `null` | `{ mermaid?: () => Promise<MermaidLike> }` supplies the library. By default AMD `require` or the global `mermaid` is used. |

## Events

`assistEvent` reports a `renderError` with the library name when Mermaid fails to load.

## Diagram Format

Write a fenced block with `mermaid` as the language. A `%%` comment line may precede the diagram keyword. Mermaid loads on the first diagram and runs at the strict security level.

| Diagram type | Source keyword |
|---|---|
| Flowchart | `flowchart` or `graph` |
| Sequence | `sequenceDiagram` |
| Class | `classDiagram` |
| State | `stateDiagram-v2` |
| Entity-relationship | `erDiagram` |
| XY chart | `xychart-beta` |
| Gantt | `gantt` |
| Pie | `pie` |
| User journey | `journey` |
| Mind map | `mindmap` |
| Timeline | `timeline` |
| Git graph | `gitGraph` |
| Quadrant | `quadrantChart` |
| Sankey | `sankey-beta` |
| Block | `block-beta` |

Other types fall back to the raw-source view.

## Diagram Cards

Actions: **Diagram** (rendered), **Code** (source), **Copy** (source), **Open in canvas**. Invalid Mermaid is repaired and re-rendered.

## Usage

```vue
<script setup>
import { ref } from "vue";
import { AIAssistViewComponent as EjsAiassistview } from "@syncfusion/ej2-vue-interactive-chat";

const aiassist = ref(null);
const onPromptRequest = () => {
  aiassist.value.addPromptResponse('```mermaid\nflowchart TD\n  A[Start] --> B{OK?}\n  B -->|Yes| C[Done]\n```');
};
</script>
```

Supply the library:

```javascript
const libraryLoaders = { mermaid: () => import('mermaid') };
```

## Default Behavior

Diagram cards render automatically for `mermaid` blocks.

## Edge Cases and Restrictions

- Load failure shows source only and raises `renderError`.
- Strict security level disables click handlers and raw HTML in diagrams.

## Best Practices

1. Ask the model for fenced `mermaid` blocks in the system prompt.
2. Keep diagrams small for readability.

See also [math-equations.md](./math-equations.md), [markdown-and-responses.md](./markdown-and-responses.md).
