# Events in Vue Emoji Picker

## Table of Contents

- [Event list](#event-list)
- [Event arguments](#event-arguments)
- [Event handling example](#event-handling-example)
- [Cancel an action](#cancel-an-action)

---

## Event list

| Name | Arguments | Description |
|---|---|---|
| `created` | `Event` | Fires when the Emoji Picker is rendered. |
| `beforeOpen` | `EmojiPickerBeforeOpenCloseEventArgs` | Fires before the popup opens. Set `cancel` to `true` to stop it from opening. |
| `open` | `EmojiPickerOpenCloseEventArgs` | Fires after the popup opens. |
| `beforeClose` | `EmojiPickerBeforeOpenCloseEventArgs` | Fires before the popup closes. Set `cancel` to `true` to stop it from closing. |
| `close` | `EmojiPickerOpenCloseEventArgs` | Fires after the popup closes. |
| `select` | `EmojiSelectEventArgs` | Fires when an item is selected. Set `cancel` to `true` to keep the popup open and to leave the recent items unchanged. |
| `search` | `EmojiSearchEventArgs` | Fires when the search text changes. |
| `destroyed` | `Event` | Fires when the Emoji Picker is destroyed. |

In the Vue template, bind the events with the `@` prefix. Use kebab-case for the two-word events, such as `@before-open` and `@before-close`.

---

## Event arguments

**EmojiSelectEventArgs**

| Name | Type | Description |
|---|---|---|
| `item` | `EmojiPickerItemModel` | The selected item. Use `item.value` to insert the character. |
| `element` | `HTMLElement` | The element of the selected item. |
| `source` | `'Category' \| 'Recent' \| 'Search'` | Where the item was selected: a category, the recent items, or the search results. |
| `event` | `Event` | The event that selected the item. |
| `cancel` | `boolean` | Set to `true` to cancel the selection. |

**EmojiPickerBeforeOpenCloseEventArgs**

| Name | Type | Description |
|---|---|---|
| `element` | `HTMLElement` | The popup element. |
| `event` | `Event` | The event that opens or closes the popup. |
| `cancel` | `boolean` | Set to `true` to cancel the action. |

**EmojiPickerOpenCloseEventArgs**

| Name | Type | Description |
|---|---|---|
| `element` | `HTMLElement` | The popup element. |

**EmojiSearchEventArgs**

| Name | Type | Description |
|---|---|---|
| `query` | `string` | The search text. |
| `items` | `EmojiPickerItemModel[]` | The items that match the search text. |

---

## Event handling example

The following example handles all the events. It logs each event to the console.

```vue
<template>
  <div id="container">
    <ejs-emojipicker @created="onCreated" @before-open="onBeforeOpen" @open="onOpen" @before-close="onBeforeClose" @close="onClose" @select="onSelect" @search="onSearch" @destroyed="onDestroyed"></ejs-emojipicker>
  </div>
</template>

<script setup lang="ts">
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";
import type {
    EmojiPickerBeforeOpenCloseEventArgs,
    EmojiPickerOpenCloseEventArgs,
    EmojiSearchEventArgs,
    EmojiSelectEventArgs
} from "@syncfusion/ej2-vue-emoji-picker";

const onCreated = (): void => {
    console.log('created');
};

const onBeforeOpen = (args: EmojiPickerBeforeOpenCloseEventArgs): void => {
    console.log('beforeOpen', args);
};

const onOpen = (args: EmojiPickerOpenCloseEventArgs): void => {
    console.log('open', args);
};

const onBeforeClose = (args: EmojiPickerBeforeOpenCloseEventArgs): void => {
    console.log('beforeClose', args);
};

const onClose = (args: EmojiPickerOpenCloseEventArgs): void => {
    console.log('close', args);
};

const onSelect = (args: EmojiSelectEventArgs): void => {
    console.log('select', args);
};

const onSearch = (args: EmojiSearchEventArgs): void => {
    console.log('search', args);
};

const onDestroyed = (): void => {
    console.log('destroyed');
};
</script>

<style>
#container {
  margin: 50px auto;
}
</style>
```

---

## Cancel an action

The `beforeOpen`, `beforeClose`, and `select` events have a `cancel` argument. Set it to `true` in the handler to stop the action. The next example stops the popup from opening while the `isLocked` value is `true`.

```vue
<template>
  <div id="container">
    <ejs-emojipicker @before-open="onBeforeOpen"></ejs-emojipicker>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";
import type { EmojiPickerBeforeOpenCloseEventArgs } from "@syncfusion/ej2-vue-emoji-picker";

const isLocked = ref<boolean>(true);

// Stops the popup from opening while the application is locked.
const onBeforeOpen = (args: EmojiPickerBeforeOpenCloseEventArgs): void => {
    args.cancel = isLocked.value;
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
- [Popup](popup.md)
- [Insert an emoji](insert-emoji.md)
- [API reference](api-reference.md)
