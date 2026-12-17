# Editor Events Reference

This reference covers all events emitted by the Modern Rich Text Editor component, including change, focus, blur, command lifecycle events, and toolbar status updates.

## Table of Contents

- [Overview](#overview)
- [Lifecycle Events](#lifecycle-events)
- [Focus & Blur Events](#focus--blur-events)
- [Change Event](#change-event)
- [Command Events](#command-events)
- [Event Pattern Examples](#event-pattern-examples)
- [Cancel a command](#cancel-a-command)
- [Event Summary](#event-summary)
- [Settings-Level Events](#settings-level-events)
- [Image Upload Events](#image-upload-events)
- [API Reference](#api-reference)

---

## Overview

The Modern Rich Text Editor emits various events to notify your application about user interactions, state changes, and content modifications. All events are wired through component bindings and fire based on user actions or programmatic calls.

---

## Lifecycle Events

### created

The `created` event fires after the Rich Text Editor UI component has been successfully initialized and rendered. Use this event to perform setup tasks that depend on the editor instance or its rendered DOM elements.

```html
<template>
  <div>
    <ejs-richtexteditor-ui :created="onCreated"></ejs-richtexteditor-ui>
    <p id="event-log" style="margin-top: 15px;">Status: Waiting for editor to be created...</p>
  </div>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const onCreated = () => {
  const logElement = document.getElementById('event-log');
  if (logElement) {
    const timestamp = new Date().toLocaleTimeString();
    logElement.innerText = `[created event]: Editor initialized successfully at ${timestamp}.`;
  }
};
</script>
```

**Use cases:**
- Load initial content or apply defaults
- Initialize third-party libraries that depend on the editor
- Set up event listeners for custom interactions
- Focus the editor programmatically

### destroyed

The `destroyed` event fires when the Rich Text Editor component is destroyed and removed from the application. Use this event to perform cleanup tasks such as releasing resources, removing event handlers, or resetting related state.

```html
<template>
  <div>
    <ejs-richtexteditor-ui ref="rteObj" :destroyed="onDestroyed">
      <p>The Rich Text Editor component is initialized. Click the <strong>Destroy</strong> button to dispose of the component and trigger the <code>destroyed</code> event.</p>
    </ejs-richtexteditor-ui>
    <button id="destroy-btn" class="e-btn" style="margin-top: 15px;" @click="destroyEditor">Destroy Editor</button>
    <p id="event-log" style="margin-top: 10px;">Status: Editor is active. Click the button to destroy.</p>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const rteObj = ref(null);

const destroyEditor = () => {
  rteObj.value.destroy();
};

const onDestroyed = () => {
  const logElement = document.getElementById('event-log');
  if (logElement) {
    logElement.innerText = '[destroyed event]: Editor component has been successfully destroyed.';
  }
};
</script>
```

**Use cases:**
- Clean up external resources or subscriptions
- Save draft data before editor is removed
- Trigger post-destruction workflows
- Cancel pending uploads or API calls

---

## Focus & Blur Events

### focus

The `focus` event fires when the editor receives focus, either through user interaction (clicking inside the editor) or a method call (`focusIn()`). Its event arguments identify the event source.

```html
<template>
  <div>
    <ejs-richtexteditor-ui :focus="onFocus" :blur="onBlur"></ejs-richtexteditor-ui>
    <p id="event-log" style="margin-top: 15px;">Click inside the editor to trigger the focus event.</p>
  </div>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const onFocus = () => {
  const logElement = document.getElementById('event-log');
  if (logElement) {
    logElement.innerText = '[focus event]: Editor focused and ready for input.';
  }
};

const onBlur = () => {
  const logElement = document.getElementById('event-log');
  if (logElement) {
    logElement.innerText = '[blur event]: Editor lost focus. Click inside the editor to focus again.';
  }
};
</script>
```

**Use cases:**
- Track whether the editor is active
- Show/hide secondary UI when editor is focused
- Validate content when focus is lost
- Update autosave or sync state

### blur

The `blur` event fires when the editor loses focus, either through user interaction (clicking outside) or a method call (`focusOut()`).

```html
<template>
  <div>
    <ejs-richtexteditor-ui :blur="onBlur"></ejs-richtexteditor-ui>
    <p id="event-log" style="margin-top: 15px;">Click outside the editor to trigger the blur event.</p>
  </div>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const onBlur = () => {
  const logElement = document.getElementById('event-log');
  if (logElement) {
    logElement.innerText = '[blur event]: Editor lost focus. Saving draft...';
  }
};
</script>
```

**Use cases:**
- Save draft content when the user leaves the editor
- Validate or process content
- Hide focus-dependent UI elements
- Update external state or notifications

---

## Change Event

### change

The `change` event fires `saveInterval` milliseconds (default `10000`) after the latest edit, or when the editor loses focus. It reports content changes such as text inserted, deleted, moved, replaced, or formatted. Its event arguments provide the current value, the action type, and the affected nodes.

```html
<template>
  <div>
    <ejs-richtexteditor-ui ref="editor" :change="onChange"></ejs-richtexteditor-ui>
    <div class="event-log" style="margin-top: 15px;">
      <p id="event-log">Action: None</p>
      <p id="affected-node">Affected Element: None</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);

const onChange = (args) => {
  const logElement = document.getElementById('event-log');
  const nodeElement = document.getElementById('affected-node');
  if (logElement && nodeElement) {
    logElement.innerText = `Action: ${args.action || 'Modified'}`;
    if (args.affectedNodes && args.affectedNodes.length > 0) {
      const primaryNode = args.affectedNodes[0];
      nodeElement.innerText = `Affected Element: <${primaryNode.type}>`;
    } else {
      nodeElement.innerText = 'Affected Element: None';
    }
  }
};
</script>
```

**Event Arguments:**

| Property | Type | Description |
| --- | --- | --- |
| `name` | `string` | Event name (`'change'`) |
| `value` | `string \| EditorDocument` | Current value in the configured `valueFormat` |
| `action` | `DocumentChangeAction` | `'Insertion'`, `'Deletion'`, `'Moved'`, `'Replaced'`, `'Update'` or `'Unknown'` |
| `affectedNodes` | `EditorNode[]` | Editor model nodes touched by the change (read `node.type`) |

**Use cases:**
- Track every content change for autosave
- Monitor changes for validation or compliance
- Update UI based on content state (e.g., disable publish button if empty)
- Implement collaborative editing (send changes to server)
- Detect specific types of modifications (insertions vs. deletions)

---

## Command Events

### beforeCommandExecute

The `beforeCommandExecute` event fires once **before** every command runs, whatever started it (toolbar, quick toolbar, keyboard shortcut, slash command, context menu, sidebar, dialog, the `commands()` API or a markdown-style input rule). Set `args.cancel = true` to stop the command.

```html
<template>
  <div>
    <ejs-richtexteditor-ui :beforeCommandExecute="onBeforeCommandExecute"></ejs-richtexteditor-ui>
    <button id="clear-btn" class="e-btn" style="margin-top: 15px;" @click="clearLogs">Clear Log</button>
    <div id="log-container" style="margin-top: 15px; padding: 10px; border: 1px solid #ddd; min-height: 50px; max-height: 200px; overflow-y: auto;">
      <div id="empty-message" style="color: #999; font-style: italic;">No events captured yet. Try typing or formatting some text...</div>
    </div>
  </div>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const onBeforeCommandExecute = (args) => {
  const logContainer = document.getElementById('log-container');
  const emptyMessage = document.getElementById('empty-message');
  if (!logContainer) { return; }
  
  if (emptyMessage) {
    emptyMessage.style.display = 'none';
  }
  
  const logEntry = document.createElement('div');
  logEntry.style.fontSize = '12px';
  logEntry.style.marginBottom = '5px';
  logEntry.innerText = `[beforeCommandExecute] ${new Date().toLocaleTimeString()} - Command: ${args.command} (${args.source})`;
  logContainer.appendChild(logEntry);
};

const clearLogs = () => {
  const logContainer = document.getElementById('log-container');
  const emptyMessage = document.getElementById('empty-message');
  if (logContainer) {
    logContainer.innerHTML = '';
    if (emptyMessage) {
      emptyMessage.style.display = 'block';
    }
  }
};
</script>
```

**Use cases:**
- Log all editor actions for debugging or audit trails
- Prevent or cancel certain actions based on permissions
- Apply default settings before an action executes
- Show loading indicators for long-running operations
- Track undo/redo operations

### commandExecuted

The `commandExecuted` event fires once **after** every command that ran, with the outcome in `args.status` (`'success'`, `'noop'`, `'cancelled'`, `'aborted'` or `'failed'`) and `args.documentChanged`. It does not fire for a command cancelled in `beforeCommandExecute`.

```html
<template>
  <div>
    <ejs-richtexteditor-ui
      ref="editor"
      :commandExecuted="onCommandExecuted">
    </ejs-richtexteditor-ui>
    <div id="status" style="margin-top: 15px; padding: 10px; background-color: #f0f0f0;">
      Status: Ready
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);

const onCommandExecuted = (args) => {
  const statusElement = document.getElementById('status');
  if (statusElement) {
    const actionName = args.command || 'Unknown';
    statusElement.innerText = `Status: ${actionName} (${args.status}) at ${new Date().toLocaleTimeString()}`;
  }
};
</script>
```

**Use cases:**
- Hide loading indicators after action completes
- Update UI state after formatting or content changes
- Save content after modifications
- Track operation performance metrics
- Trigger post-action notifications or confirmations

---

## Event Pattern Examples

### Complete Event Handling Example

```html
<template>
  <div>
    <ejs-richtexteditor-ui
      ref="editor"
      :created="onCreated"
      :focus="onFocus"
      :blur="onBlur"
      :change="onChange"
      :beforeCommandExecute="onBeforeCommandExecute"
      :commandExecuted="onCommandExecuted">
    </ejs-richtexteditor-ui>
    <div style="margin-top: 20px; padding: 15px; background-color: #f9f9f9; border: 1px solid #ddd;">
      <h4>Event Log</h4>
      <div id="eventLog" style="height: 300px; overflow-y: auto; font-size: 12px; font-family: monospace;"></div>
      <button @click="clearEventLog" style="margin-top: 10px;">Clear Log</button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);
const eventLog = ref([]);

const addLog = (event, details) => {
  const timestamp = new Date().toLocaleTimeString();
  const logEntry = `[${timestamp}] ${event}: ${details}`;
  eventLog.value.unshift(logEntry);
  updateLogDisplay();
};

const updateLogDisplay = () => {
  const logElement = document.getElementById('eventLog');
  if (logElement) {
    logElement.innerHTML = eventLog.value.map(entry => 
      `<div style="padding: 2px 0;">${entry}</div>`
    ).join('');
  }
};

const onCreated = () => {
  addLog('created', 'Editor initialized');
};

const onFocus = () => {
  addLog('focus', 'Editor gained focus');
};

const onBlur = () => {
  addLog('blur', 'Editor lost focus');
};

const onChange = (args) => {
  addLog('change', `Action: ${args.action || 'Modified'}`);
};

const onBeforeCommandExecute = (args) => {
  addLog('beforeCommandExecute', `Starting: ${args.command}`);
};

const onCommandExecuted = (args) => {
  addLog('commandExecuted', `${args.command}: ${args.status}`);
};

const clearEventLog = () => {
  eventLog.value = [];
  updateLogDisplay();
};
</script>
```

### Autosave Implementation

```html
<template>
  <div>
    <ejs-richtexteditor-ui
      ref="editor"
      :change="onChange"
      :blur="onBlur">
    </ejs-richtexteditor-ui>
    <p id="saveStatus" style="margin-top: 10px; color: #999;">Content saved</p>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);
let autosaveTimeout = null;

const onChange = () => {
  // Debounce autosave: wait 2 seconds after the last change
  clearTimeout(autosaveTimeout);
  const statusElement = document.getElementById('saveStatus');
  if (statusElement) {
    statusElement.innerText = 'Saving...';
    statusElement.style.color = '#ff9800';
  }

  autosaveTimeout = setTimeout(() => {
    saveContent();
  }, 2000);
};

const onBlur = () => {
  // Save immediately when editor loses focus
  clearTimeout(autosaveTimeout);
  saveContent();
};

const saveContent = async () => {
  const content = editor.value.ej2Instances.getHtml();
  try {
    await fetch('/api/save-content', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ content })
    });
    
    const statusElement = document.getElementById('saveStatus');
    if (statusElement) {
      statusElement.innerText = 'Content saved';
      statusElement.style.color = '#4caf50';
    }
  } catch (error) {
    const statusElement = document.getElementById('saveStatus');
    if (statusElement) {
      statusElement.innerText = 'Error saving content';
      statusElement.style.color = '#f44336';
    }
  }
};
</script>
```

### Cancel a command

Set `args.cancel = true` synchronously in `beforeCommandExecute` to stop a command. Only editor-handled commands such as `print`, import/export, `showSourceCode`, `enterFullScreen`, `restoreVersion` and `insertAIContent` also allow changing `args.value` or returning a promise.

```vue
<template>
  <ejs-richtexteditor-ui :beforeCommandExecute="onBefore"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const onBefore = (args) => {
  if (args.command === 'bold' && args.source === 'keyboard') {
    args.cancel = true; // stop Ctrl+B only; the toolbar button still works
  }
};
</script>
```

---

## Event Summary

| Event | Raised when | Bound as |
| --- | --- | --- |
| `change` | `saveInterval` ms after the last edit, or on blur | `:change` |
| `created` | The component is initialized and rendered | `:created` |
| `destroyed` | The component is destroyed and removed | `:destroyed` |
| `focus` | Focus enters the editor (editable area or toolbar) | `:focus` |
| `blur` | Focus leaves the editor | `:blur` |
| `beforeCommandExecute` | Before every command runs (cancelable) | `:beforeCommandExecute` |
| `commandExecuted` | After every command that ran | `:commandExecuted` |

Other component-level events (`selectionChanged`, `beforeKeyAction`, dialog, popup, upload, paste cleanup, resize, sidebar, AI and format painter events) are also bound as props.

## Settings-Level Events

These events live inside a settings object bound as a prop (for example `:toolbarSettings="toolbarSettings"`), not as top-level props.

| Settings | Event | Purpose |
| --- | --- | --- |
| `toolbarSettings` | `itemClicked` | Fires for every main-toolbar click, built-in and custom. Branch on `args.item.id` to handle custom items. |
| `toolbarSettings` | `updatedToolbarStatus` | Fires after the toolbar syncs its visual state with the current selection. |
| `slashCommandSettings` | `itemSelect` | Fires when the user picks an item from the slash-command popup. |

## Image Upload Events

| Event | Purpose |
| --- | --- |
| `fileUploading` | Access the current request and set a request header before the upload is sent. |
| `fileUploadSuccess` | Handle the server response after a successful upload. |
| `beforeFileUpload`, `fileUploadFailed`, `fileRemoving` | Cancel an upload, handle a failure, or keep an uploaded image from being removed. |

---

## API Reference

### BeforeCommandExecuteEventArgs

Fields: `name`, `commandId`, `command`, `value` (writable for workflow commands only), `source` (`'toolbar' | 'quickToolbar' | 'keyboard' | 'slashCommand' | 'contextMenu' | 'sidebar' | 'dialog' | 'api' | 'inputRule'`), `isInteracted`, `originalEvent?`, `context?`, `cancel`.

### CommandExecutedEventArgs

Fields: `name`, `commandId`, `command`, `value`, `source`, `isInteracted`, `status` (`'success' | 'noop' | 'cancelled' | 'aborted' | 'failed'`), `documentChanged`, `reason?`, `context?`.

### ChangeEventArgs

Arguments of `change`. Fields: `name` (`'change'`), `value` (`string | EditorDocument`, in the configured `valueFormat`), `action` and `affectedNodes`.

`action` is a `DocumentChangeAction`:

- `'Insertion'`: content was added (typing, paste, insert command).
- `'Deletion'`: content was removed (backspace, delete, remove command).
- `'Moved'`: content was relocated (drag and drop, reorder).
- `'Replaced'`: content was swapped (find and replace, transform).
- `'Update'`: attributes or formatting changed without a structural change (heading level, text color).
- `'Unknown'`: the transaction is too complex to categorize; inspect `affectedNodes`.

`affectedNodes` holds the editor nodes touched by the transaction: new nodes and their ancestors for `'Insertion'`, the nodes that existed before for `'Deletion'`, the relocated nodes for `'Moved'`, old and new nodes for `'Replaced'`, and the mutated nodes for `'Update'`.

### UpdatedToolbarStatusEventArgs

Arguments of `toolbarSettings.updatedToolbarStatus`: `activeMarks`, `blockFormats`, `styles` (snapshots at the current selection).

### Toolbar itemClicked arguments

`item?` (normalized item: `id`, `source`, `controlType`, `command?`, `toolbarItem`, `shortcut?`, `value?`) and `event?` (the originating DOM event).

### Dialog and popup event arguments

`beforeDialogOpen`, `beforeDialogClose`, `beforePopupOpen` and `beforePopupClose` arguments each add a `source` string (for example `'Link'`, `'Image'`, `'Table'`) naming the editor feature, so one handler can branch on `args.source`. Each also has `cancel`; the close variants add `closedBy`, `isInteracted`, `preventFocus`, `event`, `container`, `element` and `target`.

### DialogType

The dialog types the editor uses: `InsertImage`, `InsertAudio`, `InsertVideo`, `InsertLink` and `InsertTable`.
