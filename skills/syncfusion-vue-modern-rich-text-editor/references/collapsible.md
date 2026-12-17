# Collapsible Sections in Vue Modern Rich Text Editor

## Table of Contents

- [Overview](#overview)
- [Available Types](#available-types)
- [Commands Support](#commands-support)
- [Basic Configuration](#basic-configuration)
- [Example](#example)
- [Indentation Shortcuts](#indentation-shortcuts)
- [API References](#api-references)

---

## Overview

Collapsible sections wrap a block of text in an expandable container that users can expand or collapse. This is useful for organizing content into sections that can be hidden to reduce clutter while reading or editing.

The Modern Rich Text Editor ships five collapsible variants:
- **Collapsible Paragraph** — A regular paragraph that can be collapsed
- **Collapsible Heading 1-4** — Collapsible section headers at different hierarchy levels

**Access Method:** Collapsible sections are reached through the slash-command popup, or through the `Collapsible` dropdown toolbar item, which lists the same five entries. Both need `collapsibleExtension`, which is part of `standardExtension`.

---

## Available Types

| Type | Slash-command Entry | Dispatched Payload |
|------|-------------------|-------------------|
| Collapsible Paragraph | `Collapsible Paragraph` | `{ triggerType: 'paragraph' }` |
| Collapsible Heading 1 | `Collapsible Heading 1` | `{ triggerType: 'heading', level: 1 }` |
| Collapsible Heading 2 | `Collapsible Heading 2` | `{ triggerType: 'heading', level: 2 }` |
| Collapsible Heading 3 | `Collapsible Heading 3` | `{ triggerType: 'heading', level: 3 }` |
| Collapsible Heading 4 | `Collapsible Heading 4` | `{ triggerType: 'heading', level: 4 }` |

All five entries funnel through the `collapsible` command with a `ToggleCollapsiblePayload`:

```ts
{ triggerType: 'paragraph' | 'heading', level?: 1 | 2 | 3 | 4 }
```

---

## Commands Support

The `collapsible` command accepts a `ToggleCollapsiblePayload` where:
- **triggerType** — Selects between `'paragraph'` (collapsible paragraph) or `'heading'` (collapsible heading)
- **level** — Required when `triggerType` is `'heading'`; specifies the heading level (1–4)

| Slash-command Entry | Command | Payload |
|---|---|---|
| `Collapsible Paragraph` | `collapsible` | `{ triggerType: 'paragraph' }` |
| `Collapsible Heading 1` | `collapsible` | `{ triggerType: 'heading', level: 1 }` |
| `Collapsible Heading 2` | `collapsible` | `{ triggerType: 'heading', level: 2 }` |
| `Collapsible Heading 3` | `collapsible` | `{ triggerType: 'heading', level: 3 }` |
| `Collapsible Heading 4` | `collapsible` | `{ triggerType: 'heading', level: 4 }` |

Slash command is an extension. If `slashCommandExtension` is not loaded, the popup is not available even when `slashCommandSettings.items` is set. See [features.md](features.md) for the full slash command setup and its `itemSelect` event.

---

## Basic Configuration

Load `standardExtension` and list the five collapsible entries in `slashCommandSettings.items` to expose them through the slash command popup:

```ts
import { standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
const slashCommandSettings = {
  items: [
    'Collapsible Paragraph',
    'Collapsible Heading 1',
    'Collapsible Heading 2',
    'Collapsible Heading 3',
    'Collapsible Heading 4'
  ]
};
```

Each entry is a string identifier from `SlashCommandItems`.

---

## Example

Complete example with collapsible section support:

```vue
<template>
  <ejs-richtexteditor-ui
    :extensions="extensions"
    :slashCommandSettings="slashCommandSettings"
    placeholder="Type / for collapsible sections...">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const slashCommandSettings = {
  items: [
    'Collapsible Paragraph',
    'Collapsible Heading 1',
    'Collapsible Heading 2',
    'Collapsible Heading 3',
    'Collapsible Heading 4'
  ]
};
</script>
```

**User Interaction:**

**Via Slash Command:**
1. Place cursor where you want to insert a collapsible section
2. Type `/Collapsible` and select the desired variant:
   - `/Collapsible Paragraph` — Collapsible regular text
   - `/Collapsible Heading 1` — Collapsible H1 section
   - `/Collapsible Heading 2` — Collapsible H2 section
   - `/Collapsible Heading 3` — Collapsible H3 section
   - `/Collapsible Heading 4` — Collapsible H4 section
3. Press Enter or click to insert
4. Add content to the collapsible block
5. Users can click the collapse/expand toggle to show/hide the content

**Nested Content:**
Collapsible sections support nested content. Users can add multiple paragraphs, lists, images, and other elements within a collapsible block. When collapsed, all nested content is hidden.

**Visual Behavior:**
- Collapsible sections display with:
  - A toggle button (triangle/arrow icon) to expand/collapse
  - Clear visual separation from regular text
  - Smooth animation when toggling state
  - Proper indentation for nested content

---

## Indentation Shortcuts

| Action | Windows / Linux | macOS | Description |
| :--- | :--- | :--- | :--- |
| **Indent** | <kbd>Tab</kbd> | <kbd>Tab</kbd> | Increases the indentation level of a list item or text. |
| **Outdent** | <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Shift</kbd> + <kbd>Tab</kbd> | Decreases the indentation level of a list item or text. |

---

## API References

### CollapsibleCommandBuilder

Builder for the collapsible command.

**Location:** `ej2.syncfusion.com/vue/documentation/api/richtexteditor-ui/collapsiblecommandbuilder`

**Methods:**
- `triggerType(type: 'paragraph' | 'heading'): this` — Set trigger type. Returns `this`.
- `level(level: 1 | 2 | 3 | 4): this` — Set heading level (required when `triggerType` is `'heading'`). Returns `this`.
- `apply(): void` — Execute the collapsible command. Returns `void`.

**Usage Example:**

```ts
editor.value.ej2Instances.commands().collapsible().triggerType('heading').level(2).apply();
```

---

## Related Documentation

- [Formatting](formatting.md)
- [Block Quote](block-quote.md)
- [Code Block](codeblock.md)
- [Callout](callout.md)
- [Getting Started](getting-started.md)
