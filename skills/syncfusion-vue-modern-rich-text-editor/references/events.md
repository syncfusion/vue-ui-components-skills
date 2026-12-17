# Events

Every public event of the Vue Modern Rich Text Editor (`ejs-richtexteditor-ui`), its argument type, every argument field, whether it can be cancelled, and when it fires. Component-level events are bound as props such as `:change="onChange"`. Settings-level events are functions inside a settings object bound as a prop (for example `toolbarSettings.itemClicked`).

> Command hooks are `beforeCommandExecute` / `commandExecuted`; uploads use `beforeFileUpload` / `fileUploading` / `fileUploadSuccess` / `fileUploadFailed` / `fileRemoving` for image, video and audio alike (branch on `args.source`).

## Table of Contents
- [Wiring events in Vue](#wiring-events-in-vue)
- [Quick reference](#quick-reference)
- [Command lifecycle: beforeCommandExecute and commandExecuted](#command-lifecycle-beforecommandexecute-and-commandexecuted)
- [Command names reported in the event args](#command-names-reported-in-the-event-args)
- [beforeKeyAction](#beforekeyaction)
- [Lifecycle events: created, destroyed](#lifecycle-events-created-destroyed)
- [Focus events: focus, blur](#focus-events-focus-blur)
- [Content events: change, selectionChanged](#content-events-change-selectionchanged)
- [Dialog events](#dialog-events)
- [File upload events](#file-upload-events)
- [Paste cleanup events](#paste-cleanup-events)
- [Import and export events](#import-and-export-events)
- [Resize events](#resize-events)
- [Sidebar events](#sidebar-events)
- [AI Assist events](#ai-assist-events)
- [Format painter events](#format-painter-events)
- [Settings-level events](#settings-level-events)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

---

## Wiring events in Vue

The Vue package `@syncfusion/ej2-vue-richtexteditor-ui` re-exports `@syncfusion/ej2-richtexteditor-ui`, so extensions and models come from it. The examples use plain JavaScript, so the event-arg type names in this file are for reference (the shape of `args`); in a TypeScript project import them from the same package.

```vue
<template>
  <ejs-richtexteditor-ui ref="editor" :extensions="extensions" valueFormat="html"
    :beforeCommandExecute="onBefore"
    :commandExecuted="onExecuted"
    :change="onChange"></ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);
const extensions = [standardExtension];
const saved = ref('');

// args: BeforeCommandExecuteEventArgs
const onBefore = (args) => {
  if (args.command === 'bold' && args.source === 'keyboard') {
    args.cancel = true;                     // stop Ctrl+B only
  }
};
// args: CommandExecutedEventArgs
const onExecuted = (args) => {
  console.log(args.command, args.status, args.documentChanged);
};
// args: ChangeEventArgs
const onChange = (args) => {
  saved.value = args.value;                 // valueFormat 'html' -> string
};
</script>
```

Rules:
- Set an `args` field (`args.cancel = true`, `args.value = ...`) synchronously inside the handler. Only `beforeCommandExecute` for editor-handled (workflow) commands waits for a returned promise (see below).
- Event names are the names in this file and are case-sensitive. Bind them as props (`:change="onChange"`); the handler receives the args object directly.
- Settings-level events live inside the settings object (`const toolbarSettings = { items, itemClicked };`) bound with `:toolbarSettings="toolbarSettings"`. Do not put them on the element.
- Use `editor.value.ej2Instances` (the editor instance) to call methods after `onMounted` or inside `:created`.
- Keep settings objects and extension arrays stable (plain constants in `<script setup>`) so re-renders do not push new objects into the editor.

---

## Quick reference

Component-level events (props on `ejs-richtexteditor-ui`). Cancelable = the args have a `cancel` field the editor honours.

| Event | Args type | Cancelable | Fires |
|---|---|---|---|
| `created` | `Object` | No | Editor rendered and ready |
| `destroyed` | `Object` | No | After `destroy()` / unmount cleanup |
| `focus` | `FocusEventArgs` | No | Focus enters editable area or toolbar |
| `blur` | `BlurEventArgs` | No | Focus leaves the editor shell |
| `beforeCommandExecute` | `BeforeCommandExecuteEventArgs` | Yes | Before every command, from any source |
| `commandExecuted` | `CommandExecutedEventArgs` | No | After every command that ran (not after a cancelled one) |
| `beforeKeyAction` | `BeforeKeyActionEventArgs` | Yes | Before Enter, Backspace or Delete is handled |
| `change` | `ChangeEventArgs` | No | `saveInterval` ms after the last edit, or on blur |
| `selectionChanged` | `SelectionChangedEventArgs` | No | Every selection update, including caret moves |
| `beforeDialogOpen` | `BeforeDialogOpenEventArgs` | Yes | Before an editor dialog opens |
| `beforeDialogClose` | `BeforeDialogCloseEventArgs` | Yes | Before an editor dialog closes |
| `fileSelected` | `FileSelectedEventArgs` | Yes (Uploader args) | Files picked in an image / video / audio dialog |
| `beforeFileUpload` | `BeforeFileUploadEventArgs` | Yes | Before a file is posted to `uploadUrl` |
| `fileUploading` | `FileUploadingEventArgs` | Yes | Just before the upload request is sent |
| `fileUploadSuccess` | `FileUploadSuccessEventArgs` | No | Server accepted the file |
| `fileUploadFailed` | `FileUploadFailedEventArgs` | No | Validation, configuration or server failure |
| `fileRemoving` | `FileRemovingEventArgs` | Yes | Before an uploaded file is removed (Blob revoke or `removeUrl` POST) |
| `beforeFileDrop` | `BeforeFileDropEventArgs` | Declared | Declared on the component, not raised by the current source (see Note) |
| `wordImporting` | `FileUploadingEventArgs` | Yes | Word file is uploading for import |
| `documentExporting` | `ExportingEventArgs` | No | Before a Word / PDF export request is sent |
| `beforePasteCleanup` | `PasteCleanupArgs` | No (replace `value`) | Before pasted content is cleaned |
| `afterPasteCleanup` | `PasteCleanupArgs` | No (replace `value`) | After cleanup, before insertion |
| `resizeStart` | `ResizeStartEventArgs` | Yes | Resize of the editor, an image or a video starts |
| `resizing` | `ResizingEventArgs` | No | Continuously while resizing |
| `resizeStop` | `ResizeStopEventArgs` | No | Resize finished |
| `beforeSidebarOpen` | `BeforeSidebarOpenEventArgs` | Yes | Before the sidebar opens |
| `beforeSidebarClose` | `BeforeSidebarCloseEventArgs` | Yes | Before the sidebar closes |
| `beforeAIPromptSend` | `AIPromptSendEventArgs` | Yes | Before an AI prompt is sent |
| `aiResponseError` | `AIResponseErrorEventArgs` | No | An AI response failed |
| `formatPainterStateChange` | `FormatPainterStateChangeEventArgs` | No | Format painter mode changes |
| `formatPainted` | `FormatPaintedEventArgs` | No | After a copied format was applied (attempted) |

Settings-level events:

| Settings | Event | Args type | Cancelable | Extension |
|---|---|---|---|---|
| `toolbarSettings` | `itemClicked` | `ToolbarItemClickedEventArgs` (not exported, infer from `ToolbarSettingsModel`) | No | any |
| `toolbarSettings` | `updatedToolbarStatus` | `UpdatedToolbarStatusEventArgs` | No | any |
| `slashCommandSettings` | `itemSelect` | `SlashCommandItemSelectArgs` | Yes | `slashCommandExtension` |
| `emojiSettings` | `itemSelect` | `EmojiItemSelectEventArgs` | Yes | `emojiExtension` |
| `codeBlockSettings` | `languageChange` | `CodeBlockLanguageChangeEventArgs` | No | `codeBlockExtension` |
| `mentionSettings` | `filtering`, `mentionSelecting`, `mentionInserted`, `mentionClick` | `MentionFilteringEventArgs`, `MentionSelectingEventArgs`, `MentionInsertedEventArgs`, `MentionClickEventArgs` | `filtering`, `mentionSelecting` | `mentionExtension` |
| `commentSettings` | `commentChange`, `beforeCommentDelete`, `commentSyncStateChange` | `CommentChangeEventArgs`, `BeforeCommentDeleteEventArgs`, `CommentSyncStateChangeEventArgs` | `beforeCommentDelete` | `commentsExtension` |
| `trackChangesSettings` | `changeRecorded`, `changeResolving`, `changeResolved` | `TrackChangeRecordedEventArgs`, `TrackChangeResolvingEventArgs`, `TrackChangeResolvedEventArgs` | `changeResolving` | `trackChangesExtension` |
| `versionHistorySettings` | `created`, `restoring`, `restored`, `updated`, `deleted`, `operationFailed` | `VersionCreatedEventArgs`, `VersionRestoringEventArgs`, `VersionRestoredEventArgs`, `VersionUpdatedEventArgs`, `VersionDeletedEventArgs`, `VersionOperationFailedEventArgs` | `restoring` | `versionHistoryExtension` |

---

## Command lifecycle: beforeCommandExecute and commandExecuted

Every editor action (toolbar, quick toolbar, keyboard shortcut, slash command, context menu, sidebar, dialog, `commands()` API, markdown-style input rule) runs through one command pipeline and raises:

1. `beforeCommandExecute` once, before the command runs. Set `args.cancel = true` to stop it.
2. `commandExecuted` once, after the command ran, with `status` and `documentChanged`. Not raised for a command cancelled in step 1.

`editor.value.ej2Instances.commands().x().apply()` returns a `Promise<CommandExecutedEventArgs>` with the same fields; it never rejects.

### BeforeCommandExecuteEventArgs

| Field | Type | Writable | Description |
|---|---|---|---|
| `name` | `'beforeCommandExecute'` | No | Event name |
| `commandId` | `string` | No | Unique id (`cmd-<n>`), shared with the matching `commandExecuted` |
| `command` | `CommandName` | No | Command about to run (see the list below). Narrowing on it narrows `value` |
| `value` | `CommandValueMap[command]` | Yes (workflow commands only, see below) | Command payload, for example `{ color: '#ff0000' }` for `fontColor` |
| `source` | `CommandSource` | No | `'toolbar' \| 'quickToolbar' \| 'keyboard' \| 'slashCommand' \| 'contextMenu' \| 'sidebar' \| 'dialog' \| 'api' \| 'inputRule'` |
| `isInteracted` | `boolean` | No | `false` only when `source === 'api'` (the `commands()` API) |
| `originalEvent` | `MouseEvent \| KeyboardEvent` (optional) | No | DOM event that started the command, when there is one |
| `context` | `Object` (optional) | No | Extra read-only data. `deleteComment` / `deleteCommentThread` carry `{ thread, deleteReason: 'user' }` |
| `cancel` | `boolean` | Yes | Set `true` to stop the command |

### CommandExecutedEventArgs

| Field | Type | Description |
|---|---|---|
| `name` | `'commandExecuted'` | Event name |
| `commandId` | `string` | Same id as the matching `beforeCommandExecute` |
| `command` | `CommandName` | Command that ran |
| `value` | `CommandValueMap[command]` | Value the command actually used |
| `source` | `CommandSource` | Where it came from |
| `isInteracted` | `boolean` | `false` for the `commands()` API |
| `status` | `'success' \| 'noop' \| 'cancelled' \| 'aborted' \| 'failed'` | Outcome |
| `documentChanged` | `boolean` | `true` when the document changed during the command |
| `reason` | `string` (optional) | Abort or failure message. `'unknown'` for an unknown command, `'disabled'` when the editor is disabled or read-only |
| `context` | `Object` (optional) | Same as in `beforeCommandExecute` |

### Two kinds of commands

| Kind | Commands | Cancel | Change `args.value` | Async handler (return a promise) |
|---|---|---|---|---|
| Headless-backed (document edits) | bold, lists, headings, link, `imageInsert`, table actions, ... | Yes, synchronously | No effect | Not awaited |
| Workflow (editor-handled) | `print`, `importWord`, `importHtml`, `importMarkdown`, `exportWord`, `exportPdf`, `exportHtml`, `exportMarkdown`, `showSourceCode`, `hideSourceCode`, `enterFullScreen`, `exitFullScreen`, `restoreVersion`, `insertAIContent`, and `table` (opens the Insert Table dialog) | Yes | Yes | Yes, the pipeline waits for it |

Status rules (from `src/controller/command-pipeline.ts`):
- `cancelled`: the `commands()` promise resolves with it, but no `commandExecuted` is raised.
- `noop`: the command ran but did not change anything (or no underlying command started; then no event is raised).
- `aborted`: an exception after `beforeCommandExecute` was raised; a paired `commandExecuted` is raised.
- `failed`: unknown/unavailable command (`reason: 'unknown'`), disabled or read-only editor (`reason: 'disabled'`), or a workflow handler error. No event for the first two.
- One user action may run several internal commands; only one `beforeCommandExecute` / `commandExecuted` pair is raised for it.
- Undo history is not affected by the pipeline: one undo step per document command as before.

### Input rules

Markdown-style typing shortcuts (auto-format input rules for marks, headings, quotes, lists and horizontal rules) are reported with `source: 'inputRule'` and the matching command (`bold`, `italic`, `underline`, `strikethrough`, `inlineCode`, `heading1`-`heading4`, `blockQuote`, `bulletList`, `numberedList`, `horizontalRule`); any other rule is reported as `autoFormat` with `value.rule`. Cancelling keeps the typed text. Turn rules off with `interactionSettings: { enableAutoFormat: false }`.

### Example: guard, rewrite and audit commands

```vue
<template>
  <ejs-richtexteditor-ui ref="editor" :extensions="extensions"
    :importExportSettings="importExportSettings"
    :beforeCommandExecute="onBefore"
    :commandExecuted="onExecuted"></ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import {
  RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension, printExtension, importExportExtension
} from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);
const extensions = [standardExtension, printExtension, importExportExtension];
const importExportSettings = {
  exportPDF: { serviceUrl: 'https://example.com/api/export/pdf' }
};

const onBefore = (args) => {
  switch (args.command) {
    case 'imageInsert':
      // Block images inserted from code only.
      if (args.source === 'api') { args.cancel = true; }
      break;
    case 'link':
      if (args.value.operation === 'insert' && args.value.href?.startsWith('javascript:')) {
        args.cancel = true;
      }
      break;
    case 'exportPdf':
      // Workflow command: the value can be changed.
      args.value.fileName = 'report-' + Date.now() + '.pdf';
      break;
    case 'print':
      // Do not print an empty document.
      if (editor.value.ej2Instances.getText().trim() === '') { args.cancel = true; }
      break;
  }
};

const onExecuted = (args) => {
  if (args.documentChanged) {
    console.log(`[${args.commandId}] ${args.command} via ${args.source}: ${args.status}`);
  }
};
</script>
```

### Example: async confirmation for a workflow command

```js
// Template: :beforeCommandExecute="onBefore"
const onBefore = (args) => {
  if (args.command === 'restoreVersion') {
    // The pipeline waits for this promise (workflow commands only).
    return fetch('/api/can-restore').then((r) => r.json()).then((ok) => {
      if (!ok) { args.cancel = true; }
    });
  }
};
```

Do not return a promise to gate a headless-backed command (bold, link, `imageInsert`, ...): the cancel is read synchronously, so set `args.cancel` before returning.

---

## Command names reported in the event args

`CommandName` is the union of every key below. The builder method you call in `commands()` is not always the reported name (for example `commands().fontSize()` reports `setFontSize`); see the mapping table in [methods-and-commands.md](methods-and-commands.md).

| Area | Command names (`args.command`) | `args.value` |
|---|---|---|
| Marks | `bold`, `italic`, `underline`, `strikethrough`, `subscript`, `superscript`, `inlineCode`, `uppercase`, `lowercase` | `undefined` |
| History | `undo`, `redo` | `undefined` |
| Blocks | `paragraph`, `heading1`, `heading2`, `heading3`, `heading4`, `blockQuote`, `horizontalRule`, `indent`, `outdent` | `undefined` |
| Collapsible | `collapsible` | `{ triggerType: 'paragraph' \| 'heading', level?: 1 \| 2 \| 3 \| 4 }` |
| Code block | `codeBlock` | `{ language: string }` |
| | `codeBlockLanguage` | `{ language: string }` (language dropdown of a block) |
| | `codeBlockCopy` | `{}` |
| Callout | `callout` | `{ callout: 'info' \| 'warning' \| 'error' \| 'success' \| 'note' }` |
| Fonts and colors | `fontColor`, `backgroundColor` | `{ color: string }` |
| | `setFontSize` | `{ size: string }` (`''` clears) |
| | `setFontFamily` | `{ family: string }` (`''` clears) |
| | `setLineHeight` | `{ lineHeight: string }` (`'Default'` or `''` clears) |
| Alignment | `setTextAlign` | `{ align: 'left' \| 'center' \| 'right' \| 'justify' }` |
| Lists | `numberedList`, `bulletList` | `{ listType?: ListStyleType, keepMarks?: boolean }` |
| | `setListStyle` | `{ listType: ListStyleType }` |
| | `checklist` | `undefined` (raised by `commands().toggleTaskList()` and the `Checklist` item) |
| Format tools | `clearFormat`, `formatPainter`, `pasteFormat`, `stopFormatPainter`, `clearCopiedFormat` | `undefined` |
| | `copyFormat` | `{ mode?: 'once' \| 'sticky' \| 'none' }` |
| Link | `link` | `{ operation: 'insert' \| 'edit' \| 'remove' \| 'open' \| 'copy', url?, href?, text?, displayText?, title?, target?, rel? }` |
| Content | `insertContent` | `{ content: string \| object }` |
| Table | `table` | `undefined` (opens the Insert Table dialog; workflow) |
| | `insertTable` | `{ rows: number, columns: number, withHeaderRow?: boolean }` |
| | `insertRowBefore`, `insertRowAfter`, `deleteRow`, `insertColumnBefore`, `insertColumnAfter`, `deleteColumn`, `toggleHeaderRow`, `toggleHeaderColumn`, `deleteTable` | `undefined` |
| | `tableCellBackground` | `{ color: string }` |
| | `setTableCellVerticalAlign` | `{ attribute: 'verticalAlign', value: 'top' \| 'middle' \| 'bottom' }` |
| | `setTableCellHorizontalAlign` | `{ attribute, value: 'left' \| 'center' \| 'right' \| 'justify' }` |
| | `toggleTableStyle` | `{ style: 'dashedBorders' \| 'alternateRows' }` |
| | `mergeCells` | `{ direction?: 'top' \| 'right' \| 'bottom' \| 'left' }` |
| | `splitCell` | `{ direction?: 'horizontal' \| 'vertical' }` |
| | `tableCellProperties` | `Record<string, string \| null>` |
| | `setTableProperties` | `{ attributes: { [key: string]: string \| null }, paddingSteps?: string[] }` |
| Image | `imageInsert` | `{ src, alt?, title?, width?, height?, display?: 'inline' \| 'block', attributes? }` |
| | `imageUpdate`, `altText`, `replaceImage` | `{ target?, src?, alt?, title?, width?, height?, display?, attributes? }` |
| | `caption`, `alignImage`, `displayImage`, `inlineImage`, `breakImage`, `wrapTextImage`, `removeImage` | toggles / quick-toolbar actions |
| | `setAlignImage` | `{ attribute: 'alignImage', value: 'left' \| 'center' \| 'right' }` |
| | `setWrapTextImage` | `{ attribute: 'wrapTextImage', value: 'left' \| 'right' }` |
| | `dimensionImage` | `{ width?: number \| null, height?: number \| null }` |
| Video | `videoInsert` | `{ src, sourceType?, title?, display?, width?, height?, controls?, autoplay?, loop?, muted? }` |
| | `videoUpdate`, `replaceVideo` | `{ src?, title? }` |
| | `captionVideo`, `alignVideo`, `displayVideo`, `inlineVideo`, `breakVideo`, `wrapTextVideo`, `removeVideo` | quick-toolbar actions |
| | `setAlignVideo`, `setWrapTextVideo`, `dimensionVideo` | as for image |
| | `playbackVideo` | `{ controls?, autoplay?, loop?, muted?, start?: number \| null }` |
| Audio | `audioInsert` | `{ src, title?, display?: 'block' \| 'inline', autoplay?, loop?, muted? }` |
| | `audioUpdate`, `replaceAudio` | `{ src?, title? }` |
| | `captionAudio`, `alignAudio`, `displayAudio`, `inlineAudio`, `breakAudio`, `wrapTextAudio`, `removeAudio`, `setAlignAudio`, `setWrapTextAudio` | quick-toolbar actions |
| | `playbackAudio` | `{ autoplay?, loop?, muted?, preload?: 'none' \| 'metadata' \| 'auto', start?: number \| null }` |
| Comments | `addComment` | `{ content: { format: 'text' \| 'html', value: string } }` |
| | `replyComment` | `{ threadId, content }` |
| | `editComment` | `{ threadId, messageId, content }` |
| | `deleteComment` | `{ threadId, messageId }` |
| | `deleteCommentThread`, `resolveComment`, `reopenComment` | `{ threadId }` |
| Track changes | `trackChanges`, `enableTrackChanges`, `disableTrackChanges`, `acceptAllTrackedChanges`, `rejectAllTrackedChanges` | `undefined` |
| | `acceptTrackedChanges`, `rejectTrackedChanges` | `{ ids: string[] }` |
| Workflow | `print`, `showSourceCode`, `enterFullScreen`, `exitFullScreen` | `undefined` |
| | `hideSourceCode` | `{ source: string }` |
| | `importWord` | `{ file?: File }` |
| | `importHtml` | `{ file?: File, html?: string }` |
| | `importMarkdown` | `{ file?: File, markdown?: string }` |
| | `exportWord`, `exportPdf`, `exportHtml` | `{ html: string, fileName: string }` |
| | `exportMarkdown` | `{ markdown: string, fileName: string }` |
| | `restoreVersion` | `{ versionId: string }` |
| | `insertAIContent` | `{ content: string, mode: 'Insert' \| 'Replace', messageId: string }` |
| | `autoFormat` | `{ rule: string }` (input rules without a dedicated command) |

Note: to intercept AI content insertion, use `beforeCommandExecute` with `args.command === 'insertAIContent'`.

---

## beforeKeyAction

Fires before the editor handles Enter, Backspace or Delete (not during IME composition). Setting `cancel` makes the editor call `preventDefault`, stop propagation and skip all its own handling of the key.

| Field | Type | Description |
|---|---|---|
| `name` | `'beforeKeyAction'` | Event name |
| `key` | `'Enter' \| 'Backspace' \| 'Delete'` | Pressed key |
| `originalEvent` | `KeyboardEvent` | DOM keyboard event |
| `cancel` | `boolean` | Set `true` to skip all editor handling |

```vue
<template>
  <ejs-richtexteditor-ui ref="editor" valueFormat="html" :beforeKeyAction="onKey"></ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);

// args: BeforeKeyActionEventArgs
const onKey = (args) => {
  // Enter sends, Shift+Enter makes a new paragraph.
  if (args.key === 'Enter' && !args.originalEvent.shiftKey) {
    args.cancel = true;
    sendMessage(editor.value.ej2Instances.getHtml());
    editor.value.ej2Instances.value = '';      // valueFormat 'html'
  }
};
</script>
```

Other shortcuts (Ctrl+B, Ctrl+K, ...) are commands: intercept them in `beforeCommandExecute` with `args.source === 'keyboard'`, or remap them with the `keyBindings` property.

---

## Lifecycle events: created, destroyed

| Event | Args | Fires |
|---|---|---|
| `created` | `Object` | Once, after all modules are initialized and the editor is ready. Safe place to call methods on the instance |
| `destroyed` | `Object` | After all resources are released (`destroy()`) |

```vue
<template>
  <ejs-richtexteditor-ui ref="editor" :created="onCreated" :destroyed="onDestroyed"></ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);
const onCreated = () => { editor.value.ej2Instances.focusIn(); };
const onDestroyed = () => { console.log('editor destroyed'); };
</script>
```

Vue destroys the editor when the component unmounts (`destroyed` then fires); no manual `destroy()` is needed.

---

## Focus events: focus, blur

| Field | Type | Description |
|---|---|---|
| `name` | `'focus'` / `'blur'` | Event name |
| `isInteracted` | `boolean` | Always `false` in the current source; use `source` instead |
| `event` | `FocusEvent` | DOM focus event (an empty object when raised by a method) |
| `source` | `'Event' \| 'Method'` | `'Event'` for user focus changes, `'Method'` for `focusIn()` / `focusOut()` |

`focus` fires when focus enters the editable area or toolbar; `blur` fires when focus leaves the whole editor shell (moving between toolbar and content does not raise it). A pending `change` notification is flushed on blur.

---

## Content events: change, selectionChanged

### change (`ChangeEventArgs`)

Fires `saveInterval` ms (default `10000`) after the latest edit, coalescing edits in that window; blur flushes a pending notification immediately without a duplicate. It is not raised by `save()`.

| Field | Type | Description |
|---|---|---|
| `name` | `'change'` | Event name |
| `value` | `string \| EditorDocument` | Current value in `valueFormat` (HTML string, Markdown string or `EditorDocument` JSON). Same as the editor's `value` at that moment |
| `action` | `DocumentChangeAction` | `'Insertion' \| 'Deletion' \| 'Moved' \| 'Replaced' \| 'Update' \| 'Unknown'` |
| `affectedNodes` | `EditorNode[]` | Headless nodes touched by the change |

### selectionChanged (`SelectionChangedEventArgs`)

Fires for every selection update, including caret-only moves.

| Field | Type | Description |
|---|---|---|
| `name` | `'selectionChanged'` | Event name |
| `from` / `to` | `number` | Flat document offsets of the selection |
| `empty` | `boolean` | Collapsed selection |
| `text` | `string` | Selected text (`''` when collapsed) |
| `selection` | `Selection` | Headless model selection (check its type for node, cell, block, all selections) |
| `docChanged` | `boolean` | The same transaction also changed the document |

```js
// <ejs-richtexteditor-ui :selectionChanged="onSelection">
const onSelection = (args) => {   // SelectionChangedEventArgs
  if (!args.empty) { console.log(`Selected "${args.text}" (${args.from}-${args.to})`); }
};
```

---

## Dialog events

`beforeDialogOpen` (`BeforeDialogOpenEventArgs`) and `beforeDialogClose` (`BeforeDialogCloseEventArgs`) extend the `@syncfusion/ej2-popups` Dialog `BeforeOpenEventArgs` / `BeforeCloseEventArgs` (so they include the Dialog fields such as `cancel` and `element`) plus:

| Field | Type | Description |
|---|---|---|
| `source` | `string` (optional) | Feature that owns the dialog. Values in the source: `'Link'`, `'Image'`, `'Video'`, `'Audio'`, `'Table'`, `'TableProperties'`, `'FindReplace'`, `'VersionHistory'` |
| `cancel` | `boolean` | Set `true` to keep the dialog closed (open) / open (close) |

```js
// <ejs-richtexteditor-ui :beforeDialogOpen="onDialogOpen">
const onDialogOpen = (args) => {   // BeforeDialogOpenEventArgs
  if (args.source === 'Image' && !currentUser.canUpload) { args.cancel = true; }
};
```

Close a dialog from code with `editor.value.ej2Instances.closeDialog(DialogType.InsertImage)` ([methods-and-commands.md](methods-and-commands.md)).

---

## File upload events

Raised for image, video and audio. `args.source` is `'Image'`, `'Video'` or `'Audio'`. The args extend the `@syncfusion/ej2-inputs` Uploader event args.

| Event | Main fields | Cancel effect |
|---|---|---|
| `fileSelected` | `filesData`, `event`, `cancel`, `isModified`, `modifiedFilesData`, `source` (Uploader `SelectedEventArgs`) | Stops the selection (dialog path) |
| `beforeFileUpload` | `filesData`, `customFormData`, `currentRequest`, `cancel`, `source` | Dialog path: no upload. Drop/paste image path: image is kept local (Blob/Base64) with no request |
| `fileUploading` | `fileData`, `customFormData`, `currentRequest`, `cancel`, `source` | Upload aborted |
| `fileUploadSuccess` | `e`, `file` (`name`, `rawFile`, `size`, `status`, `statusCode`, `type`, `fileSource`, ...), `operation: 'upload'`, `response`, `statusText`, `source` | - |
| `fileUploadFailed` | `e`, `file`, `operation`, `response`, `statusText`, `source` (also raised for validation errors: wrong type, `maxFileSize`, missing `imageUrl`) | - |
| `fileRemoving` | `name: 'fileRemoving'`, `src?`, `cancel?`, `source` | Keeps the file: skips `URL.revokeObjectURL` (Blob) and the `removeUrl` POST |
| `beforeFileDrop` | `name: 'beforeFileDrop'`, `files: FileList`, `cancel?`, `source?` | Declared only |

Note: `beforeFileDrop` is declared on the component (`@Event`) but no code in `src` raises it. Use `beforeCommandExecute` with `args.command === 'imageInsert'` to block dropped/pasted images, or validate through `imageSettings.allowedTypes` / `maxFileSize`.

Upload paths:
- Dialog uploads (image, video, audio) use the Syncfusion Uploader: `currentRequest` is an opened `XMLHttpRequest` in `fileUploading`, so `setRequestHeader` works there.
- Dropped/pasted images with `imageSettings.uploadUrl` use the editor's own XHR: `beforeFileUpload` and `fileUploading` are raised before `xhr.open()`. Calling `setRequestHeader` there throws. Use `customFormData` (appended to the multipart body) or guard on `readyState`.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :imageSettings="imageSettings"
    :fileUploading="onUploading"
    :fileUploadSuccess="onSuccess"
    :fileUploadFailed="onFailed"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
const imageSettings = {
  uploadUrl: 'https://example.com/api/images/upload',
  allowedTypes: ['.png'],
  maxFileSize: 2 * 1024 * 1024
};

// args: FileUploadingEventArgs
const onUploading = (args) => {
  args.customFormData = [{ folder: 'articles' }];
  const xhr = args.currentRequest;
  if (xhr && xhr.readyState === XMLHttpRequest.OPENED) {
    xhr.setRequestHeader('Authorization', 'Bearer ' + sessionStorage.getItem('token'));
  }
};
// args: FileUploadSuccessEventArgs
const onSuccess = (args) => { console.log('uploaded', args.file); };
// args: FileUploadFailedEventArgs
const onFailed = (args) => { console.warn(args.source, args.statusText); };
</script>
```

---

## Paste cleanup events

Requires `pasteCleanupExtension` (in `standardExtension`). Both use `PasteCleanupArgs` (`source: 'PasteCleanup'`).

| Field | Type | Available in | Description |
|---|---|---|---|
| `value` | `string` | both | Before: clipboard content. After: content that will be inserted. Assign to replace |
| `pasteSource` | `string` (optional) | after | Origin, such as `word`, `excel`, `googleDocs`, `browser`, `plainText` |
| `mode` | `string` (optional) | both | `keepFormat`, `cleanFormat` or `plainText` |
| `images` | `PastedImageInfo[]` (optional) | after | `{ kind: 'hosted' \| 'local' \| 'unresolved' \| 'rejected', src, action: 'kept' \| 'preview' \| 'uploadQueued' \| 'removed', reason? }` |
| `filesData` | `File[] \| null` (optional) | after | Local image files that will be uploaded or saved |
| `source` | `string` (optional) | both | `'PasteCleanup'` |

```js
// <ejs-richtexteditor-ui :afterPasteCleanup="onAfterPaste">
const onAfterPaste = (args) => {   // PasteCleanupArgs
  args.value = args.value.replace(/<span[^>]*data-tracking[^>]*>.*?<\/span>/g, '');
};
```

There is no `cancel`; to drop a paste, set `args.value = ''`.

---

## Import and export events

Requires `importExportExtension`.

| Event | Args | Fields | Fires |
|---|---|---|---|
| `wordImporting` | `FileUploadingEventArgs` | `fileData`, `customFormData`, `currentRequest`, `cancel`, ... (Uploader `UploadingEventArgs`) | While the Word file uploads to `importExportSettings.importWord.serviceUrl` |
| `documentExporting` | `ExportingEventArgs` | `name: 'documentExporting'`, `exportType: 'Word' \| 'PDF'`, `currentRequest?: { [key: string]: string }[]` (extra HTTP headers), `customFormData?: { [key: string]: Object }[]` (sent as `formData` in the JSON body) | Before the Word/PDF export request is sent |

```js
// <ejs-richtexteditor-ui :documentExporting="onExporting">
const onExporting = (args) => {   // ExportingEventArgs
  args.currentRequest = [{ Authorization: 'Bearer ' + token }];
  args.customFormData = [{ userId: 'u1' }];
};
```

To change the exported HTML or file name, use `beforeCommandExecute` on `exportWord` / `exportPdf` / `exportHtml` (`args.value.html`, `args.value.fileName`) or `exportMarkdown` (`args.value.markdown`).

---

## Resize events

Raised while the editor (requires `resizeExtension`), an image or a video is resized.

| Event | Args | Fields |
|---|---|---|
| `resizeStart` | `ResizeStartEventArgs` | `element: HTMLElement`, `width`, `height`, `cancel` |
| `resizing` | `ResizingEventArgs` | `element`, `width`, `height`, `originalWidth`, `originalHeight` |
| `resizeStop` | `ResizeStopEventArgs` | `element`, `width`, `height`, `originalWidth`, `originalHeight` |

```js
// <ejs-richtexteditor-ui :resizeStart="onResizeStart">
const onResizeStart = (args) => {   // ResizeStartEventArgs
  if (args.element.tagName === 'IMG' && isLocked.value) { args.cancel = true; }
};
```

---

## Sidebar events

| Event | Args | Fields |
|---|---|---|
| `beforeSidebarOpen` | `BeforeSidebarOpenEventArgs` | `panelId: string`, `mode: 'Push' \| 'Over' \| 'Floating' \| 'Auto'`, `cancel` |
| `beforeSidebarClose` | `BeforeSidebarCloseEventArgs` | `panelId`, `mode`, `cancel` |

Built-in panel ids: `'aiAssist'`, `'comments'`, `'trackChanges'`, `'versionHistory'`. Note: the arg interfaces are tagged `@hidden` in source but are exported and used by the UG samples.

---

## AI Assist events

Requires `aiAssistExtension` (in `standardExtension`).

`beforeAIPromptSend` (`AIPromptSendEventArgs`): raised before a prompt from the AI Chat sidebar, a quick action or `executeAIPrompt()` is sent.

| Field | Type | Description |
|---|---|---|
| `prompt` | `string` | Prompt text |
| `context` | `AIPromptContext` | `{ type: 'Selection' \| 'Document' \| 'None', content: string }`. Change `content`, or set `type` to `'None'` to send no editor content |
| `skill` | `string` | Id of the skill used, or `''` |
| `connectors` | `string[]` | Ids of the connectors turned on |
| `quickAction` | `string` | Id of the quick action, or `''` when typed |
| `cancel` | `boolean` | Set `true` to keep the prompt from being sent |

`aiResponseError` (`AIResponseErrorEventArgs`): `messageId`, `prompt`, `error` (message), `code` (provider code such as `rate_limited`).

```js
// <ejs-richtexteditor-ui :beforeAIPromptSend="onPromptSend">
const onPromptSend = (args) => {   // AIPromptSendEventArgs
  // Redact e-mail addresses before they leave the browser.
  args.context.content = args.context.content.replace(/\S+@\S+/g, '[email]');
};
```

AI content insertion is the `insertAIContent` command (cancel or edit `args.value.content` in `beforeCommandExecute`).

---

## Format painter events

Requires `formatPainterExtension` (in `standardExtension`).

| Event | Args | Fields |
|---|---|---|
| `formatPainterStateChange` | `FormatPainterStateChangeEventArgs` | `name`, `previousMode`, `mode` (`'idle' \| 'once' \| 'sticky'`), `hasCopiedFormat: boolean` |
| `formatPainted` | `FormatPaintedEventArgs` | `name`, `ranges: { from, to }[]`, `marks: string[]`, `blockApplied: boolean`, `mode` |

`formatPainted` reports the attempt; a rejected or empty paste can still raise it.

---

## Settings-level events

### toolbarSettings.itemClicked

Args (`ToolbarItemClickedEventArgs`, not exported; infer it from `ToolbarSettingsModel`):

| Field | Type | Description |
|---|---|---|
| `item` | `ToolbarItemModel` (optional) | Normalized item: `id` (built-in name such as `'Bold'`, or a custom item's `id`/`actionId`), `source` (original item), `controlType`, `command?`, `toolbarItem`, `shortcut?`, `value?` |
| `event` | `Event` (optional) | Original click event |
| `dataIndex` | `number` (optional) | Declared; not set by the toolbar |

Fires for every main-toolbar click (built-in and custom items). It is not cancelable; to stop a built-in action use `beforeCommandExecute` with `source === 'toolbar'`.

```vue
<template>
  <ejs-richtexteditor-ui ref="editor" :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);
const toolbarSettings = {
    items: ['Bold', 'Italic', '|',
        { actionId: 'insertSignature', tooltipText: 'Insert signature', prefixIcon: 'e-icons e-signature' }],
    itemClicked: (args) => {
        if (args.item && args.item.id === 'insertSignature') {
            editor.value.ej2Instances.commands().insertContent().content('<p>Best regards,<br>Support</p>').apply();
        }
    }
};
</script>
```

### toolbarSettings.updatedToolbarStatus (`UpdatedToolbarStatusEventArgs`)

Raised after the toolbar state is synchronized with the selection. Use it to drive an external toolbar.

| Field | Shape |
|---|---|
| `name` | `'updatedToolbarStatus'` |
| `activeMarks` | `{ bold, italic, underline, strikethrough, superscript, subscript, inlineCode }` (booleans) |
| `blockFormats` | `{ paragraph, heading: string \| null, codeBlock, blockQuote, orderedList, bulletList, alignLeft, alignCenter, alignRight, alignJustify, calloutInfo, calloutWarning, calloutError, calloutSuccess, calloutNote, checklist }` |
| `styles` | `{ fontColor, backgroundColor, fontSize, fontFamily, lineHeight }` (`string \| null`) |

```vue
<template>
  <button :aria-pressed="boldPressed">Bold</button>
  <ejs-richtexteditor-ui :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const boldPressed = ref(false);
const toolbarSettings = {
  // args: UpdatedToolbarStatusEventArgs
  updatedToolbarStatus: (args) => {
    boldPressed.value = args.activeMarks.bold;
  }
};
</script>
```

### slashCommandSettings.itemSelect (`SlashCommandItemSelectArgs`)

| Field | Type | Description |
|---|---|---|
| `isInteracted` | `boolean` | User interaction |
| `item` | `HTMLLIElement` | Selected list element |
| `itemData` | `ISlashCommandItem` | `{ text, command, iconCss, description?, type }` |
| `originalEvent` | `MouseEvent \| KeyboardEvent \| TouchEvent` | DOM event |
| `cancel` | `boolean` (optional) | Set `true` to prevent the default command |

Custom items run nothing by themselves; handle them here (for example `commands().insertContent()`).

### emojiSettings.itemSelect (`EmojiItemSelectEventArgs`)

`item: EmojiItemModel` (the selected emoji / special character data, for example `item.value`), `cancel: boolean` (prevents insertion and the Recent update; the palette or `:` colon session stays open), plus `name`.

### codeBlockSettings.languageChange (`CodeBlockLanguageChangeEventArgs`)

Raised once after a code block's language changed (dropdown, API, undo/redo). Not cancelable; cancel `codeBlockLanguage` in `beforeCommandExecute` instead.

| Field | Type | Description |
|---|---|---|
| `language` | `string` | New language |
| `previousLanguage` | `string` | Previous language (`null` when none) |
| `code` | `string` | Plain text of the block |
| `codeBlock` | `HTMLElement` | Element wrapping the block (use it for syntax highlighting) |
| `isInteracted` | `boolean` (optional) | `true` for dropdown selection |

### mentionSettings events

| Event | Fields |
|---|---|
| `filtering` (`MentionFilteringEventArgs`) | `text` (query after the mention char), `signal: AbortSignal \| null` (pass to `fetch`), `updateData(dataSource)` (supply results), `cancel?` (keep current suggestions). Debounced by `filteringDelay`; when not handled, `dataSource` is filtered locally |
| `mentionSelecting` (`MentionSelectingEventArgs`) | `itemData`, `id`, `label`, `kind` (editable), `cancel?` |
| `mentionInserted` (`MentionInsertedEventArgs`) | `id`, `label`, `kind`, `origin: 'user'`. Only for local inserts from the popup (not load, paste, undo, remote) |
| `mentionClick` (`MentionClickEventArgs`) | `id`, `label`, `kind`, `element: HTMLElement`, `originalEvent: MouseEvent \| KeyboardEvent` |

```js
// :mentionSettings="mentionSettings"
const mentionSettings = {
  filtering: (args) => {   // MentionFilteringEventArgs
    fetch('/api/users?q=' + encodeURIComponent(args.text), { signal: args.signal ?? undefined })
      .then((r) => r.json())
      .then((users) => args.updateData(users))
      .catch(() => { /* aborted by a newer query */ });
  }
};
```

### commentSettings events

| Event | Fields |
|---|---|
| `commentChange` (`CommentChangeEventArgs`) | `action: CommentAction` (for example `threadCreated`, `replyCreated`, `threadResolved`), `threadId?`, `messageId?`, `threads: readonly StoredThread[]` (newest first), `activeThreadId: string \| null`, `changes: readonly CommentChange[]`, `name?` |
| `beforeCommentDelete` (`BeforeCommentDeleteEventArgs`) | `threadId`, `thread?`, `deleteReason: CommentDeleteReason`, `cancel`, `name?`. Raised only for the orphan policy (`orphanPolicy: 'delete'`); user deletes go through `beforeCommandExecute` (`deleteComment` / `deleteCommentThread`, `args.context.deleteReason === 'user'`) |
| `commentSyncStateChange` (`CommentSyncStateChangeEventArgs`) | `status`, `previousState`, `currentState` (`CommentSyncStatus`), `reason: CommentSyncReason`, `threadId?`, `error?`, `name?` |

### trackChangesSettings events

| Event | Fields |
|---|---|
| `changeRecorded` (`TrackChangeRecordedEventArgs`) | `changes: TrackedChangeView[]`, `author: string`. Local edits only |
| `changeResolving` (`TrackChangeResolvingEventArgs`) | `ids`, `all: boolean`, `action: 'accept' \| 'reject'`, `changes`, `isInteracted`, `cancel` |
| `changeResolved` (`TrackChangeResolvedEventArgs`) | `action`, `resolvedIds`, `failures: { id, reason }[]`, `droppedIds`, `isInteracted` (`false` for peer decisions) |

`TrackedChangeView`: `id`, `type` (`'insert' \| 'delete' \| 'replace' \| 'mark' \| 'attribute' \| 'structure'`), `author` (`{ id, name, color, avatarUrl?, unavailable? }`), `capturedAt`, `description`, `text?`, `originalText?`, `from`, `to`, `canAccept`, `canReject`, `operation`.

### versionHistorySettings events

| Event | Fields |
|---|---|
| `created` (`VersionCreatedEventArgs`) | `version: VersionView`, `origin: 'local' \| 'peer' \| 'storage'`, `isInteracted` |
| `restoring` (`VersionRestoringEventArgs`) | `id`, `version: VersionView \| null`, `isInteracted`, `cancel` |
| `restored` (`VersionRestoredEventArgs`) | `version`, `backup?: VersionView`, `isInteracted` |
| `updated` (`VersionUpdatedEventArgs`) | `version`, `changes: ('name' \| 'pinned')[]`, `origin`, `isInteracted` |
| `deleted` (`VersionDeletedEventArgs`) | `ids`, `reason: 'user' \| 'retention'`, `origin`, `isInteracted` |
| `operationFailed` (`VersionOperationFailedEventArgs`) | `operation` (`'init' \| 'load' \| 'create' \| 'rename' \| 'protect' \| 'delete' \| 'prune' \| 'restore' \| 'import' \| 'export' \| 'view' \| 'autoSnapshot'`), `error: { name, message }`, `willRetry`, `id?` |

`VersionView`: `id`, `name`, `createdAt`, `updatedAt`, `createdBy?`, `source` (`'manual' \| 'auto' \| 'safety' \| 'backup' \| 'import'`), `pinned`, `canRestore`, `canRename`, `pending?`.

Note: `versionHistorySettings.created` is a different event from the component-level `created`.

---

## Common use cases

| Requirement | Event and pattern |
|---|---|
| Autosave every few seconds | `saveInterval: 3000` + `change` handler posts `args.value` |
| Save only when something actually changed | `commandExecuted` with `args.documentChanged` (commands only) or `change` (all edits incl. typing) |
| Disable a shortcut but keep the toolbar button | `beforeCommandExecute`: `args.command === 'bold' && args.source === 'keyboard'` -> cancel |
| Read-only for some features | Cancel by `args.command` in `beforeCommandExecute` (for example `deleteTable`, `removeImage`) |
| Tell user actions from code | `args.isInteracted` (false only for `commands()`), `args.source` |
| Chat input: Enter sends | `beforeKeyAction` with `key === 'Enter'` -> cancel and send |
| Custom export file name | `beforeCommandExecute` on `exportPdf` / `exportWord` / `exportHtml` / `exportMarkdown`: set `args.value.fileName` |
| Auth header on export | `documentExporting`: `args.currentRequest = [{ Authorization: ... }]` |
| Restrict uploads to PNG under 2 MB | `imageSettings.allowedTypes: ['.png']`, `maxFileSize: 2097152`; show the message in `fileUploadFailed` |
| Prevent a dialog | `beforeDialogOpen` with `args.source` -> cancel |
| External formatting bar in sync | `toolbarSettings.updatedToolbarStatus` -> update your own buttons |
| Custom slash item | `slashCommandSettings.itemSelect` on `args.itemData.command` |
| Strip tracking markup on paste | `afterPasteCleanup`: rewrite `args.value` |
| Redact data sent to AI | `beforeAIPromptSend`: edit `args.context.content` |
| Highlight code blocks | `codeBlockSettings.languageChange`: highlight `args.codeBlock` |
| Notify mentioned users | `mentionSettings.mentionInserted` (validate on the server) |

---

## Pitfalls and troubleshooting

- Hook commands with `beforeCommandExecute` / `commandExecuted` and uploads with the `file*` events; an unknown event prop is ignored and never fires.
- Changing `args.value` in `beforeCommandExecute` only works for workflow commands (print, import/export, source code, full screen, `restoreVersion`, `insertAIContent`). For document commands, cancel and run your own `commands()` call instead.
- `commandExecuted` is not raised for cancelled commands; the `commands()` promise still resolves with `status: 'cancelled'`.
- A command whose extension is not loaded does nothing (no event, or `status: 'failed'` / `'noop'`). Check `extensions` first.
- `change` is debounced by `saveInterval` (default 10 s). For immediate value reads call `getHtml()` / `getDocument()` / `getMarkdown()`, or `save()` to sync `value`.
- `focus` / `blur` `isInteracted` is always `false`; use `args.source` (`'Event'` vs `'Method'`).
- For dropped/pasted images (headless XHR path) do not call `currentRequest.setRequestHeader` in `beforeFileUpload` / `fileUploading` without checking `readyState`; use `customFormData`.
- `beforeFileDrop` is declared but never raised by the current source.
- `toolbarSettings.itemClicked` is not cancelable and also fires for built-in items.
- Event names are case-sensitive props (`:change`, not `:Change`). An unknown name silently never fires.
- Settings-level events are not props on the element: put them in the bound settings object (`:toolbarSettings="toolbarSettings"`).
- Use arrow functions for settings callbacks; `this` is not the component in `<script setup>`. Reach the editor through the template ref (`editor.value.ej2Instances`).
- Vue destroys the editor automatically on unmount; no manual `destroy()` is needed. To re-create it (for example to change `extensions`, which are read once at creation), toggle it with `v-if` or change its `:key`.
