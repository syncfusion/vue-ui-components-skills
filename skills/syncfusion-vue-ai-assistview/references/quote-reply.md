# Quote Selected Text (Quote Reply)

Users select text in an assistant answer and choose **Quote in reply** (or press Alt+Q). The text is quoted in the prompt input so the next prompt refers to it.

## Table of Contents
- [Methods](#methods)
- [Request Arguments](#request-arguments)
- [Usage](#usage)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)

## Methods

| Method | Description |
|--------|-------------|
| `setQuotedText(text, sourceMessageId?)` | Sets or clears the quote. `text` is the quoted text or `null` to clear. With `sourceMessageId` the quote links back to the answer it comes from. |
| `setPromptText(text)` | Sets the prompt text. |
| `focusPromptInput()` | Focuses the prompt input. |

There is no quote property or dedicated event. The quote reaches your handler as `args.quote` in `promptRequest`.

## Request Arguments

`promptRequest` arguments include `prompt` and `quote` (the quoted text when the user replied to a quote).

## Usage

```vue
<script setup>
import { ref } from "vue";
import { AIAssistViewComponent as EjsAiassistview } from "@syncfusion/ej2-vue-interactive-chat";

const aiassist = ref(null);

const quoteFirstLine = () => {
  aiassist.value.ej2Instances.setQuotedText('Opened items get store credit.');
};

const onPromptRequest = (args) => {
  const text = args.quote ? 'Replying to "' + args.quote + '": ' + args.prompt : args.prompt;
  aiassist.value.addPromptResponse('You said: ' + text);
};
</script>
```

## Default Behavior

The quote action appears for text selected in an assistant answer. Quotes longer than 800 characters are shortened and end with an ellipsis (`…`).

## Edge Cases and Restrictions

- `setQuotedText(null)` clears the quote.
- Quote reply pairs with plans: a quoted answer can be the basis of a plan the user approves, edits or rejects (see [agent-and-model-settings.md](./agent-and-model-settings.md)).

## Best Practices

1. Send `args.quote` to the model as context, not only the prompt.
2. Pass `sourceMessageId` when quoting from code so the quote links back.

See also [methods.md](./methods.md), [primitives/prompt-input.md](./primitives/prompt-input.md).
