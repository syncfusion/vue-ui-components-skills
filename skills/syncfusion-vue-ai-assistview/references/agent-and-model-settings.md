# Agent Modes, Plans and Model Settings

Covers the model picker, Agent / Plan / Ask modes, custom agents, agent plans and the context window indicator.

## Table of Contents
- [Properties](#properties)
- [Events](#events)
- [Model Picker](#model-picker)
- [Agent Modes (Agent, Plan, Ask)](#agent-modes-agent-plan-ask)
- [Agent Plans](#agent-plans)
- [Context Window](#context-window)
- [Model Capabilities](#model-capabilities)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `models` | `ModelInfo[]` | `[]` | Models in the picker: `id`, `name`, `description`, `reasoning`, `contextWindow`, `pricing` (`{ input, output, cachedInput? }` per million tokens), `providerId`. Empty uses the providers' models. |
| `selectedModel` | `string` | `''` | `id` of the selected model; updated when the user picks another one. |
| `agentModeSettings` | `AgentModeSettingsModel` | `{ enable: false, customAgents: [], selectedMode: 'Agent' }` | `enable` shows the mode button; `selectedMode` is `Ask`, `Plan`, `Agent` (`InteractionMode`) or a custom agent name; `customAgents` is a collection of `{ id, name, description, iconCss, tools, instructions }`. |
| `planning` | `boolean \| { approval?: boolean }` | `null` | Turns on the plan function (`update_plan`). `{ approval: true }` waits for the first plan approval. `null` uses the provider option. |
| `showPlanProgress` | `boolean` | `true` | Keeps the progress of the current plan above the prompt input. |
| `contextWindowSettings` | `ContextWindowSettingsModel` | `{}` | `enable` (default `true`), `defaultContextWindow` (default `128000`), `warningThreshold` (`0.7`), `nearFullThreshold` (`0.9`). |
| `reasoningEffort` | `string` | `null` | `minimal`, `low`, `medium` or `high`. |
| `showReasoning` | `boolean` | `true` | Shows the model reasoning summary above the answer. |
| `webSearch` | `boolean` | `null` | Lets the model search the web; answers cite sources. |
| `imageGeneration` | `boolean \| object` | `null` | Lets the model create images; an object is sent as the tool's settings. |
| `maxTokens` / `maxToolRounds` / `topK` | `number` | `null` | Output token limit, tool rounds per answer (provider default 6), Top-K (Chrome AI provider only). |

## Events

| Event | Arguments | Fires when |
|-------|-----------|------------|
| `modelChange` | `AssistEventArgs` (payload `modelId`) | The model changes. |
| `agentModeChange` | `AssistEventArgs` (payload `mode`/`agentId`) | The mode changes. |
| `planChanged` | `AssistEventArgs`; `eventName` is `planUpdated` or `planDecision` | A plan is created, updated, approved, edited or rejected. |

## Model Picker

```vue
<ejs-aiassistview :models="models" selected-model="gpt-4o" :model-change="onModelChange" />
```

```javascript
const models = [
  { id: 'gpt-4o', name: 'GPT-4o', contextWindow: 128000, pricing: { input: 2.5, output: 10 } },
  { id: 'o3', name: 'o3', reasoning: true }
];
```

## Agent Modes (Agent, Plan, Ask)

```javascript
const agentModeSettings = {
  enable: true,
  selectedMode: 'Plan',
  customAgents: [{ id: 'reviewer', name: 'Reviewer', description: 'Reviews code', tools: [], instructions: 'Be strict.' }]
};
```

- **Ask**: answers questions. **Plan**: designs an approach before changes. **Agent**: runs tasks and tools.
- A custom agent name matches without regard to case; ids are not accepted for `selectedMode`. A custom name of `Agent`, `Ask` or `Plan` replaces that built-in item.

## Agent Plans

Set `planning` to keep a step list. `{ approval: true }` makes the assistant wait until the user approves, edits or rejects the first plan. Track it with `planChanged`; progress stays visible with `showPlanProgress`.

## Context Window

The indicator shows how much of the model's context the conversation uses. Size comes from the selected model's `contextWindow`, else `defaultContextWindow`. Set `contextWindowSettings.enable = false` to hide it.

## Model Capabilities

Each capability property overrides the same-named provider option when set; `null` uses the provider's.

## Default Behavior

- Mode button hidden (`enable: false`), default mode `Agent`; plan function stays available in Agent and Plan modes.
- Context indicator shown.

## Edge Cases and Restrictions

- Source comment for `agentModeSettings` default lists `customAgents: []`; `selectedMode` also accepts custom names.
- `topK` works only with the Chrome AI provider.

## Best Practices

1. Provide `contextWindow` and `pricing` per model for accurate indicators and cost limits.
2. Use `planning: { approval: true }` for risky multi-step work.

See also [permission-modes.md](./permission-modes.md), [checkpoints.md](./checkpoints.md), [budgets-and-usage.md](./budgets-and-usage.md), [primitives/agent-selector.md](./primitives/agent-selector.md), [primitives/model-selector.md](./primitives/model-selector.md).
