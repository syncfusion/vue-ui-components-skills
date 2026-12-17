# Tool Activity and Multi-Agent Activity Display

Shows tool calls, tool results, reasoning and multi-agent runs inside responses.

## Table of Contents
- [Properties](#properties)
- [Events](#events)
- [Tool Activity Display](#tool-activity-display)
- [Multi-Agent Activity Display](#multi-agent-activity-display)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `showToolCalls` | `boolean` | `true` | Shows tool calls (web search, functions) as cards in the response. |
| `showReasoning` | `boolean` | `true` | Shows the reasoning summary above the answer. |
| `toolResultTemplates` | `{ [serverTool: string]: string \| Function }` | `null` | Custom renderers for tool results, keyed by `connector.tool` (e.g. `weather.get_weather`). Context: `{ part, message, result }`. |
| `agents` | `Info[]` | `[]` | Agents of multi-agent responses: `{ id, name, description, glyph, color }`. Agent runs and handoffs show name and badge. |
| `clientActions` | `{ [name: string]: ActionHandler }` | `null` | Functions the server can ask the browser to run. |
| `uiTemplates` | `{ [type: string]: string \| Function }` | `null` | Renderers for generated interfaces keyed by `UiSpec.type`. |

## Events

| Event | Arguments | Fires when |
|-------|-----------|------------|
| `agentActivity` | `AssistEventArgs`; `eventName` is `agentStarted`, `agentCompleted` or `agentHandoff` | A sub-agent starts, completes or hands off. |
| `toolApproval` | `AssistEventArgs` | A tool approval decision is made. |
| `uiAction` | `UiActionEventArgs` (`messageId`, `uiId`, `type`, ...) | The user acts on a generated interface. |

## Methods

`registerClientAction(name, handler, options?)` (returns an unregister function), `executeTool(name, args?)` (returns a promise), `registerToolUI(tool)`.

## Tool Activity Display

```vue
<ejs-aiassistview :show-tool-calls="true" :show-reasoning="true" :agent-activity="onAgentActivity" />
```

Each tool call card shows the tool name, status (running, awaiting, complete, error, denied, cancelled), input and output. Use `toolResultTemplates` to replace the default result view for one tool.

## Multi-Agent Activity Display

List the sub-agents in `agents`; runs and handoffs appear in the response with each agent's badge. Listen to `agentActivity` to drive your own panels (see [primitives/agent-activity.md](./primitives/agent-activity.md) and [primitives/agent-trace.md](./primitives/agent-trace.md)).

```javascript
const agents = [
  { id: 'support', name: 'Support', glyph: 'SP', color: '#2563eb' },
  { id: 'billing', name: 'Billing', glyph: 'BI', color: '#16a34a' }
];
```

## Default Behavior

Tool calls and reasoning are shown; no agents are registered, so handoff badges use default letters.

## Edge Cases and Restrictions

- `toolResultTemplates` keys must be `connector.tool`, not just the tool name.
- Tool cards need a provider or back end that emits tool events; plain `addPromptResponse` text shows none.

## Best Practices

1. Keep tool-result templates small and accessible.
2. Give every agent a unique `id` and a two-letter `glyph`.

See also [permission-modes.md](./permission-modes.md), [generative-ui.md](./generative-ui.md), [chain-of-thoughts.md](./chain-of-thoughts.md).
