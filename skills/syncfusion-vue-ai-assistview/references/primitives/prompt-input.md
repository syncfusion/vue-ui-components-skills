# Prompt Input Primitive

`PromptInputPrimitive` is a standalone prompt box with attachments, context items, toolbar items, dictation, send and stop. The application owns `status` and the sent messages.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `value` | `string` | `''` | Prompt text. |
| `placeholder` | `string` | `''` | Placeholder. |
| `mode` | `PromptInputMode` | `Auto` | Input mode. |
| `minRows` / `maxRows` | `number` | `1` / `8` | Auto-grow range. |
| `maxLength` | `number` | `null` | Maximum characters. |
| `showCounter` | `boolean` | `true` | Character counter. |
| `ariaLabel` | `string` | `''` | Accessible label. |
| `status` | `PromptInputStatus` | `Ready` | Status (busy shows Stop). |
| `errorText` | `string` | `''` | Error message. |
| `showStop` | `boolean` | `true` | Shows Stop while busy. |
| `submitOnEnter` | `boolean` | `true` | Enter sends. |
| `clearOnSend` / `trimOnSend` | `boolean` | `true` | Clear / trim on send. |
| `allowEmptySend` | `boolean` | `false` | Send with no text. |
| `payloadData` | `Object` | `null` | Extra payload data. |
| `allowAttachments` | `boolean` | `true` | Attachments. |
| `allowedTypes` | `string` | `''` | Allowed file types. |
| `maxAttachments` | `number` | `10` | Maximum files. |
| `maxFileSize` | `number` | `20971520` | Bytes (20 MB). |
| `dropTarget` | `string` | `Self` | Drop area. |
| `showDropzone` | `boolean` | `false` | Drop zone. |
| `allowDictation` | `boolean` | `true` | Dictation. |
| `disabled` / `readonly` | `boolean` | `false` | State. |
| `attachIconCss`, `micIconCss`, `sendIconCss`, `stopIconCss`, `removeIconCss`, `dropIconCss`, `fileIconCss` | `string` / map | `''` / `null` | Icons. |

Collections: `attachments` (`id`, `name`, `type`, `size`, `status` default `Ready`, `progress`, `url`, `previewUrl`, `errorText`, `data`), `contextItems` (`id`, `kind`, `label`, `value`, `iconCss`, `removable` true, `persistent` false), `toolbarItems` (`id`, `text`, `iconCss`, `tooltip`, `align` `Start`/`End`, `toggle`, `pressed`, `disabled`), `dictationSettings` (`lang`, `provider`).

Templates: `headerTemplate`, `footerTemplate`, `toolsTemplate`, `actionsTemplate`, `attachmentTemplate`, `contextItemTemplate`.

## Events

`created`, `valueChange`, `beforeSend` (cancelable, `args.payload`), `beforeStop`, `attachmentAdd`, `attachmentRemove`, `attachmentPreview`, `attachmentRejected`, `contextRemove`, `toolbarItemClick`, `dictationStart`, `dictationEnd`.

## Methods

`send()` (false when canceled), `stop()`, `clear()`, `focusInput()`, `addFiles(files)`, `updateAttachment(id, changes)`, `removeAttachment(id)`, `getPayload()`, `startDictation()`, `stopDictation(insert = true)`, `destroy()`.

## Usage

```vue
<template>
  <div ref="prompt"></div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { PromptInputPrimitive } from '@syncfusion/ej2-vue-interactive-chat';

const prompt = ref(null);
let promptInput = null;

onMounted(() => {
  promptInput = new PromptInputPrimitive({
    placeholder: 'Ask about this quarter\'s numbers',
    maxAttachments: 5,
    maxLength: 400,
    toolbarItems: [{ id: 'web', text: 'Search', iconCss: 'e-icons e-search', toggle: true }],
    beforeSend: (args) => console.log(args.payload.text)
  });
  promptInput.appendTo(prompt.value);
});

onBeforeUnmount(() => promptInput.destroy());
</script>

<style>
@import '@syncfusion/ej2-tailwind3-theme/styles/primitives/index.css';
</style>
```

## Default Behavior, Edge Cases, Best Practices

- Enter sends; text is trimmed and cleared on send.
- The control never changes `status`; set it yourself. Rejected files raise `attachmentRejected`.
- Cancel `beforeSend` to validate or redact; use `updateAttachment` for upload progress; always `destroy()` on unmount.

Back to [SKILL.md](../../SKILL.md).
