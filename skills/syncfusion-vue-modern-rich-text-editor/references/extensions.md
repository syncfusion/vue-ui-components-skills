# Extensions in Vue Modern Rich Text Editor

Every feature of `<ejs-richtexteditor-ui>` (tables, images, emoji, find and replace, ...) ships as an extension that you
list in the `extensions` prop. This file covers the presets, every built-in extension and the toolbar / slash items it
owns, the always-on core, custom extensions (`editorDefineExtension`, `editorDefineUIExtension`), raw Headless Editor
definitions, and troubleshooting.

## Table of Contents

- [How the extensions property works](#how-the-extensions-property-works)
- [basicExtension preset](#basicextension-preset)
- [standardExtension preset](#standardextension-preset)
- [Combine a preset with individual extensions](#combine-a-preset-with-individual-extensions)
- [Optional extensions (not in any preset)](#optional-extensions-not-in-any-preset)
- [Always-on core](#always-on-core)
- [Built-in extensions reference](#built-in-extensions-reference)
- [Toolbar item to extension map](#toolbar-item-to-extension-map)
- [Slash menu item to extension map](#slash-menu-item-to-extension-map)
- [Quick toolbars](#quick-toolbars)
- [Extension dependencies](#extension-dependencies)
- [Extension handles and identity in Vue](#extension-handles-and-identity-in-vue)
- [Custom editor extensions: editorDefineExtension](#custom-editor-extensions-editordefineextension)
- [Custom UI extensions: editorDefineUIExtension](#custom-ui-extensions-editordefineuiextension)
- [Wiring a custom extension to the toolbar or slash menu](#wiring-a-custom-extension-to-the-toolbar-or-slash-menu)
- [Raw Headless Editor extension definitions](#raw-headless-editor-extension-definitions)
- [Headless Editor architecture](#headless-editor-architecture)
- [Common use cases](#common-use-cases)
- [Troubleshooting](#troubleshooting)

## How the extensions property works

The Vue package `@syncfusion/ej2-vue-richtexteditor-ui` re-exports everything from `@syncfusion/ej2-richtexteditor-ui`, so every extension handle, model type and `editorDefineExtension` / `editorDefineUIExtension` can be imported from the Vue package. Features load through the `extensions` prop.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `extensions` | `EditorExtension[]` | `[]` (loads `basicExtension`) | Extension handles (built-in exports, presets, results of `editorDefineExtension()` / `editorDefineUIExtension()`) or raw Headless Editor extension definitions |

Rules (from `src/extensions/presets/resolve.ts` and `richtexteditor-ui.ts`):

- Omitted or `[]` loads `basicExtension`.
- If you list anything, **only** what you list is loaded (plus the always-on core). `[boldExtension]` gives a bold-only editor.
- Duplicates are loaded once. The **first** occurrence of a name wins, silently. Editor and UI extensions share one name space.
- `extensions` is read once, when the editor is created. There is no property-change handler for it: updating it later has no effect.
  To switch feature sets, re-create the component: toggle it with `v-if`, or change its `:key`.
- Loading a feature does **not** add its toolbar item. Add items in `toolbarSettings.items` yourself.
- A toolbar / text quick toolbar / slash item whose extension is not loaded is dropped with a console warning:
  `RichTextEditorUI: toolbar item "<item>" was ignored because the "<name>" extension is not loaded.`
- Settings such as `tableSettings` are used only when the owning extension is loaded.
- An object that is neither a handle nor a Headless Editor definition is skipped with a warning.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import {
  RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, tableExtension, imageExtension
} from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, tableExtension, imageExtension];

const toolbarSettings = {
  items: ['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', '|', 'Formats', '|', 'Link', 'Image', 'Table']
};
</script>
```

## basicExtension preset

Source: `src/extensions/presets/basic.ts`. Loaded by default. Contains, in load order:

`boldExtension`, `italicExtension`, `underlineExtension`, `strikeThroughExtension`, `formatsExtension`, `quoteExtension`,
`linkExtension`, `listExtension`, `inlineCodeExtension`, `horizontalRuleExtension`.

Default toolbar (`toolbarSettings.items` default):

```js
['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', 'Strikethrough', '|', 'Formats', 'Quote', '|',
 'NumberFormatList', 'BulletFormatList', '|', 'Link', '|', 'HorizontalLine', 'InlineCode']
```

These two editors are identical:

```vue
<template>
  <div>
    <ejs-richtexteditor-ui id="editorA"></ejs-richtexteditor-ui>
    <br />
    <ejs-richtexteditor-ui id="editorB" :extensions="extensions"></ejs-richtexteditor-ui>
  </div>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension];
</script>
```

Note: `basicExtension` registers itself as the default when its module is imported. If your bundle never imports it and you
pass `[]`, the console warns ``RichTextEditorUI: `extensions` is empty and `basicExtension` is not loaded. Only the core
editor is created.`` In normal use the package entry imports it, so this only matters for unusual deep imports.

## standardExtension preset

Source: `src/extensions/presets/standard.ts`. Everything in `basicExtension`, plus (load order):

`emojiExtension`, `aiAssistExtension`, `subscriptExtension`, `superscriptExtension`, `fontColorExtension`,
`backgroundColorExtension`, `alignmentExtension`, `imageExtension`, `videoExtension`, `audioExtension`, `tableExtension`,
`clearFormatExtension`, `toLowerCaseExtension`, `toUpperCaseExtension`, `fontFamilyExtension`, `fontSizeExtension`,
`lineHeightExtension`, `codeBlockExtension`, `calloutExtension`, `checklistExtension`, `collapsibleExtension`,
`indentOutdentExtension`, `markdownExtension`, `slashCommandExtension`, `importExportExtension`, `pasteCleanupExtension`,
`counterExtension`, `resizeExtension`, `sourceCodeExtension`, `fullScreenExtension`, `printExtension`,
`findReplaceExtension`, `formatPainterExtension`, `mentionExtension`.

Not included: `commentsExtension`, `trackChangesExtension`, `versionHistoryExtension`, `collaborationExtension`.

Note: the doc comment in `standard.ts` omits emoji, AI Assist and print from its prose list, but the array
`STANDARD_ONLY_EXTENSIONS` includes them; the array is authoritative.

Side effects worth knowing because they are visible without toolbar items: `slashCommandExtension` opens the `/` menu,
`counterExtension` shows a word/character footer (both units `enable: true` by default), `resizeExtension` adds a resize
handle, `pasteCleanupExtension` processes paste, `markdownExtension` enables `getMarkdown()` and
`valueFormat: 'markdown'`.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const toolbarSettings = {
  items: ['Undo', 'Redo', '|', 'Bold', 'Italic', 'FontName', 'FontSize', 'FontColor', 'BackgroundColor', '|',
    'Formats', 'Alignment', 'NumberFormatList', 'BulletFormatList', '|',
    'Link', 'Image', 'Video', 'Table', 'CodeBlock', '|', 'FindReplace', 'SourceCode', 'FullScreen']
};
</script>
```

## Combine a preset with individual extensions

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import {
  RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, fontColorExtension,
  backgroundColorExtension, emojiExtension
} from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, fontColorExtension, backgroundColorExtension, emojiExtension];

const toolbarSettings = {
  items: ['Bold', 'Italic', 'FontColor', 'BackgroundColor', '|', 'EmojiPicker']
};
</script>
```

Listing an extension that is already in the preset (for example `[standardExtension, tableExtension]`) is harmless; it loads once.

## Optional extensions (not in any preset)

| Extension | Feature | Settings property | Toolbar items |
| --- | --- | --- | --- |
| `commentsExtension` | Comments and threads | `commentSettings` | `AddComment`, `ViewComments` |
| `trackChangesExtension` | Track changes, accept/reject | `trackChangesSettings` | `TrackChanges` |
| `versionHistoryExtension` | Saved versions, view/restore | `versionHistorySettings` (set `storage`) | `VersionHistory` |
| `collaborationExtension` | Real-time collaboration with Yjs | `collaborationSettings` (`yjs`, `fragment` required) | none |

```vue
<template>
  <ejs-richtexteditor-ui
    :extensions="extensions"
    :commentSettings="commentSettings"
    :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import {
  RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension, commentsExtension
} from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension, commentsExtension];
const commentSettings = { user: { id: 'u1', name: 'Alex' } };
const toolbarSettings = { items: ['Bold', 'Italic', '|', 'AddComment', 'ViewComments'] };
</script>
```

Note: `'VersionHistory'` is a valid toolbar item but it is **not** in the item-to-extension map, so it is not auto-hidden
when `versionHistoryExtension` is missing. Add it only when the extension is loaded.

## Always-on core

Source: `src/extensions/core/core.ts`. Loaded in every editor, whatever `extensions` contains (even `[boldExtension]`):

- Paragraphs and hard line breaks (Shift+Enter).
- Undo/redo history, configured by `undoRedoSteps` (default 30) and `undoRedoTimer` (default 300 ms); keys Mod+Z / Mod+Y.
  The `'Undo'` / `'Redo'` toolbar items and `commands().undo()` / `.redo()` need no extension.
- Placeholder (`placeholder` property).
- Block containers: structural wrappers such as `<div>` and `<section>` keep their level.
- Inline styles kept from loaded or pasted content, limited to `allowedCssProperties`.

Toolbar items with no extension (always shown): `'Undo'`, `'Redo'`, `'|'` separators, and custom items (`actionId`).

## Built-in extensions reference

"Name" is the internal extension name used in console warnings. "Kind": E = editor extension (schema/commands, passed to
the Headless Editor), UI = UI extension (never reaches the Headless Editor).

| Export | Name | Kind | Preset | Feature | Settings |
| --- | --- | --- | --- | --- | --- |
| `boldExtension` | `bold` | E | Basic | Bold | `keyBindings` |
| `italicExtension` | `italic` | E | Basic | Italic | |
| `underlineExtension` | `underline` | E | Basic | Underline | |
| `strikeThroughExtension` | `strikethrough` | E | Basic | Strikethrough | |
| `formatsExtension` | `heading` | E | Basic | Paragraph, Heading 1-4 | `format` |
| `quoteExtension` | `blockquote` | E | Basic | Blockquote | |
| `linkExtension` | `link` | E | Basic | Hyperlinks, link quick toolbar | `linkSettings` |
| `listExtension` | `list` | E | Basic | Numbered/bulleted lists, list styles | `listSettings` |
| `inlineCodeExtension` | `inlineCode` | E | Basic | Inline code | |
| `horizontalRuleExtension` | `horizontalRule` | E | Basic | Horizontal line | |
| `subscriptExtension` / `superscriptExtension` | `subscript` / `superscript` | E | Standard | Sub/superscript | |
| `toUpperCaseExtension` / `toLowerCaseExtension` | `toUpperCase` / `toLowerCase` | E | Standard | Change case | |
| `fontFamilyExtension` | `fontFamily` | E | Standard | Font family | `fontFamily` |
| `fontSizeExtension` | `fontSize` | E | Standard | Font size | `fontSize` |
| `fontColorExtension` | `fontColor` | E | Standard | Font color | `fontColor` |
| `backgroundColorExtension` | `backgroundColor` | E | Standard | Highlight color | `backgroundColor` |
| `lineHeightExtension` | `lineHeight` | E | Standard | Line height | `lineHeight` |
| `alignmentExtension` | `textAlign` | E | Standard | Text alignment | |
| `indentOutdentExtension` | `indentOutdent` | E | Standard | Indent/outdent | `interactionSettings.enableTabKeyIndent` |
| `checklistExtension` | `task-list` | E | Standard | Checklists (needs `listExtension`) | |
| `calloutExtension` | `callout` | E | Standard | Callout blocks | |
| `codeBlockExtension` | `codeBlock` | E | Standard | Code blocks | `codeBlockSettings` |
| `collapsibleExtension` | `collapsible` | E | Standard | Collapsible headings/paragraphs | |
| `clearFormatExtension` | `clearFormatting` | E | Standard | Clear formatting | `clearFormatSettings` |
| `formatPainterExtension` | `formatPainter` | E | Standard | Format painter | `formatPainterSettings` |
| `imageExtension` | `image` | E | Standard | Images, image quick toolbar | `imageSettings` |
| `videoExtension` | `video` | E | Standard | Video | `videoSettings` |
| `audioExtension` | `audio` | E | Standard | Audio | `audioSettings` |
| `tableExtension` | `table` | E | Standard | Tables, table quick toolbar | `tableSettings` |
| `markdownExtension` | (headless) | E | Standard | Markdown value format, `getMarkdown()` | `valueFormat` |
| `counterExtension` | (headless) | E | Standard | Word/character count footer, limits | `counterSettings` |
| `mentionExtension` | (headless) | E | Standard | Mentions | `mentionSettings` |
| `slashCommandExtension` | `slashCommand` | UI | Standard | Slash `/` menu | `slashCommandSettings` |
| `emojiExtension` | `emoji` | UI | Standard | Emoji picker, special characters | `emojiSettings` |
| `pasteCleanupExtension` | `pasteCleanup` | UI | Standard | Paste cleanup | `pasteCleanupSettings` |
| `importExportExtension` | `importExport` | UI | Standard | Import/export Word, PDF, HTML, Markdown | `importExportSettings` |
| `resizeExtension` | `resize` | UI | Standard | Resizable editor | `resizeSettings` |
| `sourceCodeExtension` | `sourceCode` | UI | Standard | Source code view | |
| `fullScreenExtension` | `fullScreen` | UI | Standard | Full-screen mode | `fullScreenMode` |
| `printExtension` | `print` | UI | Standard | Print | |
| `aiAssistExtension` | `aiAssist` | UI | Standard | AI Assist | `aiAssistSettings` |
| `findReplaceExtension` | `findReplace` | E | Standard | Find and replace | `keyBindings` |
| `commentsExtension` | `comments` | E | Optional | Comments | `commentSettings` |
| `trackChangesExtension` | `trackChanges` | E | Optional | Track changes | `trackChangesSettings` |
| `versionHistoryExtension` | (headless) | E | Optional | Version history | `versionHistorySettings` |
| `collaborationExtension` | `collaboration` | E + UI | Optional | Yjs collaboration (+ collaborator avatars UI) | `collaborationSettings` |

Names shown as "(headless)" come from the Headless Editor package and are not in the item maps; they never appear in
toolbar warnings. Not exported as handles: undo/redo (always on), core extensions.

## Toolbar item to extension map

Source: `TOOLBAR_ITEM_EXTENSIONS` in `src/extensions/presets/extension-items.ts`. Load the export in the right column.

| Toolbar item(s) | Extension name | Load |
| --- | --- | --- |
| `Bold` | `bold` | `boldExtension` |
| `Italic` | `italic` | `italicExtension` |
| `Underline` | `underline` | `underlineExtension` |
| `Strikethrough` | `strikethrough` | `strikeThroughExtension` |
| `Subscript` | `subscript` | `subscriptExtension` |
| `Superscript` | `superscript` | `superscriptExtension` |
| `UpperCase` | `toUpperCase` | `toUpperCaseExtension` |
| `LowerCase` | `toLowerCase` | `toLowerCaseExtension` |
| `HorizontalLine` | `horizontalRule` | `horizontalRuleExtension` |
| `InlineCode` | `inlineCode` | `inlineCodeExtension` |
| `Formats`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4`, `Paragraph` | `heading` | `formatsExtension` |
| `Quote` | `blockquote` | `quoteExtension` |
| `Collapsible` | `collapsible` | `collapsibleExtension` |
| `FontSize` | `fontSize` | `fontSizeExtension` |
| `FontName` | `fontFamily` | `fontFamilyExtension` |
| `LineHeight` | `lineHeight` | `lineHeightExtension` |
| `FontColor` | `fontColor` | `fontColorExtension` |
| `BackgroundColor` | `backgroundColor` | `backgroundColorExtension` |
| `BulletList`, `NumberedList`, `NumberFormatList`, `BulletFormatList` | `list` | `listExtension` |
| `Checklist` | `task-list` | `checklistExtension` (+ `listExtension`) |
| `Alignment`, `AlignLeft`, `AlignCenter`, `AlignRight`, `AlignJustify` | `textAlign` | `alignmentExtension` |
| `Indent`, `Outdent` | `indentOutdent` | `indentOutdentExtension` |
| `CodeBlock` | `codeBlock` | `codeBlockExtension` |
| `Callout`, `CalloutInfo`, `CalloutSuccess`, `CalloutWarning`, `CalloutError`, `CalloutNote` | `callout` | `calloutExtension` |
| `Link` | `link` | `linkExtension` |
| `Image` | `image` | `imageExtension` |
| `Video` | `video` | `videoExtension` |
| `Audio` | `audio` | `audioExtension` |
| `Table` | `table` | `tableExtension` |
| `ClearFormat` | `clearFormatting` | `clearFormatExtension` |
| `FormatPainter` | `formatPainter` | `formatPainterExtension` |
| `EmojiPicker` | `emoji` | `emojiExtension` |
| `Import`, `Export`, `ImportWord`, `ImportHTML`, `ImportMarkdown`, `ExportWord`, `ExportPDF`, `ExportHTML`, `ExportMarkdown` | `importExport` | `importExportExtension` |
| `Print` | `print` | `printExtension` |
| `SourceCode` | `sourceCode` | `sourceCodeExtension` |
| `FindReplace` | `findReplace` | `findReplaceExtension` |
| `FullScreen` | `fullScreen` | `fullScreenExtension` |
| `AIAssist`, `AIQuickActions` | `aiAssist` | `aiAssistExtension` |
| `AddComment`, `ViewComments` | `comments` | `commentsExtension` |
| `TrackChanges` | `trackChanges` | `trackChangesExtension` |
| `VersionHistory` | (not mapped; never auto-hidden) | `versionHistoryExtension` |
| `Undo`, `Redo`, `'\|'`, custom `{ actionId, ... }` items | none | always shown |

The full list of built-in toolbar item strings is the `BuiltInToolbarItem` type in `src/richtexteditor-ui/model/toolbar.types.ts`;
classic names such as `CreateLink`, `OrderedList`, `Alignments`, `StrikeThrough` do not exist.

## Slash menu item to extension map

Source: `SLASH_ITEM_EXTENSIONS`. The slash menu itself needs `slashCommandExtension` (in `standardExtension`).

| Slash item(s) (`slashCommandSettings.items`) | Extension name | Load |
| --- | --- | --- |
| `Paragraph`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4` | `heading` | `formatsExtension` |
| `Blockquote` | `blockquote` | `quoteExtension` |
| `NumberedList`, `BulletList` | `list` | `listExtension` |
| `Checklist` | `task-list` | `checklistExtension` |
| `Collapsible Paragraph`, `Collapsible Heading 1` ... `Collapsible Heading 4` | `collapsible` | `collapsibleExtension` |
| `Info`, `Warning`, `Error`, `Success`, `Note` | `callout` | `calloutExtension` |
| `Table` | `table` | `tableExtension` |
| `Image` | `image` | `imageExtension` |
| `Link` | `link` | `linkExtension` |
| `Emoji` | `emoji` | `emojiExtension` |

Default `slashCommandSettings.items`: `['Paragraph', 'Emoji', 'Heading 1', 'Heading 2', 'Heading 3', 'Heading 4',
'NumberedList', 'BulletList', 'Checklist', 'Blockquote', 'Table', 'Link', 'Image', 'Collapsible Paragraph',
'Collapsible Heading 1', 'Collapsible Heading 2', 'Collapsible Heading 3', 'Collapsible Heading 4', 'Info', 'Warning',
'Error', 'Success', 'Note']`. Missing-extension slash items are dropped and also warn (same "toolbar item" message text).

Note: the map also has a `'Video'` slash entry, but `'Video'` is not in the `SlashCommandItems` type, so it is not a
supported built-in slash item.

## Quick toolbars

- The text quick toolbar (`quickToolbarSettings.text`) is filtered with the toolbar map above.
- The link, image and table quick toolbars are created only when `linkExtension`, `imageExtension` or `tableExtension`
  is loaded. Video/audio quick toolbars come with `videoExtension` / `audioExtension`.

## Extension dependencies

| Extension | Also load | Why |
| --- | --- | --- |
| `checklistExtension` | `listExtension` | The checklist command is routed by the list plugin (`checklist.ts` doc comment) |
| `valueFormat: 'markdown'` / `getMarkdown()` | `markdownExtension` | Markdown parse/serialize |
| `versionHistoryExtension` | `versionHistorySettings.storage` | Snapshots need storage |
| `collaborationExtension` | `collaborationSettings.yjs` + `.fragment` | Headless collaboration throws without them |
| Content types in `value` | Their extensions | Nodes/marks with no loaded extension are dropped from loaded HTML |

The last row matters: with `[boldExtension]` only, a loaded `<table>` or `<img>` is not kept.

## Extension handles and identity in Vue

Every extension (built-in export, preset, `editorDefineExtension()` / `editorDefineUIExtension()` result) is an **opaque,
frozen handle** that exposes only `readonly name`. There is no `.configure()`, `.extend()` or `.config` on a handle;
built-ins are configured through component props (`linkSettings`, `tableSettings`, `keyBindings`, ...).

The editor finds a handle's implementation by **object identity** (a private `WeakMap`). Consequences:

- Create custom handles **once, at module scope** (outside `<script setup>` or in a separate module), or keep the array in a plain constant. Never create them inside a `computed`, a `watch` or a function that runs on every render.
- Do not clone/spread/serialize handles (`{ ...boldExtension }`, `JSON.parse(JSON.stringify(...))`): the copy is not
  recognized and is skipped with a warning (`was not created with editorDefineExtension or editorDefineUIExtension`).
- Do not wrap handles in `ref()` / `reactive()`. Vue's reactive proxy is a different object, so identity lookup fails. Use a plain constant array, or `markRaw` / `shallowRef` if you need reactivity.
- One handle can be listed in many editors; each editor binds its own instance.
- To change a custom extension, call `editorDefineExtension()` again to get a new handle and re-create the component
  (toggle it with `v-if`, or change its `:key`).

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions"></ejs-richtexteditor-ui>
</template>

<script setup>
import {
  RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, editorDefineExtension, NodeContent
} from '@syncfusion/ej2-vue-richtexteditor-ui';

// Good: created once.
const noteExtension = editorDefineExtension({
  name: 'note',
  nodes: () => [{ name: 'note', group: 'block', content: NodeContent.inline().zeroOrMore() }],
  domSpecs: () => ({ nodes: { note: { toDOM: () => ['div', { class: 'e-note' }, 0], parseDOM: [{ tag: 'div.e-note' }] } } })
});

// Good: a plain array. Bad: ref([...]) or a computed that calls editorDefineExtension(...) on every update.
const extensions = [basicExtension, noteExtension];
</script>
```

## Custom editor extensions: editorDefineExtension

`editorDefineExtension(config: ExtensionDefinition): EditorExtensionDefinition` adds new content types, commands, input
rules and shortcuts. It validates field names and delegates to the Headless Editor's `defineExtension()`.

| Field | Description |
| --- | --- |
| `name` | Unique name (required). Must not collide with a loaded extension name (e.g. `bold`, `table`): first occurrence wins |
| `priority` | Load order relative to other extensions |
| `nodes` | `() => NodeDefinition[]` block or inline node types |
| `marks` | `() => MarkDefinition[]` inline marks |
| `domSpecs` | `() => ExtensionDOMSpecs` with `nodes` / `marks` maps of `{ toDOM, parseDOM }` (render to and parse from HTML) |
| `nodeViews` | `() => Record<string, NodeViewConstructor>` custom renderers returning `{ dom, contentDOM }` |
| `commands` | `() => Command[]`, each `{ name, execute(context), canExecute?(context), meta? }` |
| `inputRules` | `() => InputRuleDefinition[]`, each `{ id, pattern: RegExp, handler(context) }` |
| `keyboardShortcuts` | `function () { return { 'Mod-Shift-y': () => boolean } }` (`this` is the `ExtensionScope`) |
| `selectNodeOnDelete` | Headless option for node selection on delete |

Any other field (`plugins`, `defineOptions`, `addExtensions`, `serializers`, `pasteRules`, `onRegister`, `onReady`,
`onDestroy`, `configure`, `addStorage`) throws `RichTextEditorUI: "<field>" is not an allowed extension field.`

Types exported from `@syncfusion/ej2-vue-richtexteditor-ui`: `ExtensionDefinition`, `Command`, `CommandContext`,
`CommandMeta`, `NodeDefinition`, `NodeGroup`, `AttributeDefinition`, `MarkDefinition`, `InputRuleDefinition`,
`InputRuleContext`, `ExtensionDOMSpecs`, `NodeDOMDescriptor`, `MarkDOMDescriptor`, `DOMOutputDescriptor`,
`NodeViewConstructor`, `NodeViewDescriptor`, `ExtensionScope`, `EditorExtensionDefinition`, and the value `NodeContent`.

### Custom block node

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" valueFormat="html" :value="content"></ejs-richtexteditor-ui>
</template>

<script setup>
import {
  RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, editorDefineExtension, NodeContent
} from '@syncfusion/ej2-vue-richtexteditor-ui';

const noteExtension = editorDefineExtension({
  name: 'note',
  priority: 10,
  nodes: () => [{ name: 'note', group: 'block', content: NodeContent.inline().zeroOrMore() }],
  domSpecs: () => ({
    nodes: {
      note: {
        toDOM: () => ['div', { class: 'e-note' }, 0],
        parseDOM: [{ tag: 'div.e-note' }]
      }
    }
  })
});

const extensions = [basicExtension, noteExtension];
const content = '<div class="e-note">Remember to save.</div>';
</script>
```

Without `parseDOM`, HTML such as `<div class="e-note">` in `value` or paste is not recognized as the node.

### Custom mark

```js
import { editorDefineExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

export const highlightMark = editorDefineExtension({
  name: 'highlight',
  marks: () => [{ name: 'highlight', inclusive: true }],
  domSpecs: () => ({
    marks: { highlight: { toDOM: () => ['mark', 0], parseDOM: [{ tag: 'mark' }] } }
  })
});
// <ejs-richtexteditor-ui :extensions="[basicExtension, highlightMark]" valueFormat="html" value="<p>a <mark>b</mark> c</p>" />
```

### Command + keyboard shortcut

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions"></ejs-richtexteditor-ui>
</template>

<script setup>
import {
  RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, editorDefineExtension
} from '@syncfusion/ej2-vue-richtexteditor-ui';

const blockCounter = {
  name: 'blockCounter',
  commands: () => [{
    name: 'countBlocks',
    canExecute: (context) => !!context.document,
    execute: (context) => {
      // Count the blocks of the document here.
    }
  }],
  keyboardShortcuts: function () {
    const scope = this;
    return {
      'Mod-Shift-y': () => {
        scope.editor.execute('countBlocks');
        return true;
      }
    };
  }
};

const extensions = [basicExtension, editorDefineExtension(blockCounter)];
</script>
```

`Mod` is Ctrl on Windows/Linux and Cmd on macOS. Custom commands are **not** added to `commands()`; that builder only has
the built-in methods (`bold()`, `table()`, `insertContent()`, ...). Run a custom command from inside the extension
(shortcut, input rule) as above.

### Input rule (typing pattern)

```js
import { editorDefineExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

export const arrowRule = editorDefineExtension({
  name: 'arrow',
  inputRules: () => [{
    id: 'arrow',
    pattern: /->$/,
    handler: (context) => {
      // context.match[0] is the typed text
    }
  }]
});
```

### Node view

```js
import { editorDefineExtension, NodeContent } from '@syncfusion/ej2-vue-richtexteditor-ui';

export const noteWithView = editorDefineExtension({
  name: 'note',
  nodes: () => [{ name: 'note', group: 'block', content: NodeContent.inline().zeroOrMore() }],
  domSpecs: () => ({
    nodes: { note: { toDOM: () => ['div', { class: 'e-note' }, 0], parseDOM: [{ tag: 'div.e-note' }] } }
  }),
  nodeViews: () => ({
    note: () => {
      const dom = document.createElement('div');
      dom.className = 'e-note-view';
      return { dom: dom, contentDOM: dom };
    }
  })
});
```

## Custom UI extensions: editorDefineUIExtension

`editorDefineUIExtension<TOptions>(config: EditorUIExtensionConfig<TOptions>): EditorExtensionDefinition` adds UI around
the editor (status bar, panel, badge). It has no schema or commands and never reaches the Headless Editor.

| Field | Type | Description |
| --- | --- | --- |
| `name` | `string` | Required. Shares the name space with editor extensions |
| `defaultOptions` | `TOptions` | Passed (frozen) to `create`. To use other options, define a new handle |
| `create` | `(editor: RichTextEditorUI, context: EditorUIExtensionContext, options: TOptions) => EditorUIExtensionInstance` | Required. Runs once per render, after the editor core, toolbar and extension modules exist, in list order, before `created` |
| `clipboard` | `(editor, options) => ClipboardOptions \| null` | Optional clipboard hooks read once before the editor core is created |

Missing `name` or `create` throws `editorDefineUIExtension: \`name\` and \`create\` are required.`

- `EditorUIExtensionInstance`: `{ destroy(): void }`, called once when the editor is destroyed (reverse creation order).
- `EditorUIExtensionContext.renderTemplate(template, data, target)`: renders a string template and returns
  `EditorTemplateView { update(data), destroy() }`. Templates left rendered are cleaned up on editor destroy.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions"></ejs-richtexteditor-ui>
</template>

<script setup>
import {
  RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, editorDefineUIExtension
} from '@syncfusion/ej2-vue-richtexteditor-ui';

const wordCountBar = editorDefineUIExtension({
  name: 'wordCountBar',
  defaultOptions: { template: '<span>${words} words</span>' },
  create: (editor, context, options) => {
    const bar = document.createElement('div');
    editor.element.appendChild(bar);
    const count = () => ({ words: editor.getText().split(/\s+/).filter(Boolean).length });
    const view = context.renderTemplate(options.template, count(), bar);
    const update = () => view.update(count());
    editor.addEventListener('change', update);
    return {
      destroy: () => {
        editor.removeEventListener('change', update);
        view.destroy();
        bar.remove();
      }
    };
  }
});

const extensions = [basicExtension, wordCountBar];
</script>
```

Inside `create` you can use the public editor API: `editor.commands()`, `editor.getHtml()`, `editor.getText()`,
`editor.element`, `editor.addEventListener(...)`. Use string templates; a Vue component cannot be passed as the template.

## Wiring a custom extension to the toolbar or slash menu

Toolbar and slash items are not part of an extension. Add a custom toolbar item (`{ actionId, tooltipText, prefixIcon }`)
handled in `toolbarSettings.itemClicked`, or a custom slash item (`{ text, command, iconCss, type, description }`) handled in
`slashCommandSettings.itemSelect`. To insert a custom node from such a handler, insert HTML that its `parseDOM` rule matches:

```vue
<template>
  <ejs-richtexteditor-ui
    ref="editor"
    :extensions="extensions"
    :toolbarSettings="toolbarSettings"
    :slashCommandSettings="slashCommandSettings">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import {
  RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, slashCommandExtension,
  editorDefineExtension, NodeContent
} from '@syncfusion/ej2-vue-richtexteditor-ui';

const noteExtension = editorDefineExtension({
  name: 'note',
  nodes: () => [{ name: 'note', group: 'block', content: NodeContent.inline().zeroOrMore() }],
  domSpecs: () => ({ nodes: { note: { toDOM: () => ['div', { class: 'e-note' }, 0], parseDOM: [{ tag: 'div.e-note' }] } } })
});

const extensions = [basicExtension, slashCommandExtension, noteExtension];
const NOTE_HTML = '<div class="e-note">New note</div>';
const editor = ref(null);

const toolbarSettings = {
  items: ['Bold', 'Italic', '|', { actionId: 'insertNote', tooltipText: 'Insert note', text: 'Note' }],
  itemClicked: (args) => {
    if (args.item && args.item.id && args.item.id.indexOf('insertNote') > -1) {
      editor.value.ej2Instances.commands().insertContent().content(NOTE_HTML).apply();
    }
  }
};

const slashCommandSettings = {
  items: ['Paragraph', 'Heading 1', 'BulletList',
    { text: 'Note', command: 'note', iconCss: 'e-icons e-note', type: 'Custom', description: 'Insert a note block' }],
  itemSelect: (args) => {
    if (args.itemData.command === 'note') {
      editor.value.ej2Instances.commands().insertContent().content(NOTE_HTML).apply();
    }
  }
};
</script>
```

## Raw Headless Editor extension definitions

A definition created with the Headless Editor's own `defineExtension()` (an object with a `config`) can be listed in
`extensions` as is. The editor passes it to the Headless Editor **unchanged and unchecked**, so it may use the full
headless `ExtensionConfig` (for example `plugins`), which `editorDefineExtension()` rejects.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions"></ejs-richtexteditor-ui>
</template>

<script setup>
import { defineExtension } from '@syncfusion/ej2-headless-editor';
import { RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const rawExtension = defineExtension({ name: 'myRawExtension' /* full headless ExtensionConfig */ });

const extensions = [basicExtension, rawExtension];
</script>
```

- `@syncfusion/ej2-headless-editor` is installed as a dependency of the editor; add it to your own `package.json` if you
  import it directly.
- Prefer `editorDefineExtension()` for your own extensions: it validates fields and gives a clone-safe handle.
- An object with `kind: 'ui'` that was not made by `editorDefineUIExtension()` is skipped with
  `UI extension "<name>" was ignored because it was not created with editorDefineUIExtension.`

## Headless Editor architecture

The editor has two layers:

| Layer | Package | Provides |
| --- | --- | --- |
| Headless Editor | `@syncfusion/ej2-headless-editor` | Document model, node/mark schema, JSON/HTML/Markdown conversion, commands, input rules, keyboard handling, undo/redo, paste pipeline, search engine, Yjs, comment/track-changes/version storage |
| Modern Rich Text Editor | `@syncfusion/ej2-richtexteditor-ui` (Vue: `@syncfusion/ej2-vue-richtexteditor-ui`) | Toolbar, quick toolbars, slash menu, dialogs, sidebar panels, themes, localization |

Each built-in extension pairs a Headless Editor extension with its toolbar items, dialogs and settings. `interactionSettings`,
`undoRedoSteps`, `undoRedoTimer` and the collaboration / comment / track changes / version history settings are passed to the
Headless Editor at creation. Commands from `commands()` and from the UI go through the Headless Editor and raise
`beforeCommandExecute` and `commandExecuted`. Use the Headless Editor directly only when you want to build your own editing UI
from scratch; this skill covers `<ejs-richtexteditor-ui>`.

## Common use cases

| Use case | extensions | toolbar items |
| --- | --- | --- |
| Minimal comment box | default (omit) | `['Bold', 'Italic', 'Link']` or `:toolbarSettings="{ enable: false }"` |
| Bold/italic only (strict) | `[boldExtension, italicExtension]` | `['Bold', 'Italic']` |
| Blog editor | `[basicExtension, imageExtension, videoExtension, tableExtension, codeBlockExtension, slashCommandExtension]` | add `'Image'`, `'Video'`, `'Table'`, `'CodeBlock'` |
| Notes app with checklists | `[basicExtension, checklistExtension, calloutExtension, slashCommandExtension]` | add `'Checklist'`, `'Callout'` (listExtension is in basic) |
| Markdown in/out | `[basicExtension, markdownExtension]` + `valueFormat="markdown"` | default |
| Character limit | `[basicExtension, counterExtension]` + `:counterSettings="{ characters: { enable: true, limit: 500 } }"` | none |
| Document review | `[standardExtension, commentsExtension, trackChangesExtension]` | `'AddComment'`, `'ViewComments'`, `'TrackChanges'` |
| Everything | `[standardExtension]` | list every item you want |
| Custom block type | `[basicExtension, editorDefineExtension({...})]` defined once as a constant | custom `actionId` item |
| Status bar / side widget | `[basicExtension, editorDefineUIExtension({...})]` | none |

## Troubleshooting

| Problem | Cause and fix |
| --- | --- |
| Toolbar / quick toolbar / slash item missing; console: `toolbar item "X" was ignored because the "Y" extension is not loaded` | Load the extension mapped to `Y` (tables above) |
| `commands().table()...apply()` or a `ui.*` getter does nothing / is `undefined` | Owning extension not loaded |
| `tableSettings` (or any feature settings) has no effect | Settings are read only when their extension is loaded |
| Changing `extensions` (ref/props) does nothing | Read once at creation. Re-create the component with `v-if` or a new `:key` |
| Checklist button does nothing | Load `listExtension` with `checklistExtension` (basic preset includes it) |
| Loaded HTML loses tables/images/colors | Their extensions are not loaded; unsupported nodes are dropped |
| Custom extension silently ignored | Its `name` duplicates an earlier one (first wins), or the handle was cloned, recreated or wrapped in `ref()` / `reactive()` |
| Console: `extension "X" was ignored because it was not created with editorDefineExtension or editorDefineUIExtension` | You passed a plain object or a copied handle; use the handle returned by the define function |
| Error `"<field>" is not an allowed extension field` | Only `name`, `priority`, `nodes`, `marks`, `inputRules`, `domSpecs`, `nodeViews`, `keyboardShortcuts`, `commands`, `selectNodeOnDelete` are allowed; use a raw headless definition for others |
| Error ``editorDefineUIExtension: `name` and `create` are required.`` | Provide both |
| Console: `` `extensions` is empty and `basicExtension` is not loaded `` | Pass `basicExtension`, a preset or your list explicitly |
| `'VersionHistory'` button shows but does nothing | Not auto-hidden; load `versionHistoryExtension` and set `versionHistorySettings.storage` |
| Custom node HTML not recognized on load/paste | Add `parseDOM` to its `domSpecs` entry |
| Want `boldExtension.configure(...)` / `.extend(...)` | Not supported; handles expose only `name`. Configure via component props (`keyBindings`, `linkSettings`, ...) |

