# Search in Vue Emoji Picker

## Table of Contents

- [How items are matched](#how-items-are-matched)
- [Keyboard interaction in the search box](#keyboard-interaction-in-the-search-box)
- [Disable search](#disable-search)
- [Search event](#search-event)

---

## How items are matched

The search box is shown at the top of the popup. As the user types, the palette shows only the items that match the text. The search box is shown by default. The `enableSearch` property controls it.

The search ignores letter case and accents. An item matches in this order of priority:

1. The `name` of the item is the same as the text.
2. The `name` starts with the text.
3. A word in the `name` starts with the text.
4. A keyword starts with the text.
5. A word in a keyword starts with the text.
6. The text is the Unicode code point of the item, such as `1F600` or `U+1F600`. At least four hexadecimal digits are required.

Items with a higher priority are shown first. When no item matches, the popup shows the localized **No results found** message. The number of results is also announced to screen readers.

---

## Keyboard interaction in the search box

| Key | Action |
|---|---|
| <kbd>Down Arrow</kbd> | Moves the focus to the first result. |
| <kbd>Enter</kbd> | Selects the first result. |
| <kbd>Esc</kbd> | Clears the search text. When the search box is empty, closes the popup. |

---

## Disable search

To hide the search box, bind the `enableSearch` property to `false`.

```vue
<template>
  <div id="container">
    <ejs-emojipicker :enableSearch="false"></ejs-emojipicker>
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

## Search event

The `search` event fires when the search text changes. The event arguments contain the search text in `query` and the matched items in `items`. For the full event list, see [Events](events.md).

```vue
<template>
  <div id="container">
    <ejs-emojipicker @search="onSearch"></ejs-emojipicker>
  </div>
</template>

<script setup lang="ts">
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";
import type { EmojiSearchEventArgs } from "@syncfusion/ej2-vue-emoji-picker";

// Logs the search text and the number of matched items.
const onSearch = (args: EmojiSearchEventArgs): void => {
  console.log('search', args.query, args.items.length);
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

- [Emoji items and categories](emoji-items.md)
- [Events](events.md)
- [API reference](api-reference.md)
