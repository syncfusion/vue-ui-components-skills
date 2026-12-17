# Insert an Emoji into a Text Area in Vue Emoji Picker

## Table of Contents

- [How the insert pattern works](#how-the-insert-pattern-works)
- [Complete example](#complete-example)
- [Content editable elements](#content-editable-elements)

---

## How the insert pattern works

The Emoji Picker does not insert the selected item by itself. The application decides where the item goes, in the `select` event. The following steps insert the selected emoji at the caret position of a text area.

1. Store the caret position when the text area loses the focus. The focus moves to the popup when it opens, so the caret position must be saved first.
2. In the `select` event, insert `args.item.value` at the stored position with the `setRangeText` method of the text area.
3. Bind the `focusOnClose` property to `false`. In the `close` event, move the focus back to the text area, so the user can keep typing.

---

## Complete example

The following component is a message box with an Emoji Picker next to it. The text area types are checked by TypeScript. The `EmojiSelectEventArgs` type is a type-only import.

```vue
<template>
  <div id="container">
    <div class="editor-row">
        <textarea id="message" ref="message" placeholder="Type a message" @blur="onBlur"></textarea>
        <ejs-emojipicker @select="onSelect" @close="onClose" :focusOnClose="false"></ejs-emojipicker>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";
import type { EmojiSelectEventArgs } from "@syncfusion/ej2-vue-emoji-picker";

const message = ref<HTMLTextAreaElement | null>(null);
let start = 0;
let end = 0;

// Stores the caret position before the focus moves to the popup.
const onBlur = (): void => {
    const textArea = message.value;
    if (!textArea) {
        return;
    }
    start = textArea.selectionStart;
    end = textArea.selectionEnd;
};

// Inserts the selected emoji at the stored caret position.
const onSelect = (args: EmojiSelectEventArgs): void => {
    const textArea = message.value;
    if (!textArea) {
        return;
    }
    textArea.setRangeText(args.item.value, start, end, 'end');
    start = end = textArea.selectionStart;
};

// Moves the focus back to the text area.
const onClose = (): void => {
    message.value?.focus();
};
</script>

<style>
#container {
  margin: 50px auto;
}

#message {
    width: 320px;
    height: 100px;
    resize: none;
}

.editor-row {
    display: flex;
    gap: 8px;
    align-items: flex-start;
}
</style>
```

> The `setRangeText` method is available on `HTMLTextAreaElement`. It replaces the text between `start` and `end` with the new text. The last argument `'end'` moves the caret after the inserted text.

---

## Content editable elements

For a `contenteditable` element, store the selection `Range` instead of the caret position. Insert a text node that holds the emoji into the stored range.

---

## See also

- [Events](events.md)
- [Popup](popup.md)
- [Methods](methods.md)
