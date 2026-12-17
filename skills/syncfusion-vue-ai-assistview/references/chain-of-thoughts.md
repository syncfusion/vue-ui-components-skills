# Chain of Thoughts in Vue AI AssistView Component

Reasoning models think through a question before they answer. The AI AssistView can show a summary of that reasoning above the answer, so users can follow how the answer was reached. No module injection is needed.

## Table of Contents

- [Properties](#properties)
- [Providing Reasoning](#providing-reasoning)
- [Showing Tool Calls](#showing-tool-calls)
- [Usage](#usage)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `showReasoning` | `boolean` | `true` | Shows the model's reasoning summary above the answer. |
| `showToolCalls` | `boolean` | `true` | Shows tool calls (web search, functions) as cards in the response. |
| `reasoningEffort` | `string` | `null` | Reasoning effort of reasoning models: `minimal`, `low`, `medium` or `high`. |

## Providing Reasoning

Pass the reasoning in the `details` argument of `addPromptResponse(response, isFinalUpdate, details)`:

| Field | Type | Description |
|---|---|---|
| `reasoning` | `string` | Reasoning summary as Markdown. |
| `reasoningDurationMs` | `number` | How long the model reasoned, in milliseconds. When not set, the header reads "Thought". |

## Showing Tool Calls

Tool calls appear as cards in the response when `showToolCalls` is `true`. Use it with `showReasoning` to show both the reasoning and the actions that led to the answer (see [tool-and-agent-activity.md](./tool-and-agent-activity.md)).

## Usage

```vue
<template>
  <ejs-aiassistview
    ref="aiassist"
    :show-reasoning="true"
    :show-tool-calls="true"
    :prompt-request="onPromptRequest"
  />
</template>

<script setup>
import { ref } from "vue";
import { AIAssistViewComponent as EjsAiassistview } from "@syncfusion/ej2-vue-interactive-chat";

const aiassist = ref(null);

const onPromptRequest = () => {
  aiassist.value.addPromptResponse('The answer is 42.', true, {
    reasoning: '1. Read the question.\n2. Compute the result.',
    reasoningDurationMs: 2400
  });
};
</script>
```

## Default Behavior

Reasoning and tool calls are shown when the response carries them.

## Edge Cases and Restrictions

- Older versions of this skill described the `AssistThinking` module, `provide('aiassistview', [AssistThinking])`, `blocks` with `ThinkingBlock`/`TextBlock`/`ToolBlock`, stages, context items, `editableContextClicked` and thinking templates. These are not in the current source; use `reasoning` / `reasoningDurationMs`.
- Nothing is shown when a response has no reasoning data.

## Best Practices

1. Send a short Markdown summary rather than raw chain-of-thought.
2. Set `showReasoning` to `false` where reasoning should stay hidden.
3. Use `reasoningEffort` to trade speed for depth.

See also [generative-ui.md](./generative-ui.md), [agent-and-model-settings.md](./agent-and-model-settings.md).
