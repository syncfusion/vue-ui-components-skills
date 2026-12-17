# Block Formatting in Vue Modern Rich Text Editor

Paragraph-level formatting for `RichTextEditorUIComponent`: headings and paragraphs (`Formats`), blockquote, callouts, code blocks, collapsible blocks, text alignment, indent/outdent and horizontal lines. Each block feature is an extension; its toolbar item is dropped (with a console warning) when the extension is not loaded. Lists are covered in `lists.md`; line height in `text-formatting.md`.

## Table of Contents
- [Setup Rules](#setup-rules)
- [Feature Map](#feature-map)
- [Headings and Paragraphs (Formats)](#headings-and-paragraphs-formats)
- [Blockquote](#blockquote)
- [Callout Blocks](#callout-blocks)
- [Code Blocks](#code-blocks)
- [Collapsible Blocks](#collapsible-blocks)
- [Text Alignment](#text-alignment)
- [Indent and Outdent](#indent-and-outdent)
- [Horizontal Line](#horizontal-line)
- [Slash Command Items for Blocks](#slash-command-items-for-blocks)
- [Markdown Auto-Format Triggers](#markdown-auto-format-triggers)
- [Block Commands from Code](#block-commands-from-code)
- [Intercepting Block Commands](#intercepting-block-commands)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)

## Setup Rules

- Import from `@syncfusion/ej2-vue-richtexteditor-ui` (it re-exports everything from `@syncfusion/ej2-richtexteditor-ui`, so extensions and model types come from the same package); theme CSS:
  ```css
  @import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';
  ```
- No `extensions` prop (or `[]`) loads `basicExtension`. A non-empty `extensions` array **replaces** it, so always include `basicExtension` (or `standardExtension`) when you add individual extensions.
- Loading an extension does not add its toolbar item; add the item string to `toolbarSettings.items`.
- Declare settings objects and extension arrays once in `<script setup>` so the bindings keep the same reference.
- `extensions` is read when the editor is created. To change it, re-create the component with `v-if` or by changing its `:key`.

## Feature Map

| Feature | Toolbar item(s) | Extension | Preset | Command builder |
| --- | --- | --- | --- | --- |
| Headings / paragraph | `Formats` (dropdown), `Paragraph`, `Heading 1`..`Heading 4` | `formatsExtension` | basic | `paragraph()`, `heading1()`..`heading4()` |
| Blockquote | `Quote` | `quoteExtension` | basic | `blockQuote()` |
| Horizontal line | `HorizontalLine` | `horizontalRuleExtension` | basic | `horizontalRule()` |
| Callout | `Callout` (split button), `CalloutInfo`, `CalloutSuccess`, `CalloutWarning`, `CalloutError`, `CalloutNote` | `calloutExtension` | standard | `callout().callout(variant)` |
| Code block | `CodeBlock` | `codeBlockExtension` | standard | `codeBlock().language(lang)` |
| Collapsible | `Collapsible` (dropdown) | `collapsibleExtension` | standard | `collapsible().triggerType(...).level(...)` |
| Alignment | `Alignment` (dropdown), `AlignLeft`, `AlignCenter`, `AlignRight`, `AlignJustify` | `alignmentExtension` | standard | `setTextAlign().align(...)` |
| Indent / outdent | `Indent`, `Outdent` | `indentOutdentExtension` | standard | `indent()`, `outdent()` |

Heading levels stop at 4: there is no `Heading 5`/`Heading 6` item or `heading5()` command. Names that do not exist in this editor: `Blockquote` as a toolbar item (use `Quote`; `Blockquote` is the slash item), `Alignments`, `InsertCode`, `HorizontalRule` as a toolbar item (use `HorizontalLine`).

## Headings and Paragraphs (Formats)

`Formats` is a dropdown that turns the current block into a paragraph or Heading 1-4. The single items `Paragraph`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4` can be placed directly on the toolbar (note the space in `'Heading 1'`).

### format property

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `string` | `null` | Width of the Formats dropdown |
| `items` | `ToolbarSubItem[]` | Paragraph, Heading 1, Heading 2, Heading 3, Heading 4 | Dropdown entries |

Each item: `{ id, text, command }` where `command` is `'paragraph' | 'heading1' | 'heading2' | 'heading3' | 'heading4'`. Default items:

```js
[
    { id: 'Paragraph', text: 'Paragraph', command: 'paragraph' },
    { id: 'Heading 1', text: 'Heading 1', command: 'heading1' },
    { id: 'Heading 2', text: 'Heading 2', command: 'heading2' },
    { id: 'Heading 3', text: 'Heading 3', command: 'heading3' },
    { id: 'Heading 4', text: 'Heading 4', command: 'heading4' }
]
```

```vue
<template>
  <ejs-richtexteditor-ui :format="format" :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

// Rename entries and limit to three levels.
const format = {
  width: '140px',
  items: [
    { id: 'Paragraph', text: 'Body text', command: 'paragraph' },
    { id: 'Heading 1', text: 'Title', command: 'heading1' },
    { id: 'Heading 2', text: 'Section', command: 'heading2' }
  ]
};
const toolbarSettings = { items: ['Formats', '|', 'Bold', 'Italic', '|', 'Heading 1', 'Heading 2'] };
</script>
```

Heading commands: `editor.value.ej2Instances.commands().heading2().apply()`, `editor.value.ej2Instances.commands().paragraph().apply()`.

## Blockquote

`Quote` (basic preset) toggles the current block between a blockquote and a paragraph. Command: `blockQuote()` (capital Q). Slash item: `Blockquote`. Auto-format: `> ` at the start of a paragraph. No default keyboard shortcut.

```vue
<template>
  <ejs-richtexteditor-ui :toolbarSettings="toolbarSettings" :value="value"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const toolbarSettings = { items: ['Formats', 'Quote', '|', 'Bold', 'Italic'] };
const value = '<blockquote><p>Simplicity is the soul of efficiency.</p></blockquote><p>Body text</p>';
</script>
```

## Callout Blocks

A callout is a highlighted block for tips, warnings and notes. Extension: `calloutExtension` (standard).

| Variant (`callout()` arg) | Toolbar item | Slash item |
| --- | --- | --- |
| `'info'` | `CalloutInfo` | `Info` |
| `'success'` | `CalloutSuccess` | `Success` |
| `'warning'` | `CalloutWarning` | `Warning` |
| `'error'` | `CalloutError` | `Error` |
| `'note'` | `CalloutNote` | `Note` |

`Callout` is a split button whose dropdown lists all five variants (Info, Warning, Error, Success, Note). There are no callout settings (no custom variants, colors or icons through the API); style variants with CSS if needed.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, calloutExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, calloutExtension];
// Either the dropdown, or individual variants (or both).
const toolbarSettings = {
  items: ['Formats', '|', 'Callout', '|', 'CalloutInfo', 'CalloutWarning', 'CalloutNote']
};
</script>
```

From code: `editor.value.ej2Instances.commands().callout().callout('warning').apply();` The builder defaults to `'info'` when `.callout()` is not chained.

## Code Blocks

Multi-line code in a monospace block with a header holding a language dropdown and a copy button. Extension: `codeBlockExtension` (standard). Toolbar item: `CodeBlock`. Shortcut: Ctrl + Shift + B. Auto-format: three backticks at the start of a paragraph. There is no `CodeBlock` slash command item.

### codeBlockSettings (`CodeBlockSettingsModel`)

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `defaultLanguage` | `string` | `'plaintext'` | Language of new code blocks. Existing blocks keep their language |
| `languages` | `CodeBlockLanguage[]` | `[]` (see note) | Options in each code block's language dropdown: `{ language: string; label: string }` |
| `languageChange` | `EmitType<CodeBlockLanguageChangeEventArgs>` | - | Raised once after a block's language changed (dropdown, API, undo/redo). Not cancelable; cancel via `beforeCommandExecute` |

Note: the model default of `languages` is `[]`, but the code block module falls back to the exported `codeBlockList` (15 languages: Plain text, C, C#, C++, CSS, Diff, HTML, Java, JavaScript, PHP, Python, Ruby, SQL, TypeScript, XML) when `languages` is empty. The UG states that an empty list shows a read-only label without a dropdown; the source does not do that.

`codeBlockList` is exported so you can extend it: `languages: [...codeBlockList, { language: 'json', label: 'JSON' }]`. A language value in loaded content that is not in the list is kept.

`languageChange` lives inside `codeBlockSettings`, so set it in that object, not as a separate prop on the component.

`CodeBlockLanguageChangeEventArgs`:

| Field | Type | Description |
| --- | --- | --- |
| `language` | `string` | New language |
| `previousLanguage` | `string` | Previous language (`null` when the block had none) |
| `code` | `string` | Plain text of the block (whitespace preserved) |
| `codeBlock` | `HTMLElement` | The code block element |
| `isInteracted` | `boolean` (optional) | `true` for a dropdown selection, `false` for API/undo/redo/initial sync |

### Basic code block with selected languages

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :codeBlockSettings="codeBlockSettings"
    :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import {
  RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, codeBlockExtension, codeBlockList
} from '@syncfusion/ej2-vue-richtexteditor-ui';

const codeBlockSettings = {
  defaultLanguage: 'typescript',
  languages: [...codeBlockList, { language: 'json', label: 'JSON' }]
};
const extensions = [basicExtension, codeBlockExtension];
const toolbarSettings = { items: ['Formats', '|', 'InlineCode', 'CodeBlock'] };
</script>
```

### Syntax highlighting

The editor does not color code. Use `languageChange` to run a highlighter (Prism, highlight.js) or to tag the block. The editor owns the editable DOM, so markup you inject is not part of the document and is not saved; the safest patterns are decorating `args.codeBlock` (attributes/CSS classes) or highlighting a read-only preview of the saved HTML.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :codeBlockSettings="codeBlockSettings"
    :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import {
  RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, codeBlockExtension, codeBlockList
} from '@syncfusion/ej2-vue-richtexteditor-ui';

const codeBlockSettings = {
  languages: codeBlockList,
  languageChange: (args) => {
    console.log(`Code block changed from ${args.previousLanguage} to ${args.language}`, args.isInteracted);
    args.codeBlock.setAttribute('data-highlight', args.language);
  }
};
const extensions = [basicExtension, codeBlockExtension];
const toolbarSettings = { items: ['CodeBlock'] };
</script>
```

From code: `editor.value.ej2Instances.commands().codeBlock().language('python').apply();` inserts a code block (or changes the language of the block at the cursor).

## Collapsible Blocks

A toggle line (paragraph or heading) with a body that readers expand or collapse; useful for FAQs and optional details. Extension: `collapsibleExtension` (standard). Toolbar item: `Collapsible`, a dropdown with Collapsible Paragraph and Collapsible Heading 1-4. A new collapsible block starts collapsed; click the arrow to toggle. The toolbar icon reflects the type of the collapsible block at the cursor. No settings property.

Slash items: `Collapsible Paragraph`, `Collapsible Heading 1`, `Collapsible Heading 2`, `Collapsible Heading 3`, `Collapsible Heading 4`.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, collapsibleExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, collapsibleExtension];
const toolbarSettings = { items: ['Formats', '|', 'Collapsible'] };
</script>
```

From code:

```js
editor.value.ej2Instances.commands().collapsible().triggerType('heading').level(2).apply();   // level: 1 | 2 | 3 | 4
editor.value.ej2Instances.commands().collapsible().apply();                                   // triggerType defaults to 'paragraph'
```

## Text Alignment

Extension: `alignmentExtension` (standard). Toolbar items: `Alignment` (dropdown with Left, Center, Right, Justify) or the single items `AlignLeft`, `AlignCenter`, `AlignRight`, `AlignJustify`. No default keyboard shortcut (Ctrl+E is inline code).

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, alignmentExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, alignmentExtension];
const toolbarSettings = {
  items: ['Formats', '|', 'AlignLeft', 'AlignCenter', 'AlignRight', 'AlignJustify']
};
</script>
```

From code: `editor.value.ej2Instances.commands().setTextAlign().align('center').apply();` (`'left' | 'center' | 'right' | 'justify'`; builder default `'left'`).

## Indent and Outdent

Extension: `indentOutdentExtension` (standard). Toolbar items: `Indent`, `Outdent`. Shortcuts: Tab (`indents`) and Shift + Tab (`outdents`); in lists, Tab nests the item and Shift + Tab lifts it.

`interactionSettings.enableTabKeyIndent` (default `true`): Tab at the start of a supported block indents it, Tab in the middle of a block inserts tab spacing. Set `false` to let Tab move focus out of the editor. Per the UG, Tab at the start of a list item still nests it when `enableTabKeyIndent` is `false` (list indentation uses the `indents`/`outdents` key bindings); to change that, rebind or clear `keyBindings.indents` / `keyBindings.outdents`.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :toolbarSettings="toolbarSettings"
    :interactionSettings="interactionSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, indentOutdentExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, indentOutdentExtension];
const toolbarSettings = { items: ['NumberFormatList', 'BulletFormatList', '|', 'Indent', 'Outdent'] };
const interactionSettings = { enableTabKeyIndent: true };
</script>
```

From code: `editor.value.ej2Instances.commands().indent().apply();` / `.outdent().apply();`

Changing `interactionSettings` at runtime rebuilds the editor (content kept, undo history restarts).

## Horizontal Line

`HorizontalLine` (basic preset, in the default toolbar) inserts a divider. Extension: `horizontalRuleExtension`. Command: `horizontalRule()`. No slash item and no default shortcut.

```js
const toolbarSettings = { items: ['Formats', 'Quote', '|', 'HorizontalLine'] };
// editor.value.ej2Instances.commands().horizontalRule().apply();
```

## Slash Command Items for Blocks

With `slashCommandExtension` loaded (standard), typing `/` opens a popup. Built-in block item strings for `slashCommandSettings.items`:

| Slash item | Needs extension |
| --- | --- |
| `Paragraph`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4` | `formatsExtension` |
| `Blockquote` | `quoteExtension` |
| `Info`, `Warning`, `Error`, `Success`, `Note` | `calloutExtension` |
| `Collapsible Paragraph`, `Collapsible Heading 1`..`Collapsible Heading 4` | `collapsibleExtension` |
| `NumberedList`, `BulletList`, `Checklist` | `listExtension` (+ `checklistExtension`), see `lists.md` |

There are no slash items for code block, alignment, indent or horizontal line; add a custom slash item that calls the command builder if you need them (see the slash-command reference).

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :slashCommandSettings="slashCommandSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
const slashCommandSettings = {
  items: ['Paragraph', 'Heading 1', 'Heading 2', 'Blockquote', 'Info', 'Warning', 'Collapsible Heading 2']
};
</script>
```

## Markdown Auto-Format Triggers

With `interactionSettings.enableAutoFormat` (default `true`), typing at the start of a block:

| Typed | Result |
| --- | --- |
| `# `, `## `, `### `, `#### ` | Heading 1-4 |
| `> ` | Blockquote |
| three backticks | Code block (requires `codeBlockExtension`) |

Bind `:interactionSettings="{ enableAutoFormat: false }"` (or a constant object from `<script setup>`) to keep these characters literal.

## Block Commands from Code

```vue
<template>
  <!-- mousedown.prevent keeps the editor selection -->
  <button @mousedown.prevent @click="heading2">H2</button>
  <button @mousedown.prevent @click="warning">Warning</button>
  <button @mousedown.prevent @click="jsCode">JS code</button>
  <button @mousedown.prevent @click="center">Center</button>
  <ejs-richtexteditor-ui ref="editor" :extensions="extensions"></ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);
const extensions = [standardExtension];

const heading2 = () => editor.value.ej2Instances.commands().heading2().apply();
const warning = () => editor.value.ej2Instances.commands().callout().callout('warning').apply();
const jsCode = () => editor.value.ej2Instances.commands().codeBlock().language('javascript').apply();
const center = () => editor.value.ej2Instances.commands().setTextAlign().align('center').apply();
</script>
```

All block builder calls (verified in `command-builder.ts`), shown with `const rte = editor.value.ej2Instances;`:

```js
rte.commands().paragraph().apply();
rte.commands().heading1().apply();   // heading2(), heading3(), heading4()
rte.commands().blockQuote().apply();
rte.commands().callout().callout('info').apply();           // 'info' | 'warning' | 'error' | 'success' | 'note'
rte.commands().codeBlock().language('python').apply();
rte.commands().collapsible().triggerType('heading').level(3).apply();
rte.commands().setTextAlign().align('justify').apply();
rte.commands().indent().apply();
rte.commands().outdent().apply();
rte.commands().horizontalRule().apply();
```

Each `apply()` returns `Promise<CommandExecutedEventArgs>`. Use the editor after `onMounted` or the `created` event; `editor.value` is `null` before that.

## Intercepting Block Commands

Command names in `beforeCommandExecute` / `commandExecuted`: `paragraph`, `heading1`..`heading4`, `blockQuote`, `callout` (value `{ callout }`), `codeBlock` (value `{ language }`), `collapsible` (value `{ triggerType, level? }`), `setTextAlign` (value `{ align }`), `indent`, `outdent`, `horizontalRule`.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :beforeCommandExecute="onBeforeCommandExecute"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const onBeforeCommandExecute = (args) => {
  // Disallow Heading 1 (reserved for the page title).
  if (args.command === 'heading1') {
    args.cancel = true;
  }
  // Force every new code block to TypeScript.
  if (args.command === 'codeBlock' && !args.value.language) {
    args.value = { language: 'typescript' };
  }
};
</script>
```

## Keyboard Shortcuts

| `keyBindings` key | Default (Windows) | Action | Needs |
| --- | --- | --- | --- |
| `code-block` | Ctrl + Shift + B | Code block | `codeBlockExtension` |
| `indents` | Tab | Indent / nest list item | `indentOutdentExtension` |
| `outdents` | Shift + Tab | Outdent / lift list item | `indentOutdentExtension` |

Headings, blockquote, callouts, collapsible, alignment and horizontal line have no default editor key bindings. On macOS `ctrl` maps to Cmd. `keyBindings` is a top-level prop (not under `toolbarSettings`). Rebind with `:keyBindings="{ 'code-block': 'ctrl+alt+c' }"`; remove with an empty string.

## Common Use Cases

**Documentation editor**: `standardExtension`, toolbar `['Formats', '|', 'Bold', 'Italic', 'InlineCode', '|', 'CodeBlock', 'Callout', 'Collapsible', '|', 'NumberFormatList', 'BulletFormatList', '|', 'Link', 'HorizontalLine']`, `:codeBlockSettings="{ defaultLanguage: 'typescript', languages: codeBlockList }"`.

**Only H2/H3 allowed (page already has an H1)**: `:format="{ items: [{ id: 'Paragraph', text: 'Paragraph', command: 'paragraph' }, { id: 'Heading 2', text: 'Heading', command: 'heading2' }, { id: 'Heading 3', text: 'Subheading', command: 'heading3' }] }"` plus a `beforeCommandExecute` guard cancelling `heading1`/`heading4`. Markdown auto-format (`# `) is reported as a separate command, `autoFormat` (value `{ rule }`, source `'inputRule'`); bind `:interactionSettings="{ enableAutoFormat: false }"` if typed `# ` must not create headings (the exact `rule` strings were not verified).

**FAQ builder**: `collapsibleExtension` + toolbar `Collapsible`, slash items `Collapsible Heading 3`, and a "New question" button calling `editor.value.ej2Instances.commands().collapsible().triggerType('heading').level(3).apply()`.

**Release notes with warnings**: toolbar `CalloutWarning`, `CalloutNote` only; slash items `Warning`, `Note`.

**Code snippets restricted to a few languages**: `languages: [{ language: 'bash', label: 'Bash' }, { language: 'javascript', label: 'JavaScript' }]`, `defaultLanguage: 'bash'`.

**Centered title button**: `heading1()` then `setTextAlign().align('center')`.

## Pitfalls and Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| Toolbar item silently missing / console warning `... extension is not loaded` | Add the extension (`calloutExtension`, `codeBlockExtension`, ...) to `:extensions` |
| Basic items vanished after adding an extension | Include `basicExtension` or `standardExtension` in the array |
| `'Heading1'` or `'H1'` item not recognized | Item strings contain a space: `'Heading 1'` |
| Wanted Heading 5/6 | Not supported; only levels 1-4 |
| `commands().blockquote()` is undefined | The method is `blockQuote()` |
| `commands().alignCenter()` / `textAlign()` undefined | Use `setTextAlign().align('center')` |
| `commands().callout('info')` fails | Variant is set by chaining: `callout().callout('info')` |
| Empty `languages` still shows 15 languages | The module falls back to `codeBlockList` when the list is empty |
| Tab moves focus instead of indenting | `interactionSettings.enableTabKeyIndent` is `false`, or `indentOutdentExtension` is not loaded |
| Cancelling a language change in `languageChange` | Not cancelable; cancel the `codeBlock` command in `beforeCommandExecute` |
| Slash popup never opens | `slashCommandExtension` is not loaded (it is part of `standardExtension`) |
| `editor.value` is `null` in `setup` | The template ref is set after mount; use `onMounted` or the `created` event |
| Changed `:extensions` at runtime, nothing happens | Extensions are read at creation; re-create the component with `v-if` or a new `:key` |
