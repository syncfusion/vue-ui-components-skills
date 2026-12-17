# Emoji Items and Categories in Vue Emoji Picker

## Table of Contents

- [Built-in emoji set](#built-in-emoji-set)
- [Custom items](#custom-items)
- [Flat grid without categories](#flat-grid-without-categories)
- [Special characters](#special-characters)

---

## Built-in emoji set

When the `items` property is not set or is empty, the Emoji Picker uses its built-in emoji set. The built-in items are grouped into these categories:

- Smileys & People
- Animals & Nature
- Food & Drink
- Activities
- Travel & Places
- Objects
- Symbols

The category toolbar at the top of the popup shows one button for each category. Selecting a button scrolls the palette to that category. The active button changes as the user scrolls.

---

## Custom items

To show your own items, bind the `items` property to an array of objects. Each object has these fields:

| Field | Type | Description |
|---|---|---|
| `value` | `string` | The emoji or character that is shown in the palette and returned when the item is selected. |
| `name` | `string` | The name of the item. It is used as the tooltip, as the accessible name, and to search for the item. |
| `keywords` | `string[]` | Additional words used to search for the item. |
| `groupBy` | `string` | The name of the category the item belongs to. |

Items that have the same `groupBy` value are shown together in one category. The categories appear in the order in which they first occur in the array.

The following example shows four categories with three items each.

```vue
<template>
  <div id="container">
    <ejs-emojipicker :items="items"></ejs-emojipicker>
  </div>
</template>

<script setup lang="ts">
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";

// Items with the same groupBy value are shown in one category.
const items = [
    { value: '😀', name: 'grinning face', keywords: ['smile', 'happy'], groupBy: 'Smileys & People' },
    { value: '😂', name: 'face with tears of joy', keywords: ['laugh', 'lol'], groupBy: 'Smileys & People' },
    { value: '😍', name: 'smiling face with heart-eyes', keywords: ['love'], groupBy: 'Smileys & People' },
    { value: '🤔', name: 'thinking face', keywords: ['hmm', 'think'], groupBy: 'Smileys & People' },
    { value: '🐶', name: 'dog face', keywords: ['pet', 'puppy'], groupBy: 'Animals & Nature' },
    { value: '🐱', name: 'cat face', keywords: ['pet', 'kitten'], groupBy: 'Animals & Nature' },
    { value: '🌵', name: 'cactus', keywords: ['plant', 'desert'], groupBy: 'Animals & Nature' },
    { value: '🍕', name: 'pizza', keywords: ['food', 'slice'], groupBy: 'Food & Drink' },
    { value: '☕', name: 'hot beverage', keywords: ['coffee', 'tea'], groupBy: 'Food & Drink' },
    { value: '🎂', name: 'birthday cake', keywords: ['birthday', 'party'], groupBy: 'Food & Drink' }
];
</script>

<style>
#container {
  margin: 50px auto;
}
</style>
```

> When the `groupBy` value matches the name of a built-in category, such as `Food & Drink`, the category toolbar uses the built-in icon of that category. Otherwise, the default emoji icon is used.

---

## Flat grid without categories

When no item has a `groupBy` value, the items are shown in one flat grid. The category toolbar is not shown. This is useful for a short list of quick reactions.

The following example also turns off search and recent items, because a short list does not need them.

```vue
<template>
  <div id="container">
    <ejs-emojipicker :items="items" :enableSearch="false" :showRecent="false"></ejs-emojipicker>
  </div>
</template>

<script setup lang="ts">
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";

// Items without a groupBy value are shown in one flat grid.
const items = [
    { value: '👍', name: 'thumbs up', keywords: ['like', 'yes'] },
    { value: '❤️', name: 'red heart', keywords: ['love'] },
    { value: '😂', name: 'face with tears of joy', keywords: ['laugh'] },
    { value: '😮', name: 'face with open mouth', keywords: ['wow', 'surprise'] },
    { value: '😢', name: 'crying face', keywords: ['sad'] },
    { value: '🎉', name: 'party popper', keywords: ['celebrate', 'tada'] }
];
</script>

<style>
#container {
  margin: 50px auto;
}
</style>
```

> When only some items have a `groupBy` value, the items without a category are shown in a localized **Other** category.

---

## Special characters

The items are not limited to emojis. Any character can be the `value` of an item, such as a currency symbol or an arrow. This lets you use the Emoji Picker as a special character picker.

---

## See also

- [Search](search.md)
- [Recently used emojis](recent-emojis.md)
- [Item template](item-template.md)
- [API reference](api-reference.md)
