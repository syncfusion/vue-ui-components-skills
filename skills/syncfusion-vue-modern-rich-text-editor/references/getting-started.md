# Getting Started & Basic Setup in Vue Modern Rich Text Editor

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation Methods](#installation-methods)
  - [Syncfusion CLI (Recommended)](#syncfusion-cli-recommended)
    - [Non-interactive Mode](#non-interactive-mode)
    - [Interactive Mode](#interactive-mode)
  - [Manual Setup with Vite](#manual-setup-with-vite)
- [Package Installation](#package-installation)
- [Adding CSS Theme](#adding-css-theme)
- [Adding the Component](#adding-the-component)
- [Running the Application](#running-the-application)
- [Basic Configuration](#basic-configuration)
  - [Setting Editor Content](#setting-editor-content)
  - [Content Format Selection](#content-format-selection)
  - [Toolbar Configuration](#toolbar-configuration)
  - [Image Settings](#image-settings)
  - [Placeholder Text](#placeholder-text)
  - [Auto-Save Behavior](#auto-save-behavior)
  - [Load Features with Extensions](#load-features-with-extensions)
- [Complete Basic Configuration Example](#complete-basic-configuration-example)
- [Mental Model: Extensions + Toolbar Items](#mental-model-extensions--toolbar-items)
- [Full-Featured Starter](#full-featured-starter)
- [Imperative Access with a Template Ref](#imperative-access-with-a-template-ref)
- [Basic Setup Properties](#basic-setup-properties)
- [Appearance](#appearance)
- [Common Use Cases](#common-use-cases)
- [Migrating from the Classic RichTextEditorComponent](#migrating-from-the-classic-richtexteditorcomponent)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)
- [API Reference](#api-reference)

---

## Prerequisites

Before setting up the Modern Rich Text Editor, ensure you have:

- **Node.js 24+** (LTS version recommended) — [Download from nodejs.org](https://nodejs.org/en)
- **Syncfusion CLI** — For quick project scaffolding (optional but recommended)
- **Vite** — As the bundler and development environment
- **Vue 3** — For component development

For detailed version compatibility information, refer to the [Version Compatibility](https://ej2.syncfusion.com/vue/documentation/upgrade/version-compatibility) documentation.

---

## Installation Methods

### Syncfusion CLI (Recommended)

The Syncfusion CLI provides the fastest way to set up a Modern Rich Text Editor project with pre-configured templates.

#### Install the Syncfusion CLI

Install the Syncfusion CLI globally using npm:

```bash
npm install -g @syncfusion/syncfusion-cli
```

#### Non-interactive Mode

Create a project directly with a single command:

```cmd
sf new my-app --framework vue --type ts --template rich-text-editor-ui --theme tailwind3
```

This command creates a Vue application with:
- **Framework:** Vue with Vite bundler
- **Language:** TypeScript
- **Component:** Modern Rich Text Editor UI (pre-configured)
- **Theme:** Tailwind 3
- **API Style:** Composition API

After creation, navigate to the project directory and start development:

```bash
cd my-app
npm install
npm run dev
```

#### Interactive Mode

For a guided setup experience, run:

```cmd
sf
```

The CLI will prompt you for configuration options:

```cmd
√ Project name? ... my-app
√ Choose Framework: » Vue
√ Choose Language: » TypeScript
√ Choose Template: » Rich Text Editor UI
√ Choose Theme: » Tailwind3
√ Choose Style Format: » CSS
√ Would you like to integrate the Syncfusion MCP Server (AI Assistant) into this project? ... no
√ Would you like to install Syncfusion Component Skills for AI-powered development? ... no      
√ Install dependencies and start app now? ... no
```

You can customize these options based on your requirements.

---

### Manual Setup with Vite

If you prefer manual setup, follow these steps:

#### Step 1: Create a Vue 3 Application

```bash
npm create vite@latest my-app -- --template vue-ts
```

When prompted, select options for Vue and TypeScript setup.

#### Step 2: Navigate and Install Dependencies

```bash
cd my-app
npm install
```

---

## Package Installation

All Syncfusion packages are published in the [npmjs.com](https://www.npmjs.com/search?q=ej2-vue) registry.

#### Install the Modern Rich Text Editor

```bash
npm install @syncfusion/ej2-vue-richtexteditor-ui
```

This installs the Modern Rich Text Editor UI component with full functionality including formatting, media handling, toolbar configuration, and event system.

---

## Adding CSS Theme

Syncfusion provides multiple themes. Refer to the [themes documentation](https://ej2.syncfusion.com/vue/documentation/appearance/theme#theme-packages) for complete options.

### Using Tailwind 3 Theme

#### Step 1: Install the Theme Package

```bash
npm install @syncfusion/ej2-tailwind3-theme
```

#### Step 2: Import CSS in Your Application

The theme package includes an `index.css` file that automatically imports all required styles.

**Option A: Import in `src/style.css`**

```css
@import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';
```

**Option B: Import in Component**

```vue
<style>
@import "../../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css";
</style>
```

> **Note:** Remove all default styles from **src/style.css** to ensure styles are applied correctly.

---

## Adding the Component

Once installation is complete, add the Modern Rich Text Editor to your Vue component.

### Basic Component Setup

Create or update **src/App.vue**:

```vue
<template>
  <ejs-richtexteditor-ui placeholder="Type something ..."></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';
</script>

<style>
@import "../../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css";
</style>
```

### Component Registration

The component is registered using Vue's `<script setup>` syntax (Composition API):

```typescript
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';
```

The component uses camelCase export name `RichTextEditorUIComponent` and template element name `ejs-richtexteditor-ui` (kebab-case).

---

## Running the Application

Start the development server:

```bash
npm run dev
```

The application will start on `http://localhost:5173` (or the next available port if 5173 is in use). Vite will display the URL in the terminal.

Open your browser and navigate to the displayed URL to see your Modern Rich Text Editor in action.

---

## Basic Configuration

After setting up the component, configure its core behavior through properties passed to the component element.

### Setting Editor Content

Configure the `value` property to load content when the editor is initialized. Use this for displaying existing content for editing or providing starter content.

```ts
const value = '<p>Getting started with the Rich Text Editor UI.</p>';
```

In the template:

```vue
<ejs-richtexteditor-ui :value="value"></ejs-richtexteditor-ui>
```

### Content Format Selection

Before setting editor content, choose the appropriate `valueFormat`:

```ts
const valueFormat = 'html'; // or 'json' or 'markdown'
```

**Supported values:**

| Format | Purpose | Use Case |
|--------|---------|----------|
| **'html'** | HTML string content | When working with HTML strings |
| **'json'** | Structured document model | For data exchange and storage |
| **'markdown'** | Markdown text | Requires `markdownExtension` (also in `standardExtension`) |

> **Note:** `valueFormat` defaults to **'json'**. Set it to **'html'** when loading editor content as an HTML string.

**Example:**

```vue
<template>
  <ejs-richtexteditor-ui 
    :value="value"
    :valueFormat="valueFormat">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';

const value = ref('<p>Hello, World!</p>');
const valueFormat = ref('html');
</script>
```

### Toolbar Configuration

Configure `toolbarSettings.items` to display only the editing tools required by your application.

```ts
const toolbarSettings = {
  items: ['Bold', 'Italic', 'Underline', '|', 'Formats', 'Alignment', '|', 'Link', 'Image', 'Table', '|', 'Undo', 'Redo']
};
```

Available toolbar items include:

- **History:** `Undo`, `Redo`
- **Text formatting:** `Bold`, `Italic`, `Underline`, `Strikethrough`, `Subscript`, `Superscript`, `InlineCode`, `ClearFormat`
- **Font and color:** `FontName`, `FontSize`, `FontColor`, `BackgroundColor`
- **Structure:** `Formats`, `Paragraph`, `Quote`, `Callout`, `CodeBlock`, `Indent`, `Outdent`, `HorizontalLine`
- **Alignment:** `Alignment`, `AlignLeft`, `AlignCenter`, `AlignRight`, `AlignJustify`
- **Lists:** `BulletFormatList`, `BulletList`, `NumberFormatList`, `NumberedList`
- **Insert:** `Link`, `Image`, `Table`

See [references/toolbar.md](toolbar.md) for complete toolbar configuration, layout options, and custom toolbar items.

**Example:**

```vue
<template>
  <ejs-richtexteditor-ui :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
const toolbarSettings = {
  items: ['Bold', 'Italic', 'Underline', '|', 'Formats', 'Alignment', '|', 'Link', 'Image', 'Table', '|', 'Undo', 'Redo']
};
</script>
```

### Image Settings

Configure `imageSettings` to control how images are uploaded and validated:

```ts
const hostUrl = 'https://services.syncfusion.com/js/production/';
const imageSettings = {
  allowedTypes: ['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.webp'],
  maxFileSize: 30000000,
  uploadUrl: hostUrl + 'api/RichTextEditor/SaveFile',
  removeUrl: hostUrl + 'api/RichTextEditor/DeleteFile',
  imageUrl: hostUrl + 'RichTextEditor/'
};
```

**Configuration properties:**

| Property | Type | Description |
|----------|------|-------------|
| `allowedTypes` | `string[]` | File extensions allowed for upload (e.g., `.jpg`, `.png`) |
| `maxFileSize` | `number` | Maximum file size in bytes |
| `uploadUrl` | `string` | Server endpoint for uploading images |
| `removeUrl` | `string` | Server endpoint for deleting images |
| `imageUrl` | `string` | Base URL for displaying uploaded images |

See [references/image.md](image.md) for advanced image handling, remote upload configuration, and image quick toolbar.

**Example:**

```vue
<template>
  <ejs-richtexteditor-ui :imageSettings="imageSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
const imageSettings = {
  allowedTypes: ['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.webp'],
  maxFileSize: 30000000,
  uploadUrl: 'https://services.syncfusion.com/js/production/api/RichTextEditor/SaveFile',
  imageUrl: 'https://services.syncfusion.com/js/production/RichTextEditor/'
};
</script>
```

### Placeholder Text

Use the `placeholder` property to display instructional text when the editor is empty:

```ts
const placeholder = 'Type something...';
```

**Example:**

```vue
<ejs-richtexteditor-ui :placeholder="placeholder"></ejs-richtexteditor-ui>
```

This helps users understand what content is expected before they start typing.

### Auto-Save Behavior

Use `saveInterval` to control how long the editor waits after the user becomes idle before it commits the content to `value` and raises `change`. The value is in milliseconds (default `10000`). Blur flushes a pending change immediately. There is no `enableAutoSave` property.

```vue
<template>
  <ejs-richtexteditor-ui :saveInterval="saveInterval"></ejs-richtexteditor-ui>
</template>

<script setup>
const saveInterval = 1000;
</script>
```

### Load Features with Extensions

Features such as the slash-command menu, tables, images and find and replace load through the `extensions` prop.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
</script>
```

See [references/features.md](features.md) for slash commands and the other extensions.

---

## Complete Basic Configuration Example

Here's a complete example combining all basic configuration options:

```vue
<template>
  <ejs-richtexteditor-ui 
    ref="editor"
    :value="editorValue"
    :valueFormat="valueFormat"
    :placeholder="placeholder"
    :toolbarSettings="toolbarSettings"
    :imageSettings="imageSettings"
    :saveInterval="saveInterval"
    :change="onChange"
  ></ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);

const editorValue = ref('<p>Welcome to Modern Rich Text Editor!</p>');
const valueFormat = ref('html');
const placeholder = ref('Start typing...');
const saveInterval = ref(1000);

const toolbarSettings = ref({
  items: [
    'Bold', 'Italic', 'Underline', '|',
    'Formats', 'Alignment', '|',
    'BulletList', 'NumberedList', '|',
    'Link', 'Image', 'Table', '|',
    'Undo', 'Redo'
  ]
});

const imageSettings = ref({
  allowedTypes: ['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.webp'],
  maxFileSize: 30000000,
  uploadUrl: 'https://services.syncfusion.com/js/production/api/RichTextEditor/SaveFile',
  imageUrl: 'https://services.syncfusion.com/js/production/RichTextEditor/'
});

const onChange = (args) => {
  console.log('Editor content changed', args);
};
</script>

<style>
@import "../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css";
</style>
```

---

## Mental Model: Extensions + Toolbar Items

Every feature (table, image, font color, emoji, find and replace, ...) is an **extension**. To use a feature you do two things:

1. Load its extension in `extensions` (a preset such as `standardExtension`, or individual handles such as `tableExtension`).
2. Add its item to `toolbarSettings.items` (and/or quick toolbar or slash menu). A preset does **not** change the toolbar.

If a toolbar item's extension is not loaded, the item is dropped and the console warns:
`RichTextEditorUI: toolbar item "Table" was ignored because the "table" extension is not loaded.`

`extensions` is read once when the component is created; changing it later has no effect. To apply a new list, re-create the component with `v-if`, or change its `:key`.

With no options the editor loads `basicExtension` (bold, italic, underline, strikethrough, headings/paragraph formats, quote, link, numbered/bulleted lists, inline code, horizontal rule) and shows this default toolbar:

```ts
['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', 'Strikethrough', '|', 'Formats', 'Quote', '|',
 'NumberFormatList', 'BulletFormatList', '|', 'Link', '|', 'HorizontalLine', 'InlineCode']
```

There is no injection list and no `services` list in the modern editor. The Vue package re-exports everything from `@syncfusion/ej2-richtexteditor-ui`, so import every name (extensions, settings models, event-arg types) from `@syncfusion/ej2-vue-richtexteditor-ui`.

---

## Full-Featured Starter

A typical "everything" editor: `standardExtension`, a rich toolbar, HTML value, uploads, sizing.

```vue
<template>
  <ejs-richtexteditor-ui
    :extensions="extensions"
    :toolbarSettings="toolbarSettings"
    :imageSettings="imageSettings"
    valueFormat="html"
    v-model:value="value"
    placeholder="Type something..."
    height="500"
    :saveInterval="1000"
    :change="onChange"
  ></ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
const toolbarSettings = {
  type: 'Auto',
  enableFloating: true,
  items: [
    'Undo', 'Redo', '|',
    'Formats', 'FontName', 'FontSize', 'LineHeight', '|',
    'Bold', 'Italic', 'Underline', 'Strikethrough', 'Subscript', 'Superscript', 'InlineCode', '|',
    'FontColor', 'BackgroundColor', 'ClearFormat', 'FormatPainter', '|',
    'Alignment', 'NumberFormatList', 'BulletFormatList', 'Checklist', 'Indent', 'Outdent', '|',
    'Link', 'Image', 'Video', 'Audio', 'Table', 'CodeBlock', 'Quote', 'Callout', 'HorizontalLine', 'EmojiPicker', '|',
    'FindReplace', 'SourceCode', 'Print', 'FullScreen'
  ]
};
const imageSettings = {
  allowedTypes: ['.png', '.jpg', '.jpeg', '.webp'],
  maxFileSize: 2000000,
  saveFormat: 'Base64'
};
const value = ref('<h2>Welcome</h2><p>Start writing here.</p>');

const onChange = (args) => {
  // args.value is in the `valueFormat` format (HTML string here).
  console.log(args.action, args.value);
};
</script>
```

`standardExtension` also loads: slash command (`/` menu), markdown, paste cleanup, counter (word/character footer), resize, mention, AI Assist, import/export, print. Comments, Track Changes, Version History and Collaboration are **not** in any preset.

For a lighter bundle list only what you need:

```ts
import { basicExtension, tableExtension, imageExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, tableExtension, imageExtension];
const toolbarSettings = {
  items: ['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', '|', 'Formats', '|', 'Link', 'Image', 'Table']
};
```

---

## Imperative Access with a Template Ref

Bind `ref="editor"` and call methods on `editor.value.ej2Instances` after `onMounted` (or from the `created` event).

```vue
<template>
  <button @click="makeBold">Bold</button>
  <button @click="insertSignature">Signature</button>
  <button @click="logHtml">Log HTML</button>
  <ejs-richtexteditor-ui ref="editor"></ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);

const makeBold = () => {
  editor.value.ej2Instances.commands().bold().apply();
};
const insertSignature = () => {
  editor.value.ej2Instances.commands().insertContent().content('<p>Best regards,<br>The Support Team</p>').apply();
};
const logHtml = () => {
  console.log(editor.value.ej2Instances.getHtml());
};
</script>
```

- `commands()` returns a builder; every chain ends with `.apply()`, which returns a `Promise<CommandExecutedEventArgs>`.
- Value getters: `getHtml()`, `getText()`, `getMarkdown()` (needs `markdownExtension`), `getDocument()`.
- Focus: `focusIn()`, `focusOut()`. UI actions: `editor.value.ej2Instances.ui.print()`, `ui.fullScreen?.enter()`, `ui.sourceCode?.show()`, `ui.counter?.getWordCount()` (each getter is `undefined` when its extension is not loaded).

---

## Basic Setup Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `string \| number` | `'100%'` | Editor width; number = pixels, or any CSS unit |
| `height` | `string \| number` | `'auto'` | Editor height; `'auto'` grows with content |
| `enabled` | `boolean` | `true` | `false` disables input and all toolbar items |
| `readOnly` | `boolean` | `false` | Content can be read/selected but not changed; content-changing toolbar items are disabled |
| `placeholder` | `string` | `''` | Hint text shown while the editor is empty (always-on core feature) |
| `cssClass` | `string` | `''` | Space-separated classes added to the root element |
| `htmlAttributes` | `{ [key: string]: string }` | `{}` | Attributes set on the root element (`title`, `aria-label`, `name`, ...) |
| `enableRtl` | `boolean` | `false` | Right-to-left layout, toolbar and content |
| `locale` | `string` | `'en-US'` | Culture for UI strings |
| `value` | `string \| EditorDocument` | `undefined` | Content in the format named by `valueFormat`; supports two-way binding `v-model:value` |
| `valueFormat` | `'html' \| 'json' \| 'markdown'` | `'json'` | Format of `value` and `change` args; `'markdown'` needs `markdownExtension` |
| `saveInterval` | `number` | `10000` | ms after the last edit before `change` fires (blur flushes immediately) |
| `undoRedoSteps` | `number` | `30` | Undo history depth (always-on core) |
| `undoRedoTimer` | `number` | `300` | ms window that groups adjacent edits into one undo step |
| `enablePersistence` | `boolean` | `false` | Persist editor state in local storage across reloads |
| `enableFormSupport` | `boolean` | `false` | Renders a hidden `<textarea>` that carries the value in HTML form submit; enables `reset()` |
| `extensions` | `EditorExtension[]` | `[]` (loads `basicExtension`) | Features to load; read once at creation |

### Size

```html
<ejs-richtexteditor-ui width="800px" :height="400"></ejs-richtexteditor-ui>
```

### Disabled and Read-Only

```vue
<template>
  <button @click="locked = !locked">{{ locked ? 'Edit' : 'Lock' }}</button>
  <ejs-richtexteditor-ui :readOnly="locked" valueFormat="html" value="<p>This content cannot be edited while locked.</p>"></ejs-richtexteditor-ui>
  <ejs-richtexteditor-ui :enabled="false" placeholder="Disabled editor"></ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';

const locked = ref(true);
</script>
```

In read-only mode tools that do not change content still work: source code view opens read-only, find and replace can search but not replace.

### CSS Classes and HTML Attributes

```ts
const htmlAttributes = { title: 'Article editor', name: 'article' };
```

```html
<ejs-richtexteditor-ui cssClass="e-custom-editor e-compact" :htmlAttributes="htmlAttributes"></ejs-richtexteditor-ui>
```

```css
.e-custom-editor { border: 2px solid #4f46e5; }
```

### Placeholder and RTL

```html
<ejs-richtexteditor-ui placeholder="Start typing your release notes..."></ejs-richtexteditor-ui>
<ejs-richtexteditor-ui :enableRtl="true" locale="ar"></ejs-richtexteditor-ui>
```

---

## Appearance

### Built-in Themes

The editor ships with the Syncfusion themes (Tailwind 3, Fluent 2, Material 3, Bootstrap 5.3, ...). Install a theme package and import its editor stylesheet `styles/richtexteditor-ui/index.css`, as shown in [Adding CSS Theme](#adding-css-theme). Do not import the classic `rich-text-editor/index.css` path.

Some popups (for example the emoji picker) are appended to `document.body`. Import the theme in the global `src/style.css`, not in a `<style scoped>` block, so those popups are styled too.

### Theme Studio

Use Syncfusion Theme Studio to change theme colors and download a custom theme that includes the Modern Rich Text Editor; import its `richtexteditor-ui` stylesheet the same way.

### Custom CSS

Scope your overrides with `cssClass`. Because the editor renders its own elements, put the rules in a global stylesheet or an unscoped `<style>` block (scoped styles do not reach them):

```html
<ejs-richtexteditor-ui cssClass="e-article-editor"></ejs-richtexteditor-ui>
```

```css
.e-article-editor { border-radius: 8px; }
```

### Tailwind CSS Preflight

Tailwind's Preflight resets list markers, heading sizes and other element styles the editor content relies on. If lists or headings render unstyled inside the editor, exclude the editor content from Preflight or restore those styles inside the editor (for example under your `cssClass`).

---

## Common Use Cases

| Need | How |
| --- | --- |
| Comment box, no toolbar | `:toolbarSettings="{ enable: false }"` with default `basicExtension` |
| Fixed-height scrolling editor | `:height="400"` (number = px) |
| Store HTML in a database | `valueFormat="html"`, read `args.value` in `change`, or `editor.value.ej2Instances.getHtml()` on save |
| Store/round-trip Markdown | `const extensions = [basicExtension, markdownExtension];` + `valueFormat="markdown"` |
| Faster `change` notifications | Lower `saveInterval` (e.g. `1000`) |
| Submit inside an HTML `<form>` | `:enableFormSupport="true"`; the hidden textarea takes its `name` from `htmlAttributes.name` |
| Show word/char count | Load `counterExtension` (or `standardExtension`); configure `counterSettings` |
| Arabic/Hebrew UI | `:enableRtl="true"` and `locale="ar"` (with translations loaded) |

---

## Migrating from the Classic RichTextEditorComponent

### Package and Component

| Classic (`@syncfusion/ej2-vue-richtexteditor`) | Modern (`@syncfusion/ej2-vue-richtexteditor-ui`) |
| --- | --- |
| `RichTextEditorComponent` / `<ejs-richtexteditor>` | `RichTextEditorUIComponent` / `<ejs-richtexteditor-ui>` |
| `provide('richtexteditor', [ToolbarService, LinkService, ImageService, HtmlEditorService, QuickToolbarService, TableService, ...])` | `:extensions="extensions"` with `standardExtension` or individual handles |
| Theme path `styles/rich-text-editor/index.css` | `styles/richtexteditor-ui/index.css` |

```js
// Before
provide('richtexteditor', [ToolbarService, LinkService, ImageService, HtmlEditorService, QuickToolbarService, TableService]);

// After
const extensions = [standardExtension];
```

Toolbar, quick toolbar and the editing surface are built in (no `ToolbarService`, `QuickToolbarService`, `HtmlEditorService`).

### Module to Extension

| Classic service | Modern extension |
| --- | --- |
| `ToolbarService`, `QuickToolbarService`, `HtmlEditorService` | Built in; nothing to load |
| `LinkService` | `linkExtension` (basic) |
| `ImageService` | `imageExtension` |
| `VideoService` / `AudioService` | `videoExtension` / `audioExtension` |
| `TableService` | `tableExtension` |
| `PasteCleanupService` | `pasteCleanupExtension` |
| `CountService` | `counterExtension` |
| `ResizeService` | `resizeExtension` |
| `EmojiPickerService` | `emojiExtension` |
| `FormatPainterService` | `formatPainterExtension` |
| `SlashMenuService` | `slashCommandExtension` |
| `ImportExportService` | `importExportExtension` |
| `MarkdownEditorService` (editorMode `'Markdown'`) | `markdownExtension` + `valueFormat: 'markdown'` |
| `FileManagerService` | Not available |
| `Mention` component | `mentionExtension` + `mentionSettings` |

### Content Loading

- `value` is interpreted using `valueFormat`, whose default is **`'json'`** (an `EditorDocument`). Classic editors stored HTML, so set `valueFormat="html"` when you pass HTML strings.
- Content placed between the component tags is **not** loaded. Use `value`.
- Content is stored as a structured document: HTML elements that no loaded extension supports are not kept.

```html
<ejs-richtexteditor-ui valueFormat="html" value="<p>Sample content</p>"></ejs-richtexteditor-ui>
```

### Toolbar Item Names

| Classic | Modern |
| --- | --- |
| `StrikeThrough` | `Strikethrough` |
| `SuperScript` | `Superscript` |
| `SubScript` | `Subscript` |
| `CreateLink` | `Link` |
| `CreateTable` | `Table` |
| `Blockquote` | `Quote` |
| `Alignments` | `Alignment` |
| `OrderedList` | `NumberedList` |
| `UnorderedList` | `BulletList` |
| `InsertCode` | `CodeBlock` |
| `ExportPdf` | `ExportPDF` |

Unchanged names that still exist: `Undo`, `Redo`, `Bold`, `Italic`, `Underline`, `Formats`, `FontName`, `FontSize`, `FontColor`, `BackgroundColor`, `LowerCase`, `UpperCase`, `NumberFormatList`, `BulletFormatList`, `Indent`, `Outdent`, `Image`, `Video`, `Audio`, `HorizontalLine`, `ClearFormat`, `FormatPainter`, `EmojiPicker`, `SourceCode`, `FullScreen`, `Print`, `ImportWord`, `ExportWord`, `InlineCode`. Each needs its extension loaded.

### Table Quick Toolbar Items

| Classic | Modern |
| --- | --- |
| `TableRows` | `Row` |
| `TableColumns` | `Column` |
| `TableHeader` | Header Row / Header Column switches inside the `Row` / `Column` dropdowns (also `Header` and `ColumnHeader` items) |
| `BackgroundColor` | `CellBackgroundColor` |
| `Alignments` | `Align` |
| `TableCellVerticalAlign` | `VerticalAlign` |
| `TableRemove` | `Remove` |
| `TableEditProperties` | `TableProperties` |
| `TableCellProperties` | `CellProperties` |

New items: `'Styles'`, `'MergeCells'`. Default table quick toolbar: `['Row', 'Column', '|', 'CellBackgroundColor', 'Align', 'VerticalAlign', 'Styles', '|', 'Remove']`.

Link quick toolbar items are now `'Open'`, `'Copy'`, `'Edit'`, `'Remove'` (classic `'UnLink'` becomes `'Remove'`).

### Properties

| Classic | Modern |
| --- | --- |
| `insertImageSettings` | `imageSettings` |
| `insertImageSettings.saveUrl` | `imageSettings.uploadUrl` |
| `insertImageSettings.path` | `imageSettings.imageUrl` |
| `insertVideoSettings` / `insertAudioSettings` | `videoSettings` (`videoUrl`) / `audioSettings` (`audioUrl`) |
| `slashMenuSettings` | `slashCommandSettings` |
| `emojiPickerSettings` | `emojiSettings` |
| `enableTabKey` | `interactionSettings.enableTabKeyIndent` (default `true`) |
| `showCharCount`, `maxLength` | `counterExtension` + `counterSettings.characters` `{ enable, limit, autoTrim }` (also `counterSettings.words`) |
| `importWord`, `exportWord`, `exportPdf` | `importExportExtension` + `importExportSettings.importWord` / `.exportWord` / `.exportPDF` (also `.exportHTML`, `.exportMarkdown`) |
| `enableResize` | `resizeExtension` + `resizeSettings` |
| `readonly` | `readOnly` |
| `editorMode: 'Markdown'` | `markdownExtension` + `valueFormat: 'markdown'` |
| `keyConfig` | `keyBindings` (top-level prop, e.g. `{ link: 'ctrl+k' }`) |
| `floatingToolbarOffset` | `toolbarSettings.floatingOffset` |
| `toolbarSettings.type` `'Expand'` / `'MultiRow'` / `'Scrollable'` | `'Expanded'` / `'MultiRow'` / `'Scrollable'`, plus `'Auto'` (default) |
| `quickToolbarSettings.showOnRightClick` | Not available |
| `iframeSettings`, `inlineMode`, `fileManagerSettings` | Not available |
| `enterKey`, `shiftEnterKey` | Not available (use `beforeKeyAction` to intercept Enter) |

Unchanged: `value`, `placeholder`, `width`, `height`, `enabled`, `cssClass`, `htmlAttributes`, `locale`, `enableRtl`, `enablePersistence`, `saveInterval`, `undoRedoSteps`, `undoRedoTimer`, `fontFamily`, `fontSize`, `fontColor`, `backgroundColor`, `format`, `tableSettings`, `quickToolbarSettings`, `pasteCleanupSettings`, `codeBlockSettings`.

### Events

| Classic | Modern |
| --- | --- |
| `actionBegin` | `beforeCommandExecute` (`args.command`, `args.value`, `args.source`, `args.cancel`) |
| `actionComplete` | `commandExecuted` (`args.command`, `args.status`, `args.documentChanged`) |
| `change` | `change`, raised after `saveInterval` or on blur, args `value`, `action`, `affectedNodes` |
| `toolbarClick` | `toolbarSettings.itemClicked` |
| `updatedToolbarStatus` | `toolbarSettings.updatedToolbarStatus` |
| `slashMenuItemSelect` | `slashCommandSettings.itemSelect` |
| `imageSelected`, `imageUploading`, `imageUploadSuccess`, `imageUploadFailed`, `imageRemoving`, `beforeImageUpload` | `fileSelected`, `fileUploading`, `fileUploadSuccess`, `fileUploadFailed`, `fileRemoving`, `beforeFileUpload` (shared by image, video, audio) |
| `beforeImageDrop` | `beforeFileDrop` |
| `beforeDialogOpen` / `beforeDialogClose` | Same names (`dialogOpen` / `dialogClose` have no counterpart) |
| `beforeQuickToolbarOpen`, `quickToolbarOpen`, `quickToolbarClose` | Not available |
| `created`, `destroyed`, `focus`, `blur`, `beforePasteCleanup`, `afterPasteCleanup`, `resizeStart`, `resizing`, `resizeStop` | Same names |
| (new) | `selectionChanged`, `beforeKeyAction`, `wordImporting`, `documentExporting`, `beforeSidebarOpen`, `beforeSidebarClose`, `beforeAIPromptSend`, `aiResponseError`, `formatPainterStateChange`, `formatPainted` |

```vue
<template>
  <ejs-richtexteditor-ui :beforeCommandExecute="onBeforeCommandExecute" :commandExecuted="onCommandExecuted"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

// Was: actionBegin
const onBeforeCommandExecute = (args) => {
  if (args.command === 'bold' && args.source === 'keyboard') {
    args.cancel = true;
  }
};

// Was: actionComplete
const onCommandExecuted = (args) => {
  console.log(`${args.command}: ${args.status}`);
};
</script>
```

### Methods

| Classic | Modern |
| --- | --- |
| `executeCommand('bold')` | `commands().bold().apply()` |
| `executeCommand('insertHTML', html)` | `commands().insertContent().content(html).apply()` |
| `executeCommand('createLink', ...)` | `commands().link().url('https://...').text('Link').apply()` |
| `getHtml()`, `getText()` | Same |
| `focusIn()`, `focusOut()` | Same |
| `print()` | `ui.print()` (needs `printExtension`) |
| `showFullScreen()` | `ui.fullScreen?.enter()` (needs `fullScreenExtension`) |
| `showSourceCode()` | `ui.sourceCode?.show()` (needs `sourceCodeExtension`) |
| `getCharCount()` | `ui.counter?.getCharacterCount()` (needs `counterExtension`) |
| `closeDialog(type)` | `closeDialog(type)` |

All modern methods are called on `editor.value.ej2Instances`.

### Features That Work Differently

- Each formatting tool, media type and tool is an extension: load the extension and add its toolbar item.
- Iframe mode, inline (toolbar-less floating) mode, the Markdown editor mode and the File Manager are not part of the modern editor. Use `valueFormat: 'markdown'` for Markdown content.

---

## Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| Editor renders without styles | Theme not imported | Add the `@import` to `src/style.css` |
| Cannot resolve the theme `index.css` | Wrong path or theme not installed | `npm install @syncfusion/ej2-tailwind3-theme`; path must end in `styles/richtexteditor-ui/index.css` |
| `Failed to resolve component: ejs-richtexteditor-ui` | Component not imported | Import `RichTextEditorUIComponent as EjsRichtexteditorUi` in `<script setup>` |
| A toolbar item is missing; console says "toolbar item ... was ignored" | Its extension is not loaded | Add the extension (or `standardExtension`) to `extensions` |
| HTML `value` shows as raw text / nothing | `valueFormat` defaults to `'json'` | Set `valueFormat="html"` |
| Changing `extensions` at runtime has no effect | `extensions` is read once at creation | Decide the list up front, or re-create the component with `v-if` / a new `:key` |
| Popups (emoji picker) unstyled | Theme imported in a scoped style block | Import the theme in the global `src/style.css` |
| Lists/headings unstyled with Tailwind | Tailwind Preflight resets | Restore the styles inside the editor's `cssClass` |

---

## Next Steps

After basic setup:

1. **Customize Toolbar** — See [references/toolbar.md](toolbar.md) for advanced toolbar configuration
2. **Add Text Formatting** — See [references/formatting.md](formatting.md) for inline and block formatting
3. **Handle Media** — See [references/image.md](image.md) and [references/table.md](table.md)
4. **Connect Events** — See [references/editor-events.md](editor-events.md)
5. **Use Keyboard Shortcuts** — See [references/formatting.md](formatting.md) keyboard section
6. **Implement Slash Commands** — See [references/features.md](features.md)

---

## API Reference

### ValueFormat

Allowed value formats.

- `'html'`: value is an HTML string.
- `'json'`: value is an `EditorDocument` object.
- `'markdown'`: value is a Markdown string (needs `markdownExtension`).

