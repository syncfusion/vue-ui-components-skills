# Budgets and Usage

Budgets limit the tokens and cost the assistant can use and warn users before a limit is reached. Usage shows what a conversation has used so far.

## Table of Contents
- [Properties](#properties)
- [Events](#events)
- [Methods](#methods)
- [Usage](#usage)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)

## Properties

`budgetSettings` (`BudgetSettingsModel`, default `{}`). A value of `0` means no limit.

| Option | Type | Default | Description |
|---|---|---|---|
| `maxResponseTokens` | `number` | `0` | Output plus reasoning tokens of one response; the response stops at this value. |
| `maxResponseCost` | `number` | `0` | Cost of one response; it stops at this value. |
| `maxConversationTokens` | `number` | `0` | Tokens of a conversation; sending is blocked at this value. |
| `maxConversationCost` | `number` | `0` | Cost of a conversation; sending is blocked at this value. |
| `warnAt` | `number` | `0.8` | Share of a limit (0 to 1) at which a warning shows. |
| `currency` | `string` | `$` | Currency symbol for costs. |

`showResponseMetrics` (`boolean`, default `true`) shows duration and token usage under each response (see [telemetry.md](./telemetry.md)).

## Events

| Event | Arguments | Fires when |
|-------|-----------|------------|
| `budgetExceeded` | `AssistEventArgs`; payload has `scope` (`response` / `conversation`), `kind`, `used`, `limit` | A token or cost limit is reached. |

## Methods

`getConversationUsage()` returns `{ inputTokens, outputTokens, totalTokens, cost, responses }` for the open conversation. `cost` is `null` when a model of the conversation has no pricing.

## Usage

```vue
<template>
  <ejs-aiassistview
    ref="aiassist"
    :models="models"
    :budget-settings="budgetSettings"
    :budget-exceeded="onBudgetExceeded"
  />
</template>

<script setup>
import { AIAssistViewComponent as EjsAiassistview } from "@syncfusion/ej2-vue-interactive-chat";

const models = [{ id: 'gpt-4o', name: 'GPT-4o', pricing: { input: 2.5, output: 10 } }];
const budgetSettings = { maxConversationTokens: 20000, maxConversationCost: 1, warnAt: 0.8, currency: '$' };
const onBudgetExceeded = (args) => console.log(args.payload);
</script>
```

## Default Behavior

No limits; the warning appears at 80% of a limit once one is set.

## Edge Cases and Restrictions

- Cost uses the selected model's `pricing`; models without pricing give no cost and cost limits are not applied.
- Conversation limits block sending; response limits stop the running response.

## Best Practices

1. Always set `pricing` when using cost limits.
2. Handle `budgetExceeded` to tell users how to continue (new chat, higher limit).

See also [agent-and-model-settings.md](./agent-and-model-settings.md), [conversation-history.md](./conversation-history.md).
