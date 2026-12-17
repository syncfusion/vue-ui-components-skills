# Slash Commands / Features Reference

This reference covers slash commands, which provide users with an efficient way to apply formatting, insert elements, and execute custom commands by typing the `/` character.

## Table of Contents

- [Overview](#overview)
- [Enabling Slash Commands](#enabling-slash-commands)
- [Extension Loading](#extension-loading)
- [Built-in Commands](#built-in-commands)
- [Configuring Slash Command Items](#configuring-slash-command-items)
- [Custom Slash Command Items](#custom-slash-command-items)
- [Handling itemSelect Events](#handling-itemselect-events)
- [Customizing Popup Appearance](#customizing-popup-appearance)
- [Selection and Lifecycle](#selection-and-lifecycle)
- [Complete Slash Command Example](#complete-slash-command-example)
- [API Reference](#api-reference)

---

## Overview

Slash commands provide users with quick access to editor features through an intuitive interface. When the user types `/` in the editor, a filtered popup appears showing available commands. Users can search by typing additional characters, and pressing Enter executes the selected command.

**Benefits:**
- Discover available features without reaching for the toolbar
- Faster command execution for power users
- Extensible with custom commands
- Touch-friendly on mobile devices

---

## Enabling Slash Commands

The slash command is a UI extension (`slashCommandExtension`). It is included in `standardExtension` and is not part of `basicExtension`. Add it to the `extensions` prop to turn the feature on. The popup opens when the user types `/` in the editor.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
</script>
```

To add it to a smaller setup, list it explicitly:

```js
import { basicExtension, slashCommandExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, slashCommandExtension];
```

To turn the feature off, leave `slashCommandExtension` out of `extensions`. The editor works normally without it. The `extensions` prop is read once when the editor is created. To change it later, re-create the component with `v-if` or by changing its `:key`.

---

## Extension Loading

Features load through the `extensions` prop, as shown above. The popup is built when the editor finishes initializing and is removed when the editor is destroyed (the editor is destroyed automatically when the component unmounts).

Items contributed by other features (`Link`, `Image`, `Table`, `Emoji`, headings, lists, callouts, and so on) appear only when the extension that provides them is also loaded. For example, `Emoji` needs `emojiExtension` and `Table` needs `tableExtension`. Items whose extension is not loaded are filtered out of the popup.

---

## Built-in Commands

The Slash command ships with a curated set of built-in items. When `items` is not overridden, all of the following are available:

### Basic Blocks

| Item | Dispatches | Description |
| --- | --- | --- |
| `Paragraph` | `paragraph` | Insert a paragraph block |
| `Heading 1` | `heading1` | Insert an H1 heading |
| `Heading 2` | `heading2` | Insert an H2 heading |
| `Heading 3` | `heading3` | Insert an H3 heading |
| `Heading 4` | `heading4` | Insert an H4 heading |

### Lists

| Item | Dispatches | Description |
| --- | --- | --- |
| `NumberedList` | `numberedList` | Insert a numbered list |
| `BulletList` | `bulletList` | Insert a bulleted list |
| `Checklist` | `checklist` | Insert a checklist |

### Quotes & Callouts

| Item | Dispatches | Description |
| --- | --- | --- |
| `Blockquote` | `blockQuote` | Insert a blockquote |
| `Info` | `calloutInfo` | Insert an info callout |
| `Warning` | `calloutWarning` | Insert a warning callout |
| `Error` | `calloutError` | Insert an error callout |
| `Success` | `calloutSuccess` | Insert a success callout |
| `Note` | `calloutNote` | Insert a note callout |

### Collapsible Sections

| Item | Dispatches | Description |
| --- | --- | --- |
| `Collapsible Paragraph` | `collapsible` with `triggerType: 'paragraph'` | Collapsible paragraph |
| `Collapsible Heading 1` | `collapsible` with `level: 1` | Collapsible heading 1 |
| `Collapsible Heading 2` | `collapsible` with `level: 2` | Collapsible heading 2 |
| `Collapsible Heading 3` | `collapsible` with `level: 3` | Collapsible heading 3 |
| `Collapsible Heading 4` | `collapsible` with `level: 4` | Collapsible heading 4 |

### Media & Inserts

| Item | Dispatches | Description |
| --- | --- | --- |
| `Emoji` | Opens the emoji picker at the caret | Insert an emoji (`emojiExtension` required) |
| `Link` | `InsertLink` | Insert a link (`linkExtension` required) |
| `Image` | `InsertImage` | Insert an image (`imageExtension` required) |
| `Table` | `InsertTable` | Insert a table (`tableExtension` required) |

> Built-in items never raise the `itemSelect` event for their default action — the editor dispatches the command itself.

---

## Configuring Slash Command Items

The `items` property controls which items appear in the popup. Override `items` to:

- **Restrict** to a subset of built-ins
- **Reorder** items — array order is the popup order
- **Add** custom items alongside built-ins
- **Remove** specific groups

### Example: Restrict to Basics

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :slashCommandSettings="slashCommandSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const slashCommandSettings = {
  items: [
    'Paragraph',
    'Heading 1',
    'Heading 2',
    'Heading 3',
    'BulletList',
    'NumberedList'
  ]
};
</script>
```

---

## Custom Slash Command Items

Extend the popup with custom commands not covered by built-ins. Each custom item is an object implementing the `ISlashCommandItem` interface:

### Item Properties

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | `string` | Yes | Label shown in the popup |
| `command` | `string` | Yes | Logical command name (used for identification in `itemSelect` and routing) |
| `iconCss` | `string` | No | CSS class for the leading icon (e.g., `'e-icons e-link'`) |
| `description` | `string` | No | Secondary text shown beneath the label |
| `type` | `string` | No | Group used to classify the item. Built-in values are `'Inline'`, `'Basic Block'` and `'Media'`; custom strings are allowed |

A custom item is any element of `items` that is not one of the built-in names listed above.

### Adding Custom Items

Mix built-in and custom items in the same array:

```js
const slashCommandSettings = {
  items: [
    'Paragraph',
    'Heading 1',
    {
      text: 'Insert Date',
      command: 'insertDate',
      iconCss: 'e-icons e-date',
      description: 'Insert today\'s date',
      type: 'Inline'
    },
    {
      text: 'Horizontal Rule',
      command: 'horizontalLine',
      iconCss: 'e-icons e-horizontal-rule',
      description: 'Insert a separator line',
      type: 'Basic Block'
    }
  ]
};
```

When a custom item is selected, the editor does not dispatch any command on its own. Your `itemSelect` handler is responsible for the action.

---

## Handling itemSelect Events

The `itemSelect` event fires when the user picks an item from the popup. It is a settings-level callback: set it inside the `slashCommandSettings` object, not as a template event. The handler receives `SlashCommandItemSelectArgs`:

### Event Arguments

| Property | Type | Description |
| --- | --- | --- |
| `isInteracted` | `boolean` | `true` if triggered by user interaction; `false` for programmatic selection |
| `item` | `HTMLLIElement` | The selected DOM list item |
| `itemData` | `ISlashCommandItem` | The data of the selected item from `slashCommandSettings.items` |
| `originalEvent` | `MouseEvent \| KeyboardEvent \| TouchEvent` | The underlying browser event |
| `cancel` | `boolean` | Set to `true` to suppress the editor's default command execution |

The event fires for every selection, including built-in items. For built-in items, the default dispatch happens after the handler returns; setting `cancel` suppresses it. For custom items there is no default dispatch, so the handler is the only place where the action runs.

### Example: Custom Item Handler

Define the handler before the settings object that uses it, and reach the editor through a template ref.

```vue
<template>
  <ejs-richtexteditor-ui
    ref="editor"
    :extensions="extensions"
    :slashCommandSettings="slashCommandSettings">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);
const extensions = [standardExtension];

const onSlashCommandItemSelect = (args) => {
  if (args.itemData.command === 'applyInlineCode') {
    // Take over the action — cancel the default execution
    args.cancel = true;
    // Run the action through the editor's command pipeline
    editor.value.ej2Instances.commands().inlineCode().apply();
  } else if (args.itemData.command === 'insertDate') {
    args.cancel = true;
    const today = new Date().toLocaleDateString();
    editor.value.ej2Instances.commands().insertText().text(today).apply();
  }
};

const slashCommandSettings = {
  items: [
    'Paragraph',
    'Heading 1',
    {
      text: 'Inline Code',
      command: 'applyInlineCode',
      iconCss: 'e-icons e-code',
      description: 'Wrap selection in inline code',
      type: 'Inline'
    },
    {
      text: 'Insert Date',
      command: 'insertDate',
      iconCss: 'e-icons e-date',
      description: 'Insert today\'s date',
      type: 'Inline'
    }
  ],
  itemSelect: onSlashCommandItemSelect
};
</script>
```

### Branch Multiple Commands

Use `args.itemData.command` to route multiple commands through a single handler:

```js
const onSlashCommandItemSelect = (args) => {
  const cmd = args.itemData.command;

  if (cmd === 'insertDate') {
    args.cancel = true;
    const date = new Date().toLocaleDateString();
    editor.value.ej2Instances.commands().insertText().text(date).apply();
  } else if (cmd === 'insertTime') {
    args.cancel = true;
    const time = new Date().toLocaleTimeString();
    editor.value.ej2Instances.commands().insertText().text(time).apply();
  }
};
```

> Declare the handler with `const` **above** `slashCommandSettings`. A `const` arrow function is not available before its declaration, so referencing it earlier fails.

---

## Customizing Popup Appearance

### Popup Size

Control popup dimensions with `popupWidth` and `popupHeight`. Defaults are `'300px'` and `'320px'`.

```js
const slashCommandSettings = {
  popupWidth: 250,      // Pixel value
  popupHeight: 300      // Pixel value
};
```

Both properties accept:
- Numbers (treated as pixels): `250`, `300`
- CSS strings: `'250px'`, `'100%'`

---

## Selection and Lifecycle

### Filtering

Items are filtered as the user types after `/`. The match is against the item's `text` and `description` fields. Backspace restores the full list.

### Caret Restoration

The popup saves the editor's selection when filtering and restores it before executing the chosen command. The command always applies to the position where `/` was typed.

### Runtime Changes

`items`, `popupWidth` and `popupHeight` can be changed after creation, for example `editor.value.ej2Instances.slashCommandSettings.popupHeight = '400px'`; the popup updates.

### Read-only & Disabled Editors

When the editor's `readOnly` property is `true` or `enabled` is `false`, the Slash command popup does not appear.

### Destroy

When the editor instance is destroyed, the Slash command extension removes its listeners and tears down the popup. No manual cleanup is required.

### Default Labels

The popup's text and descriptions come from the editor's locale. The default English strings are the item names in the built-in tables above.

For the block formats this popup can insert, see [callout.md](callout.md), [collapsible.md](collapsible.md), [block-quote.md](block-quote.md) and [lists.md](lists.md). For the `commands()` builder used in a custom `itemSelect` handler, see [editor-methods.md](editor-methods.md).

---

## Complete Slash Command Example

```vue
<template>
  <ejs-richtexteditor-ui
    ref="editor"
    :extensions="extensions"
    :slashCommandSettings="slashCommandSettings">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);
const extensions = [standardExtension];

const onItemSelect = (args) => {
  const cmd = args.itemData.command;

  if (cmd === 'insertDate') {
    args.cancel = true;
    const date = new Date().toLocaleDateString();
    editor.value.ej2Instances.commands().insertText().text(date).apply();
  } else if (cmd === 'insertTime') {
    args.cancel = true;
    const time = new Date().toLocaleTimeString();
    editor.value.ej2Instances.commands().insertText().text(time).apply();
  }
};

const slashCommandSettings = {
  items: [
    // Built-in items
    'Paragraph',
    'Heading 1',
    'Heading 2',
    'BulletList',
    'NumberedList',
    'Checklist',
    'Blockquote',
    'Info',
    'Warning',
    'Error',
    // Custom items
    {
      text: 'Insert Date',
      command: 'insertDate',
      iconCss: 'e-icons e-date',
      description: 'Insert today\'s date',
      type: 'Inline'
    },
    {
      text: 'Insert Time',
      command: 'insertTime',
      iconCss: 'e-icons e-time',
      description: 'Insert current time',
      type: 'Inline'
    }
  ],
  popupWidth: 280,
  popupHeight: 400,
  itemSelect: onItemSelect
};
</script>
```

---

## API Reference

### ISlashCommandItem

Specifies the custom slash command item configuration.

- `command: string` — Specifies the command to execute when the slash command item is clicked.
- `description: string` — Specifies the description to be displayed for the slash command item.
- `iconCss: string` — Specifies the icon class for the slash command item.
- `text: string` — Specifies the text to be displayed in the slash command item.
- `type: string` — Specifies the type of the slash command item. Grouping is done based on this value.

### SlashCommandItems

Lists the items available in the slash command popup: `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4`, `Collapsible Paragraph`, `Collapsible Heading 1`, `Collapsible Heading 2`, `Collapsible Heading 3`, `Collapsible Heading 4`, `Paragraph`, `Blockquote`, `Info`, `Warning`, `Error`, `Success`, `Note`, `NumberedList`, `BulletList`, `Checklist`, `Table`, `Image`, `Link`, `Emoji`.

### SlashCommandItemSelectArgs

- `cancel: boolean` — Specifies whether to cancel the default action.
- `isInteracted: boolean` — Returns true if the event is triggered by user interaction; otherwise false.
- `item: HTMLLIElement` — Returns the selected list item element of the slash command list.
- `itemData: ISlashCommandItem` — Returns the selected slash command item data.
- `originalEvent: MouseEvent | KeyboardEvent | TouchEvent` — Specifies the original event arguments.

### SlashCommandSettings

Configures the slash command settings of the editor (`SlashCommandSettingsModel` is its interface).

- `items: []` — Items shown in the popup. Defaults to `['Paragraph', 'Emoji', 'Heading 1', 'Heading 2', 'Heading 3', 'Heading 4', 'NumberedList', 'BulletList', 'Checklist', 'Blockquote', 'Table', 'Link', 'Image', 'Collapsible Paragraph', 'Collapsible Heading 1', 'Collapsible Heading 2', 'Collapsible Heading 3', 'Collapsible Heading 4', 'Info', 'Warning', 'Error', 'Success', 'Note']`.
- `popupHeight: string | number` — Height of the popup. A number is treated as pixels. Defaults to `'320px'`.
- `popupWidth: string | number` — Width of the popup. A number is treated as pixels. Defaults to `'300px'`.
- `itemSelect: EmitType<SlashCommandItemSelectArgs>` — Raised when an item is selected. Set `args.cancel` to `true` to prevent the default command execution.

### SlashCommandType

Defines the type of the slash command item: `Inline`, `Basic Block`, `Media`.
