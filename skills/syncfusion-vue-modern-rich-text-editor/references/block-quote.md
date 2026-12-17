# Block Quote in Vue Modern Rich Text Editor

## Table of Contents

- [Overview](#overview)
- [Commands Support](#commands-support)
- [Basic Configuration](#basic-configuration)
- [Example](#example)

---

## Overview

A block quote wraps the current block in a `<blockquote>` element to visually set it apart from surrounding text. Block quotes are commonly used to highlight quotations, cited passages, or important excerpts.

The Modern Rich Text Editor exposes the block quote through:
- **Toolbar:** `Quote` built-in toolbar identifier
- **Slash Commands:** `Blockquote` slash-command entry

| Public Surface | Identifier | Dispatched Command |
|---|---|---|
| Toolbar item | `Quote` | `blockQuote` |
| Slash command | `Blockquote` | `blockQuote` |

`Quote` belongs to `quoteExtension`, which is part of `basicExtension` (the default when `extensions` is omitted). The slash-command popup needs `slashCommandExtension`, which is part of `standardExtension`.

---

## Commands Support

The `blockQuote` command does not require a payload. It toggles a blockquote on the current selection:
- Invoking it on a plain paragraph wraps it in a blockquote
- Invoking it again on the resulting blockquote unwraps it

| Command | Payload | Toolbar Item | Slash-command Entry |
|---------|---------|--------------|-------------------|
| `blockQuote` | — | `Quote` | `Blockquote` |

---

## Basic Configuration

Add the `Quote` toolbar item alongside other block-format buttons:

```ts
const toolbarSettings = {
  items: [
    'Bold', 'Italic', 'Underline', '|',
    'Formats', 'Alignment', '|',
    'Quote', 'CodeBlock', '|',
    'Undo', 'Redo'
  ]
};
```

To expose block quotes through the slash-command popup, load `slashCommandExtension` (included in `standardExtension`) and include `Blockquote` in `slashCommandSettings.items`:

```ts
import { standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
const slashCommandSettings = {
  items: ['Blockquote']
};
```

---

## Example

Complete example with block quote support via toolbar and slash commands:

```vue
<template>
  <ejs-richtexteditor-ui
    :extensions="extensions"
    :toolbarSettings="toolbarSettings"
    :slashCommandSettings="slashCommandSettings"
    placeholder="Quote a passage...">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const toolbarSettings = {
  items: [
    'Bold', 'Italic', 'Underline', '|',
    'Formats', 'Alignment', '|',
    'Quote', 'CodeBlock', '|',
    'Undo', 'Redo'
  ]
};

const slashCommandSettings = {
  items: ['Blockquote']
};
</script>
```

**User Interaction:**
1. Place cursor in a paragraph
2. Click the `Quote` toolbar button to wrap it in a blockquote
3. Or type `/blockquote` to access via slash command
4. Click or execute again to remove the blockquote formatting

Slash command is an extension. If `slashCommandExtension` is not loaded, the popup is not available even when `slashCommandSettings.items` is set. Slash items whose own extension is missing are dropped with a dev-mode warning. See [features.md](features.md) for the full slash command setup and its `itemSelect` event.

For the other block formats see [codeblock.md](codeblock.md), [callout.md](callout.md), [collapsible.md](collapsible.md), and [toolbar.md](toolbar.md).
