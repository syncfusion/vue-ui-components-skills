# Popup in Vue Emoji Picker

## Table of Contents

- [Popup size](#popup-size)
- [Open the popup from a custom trigger](#open-the-popup-from-a-custom-trigger)
- [Focus when the popup closes](#focus-when-the-popup-closes)
- [When the popup closes](#when-the-popup-closes)

---

## Popup size

The `popupWidth` and `popupHeight` properties set the size of the popup. The value can be a number in pixels or a string with a valid CSS unit. The default value `auto` uses the size defined by the theme.

This example sets the width to 300 pixels and the height to `320px`.

```vue
<template>
  <div id="container">
    <ejs-emojipicker :popupWidth="300" popupHeight="320px"></ejs-emojipicker>
  </div>
</template>

<script setup lang="ts">
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";
</script>

<style>
#container {
  margin: 50px auto;
}
</style>
```

> When the popup is too narrow to show all the category buttons, the category toolbar becomes scrollable.

---

## Open the popup from a custom trigger

By default, the Emoji Picker renders a button that opens and closes the popup. To use your own element instead:

* Bind the `showButton` property to `false`. The built-in button is not rendered.
* Bind the `relateTo` property to the element, or to a CSS selector of the element. The popup is positioned relative to it.
* Call the `toggle`, `show`, or `hide` method from your element.

The following example adds a button labeled **Add reaction**. The button toggles the popup through a typed template ref.

```vue
<template>
  <div id="container">
    <button id="emoji-trigger" class="e-btn" @click="onTriggerClick">Add reaction</button>
    <ejs-emojipicker ref="emojiPicker" :showButton="false" relateTo="#emoji-trigger"></ejs-emojipicker>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";

const emojiPicker = ref<InstanceType<typeof EjsEmojipicker> | null>(null);

// Opens or closes the popup from the custom trigger.
const onTriggerClick = (): void => {
    emojiPicker.value?.ej2Instances.toggle();
};
</script>

<style>
#container {
  margin: 50px auto;
}
</style>
```

> Clicking the `relateTo` element does not close the popup as an outside click, so the custom trigger can toggle the popup.

---

## Focus when the popup closes

By default, the focus moves back to the Emoji Picker element when the popup closes. To keep the focus where it is, or to move it to another element in the `close` event, bind the `focusOnClose` property to `false`.

The [insert emoji example](insert-emoji.md) shows this pattern.

---

## When the popup closes

The popup closes in these cases:

* An item is selected, unless the `select` event is canceled.
* The <kbd>Esc</kbd> key is pressed.
* The user clicks outside the popup and the Emoji Picker.
* The Emoji Picker button is clicked again, or the `hide` or `toggle` method is called.

The `beforeOpen` and `beforeClose` events can be canceled to stop the popup from opening or closing. For details, see [Events](events.md).

---

## See also

- [Events](events.md)
- [Methods](methods.md)
- [Insert an emoji](insert-emoji.md)
- [API reference](api-reference.md)
