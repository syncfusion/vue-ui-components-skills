# Item Template in Vue Emoji Picker

## Table of Contents

- [How the template works](#how-the-template-works)
- [Complete example](#complete-example)

---

## How the template works

The `itemTemplate` property customizes how each item is rendered in the palette. By default, the `value` of the item is shown.

The template can be a template string, the CSS selector of a template element, or a function. The template receives the item, so it can use the `value`, `name`, `keywords`, and `groupBy` fields. In a template string, write the field names inside `${ }`, as the example shows.

---

## Complete example

The following example shows each item in a custom element. The element grows when the item is hovered.

```vue
<template>
  <div id="container">
    <ejs-emojipicker :itemTemplate="itemTemplate"></ejs-emojipicker>
  </div>
</template>

<script setup lang="ts">
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";

// Renders each item with a custom element.
const itemTemplate: string = '<span class="e-custom-emoji" title="${name}">${value}</span>';
</script>

<style>
#container {
  margin: 50px auto;
}

.e-custom-emoji {
    display: inline-block;
    transition: transform 0.15s ease-in-out;
}

.e-emoji-picker-item:hover .e-custom-emoji {
    transform: scale(1.3);
}
</style>
```

> The template only changes the content of the item. Keyboard navigation, selection, and the accessible name of the item work in the same way as for the default items.

---

## See also

- [Emoji items and categories](emoji-items.md)
- [Appearance](appearance.md)
- [API reference](api-reference.md)
