# Lists Reference

This reference covers bullet lists, numbered lists, checklists, list formatting, and list-related keyboard shortcuts in the Modern Rich Text Editor.

## Table of Contents

- [Overview](#overview)
- [Setup and Required Extensions](#setup-and-required-extensions)
- [Toolbar Items](#toolbar-items)
- [listSettings](#listsettings)
- [List Types](#list-types)
- [Bullet Lists](#bullet-lists)
- [Numbered Lists](#numbered-lists)
- [Checklists](#checklists)
- [List Configuration](#list-configuration)
- [List Nesting](#list-nesting)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Programmatic List Control](#programmatic-list-control)
- [List Commands Reference](#list-commands-reference)
- [Slash Command and Markdown Triggers](#slash-command-and-markdown-triggers)
- [Intercepting List Commands](#intercepting-list-commands)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)
- [API References](#api-references)

---

## Overview

The Modern Rich Text Editor provides three primary list types for organizing and presenting content:

- **Numbered (Ordered) Lists** — Numeric, alphabetic, or Roman numeral markers
- **Bullet (Unordered) Lists** — Circular, square, or disc bullet styles
- **Checklists** — Interactive checkbox items for task management

---

## Setup and Required Extensions

| Feature | Extension | Preset |
| --- | --- | --- |
| Numbered / bulleted lists, list style dropdowns | `listExtension` | basic (default) |
| Checklist (task list) | `checklistExtension` **plus** `listExtension` | standard |
| Tab / Shift+Tab nesting via key bindings, `Indent` / `Outdent` items | `indentOutdentExtension` | standard |
| Slash command list items | `slashCommandExtension` | standard |

- Features load through the `extensions` prop. A non-empty array replaces the default `basicExtension`, so include a preset: `const extensions = [basicExtension, checklistExtension];`. Do not use `[checklistExtension]` alone, because the Checklist action is routed by the list plugin.
- Import extensions from `@syncfusion/ej2-vue-richtexteditor-ui` (it re-exports the core package).
- Loading an extension does not add toolbar items; add them to `toolbarSettings.items`. Items whose extension is missing are dropped with a console warning.
- `extensions` is read once at creation. To change it later, remount the editor with `v-if` or a changed `:key`.

```vue
<template>
  <ejs-richtexteditor-ui
    :extensions="extensions"
    :toolbarSettings="toolbarSettings"
    :listSettings="listSettings">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, checklistExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

// basicExtension already contains listExtension, which the checklist needs.
const extensions = [basicExtension, checklistExtension];
const toolbarSettings = { items: ['NumberFormatList', 'BulletFormatList', 'Checklist'] };
const listSettings = { checklistType: 'Circle' };
</script>
```

---

## Toolbar Items

| Item | Type | Description | Extension |
| --- | --- | --- | --- |
| `NumberedList` | button | Toggles a numbered list | `listExtension` |
| `BulletList` | button | Toggles a bulleted list | `listExtension` |
| `NumberFormatList` | split button | Numbered list + dropdown of number styles | `listExtension` |
| `BulletFormatList` | split button | Bulleted list + dropdown of bullet styles | `listExtension` |
| `Checklist` | button | Toggles a checklist | `checklistExtension` + `listExtension` |

The default toolbar already has `NumberFormatList` and `BulletFormatList`. Use `NumberFormatList` / `BulletFormatList` as the item names.

---

## listSettings

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `numberFormatListItems` | `NumberFormatListItem[]` | 6 number styles | Entries of the `NumberFormatList` dropdown |
| `bulletFormatListItems` | `BulletFormatListItem[]` | 3 bullet styles | Entries of the `BulletFormatList` dropdown |
| `checklistType` | `'Circle' \| 'Square'` | `'Square'` | Checkbox marker shape |

Each entry is a built-in style string (for example `'disc'`) or a `{ text, listType }` object (custom label).

Default dropdown entries:

| Dropdown | Text | `listType` |
| --- | --- | --- |
| Number | Number | `decimal` |
| Number | Lower Greek | `lower-greek` |
| Number | Lower Roman | `lower-roman` |
| Number | Upper Alpha | `upper-alpha` |
| Number | Lower Alpha | `lower-alpha` |
| Number | Upper Roman | `upper-roman` |
| Bullet | Disc | `disc` |
| Bullet | Circle | `circle` |
| Bullet | Square | `square` |

Notes:
- Only these nine built-in styles are applied. `listType` is typed `string`, but other CSS values (`lower-latin`, a `@counter-style` name, an emoji marker) are ignored. Custom labels for built-in styles work; new styles do not.
- Extra fields such as `id` / `command` on an entry are ignored by the toolbar (it always uses `text` as the id and `setListStyle` as the command). Use strings or `{ text, listType }`.
- `listSettings` can change at runtime and the dropdown items are refreshed.

---

## List Types

### Overview Table

| List Type | Purpose | Use Case |
| --- | --- | --- |
| **Numbered List** | Ordered lists with numeric formatting | Step-by-step instructions, sequences, ranked items |
| **Bullet List** | Unordered lists with bullet markers | Key points, feature lists, general items |
| **Checklist** | Interactive checkbox items | Task lists, requirements, verification items |

---

## Bullet Lists

Bullet lists display items with bullet markers (•, ○, ■) without sequential ordering.

### Supported Bullet Styles

| Style | HTML Value | Appearance |
| --- | --- | --- |
| Disc | `'disc'` | Filled circle (●) |
| Circle | `'circle'` | Hollow circle (○) |
| Square | `'square'` | Square (■) |

### Using Built-in Bullet List

```html
<template>
  <ejs-richtexteditor-ui :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const toolbarSettings = {
  items: ['BulletList']
};
</script>
```

### Customizing Bullet Styles

```html
<template>
  <ejs-richtexteditor-ui
    :toolbarSettings="toolbarSettings"
    :listSettings="listSettings">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const toolbarSettings = {
  items: ['BulletFormatList']
};

const listSettings = {
  bulletFormatListItems: [
    { text: 'Disc', listType: 'disc' },
    { text: 'Circle', listType: 'circle' },
    { text: 'Square', listType: 'square' }
  ]
};
</script>
```

### Programmatic Bullet List Control

```typescript
// Toggle a bulleted list with default disc bullets
editor.value.ej2Instances.commands().bulletList().apply();

// Insert with specific bullet style
editor.value.ej2Instances.commands().bulletList().options({ listType: 'square' }).apply();

// Change bullet style of existing list
editor.value.ej2Instances.commands().setListStyle().listType('circle').apply();
```

---

## Numbered Lists

Numbered lists display items in sequential order using numeric markers or custom numbering formats.

### Supported Number Formats

| Format | HTML Value | Example |
| --- | --- | --- |
| Decimal | `'decimal'` | 1, 2, 3, ... |
| Lowercase Alpha | `'lower-alpha'` | a, b, c, ... |
| Uppercase Alpha | `'upper-alpha'` | A, B, C, ... |
| Lowercase Roman | `'lower-roman'` | i, ii, iii, ... |
| Uppercase Roman | `'upper-roman'` | I, II, III, ... |
| Lowercase Greek | `'lower-greek'` | α, β, γ, ... |

### Using Built-in Numbered List

```html
<template>
  <ejs-richtexteditor-ui :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const toolbarSettings = {
  items: ['NumberedList']
};
</script>
```

### Customizing Number Formats

```html
<template>
  <ejs-richtexteditor-ui
    :toolbarSettings="toolbarSettings"
    :listSettings="listSettings">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const toolbarSettings = {
  items: ['NumberFormatList']
};

const listSettings = {
  numberFormatListItems: [
    { text: 'Decimal', listType: 'decimal' },
    { text: 'Roman', listType: 'upper-roman' },
    { text: 'Lowercase Alpha', listType: 'lower-alpha' },
    { text: 'Uppercase Alpha', listType: 'upper-alpha' }
  ]
};
</script>
```

### Programmatic Numbered List Control

```typescript
// Toggle a numbered list with default decimal format
editor.value.ej2Instances.commands().numberedList().apply();

// Insert with specific format
editor.value.ej2Instances.commands().numberedList().options({ listType: 'upper-roman' }).apply();

// Change format of existing list
editor.value.ej2Instances.commands().setListStyle().listType('lower-alpha').apply();
```

---

## Checklists

Checklists display items with interactive checkboxes, allowing users to mark items as complete or incomplete.

### Checkbox Shapes

The `checklistType` property defines the visual shape of checkboxes.

| Shape | HTML | Representation |
| --- | --- | --- |
| **Square** | `'Square'` | □ (unchecked), ☑ (checked) |
| **Circle** | `'Circle'` | ○ (unchecked), ◉ (checked) |

### Using Checklists

```html
<template>
  <ejs-richtexteditor-ui
    :extensions="extensions"
    :toolbarSettings="toolbarSettings"
    :listSettings="listSettings">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, checklistExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, checklistExtension];
const toolbarSettings = {
  items: ['Checklist']
};

const listSettings = {
  checklistType: 'Square'  // or 'Circle'
};
</script>
```

A checklist shows a checkbox before each item. Users click the checkbox to mark the item done; Enter adds a new unchecked item. Saved HTML uses `<li data-type="taskItem">` items. Load `checklistExtension` together with `listExtension` (see [Setup and Required Extensions](#setup-and-required-extensions)).

> `listSettings.checklistType` exists in the model (default `'Square'`), but its visual effect could not be verified in the source snapshot.

### Programmatic Checklist Control

```typescript
// Insert a checklist at the current cursor position
editor.value.ej2Instances.commands().toggleTaskList().apply();

// Change checkbox shape: update the bound listSettings object (for example with a ref)
```

---

## List Configuration

### Full List Configuration

```html
<template>
  <ejs-richtexteditor-ui
    :extensions="extensions"
    :toolbarSettings="toolbarSettings"
    :listSettings="listSettings">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, checklistExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, checklistExtension];
const toolbarSettings = {
  items: [
    'BulletList', 'NumberedList', 'Checklist', '|',
    'BulletFormatList', 'NumberFormatList'
  ]
};

const listSettings = {
  bulletFormatListItems: [
    { text: 'Disc', listType: 'disc' },
    { text: 'Circle', listType: 'circle' },
    { text: 'Square', listType: 'square' }
  ],
  numberFormatListItems: [
    { text: 'Decimal', listType: 'decimal' },
    { text: 'Lower Roman', listType: 'lower-roman' },
    { text: 'Upper Roman', listType: 'upper-roman' },
    { text: 'Lower Alpha', listType: 'lower-alpha' },
    { text: 'Upper Alpha', listType: 'upper-alpha' },
    { text: 'Lower Greek', listType: 'lower-greek' }
  ],
  checklistType: 'Square'
};
</script>
```

---

## List Nesting

Nest lists by indenting items with the Tab key or using the Indent toolbar button.

### Create Nested Lists

```html
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, indentOutdentExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, indentOutdentExtension];
const toolbarSettings = {
  items: [
    'BulletList', 'NumberedList', '|',
    'Indent', 'Outdent'
  ]
};
</script>
```

Tab / Shift+Tab nesting uses the `indents` / `outdents` key bindings registered by `indentOutdentExtension` (in `standardExtension`); the `Indent` / `Outdent` toolbar items and `commands().indent()` / `outdent()` need it too. To disable the keys, clear the bindings with the top-level prop: `:keyBindings="{ indents: '', outdents: '' }"`.

**Manual nesting:**
1. Create a list item
2. Press <kbd>Tab</kbd> to indent and create a nested list
3. Press <kbd>Shift</kbd>+<kbd>Tab</kbd> to outdent and return to parent level

### Programmatic Indentation

```typescript
// Increase indentation
editor.value.ej2Instances.commands().indent().apply();

// Decrease indentation
editor.value.ej2Instances.commands().outdent().apply();
```

---

## Keyboard Shortcuts

### List Shortcuts

| Action | Windows/Linux | macOS | Description |
| --- | --- | --- | --- |
| **Ordered List** | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd> | <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd> | Insert or toggle numbered list |
| **Unordered List** | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>O</kbd> | <kbd>⌘</kbd>+<kbd>Option</kbd>+<kbd>O</kbd> | Insert or toggle bulleted list |
| **Checklist** | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>7</kbd> | <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>7</kbd> | Insert or toggle checklist |
| **Indent** | <kbd>Tab</kbd> | <kbd>Tab</kbd> | Increase indentation level |
| **Outdent** | <kbd>Shift</kbd>+<kbd>Tab</kbd> | <kbd>Shift</kbd>+<kbd>Tab</kbd> | Decrease indentation level |

The note on the Checklist shortcut: `checklist: 'ctrl+shift+7'` is in the default key bindings, but no extension in the source registers it, so treat it as unverified.

Rebind or remove shortcuts with the top-level `keyBindings` prop (not under `toolbarSettings`): `:keyBindings="{ 'ordered-list': 'ctrl+alt+n', 'unordered-list': '' }"`. Key names: `ordered-list`, `unordered-list`, `indents`, `outdents`.

**Indentation Notes:**
- In a list, pressing <kbd>Tab</kbd> indents the current item (creating a nested list). Pressing <kbd>Shift</kbd>+<kbd>Tab</kbd> outdents.
- Outside a list, <kbd>Tab</kbd> may insert a tab character (behavior depends on editor configuration).
- Outdenting the first level of a list converts it back to a paragraph.

---

## Programmatic List Control

### Common List Operations

```html
<template>
  <ejs-richtexteditor-ui ref="editor"></ejs-richtexteditor-ui>
  <div style="margin-top: 15px;">
    <button @click="createBulletList">Create Bullet List</button>
    <button @click="createNumberedList">Create Numbered List</button>
    <button @click="createChecklist">Create Checklist</button>
    <button @click="changeListStyle">Change List Style</button>
    <button @click="indent">Indent</button>
    <button @click="outdent">Outdent</button>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);

const createBulletList = () => {
  editor.value.ej2Instances.commands().bulletList().apply();
};

const createNumberedList = () => {
  editor.value.ej2Instances.commands().numberedList().apply();
};

const createChecklist = () => {
  editor.value.ej2Instances.commands().toggleTaskList().apply();
};

const changeListStyle = () => {
  // Change current list style to square bullets
  editor.value.ej2Instances.commands().setListStyle().listType('square').apply();
};

const indent = () => {
  editor.value.ej2Instances.commands().indent().apply();
};

const outdent = () => {
  editor.value.ej2Instances.commands().outdent().apply();
};
</script>
```

### Toggle Lists

Apply the same list command twice to toggle the list off:

```typescript
// First application: creates a bullet list
editor.value.ej2Instances.commands().bulletList().apply();

// Second application: removes the bullet list (reverts to paragraph)
editor.value.ej2Instances.commands().bulletList().apply();
```

---

## Complete List Example

```html
<template>
  <ejs-richtexteditor-ui
    :extensions="extensions"
    :toolbarSettings="toolbarSettings"
    :listSettings="listSettings"
    placeholder="Type something ...">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, checklistExtension, indentOutdentExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, checklistExtension, indentOutdentExtension];
const toolbarSettings = {
  items: [
    'Bold', 'Italic', 'Underline', '|',
    'BulletList', 'NumberedList', 'Checklist', '|',
    'BulletFormatList', 'NumberFormatList', '|',
    'Indent', 'Outdent', '|',
    'Undo', 'Redo'
  ]
};

const listSettings = {
  bulletFormatListItems: [
    { text: 'Disc', listType: 'disc' },
    { text: 'Circle', listType: 'circle' },
    { text: 'Square', listType: 'square' }
  ],
  numberFormatListItems: [
    { text: 'Number', listType: 'decimal' },
    { text: 'Lower Roman', listType: 'lower-roman' },
    { text: 'Upper Roman', listType: 'upper-roman' },
    { text: 'Lower Alpha', listType: 'lower-alpha' },
    { text: 'Upper Alpha', listType: 'upper-alpha' },
    { text: 'Lower Greek', listType: 'lower-greek' }
  ],
  checklistType: 'Square'
};
</script>
```

---

## Slash Command and Markdown Triggers

Slash items (need `slashCommandExtension`): `NumberedList`, `BulletList`, `Checklist` (the last also needs `checklistExtension`). All three are in the default `slashCommandSettings.items`.

```js
const extensions = [standardExtension];
const slashCommandSettings = {
  items: ['Paragraph', 'Heading 2', 'NumberedList', 'BulletList', 'Checklist']
};
// <ejs-richtexteditor-ui :extensions="extensions" :slashCommandSettings="slashCommandSettings" />
```

Auto-format (`interactionSettings.enableAutoFormat`, default `true`): `1. ` at the start of a paragraph starts a numbered list; `- ` or `* ` starts a bulleted list.

---

## List Commands Reference

| Builder | Event command name | Payload | Description |
| --- | --- | --- | --- |
| `numberedList()` | `numberedList` | `.options({ listType?, keepMarks? })` | Toggles a numbered list; optional style |
| `bulletList()` | `bulletList` | `.options({ listType?, keepMarks? })` | Toggles a bulleted list; optional style |
| `setListStyle()` | `setListStyle` | `.listType(style)` | Applies a numbered/bulleted style (creates the list if needed) |
| `toggleTaskList()` | `checklist` | - | Toggles a checklist |
| `indent()` / `outdent()` | `indent` / `outdent` | - | Nest / lift a list item (needs `indentOutdentExtension`) |

`apply()` returns a promise with the command result (`CommandExecutedEventArgs`). There is no `checklist()` builder method; use `toggleTaskList()`. How `setListStyle().listType('none' | 'task')` behaves was not verified, so do not rely on it.

---

## Intercepting List Commands

```vue
<template>
  <ejs-richtexteditor-ui
    :extensions="extensions"
    :beforeCommandExecute="onBeforeCommandExecute"
    :commandExecuted="onCommandExecuted">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const onBeforeCommandExecute = (args) => {
  // Force numbered lists created from toolbar/keyboard to use upper-roman.
  if (args.command === 'numberedList' && !args.value?.listType) {
    args.value = { ...(args.value || {}), listType: 'upper-roman' };
  }
  // Disallow checklists in this form.
  if (args.command === 'checklist') {
    args.cancel = true;
  }
};

const onCommandExecuted = (args) => {
  if (args.command === 'setListStyle') {
    console.log('List style now', args.value.listType, args.status);
  }
};
</script>
```

---

## Common Use Cases

- **To-do editor**: `extensions = [basicExtension, checklistExtension]`, toolbar `['Checklist', 'BulletList', '|', 'Bold']`, slash items `['Checklist', 'BulletList']`.
- **Legal/outline numbering**: `numberFormatListItems: [{ text: '1.', listType: 'decimal' }, { text: 'a.', listType: 'lower-alpha' }, { text: 'i.', listType: 'lower-roman' }]`, plus `indentOutdentExtension` for nesting; apply a style per level with `setListStyle().listType(...)`.
- **Only one bullet style**: `bulletFormatListItems: ['disc']`, and use `BulletList` (plain button) instead of `BulletFormatList`.
- **"Convert to steps" button**: select paragraphs, then `commands().numberedList().options({ listType: 'decimal' }).apply()`. Prevent the button from stealing the selection with `@mousedown.prevent`.
- **Disable list creation by typing `1. ` / `- `**: `:interactionSettings="{ enableAutoFormat: false }"` (this also disables heading/quote/code auto-format).
- **Count checked items**: parse `getHtml()` and query `li[data-type="taskItem"]`; the exact checked attribute was not verified.

---

## Pitfalls and Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| `Checklist` item missing (console: `"task-list" extension is not loaded`) | Add `checklistExtension` |
| Checklist toggles nothing | `listExtension` missing; use a preset or add `listExtension` |
| `OrderedList` / `UnorderedList` items ignored | Modern names: `NumberedList`, `BulletList`, `NumberFormatList`, `BulletFormatList` |
| Custom list style (`lower-latin`, emoji marker) does nothing | Only the 9 built-in styles are applied |
| Tab does not nest list items | Load `indentOutdentExtension` (or `standardExtension`); check `keyBindings.indents` is not cleared |
| `commands().checklist()` / `commands().taskList()` undefined | Use `commands().toggleTaskList()` |
| `checklistType: 'Circle'` has no visible effect | See the note in [Checklists](#checklists) |
| Need to hook or run a list command | Use `beforeCommandExecute`, `commands()` and the `extensions` prop |

---

## API References

- `listSettings` (`ListSettings` / `ListSettingsModel`): `numberFormatListItems`, `bulletFormatListItems`, `checklistType` — [API](https://ej2.syncfusion.com/vue/documentation/api/richtexteditor-ui/listsettings)
- `NumberFormatListItem` = number style string or `CustomFormatListItem`; `BulletFormatListItem` = bullet style string or `CustomFormatListItem`; `CustomFormatListItem` = `{ text: string; listType: string }`
- Command builders: `ListCommandBuilder` (`numberedList()`, `bulletList()`), `ListStyleCommandBuilder` (`setListStyle()`), `ChecklistCommandBuilder` (`toggleTaskList()`), all started from `commands()`.

```ts
editor.value.ej2Instances.commands().toggleTaskList().apply();
```

---

## Related Documentation

- [Formatting](formatting.md)
- [Keyboard Support](keyboard-support.md)
- [Getting Started](getting-started.md)
