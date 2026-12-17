# Response Metrics (Telemetry) in AI AssistView

## Table of Contents
- [Overview](#overview)
- [Properties](#properties)
- [Reporting Usage and Timing](#reporting-usage-and-timing)
- [Getting Started](#getting-started)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)

## Overview

AI AssistView shows the response metrics under each response: the response duration and the token usage. The values come from your application: pass them in the `details` argument of `addPromptResponse`.

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `showResponseMetrics` | `boolean` | `true` | Shows the response duration and token usage details under each response. Set it to `false` to hide them. |

## Reporting Usage and Timing

Pass `usage` and `timing` in the third argument (`details: ResponseDetails`) of `addPromptResponse(response, isFinalUpdate, details)`.

`usage` fields (token counts):

| Field | Type | Description |
|---|---|---|
| `inputTokens` | `number` | Input (prompt) tokens, including the cached ones. |
| `cachedInputTokens` | `number` | Part of `inputTokens` read from the provider's prompt cache. It is not added to `inputTokens`. |
| `outputTokens` | `number` | Tokens generated in the response. |
| `reasoningTokens` | `number` | Tokens used for reasoning by the model. |
| `toolCalls` | `number` | Number of tool calls made while generating the response. |
| `estimated` | `boolean` | `true` when the counts are estimates rather than provider-reported values. |

`timing` fields (milliseconds):

| Field | Type | Description |
|---|---|---|
| `durationMs` | `number` | Total time taken to generate the response. |
| `ttftMs` | `number` | Time to the first token. |
| `streamMs` | `number` | Time spent streaming the response. |
| `waitMs` | `number` | Time the response waited for the user (approvals, questions, plans, forms, actions). Not included in the other values. |

## Getting Started

```vue
<template>
  <ejs-aiassistview
    ref="aiassist"
    :show-response-metrics="true"
    :prompt-request="onPromptRequest"
  />
</template>

<script setup>
import { ref } from "vue";
import { AIAssistViewComponent as EjsAiassistview } from "@syncfusion/ej2-vue-interactive-chat";

const aiassist = ref(null);

const onPromptRequest = (args) => {
  setTimeout(() => {
    aiassist.value.addPromptResponse('Response to: ' + args.prompt, true, {
      usage: { inputTokens: 128, cachedInputTokens: 0, outputTokens: 512, reasoningTokens: 0 },
      timing: { durationMs: 1800, ttftMs: 300, streamMs: 1500 }
    });
  }, 1000);
};
</script>
```

Options API:

```javascript
methods: {
  onPromptRequest(args) {
    this.$refs.aiassist.ej2Instances.addPromptResponse('Response to: ' + args.prompt, true, {
      usage: { inputTokens: 128, outputTokens: 512 },
      timing: { durationMs: 1800 }
    });
  }
}
```

## Default Behavior

- `showResponseMetrics` is `true`; metrics appear for responses that carry `usage` or `timing` data.
- Cost is calculated from the selected model's `pricing` (see [budgets-and-usage.md](./budgets-and-usage.md)).

## Edge Cases and Restrictions

- For custom back ends the component does not measure tokens; if you omit `usage` and `timing`, nothing is shown for that response.
- `cachedInputTokens` is part of `inputTokens`; do not add it again.
- Metrics are controlled only by `showResponseMetrics` and the `details` argument; there is no per-metric filter or report callback.

## Best Practices

1. Report provider-measured counts where available and set `estimated: true` otherwise.
2. Pass `usage` and `timing` on the final update (`isFinalUpdate = true`) of a streamed response.
3. Set `showResponseMetrics` to `false` on surfaces that should not expose token data.
