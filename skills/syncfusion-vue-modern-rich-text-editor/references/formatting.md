# Formatting Reference

This reference covers text formatting, block formats, color selection, and keyboard shortcuts for applying formatting in the Modern Rich Text Editor.

## Table of Contents

- [Overview](#overview)
- [Inline Text Formatting](#inline-text-formatting)
- [Block Formats](#block-formats)
- [Font and Color Options](#font-and-color-options)
- [Clear Formatting](#clear-formatting)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Programmatic Control](#programmatic-control)
- [Font Configuration APIs](#font-configuration-apis)
- [Color Command Builders](#color-command-builders)
- [Color Configuration](#color-configuration)
- [Other Builders and Types](#other-builders-and-types)

---

## Overview

The Modern Rich Text Editor provides comprehensive formatting capabilities through both UI controls and programmatic commands. Formatting is applied at two levels:

- **Inline formats** — Character-level marks (bold, italic, color, font)
- **Block formats** — Structure-level marks (headings, quotes, code blocks)

Both routes (a toolbar click and the fluent `editor.value.ej2Instances.commands().<builder>().<setter>().apply()` chain) go through the same `beforeCommandExecute` / `commandExecuted` pipeline and share the same cancellation and history behavior.

Most formats need an extension. `Bold`, `Italic`, `Underline`, `Strikethrough` and `InlineCode` are in `basicExtension` (the default). `Subscript`, `Superscript`, `LowerCase`, `UpperCase`, `FontName`, `FontSize`, `FontColor`, `BackgroundColor` and `ClearFormat` need `standardExtension` (or the individual extension). A toolbar item whose extension is not loaded is dropped with a dev-mode console warning. A non-empty `extensions` array replaces the default, so keep `basicExtension` or `standardExtension` in it. Extensions are read once at creation; to change them, re-create the component with `v-if` or a new `:key`.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :toolbarSettings="toolbarSettings" placeholder="Type something ..."></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
const toolbarSettings = {
  items: [
    'Bold', 'Italic', 'Underline', 'Strikethrough',
    'Subscript', 'Superscript', 'LowerCase', 'UpperCase', '|',
    'InlineCode', '|',
    'FontName', 'FontSize', 'FontColor', 'BackgroundColor', '|',
    'ClearFormat'
  ]
};
</script>
```

Toggle commands (`bold`, `italic`, ..., `uppercase`, `lowercase`, `inlineCode`, `clearFormat`) carry no payload. They flip the mark for the selection or set the active typing mark for a collapsed caret.

---

## Inline Text Formatting

### Bold

Makes selected text thicker and darker.

**Toolbar item:** `Bold`
**Keyboard shortcut:** <kbd>Ctrl</kbd>+<kbd>B</kbd> (Windows/Linux), <kbd>⌘</kbd>+<kbd>B</kbd> (macOS)

```html
<template>
  <ejs-richtexteditor-ui :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const toolbarSettings = {
  items: ['Bold']
};
</script>
```

**Programmatic application:**

```typescript
editor.value.ej2Instances.commands().bold().apply();
```

### Italic

Slants the selected text to the right.

**Toolbar item:** `Italic`
**Keyboard shortcut:** <kbd>Ctrl</kbd>+<kbd>I</kbd> (Windows/Linux), <kbd>⌘</kbd>+<kbd>I</kbd> (macOS)

```typescript
editor.value.ej2Instances.commands().italic().apply();
```

### Underline

Adds a line beneath the selected text.

**Toolbar item:** `Underline`
**Keyboard shortcut:** <kbd>Ctrl</kbd>+<kbd>U</kbd> (Windows/Linux), <kbd>⌘</kbd>+<kbd>U</kbd> (macOS)

```typescript
editor.value.ej2Instances.commands().underline().apply();
```

### Strikethrough

Applies a line through the selected text.

**Toolbar item:** `Strikethrough`
**Keyboard shortcut:** <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd> (Windows/Linux), <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd> (macOS)

```typescript
editor.value.ej2Instances.commands().strikethrough().apply();
```

### Subscript

Positions the selected text slightly below the normal line.

**Toolbar item:** `Subscript`
**Keyboard shortcut:** <kbd>Ctrl</kbd>+<kbd>=</kbd> (Windows/Linux), <kbd>⌘</kbd>+<kbd>=</kbd> (macOS)

```typescript
editor.value.ej2Instances.commands().subscript().apply();
```

### Superscript

Positions the selected text slightly above the normal line.

**Toolbar item:** `Superscript`
**Keyboard shortcut:** <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>=</kbd> (Windows/Linux), <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>=</kbd> (macOS)

```typescript
editor.value.ej2Instances.commands().superscript().apply();
```

### Inline Code

Formats the selected text as inline code with a monospace font and background highlight.

**Toolbar item:** `InlineCode`
**Keyboard shortcut:** <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux), <kbd>⌘</kbd>+<kbd>E</kbd> (macOS)

```typescript
editor.value.ej2Instances.commands().inlineCode().apply();
```

### Case Transformation

**Uppercase** — Converts the selected text to uppercase.

**Toolbar item:** `UpperCase`
**Keyboard shortcut:** <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd> (Windows/Linux), <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd> (macOS)

```typescript
editor.value.ej2Instances.commands().uppercase().apply();
```

**Lowercase** — Converts the selected text to lowercase.

**Toolbar item:** `LowerCase`
**Keyboard shortcut:** <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd> (Windows/Linux), <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd> (macOS)

```typescript
editor.value.ej2Instances.commands().lowercase().apply();
```

---

## Block Formats

Block formats control the structure and layout of content blocks (paragraphs, headings, quotes, code blocks).

### Paragraph

The default block format for normal text. Any selected content can be converted to a paragraph.

**Toolbar item:** `Paragraph` (via `Formats` dropdown)

```typescript
editor.value.ej2Instances.commands().paragraph().apply();
```

### Headings

Organize content with heading levels H1 through H4.

| Heading | Toolbar Item | Keyboard Shortcut |
| --- | --- | --- |
| Heading 1 | `Heading 1` | Via Formats dropdown |
| Heading 2 | `Heading 2` | Via Formats dropdown |
| Heading 3 | `Heading 3` | Via Formats dropdown |
| Heading 4 | `Heading 4` | Via Formats dropdown |

```typescript
editor.value.ej2Instances.commands().heading1().apply();
editor.value.ej2Instances.commands().heading2().apply();
editor.value.ej2Instances.commands().heading3().apply();
editor.value.ej2Instances.commands().heading4().apply();
```

### Blockquote

Indents and styles quoted text.

**Toolbar item:** `Quote` (via `Formats` dropdown)

```typescript
editor.value.ej2Instances.commands().blockQuote().apply();
```

### Code Block

Displays text as a preformatted code snippet with monospace font.

**Toolbar item:** `CodeBlock`
**Keyboard shortcut:** <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> (Windows/Linux), <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> (macOS)

```typescript
editor.value.ej2Instances.commands().codeBlock().apply();
```

### Callout

Highlight important information with colored callout boxes (Info, Warning, Error, Success, Note).

**Toolbar item:** `Callout` (via `Formats` dropdown)

```typescript
// 'info' | 'warning' | 'error' | 'success' | 'note' (defaults to 'info' when .callout() is not chained)
editor.value.ej2Instances.commands().callout().callout('info').apply();
editor.value.ej2Instances.commands().callout().callout('warning').apply();
```

### Collapsible Heading

Create expandable/collapsible sections with collapsible headings.

**Toolbar item:** `Collapsible Paragraph`, `Collapsible Heading 1`, etc. (via `Formats` dropdown)

```typescript
editor.value.ej2Instances.commands().collapsible().triggerType('paragraph').apply();
editor.value.ej2Instances.commands().collapsible().triggerType('heading').level(1).apply();
```

### Indentation

**Indent** — Increases indentation of the current block.

**Toolbar item:** `Indent`

```typescript
editor.value.ej2Instances.commands().indent().apply();
```

**Outdent** — Decreases indentation of the current block.

**Toolbar item:** `Outdent`
**Keyboard shortcut:** <kbd>Shift</kbd>+<kbd>Tab</kbd>

```typescript
editor.value.ej2Instances.commands().outdent().apply();
```

### Horizontal Line

Inserts a horizontal divider.

**Toolbar item:** `HorizontalLine`

```typescript
editor.value.ej2Instances.commands().horizontalRule().apply();
```

---

## Font and Color Options

### Font Family

Apply different fonts to selected text. The editor ships with a default set of fonts and supports custom fonts.

**Toolbar item:** `FontName`

#### Built-in Fonts

```html
<template>
  <ejs-richtexteditor-ui :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const toolbarSettings = {
  items: ['FontName']
};
</script>
```

#### Custom Fonts

```html
<template>
  <ejs-richtexteditor-ui
    :toolbarSettings="toolbarSettings"
    :fontFamily="fontFamily">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const toolbarSettings = {
  items: ['FontName']
};

const fontFamily = {
  items: [
    { text: 'Default', value: 'Default' },
    { text: 'Segoe UI', value: 'Segoe UI, sans-serif' },
    { text: 'Roboto', value: 'Roboto, sans-serif' },
    { text: 'Georgia', value: 'Georgia, serif' },
    { text: 'Courier New', value: 'Courier New, monospace' }
  ]
};
</script>
```

#### Google Fonts

Reference web fonts in your page and add them to the `fontFamily` configuration:

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Roboto">
<link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Great+Vibes">

<script setup>
const fontFamily = {
  items: [
    { text: 'Default', value: 'Default' },
    { text: 'Roboto', value: 'Roboto, sans-serif' },
    { text: 'Great Vibes', value: '"Great Vibes", cursive' }
  ]
};
</script>
```

**Programmatic application:**

```typescript
editor.value.ej2Instances.commands().fontName().family('Georgia, serif').apply();

// Remove font family
editor.value.ej2Instances.commands().fontName().family('').apply();
```

> **Note:** The toolbar item label is `FontName`, but the command name and mark type are both `fontFamily`. The fluent builder is exposed as `.fontName()` to match the toolbar label.

### Font Size

Apply different font sizes to selected text.

**Toolbar item:** `FontSize`

#### Built-in Sizes

```html
<script setup>
const toolbarSettings = {
  items: ['FontSize']
};
</script>
```

#### Custom Sizes

```html
<template>
  <ejs-richtexteditor-ui
    :toolbarSettings="toolbarSettings"
    :fontSize="fontSize">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const toolbarSettings = {
  items: ['FontSize']
};

const fontSize = {
  items: [
    { text: 'Default', value: 'Default' },
    { text: '10', value: '10px' },
    { text: '12', value: '12px' },
    { text: '14', value: '14px' },
    { text: '16', value: '16px' },
    { text: '18', value: '18px' },
    { text: '24', value: '24px' },
    { text: '32', value: '32px' }
  ]
};
</script>
```

**Programmatic application:**

```typescript
editor.value.ej2Instances.commands().fontSize().size('18px').apply();

// Remove font size
editor.value.ej2Instances.commands().fontSize().size('').apply();
```

`size` accepts any CSS size string (`'12px'`, `'1.5em'`, `'small'`, `'120%'`). The default dropdown item sends `{ size: 'Default' }`, which removes the font size.

### Font Color

Apply foreground color to selected text.

**Toolbar item:** `FontColor`

```html
<template>
  <ejs-richtexteditor-ui :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const toolbarSettings = {
  items: ['FontColor']
};
</script>
```

**Programmatic application:**

```typescript
// Apply color
editor.value.ej2Instances.commands().fontColor().color('#DC2626').apply();

// Remove color (use empty string)
editor.value.ej2Instances.commands().fontColor().color('').apply();
```

The empty string is the documented way to remove a color mark. Any other "no color" string is treated as a literal color.

#### Custom Font and Background Colors

`fontColor` and `backgroundColor` are top-level props (not part of `toolbarSettings`). They offer two modes: `Palette` (a predefined set of colors) and `Picker` (a color scheme for custom colors). `modeSwitcher` lets the user switch between them, `columns` sets the palette columns, and `default` is the color applied when none is selected.

```vue
<template>
  <ejs-richtexteditor-ui
    :extensions="extensions"
    :toolbarSettings="toolbarSettings"
    :fontColor="fontColor"
    :backgroundColor="backgroundColor"
    placeholder="Type something ...">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
const toolbarSettings = { items: ['FontColor', 'BackgroundColor'] };
const fontColor = { default: '#DC2626', mode: 'Palette', columns: 5, modeSwitcher: true };
const backgroundColor = { default: '#FFF7C7', mode: 'Picker', columns: 5, modeSwitcher: false };
</script>
```

### Background Color (Highlight)

Apply background highlight color to selected text.

**Toolbar item:** `BackgroundColor`

```html
<script setup>
const toolbarSettings = {
  items: ['BackgroundColor']
};
</script>
```

**Programmatic application:**

```typescript
// Apply highlight
editor.value.ej2Instances.commands().backgroundColor().color('rgba(255, 247, 199, 1)').apply();

// Remove highlight
editor.value.ej2Instances.commands().backgroundColor().color('').apply();
```

---

## Clear Formatting

Removes all inline formatting (bold, italic, color, font, etc.) from the selected text while preserving block structure.

**Toolbar item:** `ClearFormat`
**Keyboard shortcut:** <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> (Windows/Linux), <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> (macOS)

```html
<template>
  <ejs-richtexteditor-ui :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const toolbarSettings = {
  items: ['ClearFormat']
};
</script>
```

**Programmatic application:**

```typescript
editor.value.ej2Instances.commands().clearFormat().apply();
```

---

## Keyboard Shortcuts

Quick reference for formatting keyboard shortcuts:

| Action | Windows/Linux | macOS |
| --- | --- | --- |
| Bold | <kbd>Ctrl</kbd>+<kbd>B</kbd> | <kbd>⌘</kbd>+<kbd>B</kbd> |
| Italic | <kbd>Ctrl</kbd>+<kbd>I</kbd> | <kbd>⌘</kbd>+<kbd>I</kbd> |
| Underline | <kbd>Ctrl</kbd>+<kbd>U</kbd> | <kbd>⌘</kbd>+<kbd>U</kbd> |
| Strikethrough | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd> | <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>S</kbd> |
| Subscript | <kbd>Ctrl</kbd>+<kbd>=</kbd> | <kbd>⌘</kbd>+<kbd>=</kbd> |
| Superscript | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>=</kbd> | <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>=</kbd> |
| Inline Code | <kbd>Ctrl</kbd>+<kbd>E</kbd> | <kbd>⌘</kbd>+<kbd>E</kbd> |
| Clear Format | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> | <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> |
| Uppercase | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd> | <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd> |
| Lowercase | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd> | <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>L</kbd> |

### Configuring Shortcuts (`keyBindings`)

Override or add shortcuts with the top-level `keyBindings` prop (not part of `toolbarSettings`).

- Separate modifiers and keys with `+` (for example `'ctrl+alt+k'`).
- Supported modifier tokens: `ctrl`, `shift`, `alt`, `meta`.
- Key values are lowercase (for example `'ctrl+b'`).
- Toolbar tooltips and accessibility attributes update to match custom bindings.
- Actions you do not list keep their defaults; an empty string removes a shortcut.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :keyBindings="keyBindings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
const keyBindings = {
  'strikethrough': 'ctrl+alt+s',
  'clear-format': '',
  'code-block': 'ctrl+shift+c'
};
</script>
```

The inline-format action names are `bold`, `italic`, `underline`, `strikethrough`, `subscript`, `superscript`, `inlinecode`, `uppercase`, `lowercase` and `clear-format`. Font family, font size, colors and line height have no default shortcut. See [toolbar.md](toolbar.md) for the full list of action names.

### Quick Reference Card

**Print-friendly summary of all formatting shortcuts:**

```
TEXT FORMATTING
├─ Bold        Ctrl+B (⌘+B)
├─ Italic      Ctrl+I (⌘+I)
├─ Underline   Ctrl+U (⌘+U)
├─ Strike      Ctrl+Shift+S (⌘+Shift+S)
├─ Subscript   Ctrl+= (⌘+=)
├─ Superscript Ctrl+Shift+= (⌘+Shift+=)
├─ Inline Code Ctrl+E (⌘+E)
├─ Clear       Ctrl+Shift+R (⌘+Shift+R)
├─ Uppercase   Ctrl+Shift+U (⌘+Shift+U)
└─ Lowercase   Ctrl+Shift+L (⌘+Shift+L)

LISTS & INDENTATION
├─ Ordered List    Ctrl+Shift+O (⌘+Shift+O)
├─ Unordered List  Ctrl+Alt+O (⌘+Option+O)
├─ Checklist       Ctrl+Shift+7 (⌘+Shift+7)
├─ Indent          Tab
└─ Outdent         Shift+Tab

INSERT & BLOCKS
├─ Link        Ctrl+K (⌘+K)
├─ Image       Ctrl+Shift+I (⌘+Shift+I)
├─ Table       Ctrl+Shift+E (⌘+Shift+E)
└─ Code Block  Ctrl+Shift+B (⌘+Shift+B)

HISTORY & NAVIGATION
├─ Undo         Ctrl+Z (⌘+Z)
├─ Redo         Ctrl+Shift+Z (⌘+Shift+Z)
├─ Toolbar      Alt+F10 (Option+F10)
└─ Close        Esc
```

---

## Programmatic Control

### Complete Formatting Example

```html
<template>
  <div>
    <ejs-richtexteditor-ui
      ref="editor"
      :toolbarSettings="toolbarSettings"
      placeholder="Type something ...">
    </ejs-richtexteditor-ui>
    <div class="button-group" style="margin-top: 15px;">
      <button @click="applyBold">Bold</button>
      <button @click="applyUnderline">Underline</button>
      <button @click="applyFontSize">Font Size 18px</button>
      <button @click="applyFontColor">Font Color</button>
      <button @click="applyHighlight">Highlight</button>
      <button @click="applyClearFormat">Clear Format</button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);

const toolbarSettings = {
  items: [
    'Bold', 'Italic', 'Underline', 'Strikethrough', '|',
    'FontSize', 'FontName', 'FontColor', 'BackgroundColor', '|',
    'InlineCode', 'ClearFormat'
  ]
};

const applyBold = () => {
  editor.value.ej2Instances.commands().bold().apply();
};

const applyUnderline = () => {
  editor.value.ej2Instances.commands().underline().apply();
};

const applyFontSize = () => {
  editor.value.ej2Instances.commands().fontSize().size('18px').apply();
};

const applyFontColor = () => {
  editor.value.ej2Instances.commands().fontColor().color('#00A3FF').apply();
};

const applyHighlight = () => {
  editor.value.ej2Instances.commands().backgroundColor().color('#FFF7C7').apply();
};

const applyClearFormat = () => {
  editor.value.ej2Instances.commands().clearFormat().apply();
};
</script>
```

---

## Font Configuration APIs

### FontSize

Font size settings for the editor. Configures the font size dropdown within the toolbar.

**Properties:**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `items` | `FontSizeItem[]` | `DEFAULT_FONT_SIZE_ITEMS` | Items shown in the dropdown. Each item has `id`, `text`, `command` and `value` |
| `width` | `string` | `'60px'` | Width of the dropdown content area |

---

### FontSizeModel

Interface for the `FontSize` class. Same properties (`items`, `width`), all optional.

---

### FontSizeItem

Typed interface for one font size dropdown item.

| Property | Type | Description |
|----------|------|-------------|
| `command` | `string` | Editor command to execute (must be `'fontSize'`) |
| `id` | `string` | Unique identifier of the menu item |
| `text` | `string` | Display text (for example `'14'`) |
| `value` | `string` | Size payload with CSS unit (for example `{ size: '14px' }`) |

---

### FontSizeCommandBuilder

Builder for the font size command.

- `size(sizeValue: string): this` — Sets the font size (any CSS size string). An empty string removes the size.
- `apply(): void` — Executes the command.

```vue
<template>
  <div>
    <button @click="applyFontSize">Apply 18px</button>
    <ejs-richtexteditor-ui ref="editor" :extensions="extensions"></ejs-richtexteditor-ui>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);
const extensions = [standardExtension];

const applyFontSize = () => {
  editor.value.ej2Instances.commands().fontSize().size('18px').apply();
};
</script>
```

---

### FontFamily

Font family settings for the editor. Configures the font family dropdown within the toolbar.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `items` | `FontFamilyItem[]` | `DEFAULT_FONT_FAMILY_ITEMS` | Items shown in the dropdown |
| `width` | `string` | `'72px'` | Width of the dropdown content area |

---

### FontFamilyModel

Interface for the `FontFamily` class. Same properties (`items`, `width`), all optional.

---

### FontFamilyItem

Typed interface for one font family dropdown item.

| Property | Type | Description |
|----------|------|-------------|
| `command` | `string` | Editor command to execute (must be `'fontName'`) |
| `id` | `string` | Unique identifier of the menu item |
| `text` | `string` | Display text (for example `'Arial'`) |
| `value` | `string` | Font family payload (for example `{ family: 'Arial' }`) |

---

### FontFamilyCommandBuilder

Builder for the font family command.

- `family(fontName: string): this` — Sets the font family name. An empty string removes it.
- `apply(): void` — Executes the command.

```js
editor.value.ej2Instances.commands().fontName().family('Georgia, serif').apply();
```

---

### FontColor

Configuration for the font color picker (`FontColor` toolbar item).

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `columns` | `number` | `5` | Number of columns in the color palette |
| `default` | `string` | `'#DC2626'` | Default font color |
| `mode` | `ColorModeType` | `'Palette'` | Color mode |
| `modeSwitcher` | `boolean` | `false` | Shows or hides the mode switcher button |
| `preset` | `{ [key: string]: string[] }` | A `Custom` group of 25 colors | Color codes keyed by group label |
| `showRecentColors` | `boolean` | `true` | Shows the recent colors section |

---

### FontColorModel

Interface for the `FontColor` class. Same properties, all optional.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :toolbarSettings="toolbarSettings" :fontColor="fontColor"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
const toolbarSettings = { items: ['FontColor', 'BackgroundColor'] };
// fontColor is a top-level prop, not part of toolbarSettings
const fontColor = {
  mode: 'Palette',
  columns: 4,
  preset: { Custom: ['#000000', '#FFFFFF', '#FF0000', '#00FF00', '#0000FF', '#FFFF00', '#FF00FF', '#00FFFF'] }
};
</script>
```

---

## Color Command Builders

### ColorCommandBuilder

Builder for the font color and background color commands. Returned by `commands().fontColor()` and `commands().backgroundColor()`.

- `color(value: string): this` — Sets the color (any CSS color string). An empty string removes the mark.
- `apply(): void` — Executes the command.

```vue
<template>
  <button @click="applyColor">Apply Red Color</button>
  <ejs-richtexteditor-ui ref="editor" :extensions="extensions"></ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);
const extensions = [standardExtension];

const applyColor = () => {
  editor.value.ej2Instances.commands().fontColor().color('#FF0000').apply();
};
</script>
```

---

## Color Configuration

### ColorPickerType

Identifies which color picker triggered an event or is referenced in a payload.

- `FontColor`
- `BackgroundColor`

---

### ColorModeType

Color picker display modes.

- `Palette` — Renders a fixed swatch grid.
- `Picker` — Renders an inline color picker only (no palette).

---

### BackgroundColor

Configuration for the background (highlight) color picker (`BackgroundColor` toolbar item). It has the same properties as `FontColor` (`columns`, `default`, `mode`, `modeSwitcher`, `preset`, `showRecentColors`). The default color is `'#FFF7C7'`.

---

### BackgroundColorModel

Interface for the `BackgroundColor` class. Same properties, all optional.

```js
// backgroundColor is a top-level prop
const backgroundColor = { default: '#FFF7C7', mode: 'Picker', columns: 5, modeSwitcher: false };
```

---

## Other Builders and Types

### AlignmentCommandBuilder

- `align(value: TextAlignment): this` — Sets the text alignment.
- `apply(): void` — Executes the command.

`TextAlignment` members: `left`, `center`, `right`, `justify`.

### ToggleCommandBuilder

Base builder for toggle commands (bold, italic, ...). `apply(): void` executes the toggle.

### Format and FormatModel

Configuration for the `Formats` toolbar item.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `items` | `ToolbarSubItem[]` | `DEFAULT_FORMAT_ITEMS` | Items shown in the Format dropdown |
| `width` | `string` | `'75px'` | Width of the Format dropdown |

### CommandExecutor

The object returned by `commands()`. Inline-format builders:

| Method | Returns |
|--------|---------|
| `bold()`, `italic()`, `underline()`, `strikethrough()`, `subscript()`, `superscript()`, `inlineCode()`, `uppercase()`, `lowercase()`, `clearFormat()` | `ToggleCommandBuilder` |
| `fontColor()`, `backgroundColor()` | `ColorCommandBuilder` |
| `fontName()` | `FontFamilyCommandBuilder` |
| `fontSize()` | `FontSizeCommandBuilder` |
| `setTextAlign()` | `AlignmentCommandBuilder` |
