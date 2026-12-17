# Appearance in Vue Emoji Picker

## Table of Contents

- [Custom icon](#custom-icon)
- [CSS class](#css-class)
- [Disabled state](#disabled-state)
- [Themes](#themes)
- [CSS classes for customization](#css-classes-for-customization)

---

## Custom icon

The Emoji Picker button shows only an icon. The `iconCss` property sets the CSS classes of the icon. The default value is `e-icons e-emoji`. The accessible name of the button is the localized **Emoji Picker** text.

This example replaces the icon with a CSS character. The theme import is not repeated here. Add it to the application as shown in [Getting started](getting-started.md).

```vue
<template>
  <div id="container">
    <ejs-emojipicker iconCss="e-custom-icon"></ejs-emojipicker>
  </div>
</template>

<script setup lang="ts">
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";
</script>

<style>
#container {
  margin: 50px auto;
}

.e-custom-icon::before {
    content: '\1F60A';
    font-size: 18px;
}
</style>
```

---

## CSS class

The `cssClass` property adds one or more CSS classes, separated by a space, to both the Emoji Picker button and the popup. Use it to style one Emoji Picker without changing the others.

```vue
<template>
  <div id="container">
    <ejs-emojipicker cssClass="e-custom-picker"></ejs-emojipicker>
  </div>
</template>

<script setup lang="ts">
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";
</script>

<style>
#container {
  margin: 50px auto;
}

.e-emoji-picker.e-custom-picker,
.e-emoji-picker-popup.e-custom-picker .e-emoji-picker-header {
    background-color: #e0f2fe;
}

.e-emoji-picker-popup.e-custom-picker .e-emoji-picker-item:hover {
    background-color: #bae6fd;
}
</style>
```

---

## Disabled state

To disable the Emoji Picker, bind the `disabled` property to `true`. A disabled Emoji Picker cannot be opened. An open popup is closed when the property changes to `true`.

```vue
<template>
  <div id="container">
    <ejs-emojipicker :disabled="true"></ejs-emojipicker>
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

## Themes

The Emoji Picker supports the Syncfusion built-in themes, such as Tailwind 3, Bootstrap 5.3, Fluent 2, Material 3, and High Contrast. Each theme has a light mode and a dark mode. To change the look of a theme, use the [Theme Studio](https://ej2.syncfusion.com/themestudio/).

To use another theme, install its theme package and import the `emoji-picker/index.css` file from that package. See the [themes documentation](https://ej2.syncfusion.com/vue/documentation/appearance/theme).

---

## CSS classes for customization

Use these CSS classes to style the parts of the Emoji Picker.

| CSS class | Element |
|---|---|
| `e-emoji-picker` | The Emoji Picker button. |
| `e-emoji-picker-popup` | The popup. |
| `e-emoji-picker-header` | The header that contains the search box. |
| `e-emoji-picker-search` | The search box. |
| `e-emoji-picker-toolbar` | The category toolbar. |
| `e-emoji-picker-category` | A category button in the toolbar. |
| `e-emoji-picker-content` | The scrollable area of the palette. |
| `e-emoji-picker-grid` | The grid of items. |
| `e-emoji-picker-item` | An item in the grid. |
| `e-emoji-picker-selected` | The last selected item. |
| `e-emoji-picker-no-result` | The message shown when the search finds no items. |
| `e-emoji-picker-footer` | The footer that shows the focused item and the **Esc to close** hint. |

---

## See also

- [Getting started](getting-started.md)
- [Item template](item-template.md)
- [API reference](api-reference.md)
