# Callouts in Vue Modern Rich Text Editor

## Table of Contents

- [Overview](#overview)
- [Available Callout Types](#available-callout-types)
- [Commands Support](#commands-support)
- [Basic Configuration](#basic-configuration)
- [Example](#example)
- [API References](#api-references)

---

## Overview

Callouts highlight a block of text with a status indicator to emphasize important information. The Modern Rich Text Editor ships five callout variants, each available through:
- **Toolbar:** `Callout` split-button item (exposes all five variants together)
- **Slash Commands:** Each variant as its own entry (`Info`, `Success`, `Warning`, `Error`, `Note`)

The variants cannot be wired as separate top-level toolbar buttons; the public `callout` command only fires through the `Callout` split-button child or through a slash-command selection.

---

## Available Callout Types

| Variant | Slash-command Entry | Purpose |
|---------|-------------------|---------|
| **Info** | `Info` | Informational messages |
| **Success** | `Success` | Success or positive feedback |
| **Warning** | `Warning` | Warning or caution messages |
| **Error** | `Error` | Error or critical information |
| **Note** | `Note` | General notes or additional information |

All five variants funnel through the same `callout` command with a `CalloutCommand` payload:

```ts
{ callout: 'info' | 'success' | 'warning' | 'error' | 'note' }
```

---

## Commands Support

The `callout` command accepts a `CalloutCommand` payload where the `callout` property specifies the variant.

| Public Surface | Identifier | Dispatched Command | Payload `callout` |
|---|---|---|---|
| Toolbar split-button | `Callout` (child: `CalloutInfo`) | `callout` | `'info'` |
| Toolbar split-button | `Callout` (child: `CalloutSuccess`) | `callout` | `'success'` |
| Toolbar split-button | `Callout` (child: `CalloutWarning`) | `callout` | `'warning'` |
| Toolbar split-button | `Callout` (child: `CalloutError`) | `callout` | `'error'` |
| Toolbar split-button | `Callout` (child: `CalloutNote`) | `callout` | `'note'` |
| Slash command | `Info` | `callout` | `'info'` |
| Slash command | `Success` | `callout` | `'success'` |
| Slash command | `Warning` | `callout` | `'warning'` |
| Slash command | `Error` | `callout` | `'error'` |
| Slash command | `Note` | `callout` | `'note'` |

The callout-variant children `CalloutInfo`, `CalloutSuccess`, `CalloutWarning`, `CalloutError`, and `CalloutNote` are also accepted as identifiers in the Text Quick Toolbar array — see [toolbar.md](toolbar.md).

Callouts need `calloutExtension` (part of `standardExtension`). Slash command is also an extension: if `slashCommandExtension` is not loaded, the slash-command popup is not available even when `slashCommandSettings.items` is set. See [features.md](features.md) for the full slash command setup.

---

## Basic Configuration

### Toolbar Configuration

Add the `Callout` split-button to expose all five variants through a single toolbar control:

```ts
const toolbarSettings = {
  items: [
    'Bold', 'Italic', 'Underline', '|',
    'Callout', '|',
    'Undo', 'Redo'
  ]
};
```

### Slash Command Configuration

To surface the variants through the slash-command popup, load `standardExtension` and list the matching entries in `slashCommandSettings.items`:

```ts
import { standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
const slashCommandSettings = {
  items: [
    'Info', 'Success', 'Warning', 'Error', 'Note'
  ]
};
```

---

## Example

Complete example with callout support via toolbar and slash commands:

```vue
<template>
  <ejs-richtexteditor-ui
    :extensions="extensions"
    :toolbarSettings="toolbarSettings"
    :slashCommandSettings="slashCommandSettings"
    placeholder="Type / for slash commands...">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const toolbarSettings = {
  items: [
    'Bold', 'Italic', 'Underline', '|',
    'Callout', '|',
    'Undo', 'Redo'
  ]
};

const slashCommandSettings = {
  items: [
    'Info', 'Success', 'Warning', 'Error', 'Note'
  ]
};
</script>
```

**User Interaction:**

**Via Toolbar:**
1. Place cursor in a paragraph
2. Click the `Callout` split-button dropdown
3. Select a variant (Info, Success, Warning, Error, or Note)
4. The paragraph is wrapped in the selected callout type

**Via Slash Command:**
1. Type `/` in the editor
2. Type the callout variant name (e.g., `/Info`, `/Warning`)
3. Press Enter or click to insert
4. The callout block is created at the cursor position

Each callout variant displays with distinct visual styling (colors, icons) to indicate its purpose.

---

## API References

### CalloutCommandBuilder

Builder for the callout command. Sets the callout variant (info | warning | error | success | note) before dispatching the toggle to the headless editor.

**Location:** `ej2.syncfusion.com/vue/documentation/api/richtexteditor-ui/calloutcommandbuilder`

**Methods:**
- `callout(variant: 'info' | 'success' | 'warning' | 'error' | 'note'): this` — Set the callout variant. Returns `this`.
- `apply(): void` — Execute the callout command with set options. Returns `void`.

**Usage Example:**

```ts
editor.value.ej2Instances.commands().callout().callout('warning').apply();
```

---

## Related Documentation

- [Formatting](formatting.md)
- [Block Quote](block-quote.md)
- [Code Block](codeblock.md)
- [Collapsible](collapsible.md)
- [Editor Methods](editor-methods.md)
- [Getting Started](getting-started.md)
