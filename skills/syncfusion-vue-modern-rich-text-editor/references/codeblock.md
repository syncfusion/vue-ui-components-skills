# Code Block in Vue Modern Rich Text Editor

## Table of Contents

- [Overview](#overview)
- [Commands Support](#commands-support)
- [Basic Configuration](#basic-configuration)
- [Language Selection](#language-selection)
- [Code Block Settings](#code-block-settings)
- [Example](#example)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [API References](#api-references)

---

## Overview

A code block inserts a `<pre>` element at the current selection and tags it with a language identifier for syntax highlighting. Code blocks are ideal for displaying code snippets with proper formatting.

The Modern Rich Text Editor exposes the code block through:
- **Toolbar:** `CodeBlock` built-in toolbar identifier
- **Keyboard Shortcut:** `Ctrl+Shift+B` (Windows/Linux) / `⌘ ⇧ B` (macOS)
- **Commands:** `codeBlock` command builder

`CodeBlock` needs `codeBlockExtension`, which is part of `standardExtension` but not `basicExtension`. Without it the toolbar item is dropped with a dev-mode warning. The `CodeBlock` item is also accepted in the Text Quick Toolbar array — see [toolbar.md](toolbar.md).

**Note:** There is no dedicated slash-command entry for code blocks; users reach it through the toolbar or programmatic commands.

---

## Commands Support

The `codeBlock` command accepts a `CodeBlockCommand` payload with a `language` property:

```ts
{ language: string }
```

The `language` value is the language identifier applied to the code block. An empty string applies a plain code block with no specific language annotation.

Common language identifiers include `"javascript"`, `"typescript"`, `"html"`, `"css"`, `"python"` and `"plaintext"`.

| Command | Payload | Toolbar Item | Keyboard Shortcut |
|---------|---------|--------------|------------------|
| `codeBlock` | `CodeBlockCommand` (`{ language: string }`) | `CodeBlock` | `Ctrl+Shift+B` / `⌘ ⇧ B` |

---

## Basic Configuration

Add the `CodeBlock` toolbar item next to other block-format buttons:

```ts
import { standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
const toolbarSettings = {
  items: [
    'Bold', 'Italic', 'Underline', '|',
    'Formats', 'Alignment', '|',
    'CodeBlock', 'Quote', 'HorizontalLine', '|',
    'Undo', 'Redo'
  ]
};
```

---

## Language Selection

Insert a code block with a specific language programmatically:

```ts
editor.value.ej2Instances.commands().codeBlock().language('javascript').apply();
```

The language dropdown on each code block header lists the entries of `codeBlockSettings.languages`. See [Code Block Settings](#code-block-settings).

---

## Code Block Settings

`codeBlockSettings` configures the language dropdown and copy button shown on each code block header.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `defaultLanguage` | `string` | `'plaintext'` | Language applied to new code blocks without an explicit language. Existing language values are preserved. |
| `languages` | `CodeBlockLanguage[]` (`{ language, label }`) | `[]` | Dropdown options on each header. When empty, the module falls back to the exported `codeBlockList`. Unlisted language values in loaded content are preserved. |
| `languageChange` | `EmitType<CodeBlockLanguageChangeEventArgs>` | — | Raised once after a block's language changes (dropdown, API, undo/redo). Non-cancelable; cancel through `beforeCommandExecute`. |

`CodeBlockLanguageChangeEventArgs` has `language`, `previousLanguage`, `code` (plain text), `codeBlock` (the block element) and an optional `isInteracted` (`true` for a dropdown selection, `false` for API, undo/redo or initial sync). `codeBlockList` is an exported list of ready-made languages (plaintext, C, C#, C++, CSS, Diff, HTML, Java, JavaScript, PHP, Python, Ruby, SQL, TypeScript, XML).

```vue
<template>
  <ejs-richtexteditor-ui
    :extensions="extensions"
    :toolbarSettings="toolbarSettings"
    :codeBlockSettings="codeBlockSettings">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension, codeBlockList } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
const toolbarSettings = { items: ['CodeBlock', 'Quote', '|', 'Undo', 'Redo'] };
const codeBlockSettings = {
  defaultLanguage: 'typescript',
  languages: codeBlockList,
  languageChange: (args) => {
    console.log(args.previousLanguage, '->', args.language);
  }
};
</script>
```

The editor does not colour code itself; use `languageChange` to decorate `args.codeBlock` or to run a highlighter on a read-only preview. The `codeBlockLanguage` and `codeBlockCopy` commands back the dropdown and copy button.

---

## Example

Complete example with code block support and a button that inserts a JavaScript block:

```vue
<template>
  <button @click="insertJavaScriptCode">Insert JavaScript block</button>
  <ejs-richtexteditor-ui
    ref="editor"
    :extensions="extensions"
    :toolbarSettings="toolbarSettings"
    :change="onContentChange"
    placeholder="Insert code snippets...">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);
const extensions = [standardExtension];

const toolbarSettings = {
  items: [
    'Bold', 'Italic', 'Underline', '|',
    'Formats', 'Alignment', '|',
    'CodeBlock', 'Quote', 'HorizontalLine', '|',
    'Undo', 'Redo'
  ]
};

const onContentChange = (args) => {
  console.log('Content changed');
};

const insertJavaScriptCode = () => {
  editor.value.ej2Instances.commands().codeBlock().language('javascript').apply();
};
</script>
```

**User Interaction:**

**Via Toolbar:**
1. Place cursor where you want to insert code
2. Click the `CodeBlock` toolbar button
3. A code block is inserted with the default language
4. Type or paste your code into the block

**Via Keyboard Shortcut:**
1. Place cursor where you want to insert code
2. Press `Ctrl+Shift+B` (Windows/Linux) or `⌘ ⇧ B` (macOS)
3. A code block is inserted

---

## Keyboard Shortcuts

| Action | Windows / Linux | macOS | Description |
| :--- | :--- | :--- | :--- |
| **Code Block** | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> | <kbd>⌘</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> | Converts the block into a preformatted code snippet. |

The default shortcut (`ctrl+shift+b`) can be overridden with the top-level `keyBindings` prop (not `toolbarSettings.keyBindings`):

```ts
const keyBindings = {
  link: 'ctrl+alt+k',
  image: 'ctrl+alt+i',
  'code-block': 'ctrl+shift+c'
};
```

```html
<ejs-richtexteditor-ui :extensions="extensions" :toolbarSettings="toolbarSettings" :keyBindings="keyBindings"></ejs-richtexteditor-ui>
```

Modifiers and key values are separated with a `+` symbol. Supported modifier tokens are `ctrl`, `shift`, `alt`, and `meta`. The editor updates the toolbar button tooltips and accessibility attributes to match. Shortcuts do nothing when the editor is disabled, `readOnly` is true, or the selection is outside the editor. See [toolbar.md](toolbar.md) for the full set of built-in shortcuts.

---

## API References

### CodeBlockCommandBuilder

Builder for the code block command.

**Location:** `ej2.syncfusion.com/vue/documentation/api/richtexteditor-ui/codeblockcommandbuilder`

**Methods:**
- `language(lang: string): this` — Set the code language (e.g. `'javascript'`, `'typescript'`, `'html'`, `'css'`, `'python'`, `'plaintext'`). Returns `this`.
- `apply(): void` — Execute the code block command with set options. Returns `void`.

**Usage Example:**

```ts
editor.value.ej2Instances.commands().codeBlock().language('javascript').apply();
```

---

## Related Documentation

- [Collapsible](collapsible.md)
- [Formatting](formatting.md)
- [Block Quote](block-quote.md)
- [Callout](callout.md)
- [Getting Started](getting-started.md)
