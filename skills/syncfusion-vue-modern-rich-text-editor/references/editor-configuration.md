# Editor Configuration: Interaction, Undo/Redo, Dialogs, Sidebar, Keyboard, Accessibility, Globalization

Editor-wide behavior settings of the Vue Modern Rich Text Editor (`RichTextEditorUIComponent`, template tag `ejs-richtexteditor-ui`): typing behavior, history, where dialogs and the sidebar render, keyboard shortcuts, accessibility, localization and right-to-left layout.

## Table of Contents
- [Interaction Settings](#interaction-settings)
- [Undo and Redo](#undo-and-redo)
- [Dialog Settings](#dialog-settings)
- [Sidebar Settings](#sidebar-settings)
- [Keyboard Shortcuts (keyBindings)](#keyboard-shortcuts-keybindings)
- [beforeKeyAction (Enter, Backspace, Delete)](#beforekeyaction-enter-backspace-delete)
- [Accessibility](#accessibility)
- [Localization (locale, L10n.load)](#localization-locale-l10nload)
- [Right-to-Left (enableRtl)](#right-to-left-enablertl)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)

All imports come from `@syncfusion/ej2-vue-richtexteditor-ui` unless noted (`L10n` comes from `@syncfusion/ej2-base`). Examples use `<script setup>` and import the component as `EjsRichtexteditorUi`. Define settings objects in the script (not as inline template literals) and bind them with `:prop="value"`.

---

## Interaction Settings

`interactionSettings` (`InteractionSettingsModel`) changes editing behavior only, never the saved content format. No extension required.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enableAutoFormat` | `boolean` | `true` | Markdown-style typing shortcuts at the start of a block become formatting: `# ` / `## ` heading, `> ` quote, `- ` bulleted list, `1. ` numbered list, three backticks code block |
| `enableTabKeyIndent` | `boolean` | `true` | Tab at the start of a supported block indents it, Shift+Tab outdents, Tab mid-block inserts tab spacing. `false`: Tab moves focus out of the editor |

```vue
<template>
  <ejs-richtexteditor-ui :interactionSettings="interactionSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

// Plain-typing editor: keep "# " and "- " as literal text, let Tab move focus (form-friendly).
const interactionSettings = { enableAutoFormat: false, enableTabKeyIndent: false };
</script>
```

Notes:
- With `enableTabKeyIndent: false`, Tab at the start of a list item still nests the item, because list indentation uses the `indents` / `outdents` key bindings. To stop that, clear them: `const keyBindings = { indents: '', outdents: '' };`.
- Auto-format runs as the `autoFormat` command (`args.value.rule`), so a single rule can be cancelled in `beforeCommandExecute`.
- Changing `interactionSettings` at runtime makes the editor rebuild: content is kept but the undo history restarts. Avoid toggling it often.

---

## Undo and Redo

Undo/redo is always on; no extension is needed. The `Undo` and `Redo` toolbar items are part of the default toolbar.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `undoRedoSteps` | `number` | `30` | Maximum undo steps kept. The history can briefly exceed the limit; old entries are dropped once a 20-entry overflow is reached |
| `undoRedoTimer` | `number` | `300` | Milliseconds within which compatible adjacent changes are merged into one undo step. Larger value = coarser steps |

| Action | Toolbar item | Default key (`keyBindings` key) | Command builder |
| --- | --- | --- | --- |
| Undo | `Undo` | Ctrl+Z (`undo`) | `commands().undo().apply()` |
| Redo | `Redo` | Ctrl+Shift+Z (`redo`); Ctrl+Y also works by default (see [headless defaults](#additional-default-keys-from-the-headless-editor)) | `commands().redo().apply()` |

```vue
<template>
  <button @click="undo">Undo</button>
  <button @click="redo">Redo</button>
  <ejs-richtexteditor-ui ref="editor" :toolbarSettings="toolbarSettings" :undoRedoSteps="50"
    :undoRedoTimer="500" :keyBindings="keyBindings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);
const toolbarSettings = { items: ['Undo', 'Redo', '|', 'Bold', 'Italic'] };
const keyBindings = { redo: 'ctrl+y' };

const undo = () => { editor.value.ej2Instances.commands().undo().apply(); };
const redo = () => { editor.value.ej2Instances.commands().redo().apply(); };
</script>
```

Notes:
- `undoRedoSteps` and `undoRedoTimer` are read when the editor is created (there is no runtime property handler). To change them, re-create the component with `v-if` or a new `:key`.
- `apply()` returns `Promise<CommandExecutedEventArgs>`; `status` is `'noop'` when there is nothing to undo.
- Undo / redo raise `beforeCommandExecute` / `commandExecuted` with `command: 'undo' | 'redo'`.

---

## Dialog Settings

The editor opens dialogs for links, images, video, audio, tables, table properties, find and replace, paste options and version history. `dialogSettings` (`DialogSettingsModel`) controls where they render. Settings are read each time a dialog opens, so runtime changes apply to the next opening.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `string \| HTMLElement \| null` | `null` | Host of the dialog. `null`: inside the editor. `'body'`: on `document.body`, centered in the viewport. Any CSS selector or element; an unresolved selector falls back to the editor |
| `modalMode` | `ModalMode` enum (`ModalMode.Auto`, `ModalMode.Modal`, `ModalMode.NonModal`) | `ModalMode.Auto` | `ModalMode.Auto`: modal on mobile, non-modal on desktop. `ModalMode.Modal`: always modal with overlay. `ModalMode.NonModal`: never modal. Import `ModalMode` from `@syncfusion/ej2-vue-richtexteditor-ui` |
| `zIndex` | `number` | `1005` | Dialog stacking order; the modal overlay is one level below |

Note: per the source, `target` is honored only when the dialog opens non-modal (`ModalMode.NonModal`, or `ModalMode.Auto` on desktop). A modal dialog is always mounted on `document.body` and `target` is ignored.

```vue
<template>
  <div style="height: 300px; overflow: auto">
    <ejs-richtexteditor-ui :extensions="extensions" :dialogSettings="dialogSettings"
      :beforeDialogOpen="onBeforeDialogOpen"></ejs-richtexteditor-ui>
  </div>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension, ModalMode } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
// Editor inside a small scrolling card: render dialogs on <body> so they are not clipped.
const dialogSettings = { target: 'body', modalMode: ModalMode.NonModal, zIndex: 2000 };
const userCanUpload = false;

const onBeforeDialogOpen = (args) => {
  if (args.source === 'Image' && !userCanUpload) {
    args.cancel = true;
  }
};
</script>
```

### Dialog events

| Event | Args | Notes |
| --- | --- | --- |
| `beforeDialogOpen` | `BeforeDialogOpenEventArgs` (ej2 `BeforeOpenEventArgs` + `source`) | `args.cancel = true` keeps it closed |
| `beforeDialogClose` | `BeforeDialogCloseEventArgs` (ej2 `BeforeCloseEventArgs` + `source`) | `args.cancel = true` keeps it open |

`args.source` values used in the source: `'Link'`, `'Image'`, `'Video'`, `'Audio'`, `'Table'`, `'TableProperties'`, `'FindReplace'`, `'PasteCleanup'`, `'VersionHistory'`.

### Close a dialog from code

```ts
import { DialogType } from '@syncfusion/ej2-vue-richtexteditor-ui';

editor.value.ej2Instances.closeDialog(DialogType.InsertLink);
```

`DialogType` values: `InsertLink`, `InsertImage`, `InsertAudio`, `InsertVideo`, `InsertTable`. Other dialogs (find and replace, paste prompt, version history) cannot be closed through `closeDialog()`.

---

## Sidebar Settings

The sidebar is a panel host beside the content, created by features that open panels: Comments (`commentsExtension`, panel id `'comments'`), Track Changes (`trackChangesExtension`, `'trackChanges'`), Version History (`versionHistoryExtension`, `'versionHistory'`) and AI Assist (`aiAssistExtension`, `'aiAssist'`). Only one panel is visible at a time; the header shows the panel title, a view menu (Sidebar / Floating) and a close button. There is no sidebar extension or toolbar item of its own.

Note: `commentsExtension`, `trackChangesExtension`, `versionHistoryExtension` and `collaborationExtension` are not part of `standardExtension`; `aiAssistExtension` is.

`sidebarSettings` (`SidebarSettingsModel`):

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `position` | `'Left' \| 'Right'` | `'Right'` | Physical side; `'Right'` stays right in RTL |
| `type` | `'Push' \| 'Over' \| 'Floating' \| 'Auto'` (`SidebarMode`) | `'Push'` | Layout (see below) |
| `isOpen` | `boolean` | `false` | Open the sidebar when the first panel is added |
| `width` | `string \| number` | `'360px'` | Sidebar width |
| `minHeight` | `string \| number` | `'360px'` | Minimum content height of an auto-height editor while the sidebar is open |
| `zIndex` | `string \| number` | `1000` | Stacking order; applies when the sidebar overlaps the content (`'Over'`) |
| `dockBreakpoint` | `string \| number` | `'960px'` | `'Auto'` only: editor width at or above which the sidebar docks (`Push`) |
| `overlayBreakpoint` | `string \| number` | `'600px'` | `'Auto'` only: editor width at or above which it is a drawer over the content (`Over`); below it, the drawer keeps the configured width |

| `type` | Layout |
| --- | --- |
| `'Push'` | Docked beside the content; the content narrows |
| `'Over'` | Drawer over the content edge with a shadow; content does not reflow |
| `'Floating'` | Card floating over the content, inset, rounded with shadow |
| `'Auto'` | Chosen from the editor's (not the window's) width using the breakpoints. Events keep reporting `'Auto'` |

### Sidebar events

| Event | Args | Fields |
| --- | --- | --- |
| `beforeSidebarOpen` | `BeforeSidebarOpenEventArgs` | `panelId`, `mode` (`SidebarMode`), `cancel` |
| `beforeSidebarClose` | `BeforeSidebarCloseEventArgs` | `panelId`, `mode`, `cancel` |

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :commentSettings="commentSettings"
    :sidebarSettings="sidebarSettings" :toolbarSettings="toolbarSettings"
    :beforeSidebarOpen="onBeforeSidebarOpen"></ejs-richtexteditor-ui>
</template>

<script setup>
import {
  RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension, commentsExtension
} from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension, commentsExtension];
const commentSettings = { user: { id: 'u1', name: 'Alex' } };
const sidebarSettings = { position: 'Right', type: 'Auto', width: '320px' };
const toolbarSettings = { items: ['Bold', 'Italic', '|', 'AddComment', 'ViewComments'] };

const onBeforeSidebarOpen = (args) => {
  console.log(`Opening ${args.panelId} in ${args.mode} layout`);
  // e.g. block the comments panel on small screens:
  if (args.panelId === 'comments' && window.innerWidth < 480) {
    args.cancel = true;
  }
};
</script>
```

To open/close specific panels from code, use the feature APIs (for example `editor.value.ej2Instances.ui.trackChanges?.showChangesPanel()`, `editor.value.ej2Instances.ui.versionHistory?.showPanel()`); see the collaboration reference.

---

## Keyboard Shortcuts (keyBindings)

`keyBindings` is a component-level input only. Note: there is no `keyBindings` on `toolbarSettings` or any other settings object.

- Type: `EditorKeyBindingMap` = `Partial<Record<EditorKeyBindingAction, string>>`. That type is not exported from the package index; type your object as `RichTextEditorUIModel['keyBindings']`.
- Format: keys joined by `+`, case-insensitive: `'ctrl+shift+k'`, `'alt+b'`, `'tab'`. Modifiers: `ctrl`, `alt`, `shift`, `cmd` / `meta`.
- macOS: `ctrl` is mapped to Cmd automatically; no separate Mac bindings.
- Only the actions you set change; other defaults stay.
- `''` removes a shortcut.
- A shortcut works only when its feature's extension is loaded (for example `table` needs `tableExtension`).
- Read when the editor is created; set it up front.

### Default shortcuts (all valid `keyBindings` keys)

| `keyBindings` key | Default (Windows/Linux) | Action | Extension needed |
| --- | --- | --- | --- |
| `toolbar-focus` | Alt+F10 | Move focus to the toolbar | none |
| `undo` | Ctrl+Z | Undo | none |
| `redo` | Ctrl+Shift+Z | Redo | none |
| `bold` | Ctrl+B | Bold | `boldExtension` (basic) |
| `italic` | Ctrl+I | Italic | `italicExtension` (basic) |
| `underline` | Ctrl+U | Underline | `underlineExtension` (basic) |
| `strikethrough` | Ctrl+Shift+S | Strikethrough | `strikeThroughExtension` (basic) |
| `subscript` | Ctrl+= | Subscript | `subscriptExtension` |
| `superscript` | Ctrl+Shift+= | Superscript | `superscriptExtension` |
| `inlinecode` | Ctrl+E | Inline code | `inlineCodeExtension` (basic) |
| `uppercase` | Ctrl+Shift+U | Uppercase | `toUpperCaseExtension` |
| `lowercase` | Ctrl+Shift+L | Lowercase | `toLowerCaseExtension` |
| `clear-format` | Ctrl+Shift+R | Clear formatting | `clearFormatExtension` |
| `ordered-list` | Ctrl+Shift+O | Numbered list | `listExtension` (basic) |
| `unordered-list` | Ctrl+Alt+O | Bulleted list | `listExtension` (basic) |
| `checklist` | Ctrl+Shift+7 | Checklist | `checklistExtension` |
| `indents` | Tab | Indent | list / `indentOutdentExtension` |
| `outdents` | Shift+Tab | Outdent | list / `indentOutdentExtension` |
| `code-block` | Ctrl+Shift+B | Code block | `codeBlockExtension` |
| `link` | Ctrl+K | Insert / edit link | `linkExtension` (basic) |
| `image` | Ctrl+Shift+I | Insert image | `imageExtension` |
| `video` | Ctrl+Alt+V | Insert video | `videoExtension` |
| `audio` | Ctrl+Shift+A | Insert audio | `audioExtension` |
| `table` | Ctrl+Shift+E | Insert table | `tableExtension` |
| `comment` | Ctrl+Alt+M | Add comment | `commentsExtension` |
| `track-changes` | Ctrl+Shift+Y | Toggle track changes | `trackChangesExtension` |
| `source-code` | Ctrl+Shift+H | Source code view | `sourceCodeExtension` |
| `full-screen` | Ctrl+Shift+F | Full screen | `fullScreenExtension` |
| `find` | Ctrl+F | Find | `findReplaceExtension` |
| `replace` | Ctrl+H | Find and replace | `findReplaceExtension` |

### Fixed keys (not configurable through keyBindings)

| Keys | Action |
| --- | --- |
| Esc | Leave full screen; close dialogs and popups |
| Ctrl+Shift+V | Paste as plain text (with `pasteCleanupExtension`) |
| Alt+Shift+C / Alt+Shift+V | Copy / apply formatting (format painter) |
| Alt+C / Alt+W / Alt+L | Match case / whole word / find in selection (inside the find dialog) |
| Enter / Shift+Enter, Up / Down | Next / previous match (inside the find dialog) |

### Additional default keys from the headless editor

The underlying headless editor registers its own default keys for some actions (source: `src/extensions/define.ts`, `HEADLESS_DEFAULT_SHORTCUTS`). They are active in addition to the defaults above until you set that action in `keyBindings`, which removes the headless key:

| Action | Extra default key |
| --- | --- |
| `redo` | Ctrl+Y |
| `strikethrough` | Ctrl+Shift+X |
| `subscript` | Ctrl+, |
| `superscript` | Ctrl+. |
| `clear-format` | Ctrl+\ |
| `code-block` | Ctrl+Alt+C |
| `inlinecode` | Ctrl+` |
| `unordered-list` / `ordered-list` | Ctrl+Shift+8 / Ctrl+Shift+9 |

### Change and remove shortcuts

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :keyBindings="keyBindings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
const keyBindings = {
  bold: 'alt+b',
  redo: 'ctrl+y',
  link: 'ctrl+shift+k',
  strikethrough: '',        // removed (also removes the headless Ctrl+Shift+X)
  find: '',                 // let the browser's Ctrl+F work
  replace: ''
};
</script>
```

Toolbar tooltips show each item's current shortcut.

Duplicate bindings: if two formatting / insert actions resolve to the same key (for example `bold: 'ctrl+i'` while `italic` keeps Ctrl+I), the editor throws `Duplicate editor key binding detected for "<action>"`. When you move a key, move or clear the action that already owns it.

### Intercept shortcut commands

Shortcut-triggered commands go through `beforeCommandExecute` with `args.source === 'keyboard'`:

```ts
const onBeforeCommandExecute = (args) => {
  if (args.source === 'keyboard' && args.command === 'underline') {
    args.cancel = true;   // allow underline from the toolbar only
  }
};
```

Bind it with `:beforeCommandExecute="onBeforeCommandExecute"`.

---

## beforeKeyAction (Enter, Backspace, Delete)

`beforeKeyAction` fires before the editor handles Enter, Backspace or Delete. Set `cancel = true` to block the editor's handling.

| Field | Type |
| --- | --- |
| `name` | `'beforeKeyAction'` |
| `key` | `'Enter' \| 'Backspace' \| 'Delete'` |
| `originalEvent` | `KeyboardEvent` |
| `cancel` | `boolean` |

```vue
<template>
  <ejs-richtexteditor-ui :beforeKeyAction="onBeforeKeyAction"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const emit = defineEmits(['submitted']);

// Single-line editor: Enter submits instead of creating a new paragraph.
const onBeforeKeyAction = (args) => {
  if (args.key === 'Enter' && !args.originalEvent.shiftKey) {
    args.cancel = true;
    emit('submitted');
  }
};
</script>
```

Note: `BeforeKeyActionEventArgs` is defined in `src/common/command-catalog.ts`, which is re-exported from the package index.

---

## Accessibility

Built in:
- The host element gets `role="application"` and a default `aria-label` of "Rich Text Editor".
- Toolbar items have accessible names from their localized tooltips; toggle items report pressed state.
- Dialogs have the dialog role and a label. Checklist checkboxes report checked state.
- Live regions announce results (for example find-and-replace match counts).
- Keyboard: Alt+F10 moves focus to the toolbar; dialogs, dropdowns, quick toolbars, slash menu, emoji picker and sidebar panels work with arrow keys, Tab, Enter and Esc. The version-history list supports arrows, Home, End, Enter, F2 (rename), Delete and Shift+F10 (menu).

Give each editor a meaningful accessible name with `htmlAttributes` (applied to the host element):

```ts
const htmlAttributes = { 'aria-label': 'Article body' };
```

```html
<ejs-richtexteditor-ui :htmlAttributes="htmlAttributes" placeholder="Write the article body"></ejs-richtexteditor-ui>
```

Checklist for accessible apps:
- Provide `aria-label` (or a visible label plus `aria-labelledby`) per editor, especially with several editors on a page.
- Keep `enableTabKeyIndent: true` only when users expect Tab to indent; in forms where Tab must move focus, set it to `false` (see [Interaction Settings](#interaction-settings)).
- Ask authors to fill image alternative text (the `AltText` item of the image quick toolbar).
- Do not remove `toolbar-focus` (Alt+F10) unless you provide another way to reach the toolbar.

---

## Localization (locale, L10n.load)

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `locale` | `string` | `'en-US'` | Culture used for toolbar tooltips, dialog labels, buttons and messages. Can change at runtime (toolbar and quick toolbars update) |

Load translations with `L10n.load` from `@syncfusion/ej2-base` under the namespace key `'richtexteditor-ui'` (the component's module name), then set `locale`. Untranslated keys fall back to English.

```vue
<template>
  <ejs-richtexteditor-ui locale="de-DE" :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';
import { L10n } from '@syncfusion/ej2-base';

// Call once at module load, before the editor is created.
L10n.load({
    'de-DE': {
        'richtexteditor-ui': {
            undo: 'Rückgängig',
            redo: 'Wiederholen',
            bold: 'Fett',
            italic: 'Kursiv',
            underline: 'Unterstrichen',
            strikethrough: 'Durchgestrichen',
            dialogInsert: 'Einfügen',
            dialogCancel: 'Abbrechen',
            countWords: 'Wörter',
            countCharacters: 'Zeichen'
        }
    }
});

const toolbarSettings = {
  items: ['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', 'Strikethrough']
};
</script>
```

### Where the keys are defined

- The English defaults live in the object `RICH_TEXT_EDITOR_LOCALE` in `src/base/service/locale.ts` (returned by `Locale.getDefaultLocale()`). It is internal: not exported from the package index, so copy key names from it (or from the `richtexteditor-ui` section of the Syncfusion `ej2-locale` repository); do not import it.
- Slash command, mention and table strings are in `defaultLocale` (`src/richtexteditor-ui/model/default-locale.ts`, exported), under the same `'richtexteditor-ui'` namespace.
- The emoji picker uses its own namespace, `'emojipicker'`.

Representative key groups (names exactly as in the source):

| Area | Keys |
| --- | --- |
| Toolbar | `undo`, `redo`, `bold`, `italic`, `underline`, `strikethrough`, `subscript`, `superscript`, `uppercase`, `lowercase`, `horizontalline`, `inlineCode`, `formats`, `fontSize`, `lineHeight`, `fontColor`, `backgroundColor`, `fontName`, `bulletList`, `numberedList`, `checklist`, `alignment`, `blockquote`, `codeBlock`, `callout`, `link`, `image`, `table`, `clearFormat`, `formatPainter`, `indent`, `outdent`, `sourceCode`, `print`, `import`, `export`, `fullScreen`, `exitFullScreen`, `findReplace`, `emojiPicker` |
| Headings / blocks | `heading1`-`heading4`, `paragraph`, `collapsible`, `calloutInfo`, `calloutSuccess`, `calloutWarning`, `calloutError`, `calloutNote` |
| Dialog buttons | `dialogInsert`, `dialogCancel`, `dialogUpdate` |
| Links | `linkWebUrl`, `linkText`, `linkTooltipLabel`, `linkHeader`, `linkOpenInNewWindow`, `openLink`, `editLink`, `removeLink`, `copyLink`, `protocolNotAllowed` |
| Images / media | `insertImage`, `replaceImage`, `altText`, `imageCaption`, `imageUploadMessage`, `browse`, `insertVideo`, `insertAudio` |
| Tables | `insertTable`, `tableRows`, `tableColumns`, `tableProperties`, `tableCellProperties`, `delete` |
| Import / export | `importWord`, `importHTML`, `importMarkdown`, `exportWord`, `exportPdf`, `exportHTML`, `exportMarkdown`, `serviceUrlMissingImport`, `serviceUrlMissingExport` |
| Paste | `pasteCleanupPrompt`, `pasteCleanupPromptMessage`, `pasteCleanupKeepFormat`, `pasteCleanupCleanFormat`, `pasteCleanupPlainText`, `pasteCleanupOk`, `pasteCleanupCancel` |
| Counter / resize | `countWords`, `countCharacters`, `resizeHandle` |
| Find and replace | `findReplaceFindLabel`, `findReplaceFindPlaceholder`, `findReplaceReplaceLabel`, `findReplaceReplacePlaceholder`, `findReplaceMatchCase`, `findReplaceWholeWord`, `findReplaceInSelection`, `findReplaceReplace`, `findReplaceReplaceAll`, `findReplaceNoResults`, `findReplaceMatchPosition`, `findReplaceFind`, `findReplacePrevious`, `findReplaceNext`, `findReplaceCounter` (`{0}` of `{1}`), `findReplaceMatchesFound`, `findReplaceOneMatchFound`, `findReplaceNoMatches`, `findReplaceReplaced`, `findReplaceReplacedOne` |
| Sidebar | `sidebar`, `sidebarClose`, `sidebarView`, `sidebarViewSidebar`, `sidebarViewFloating` |
| Slash menu (`defaultLocale`) | `slashCommandItem<Name>Text` / `slashCommandItem<Name>Description` for `HeadingOne`-`HeadingFour`, `Paragraph`, `CollapsibleParagraph`, `CollapsibleHeadingOne`-`CollapsibleHeadingFour`, `Blockquote`, `CalloutInfo`, `CalloutWarning`, `CalloutError`, `CalloutSuccess`, `CalloutNote`, `OrderedList`, `UnorderedList`, `Checklist`, `Code`, `Table`, `Link`, `Image`; emoji entry: `slashEmoji`, `slashEmojiDescription`; `mentionNoRecords` |
| Emoji / mention | `emojiPickerTooltip`, `specialCharacters`, `emojiSuggestions`, `emojiNoResults`, `mentionAriaLabel` (contains `{0}`), `mentionPopupLabel` |
| Lists / line height / quote | `numberFormatList`, `bulletFormatList`, `quote`, `lineHeightDefault` |
| Collapsible | `collapsibleParagraph`, `collapsibleHeading1`-`collapsibleHeading4` |
| Code block | `codeBlockCopiedToClipboard`, `codeBlockCopyFailed` |
| Link dialog / quick toolbar | `linkurl`, `textPlaceholder`, `protocolHttp`, `protocolHttps`, `protocolMailto`, `protocolTel`, `quickToolbarOpenLink`, `quickToolbarCopyLink`, `quickToolbarEditLink`, `quickToolbarRemoveLink`, `linkCopiedToClipboard`, `linkCopyFailed` |
| Image | `imageDeviceUploadMessage`, `alternativeText`, `wrapText`, `changeSize`, `imageWidth`, `imageHeight` |
| Video / audio | `videoCaption`, `videoChangeSize`, `videoPlaybackSettings`, `videoControls`, `videoAutoplay`, `videoLoop`, `videoMuted`; `audioCaption`, `audioPlaybackSettings`, `audioAutoplay`, `audioLoop`, `audioMuted` |
| Table toolbar / properties | `align`, `header`, `tableColumnHeader`, `headerRow`, `headerColumn`, `tableCellVerticalAlign`, `tableCellHorizontalAlign`, `tableWidth`, `tableBackgroundColor`, `cellPadding`, `cellSpacing`, `tableBorderLabel`, `tableBorderWidth`, `tableBorderStyle`, `tableBorderColor`, `tableSelectStyle`, `mixedValues`, `tableStyles`, `tableStylesDashedBorders`, `tableStylesAlternateRows` |
| Table merge / split | `tableMergeCells`, `mergeCellUp`, `mergeCellRight`, `mergeCellDown`, `mergeCellLeft`, `horizontalSplit`, `verticalSplit` |
| Table cell properties | `cellPropsWidth`, `cellPropsHeight`, `cellPropsPadding`, `cellPropsBackground`, `cellPropsHorizontalAlign`, `cellPropsVerticalAlign`, `cellPropsBorder`, `cellPropsBorderWidth`, `cellPropsBorderStyle`, `cellPropsBorderColor`, `cellPropsMixed`, `cellPropsSelectStyle`, `cellPropsAuto`, `cellPropsAlignTop`, `cellPropsAlignMiddle`, `cellPropsAlignBottom` |
| Import / export messages | `htmlImportUnsupportedExtension`, `htmlImportEmptyContent`, `htmlImportReadFailed`, `htmlImportUnavailable`, `htmlExportUnavailable`, `markdownImportUnsupportedExtension`, `markdownImportEmptyContent`, `markdownImportReadFailed`, `markdownImportUnavailable`, `markdownExportUnavailable` |
| Source code | `sourceCodeJsonAriaLabel`, `sourceCodeHtmlAriaLabel`, `sourceCodeMarkdownAriaLabel`, `sourceCodeJsonSyntaxError` (`{0}` line, `{1}` column, `{2}` message), `sourceCodeInvalid` (`{0}`), `sourceCodeContentRemoved` |
| Track changes | `trackChanges`, `trackChangesToggle`, `acceptAllChanges`, `discardAllChanges`, `acceptSelectedChanges`, `discardSelectedChanges`, `viewChanges`, `changesPanelTitle` (`{0}`), `noPendingChanges`, `acceptChange`, `discardChange`, `trackChangesMoreOptions`; descriptions `tcInsert`, `tcRemove`, `tcReplace`, `tcWith`, `tcOn`, `tcSetFormat`, `tcRemoveFormat`, `tcSetAttribute`, `tcChangeType`, `tcInsertBlock`, `tcRemoveBlock`, `tcSplit`, `tcMerge`; panel text `tcToday`, `tcYesterday`, `tcUnknownAuthor`, `tcConflict`, `tcPending`, `tcAccepted`, `tcDiscarded`, `tcTrackingOn`, `tcTrackingOff` |
| Version history: panel and dialogs | `versionHistory`, `versionSave`, `versionHistoryPanelTitle`, `versionSaveCurrent`, `versionOpenHistory`, `versionSaveDialogTitle`, `versionNamePlaceholder`, `versionCancel`, `versionRename`, `versionRestoreThis`, `versionRestore`, `versionMoreOptions`, `versionShowHistory`, `versionHideHistory`, `versionBackToEdit`, `versionDelete`, `versionDeleteTitle`, `versionDeleteNamed` (`{0}`), `versionDeleteUnnamed` (`{0}`), `versionDeletedToast`, `versionFilter`, `versionFilterAll`, `versionFilterNamed`, `versionLoadMore`, `versionRetry`, `versionNewFrom` (`{0}`) |
| Version history: labels and sections | `versionAutoBadge`, `versionAutoBadgeTooltip`, `versionPendingBadge`, `versionPendingTooltip`, `versionSectionToday`, `versionSectionYesterday`, `versionSectionThisWeek`, `versionSectionLastWeek`, `versionSectionThisMonth`, `versionSectionLastMonth`, `versionChangeCounter` (`{0}`, `{1}`), `versionPrevChange`, `versionNextChange`, `versionSavedBy` (`{0}`), `versionDefaultTitle`, `versionRestoredTitle`, `versionBackupNamed` (`{0}`), `versionBackupDated` (`{0}`) |
| Version history: status messages | `versionLoading`, `versionEmpty`, `versionNotConfigured`, `versionSharedStorageRequired`, `versionLoadError`, `versionBackgroundError`, `versionNoChanges`, `versionRestored`, `versionUndo`, `versionRestoreConflict`, `versionSchemaMismatch`, `versionDeletedNotice`, `versionUnavailable`, `versionPending`, `versionTrackingActive`, `versionPendingChangesTitle`, `versionPendingChangesMessage`, `versionReadOnly`, `versionDenied`, `versionSourceViewActive`, `versionSaveDisabledInView` |
| Comments | `comments`, `addComment`, `commentPlaceholder`, `viewComments`, `replyPlaceholder`, `commentReply`, `commentEdit`, `commentResolve`, `commentReopen`, `commentDelete`, `commentHideReplies`, `commentViewReplies`, `commentReplies`, `commentSend`, `commentCancel`, `commentSave`, `commentClose`, `commentFilter`, `commentFilterStatus`, `commentFilterOpen`, `commentFilterResolved`, `commentNoComments`, `commentLoadError`, `commentResolvedLabel`, `commentMoreOptions`, `commentEdited`, `commentOrphaned`, `commentBlockHeading`, `commentBlockListItem`, `commentLinkPlaceholder`, `commentFormatToolbar` |
| Comments: time, count and dictation | `commentJustNow`, `commentMinutesAgo` (`{0}`), `commentHoursAgo` (`{0}`), `commentDaysAgo` (`{0}`), `commentCount` (`{0}`), `commentCountOne`, `commentSpeech`, `commentSpeechStop`, `commentSpeechListening`, `commentSpeechError` |
| AI Assist: chat and history | `aiAssist`, `aiPromptPlaceholder`, `aiQuickActions`, `aiChat`, `aiNewChat`, `aiHistory`, `aiSkillsConnectors`, `aiManageSkillsConnectors`, `aiHistorySearch`, `aiHistoryEmpty`, `aiHistoryNoMatch`, `aiDeleteChat`, `aiRenameChat`, `aiToday`, `aiYesterday`, `aiPrevious7Days`, `aiOlder`, `aiBack`, `aiMessageCount` (`{0}`), `aiMessageCountOne`, `aiSavedInBrowser`, `aiClearAll`, `aiClearAllTitle`, `aiClearAllContent`, `aiCancel`, `aiWelcome`, `aiDisclaimer`, `aiAskAI`, `aiChatCommands` |
| AI Assist: response actions and suggestions | `aiInsert`, `aiReplace`, `aiCopy`, `aiRegenerate`, `aiReadAloud`, `aiSuggestSummarize`, `aiSuggestTranslate`, `aiSuggestAnalyze`, `aiSuggestTasks` |
| AI Assist: quick actions | `aiSummarize`, `aiExplain`, `aiActionItems`, `aiSuggestTitle`, `aiImproveWriting`, `aiContinueWriting`, `aiFixGrammar`, `aiAdjustLength`, `aiMakeShorter`, `aiMakeLonger`, `aiChangeTone`, `aiToneProfessional`, `aiToneCasual`, `aiToneFriendly`, `aiToneConfident`, `aiTranslate`, `aiLanguageEnglish`, `aiLanguageFrench`, `aiLanguageGerman`, `aiLanguageSpanish`, `aiLanguageJapanese`, `aiLanguageHindi` |
| Collaboration | `collaborators`, `collaboratorUnnamed`, `collaboratorsOverflow` (`{0}`) |

Some keys contain placeholders such as `{0}` (for example `lineHeightCustom`, `findReplaceMatchPosition`); keep them in translations.

---

## Right-to-Left (enableRtl)

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enableRtl` | `boolean` | `false` | Flips the editor layout, toolbar and content direction for Arabic, Hebrew, etc. Can change at runtime |

```html
<ejs-richtexteditor-ui :enableRtl="true" locale="ar"></ejs-richtexteditor-ui>
```

`sidebarSettings.position` is physical: `'Right'` stays on the right in RTL. Load the `'ar'` translations with `L10n.load` as shown above; `locale="ar"` alone does not translate anything.

---

## Common Use Cases

- **Comment box inside a form**: `:interactionSettings="interactionSettings"` with `{ enableAutoFormat: false, enableTabKeyIndent: false }` so Tab moves to the next field and `# ` stays literal.
- **Word-like shortcuts**: `keyBindings = { redo: 'ctrl+y', 'clear-format': 'ctrl+space' }` (ensure no other action already uses the key).
- **Browser find instead of editor find**: `keyBindings = { find: '', replace: '' }` or don't load `findReplaceExtension`.
- **Editor inside a modal / scroll container**: `dialogSettings = { target: 'body', zIndex: 3000 }` with a `zIndex` above your modal's.
- **Always-modal dialogs on desktop**: `dialogSettings = { modalMode: ModalMode.Modal }`.
- **Restrict media insertion by role**: cancel `beforeDialogOpen` when `args.source` is `'Image'`, `'Video'` or `'Audio'`, and hide those toolbar items.
- **Responsive comments panel**: `sidebarSettings = { type: 'Auto', dockBreakpoint: '1100px' }`.
- **Coarser undo**: `:undoRedoTimer="1000"`; **longer history**: `:undoRedoSteps="100"`.
- **Multi-language app**: call `L10n.load` for every culture at startup, switch `locale` from a `ref()` (runtime change is supported).

---

## Pitfalls and Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| `keyBindings` on `toolbarSettings` has no effect / TS error | `keyBindings` exists only on the component |
| Error `Duplicate editor key binding detected` | Two actions share one key; move or clear (`''`) the other action |
| A shortcut does nothing | Its extension is not loaded, the editor is read-only/disabled, or focus is outside the editor |
| Ctrl+Y still redoes after setting `undo` only | Headless default Ctrl+Y belongs to `redo`; set `redo` in `keyBindings` to remove it |
| Tab still nests list items with `enableTabKeyIndent: false` | Lists use `indents` / `outdents`; clear them in `keyBindings` |
| Undo history lost after changing `interactionSettings` | Expected: the editor rebuilds on that change |
| Changing `undoRedoSteps` / `undoRedoTimer` / `keyBindings` at runtime does nothing | Read at creation; re-create the component with `v-if` or a new `:key` |
| Dialog clipped inside a small editor | `dialogSettings.target = 'body'` (non-modal) or `modalMode: ModalMode.Modal` |
| `dialogSettings.target` ignored | The dialog is modal (`ModalMode.Modal`, or `ModalMode.Auto` on mobile); modal dialogs always mount on `body` |
| `closeDialog()` does not close find/replace | Only `DialogType` insert dialogs are supported |
| Sidebar never appears | No feature that opens a panel is loaded (comments, track changes, version history, AI Assist) |
| Translations do not show | Wrong namespace: use `'richtexteditor-ui'` (not `'richtexteditor'`); call `L10n.load` before the editor is created; `locale` must match the culture key exactly |
| Emoji picker stays English | It uses the `'emojipicker'` namespace |
