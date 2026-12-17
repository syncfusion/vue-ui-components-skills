# Recently Used Emojis in Vue Emoji Picker

## Table of Contents

- [Show recent emojis](#show-recent-emojis)
- [Keep recent emojis across page loads](#keep-recent-emojis-across-page-loads)
- [Add an item to the recent emojis](#add-an-item-to-the-recent-emojis)

---

## Show recent emojis

The Emoji Picker keeps track of the items that the user selects. It shows them in the first category, **Recently Used**. The category appears after the first item is selected. It holds up to 16 items, with the most recently selected item first. Selecting an item that is already in the list moves it to the top.

The `showRecent` property controls the category. It is `true` by default. To hide the category, bind `showRecent` to `false`.

---

## Keep recent emojis across page loads

The recent items are kept for each instance of the Emoji Picker. By default, they are lost when the page is reloaded. To keep them in the local storage of the browser, bind the `enablePersistence` property to `true`.

The recent items are stored with the `id` of the Emoji Picker element. Set a unique and fixed `id` for each Emoji Picker that uses persistence.

```vue
<template>
  <div id="container">
    <ejs-emojipicker id="emoji-picker-recent" :showRecent="true" :enablePersistence="true"></ejs-emojipicker>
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

---

## Add an item to the recent emojis

To add an item to the recent category from code, call the `recordRecent` method with the item. This is useful when the item is inserted by another action, such as an emoji shortcut typed in a text box.

The following example adds one item to the recent category when a button is clicked.

```vue
<template>
  <div id="container">
    <button class="e-btn" @click="addReaction">Record party popper</button>
    <ejs-emojipicker ref="emojiPicker" id="emoji-picker-recent" :enablePersistence="true"></ejs-emojipicker>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";
import type { EmojiPickerItemModel } from "@syncfusion/ej2-vue-emoji-picker";

const emojiPicker = ref<InstanceType<typeof EjsEmojipicker> | null>(null);

const partyPopper: EmojiPickerItemModel = {
  value: '🎉',
  name: 'party popper',
  keywords: ['celebrate', 'tada']
};

// Adds the item to the Recently Used category.
const addReaction = (): void => {
  emojiPicker.value?.ej2Instances.recordRecent(partyPopper);
};
</script>

<style>
#container {
  margin: 50px auto;
}
</style>
```

---

## See also

- [Methods](methods.md)
- [Emoji items and categories](emoji-items.md)
- [API reference](api-reference.md)
