# Methods in Vue Emoji Picker

## Table of Contents

- [Method list](#method-list)
- [Call a method from a template ref](#call-a-method-from-a-template-ref)
- [Open and close the popup](#open-and-close-the-popup)
- [Other methods](#other-methods)

---

## Method list

| Method | Description |
|---|---|
| `show` | Opens the popup. |
| `hide` | Closes the popup. |
| `toggle` | Opens the popup when it is closed, and closes it when it is open. |
| `isOpen` | Returns `true` when the popup is open. |
| `focusIn` | Sets the focus to the Emoji Picker. |
| `recordRecent` | Adds an item to the recently used items. See [Recently used emojis](recent-emojis.md). |
| `destroy` | Removes the Emoji Picker and its popup from the page. |

---

## Call a method from a template ref

The Vue docs samples call the Syncfusion methods through `ej2Instances` on the template ref. Type the ref with `InstanceType` of the imported component, and use optional chaining, so the code does not fail before the component is mounted.

Declare the ref with `ref<InstanceType<typeof EjsEmojipicker> | null>(null)` and bind it to the component with `ref="emojiPicker"`. Then call the method on `emojiPicker.value?.ej2Instances`. The full pattern is in the example below.

---

## Open and close the popup

The following example opens, closes, and toggles the popup with the `show`, `hide`, and `toggle` methods.

```vue
<template>
  <div id="container">
    <div class="method-buttons">
        <button class="e-btn" @click="showPopup">Show</button>
        <button class="e-btn" @click="hidePopup">Hide</button>
        <button class="e-btn" @click="togglePopup">Toggle</button>
    </div>
    <ejs-emojipicker ref="emojiPicker"></ejs-emojipicker>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";

const emojiPicker = ref<InstanceType<typeof EjsEmojipicker> | null>(null);

const showPopup = (): void => {
    emojiPicker.value?.ej2Instances.show();
};

const hidePopup = (): void => {
    emojiPicker.value?.ej2Instances.hide();
};

const togglePopup = (): void => {
    emojiPicker.value?.ej2Instances.toggle();
};
</script>

<style>
#container {
  margin: 50px auto;
}

.method-buttons {
    display: flex;
    gap: 8px;
    margin-bottom: 12px;
}
</style>
```

---

## Other methods

- **isOpen:** Call `ej2Instances.isOpen()` to read whether the popup is open. It returns a boolean.
- **focusIn:** Call `ej2Instances.focusIn()` to move the focus to the Emoji Picker, for example after a dialog opens.
- **recordRecent:** Call `ej2Instances.recordRecent(item)` to add an item to the recent items. The [recent emojis example](recent-emojis.md) shows the call.
- **destroy:** Call `ej2Instances.destroy()` to remove the Emoji Picker and its popup from the page. The `destroyed` event fires when the component is destroyed. See [Events](events.md).

---

## See also

- [Popup](popup.md)
- [Events](events.md)
- [API reference](api-reference.md)
