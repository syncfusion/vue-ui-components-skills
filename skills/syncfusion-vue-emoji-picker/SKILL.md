---
name: syncfusion-vue-emoji-picker
description: Implement Syncfusion Vue Emoji Picker component for selecting emojis and special characters in a popup palette, with built-in or custom items, grouped categories, search, recently used items, custom triggers, item templates, localization, right-to-left layout, events, and methods. Use this skill ALWAYS when user needs an emoji picker, emoji palette, emoji selector, reaction picker, special character picker, emoji popup, mentions @syncfusion/ej2-vue-emoji-picker, EmojiPickerComponent, or ejs-emojipicker.
metadata:
  author: "Syncfusion Inc"
  version: "34.1.29"
  category: "Inputs"
---

# Syncfusion Vue Emoji Picker Component

The Syncfusion Vue Emoji Picker is a button that opens a popup palette of emojis or other characters. The user picks an item from the palette, and your application decides what to do with it. The component does not insert text by itself. This skill guides you through the Vue 3 Composition API setup, the item model, search, recent items, popup behavior, custom triggers, item templates, localization, accessibility, events, and methods.

## Component Overview

The Vue Emoji Picker provides:

- **Built-in emoji set:** Used when the `items` property is not set. Items are grouped into seven categories.
- **Custom items:** Bind `items` to your own list with `value`, `name`, `keywords`, and `groupBy` fields.
- **Flat grid:** Items without a `groupBy` value are shown in one grid without a category toolbar.
- **Search:** Filters items by name, keywords, and Unicode code point. Can be disabled.
- **Recent items:** Shows the recently selected items in a **Recently Used** category. Can be kept across page loads.
- **Popup:** Size with `popupWidth` and `popupHeight`. Open from the built-in button or from a custom element with `relateTo` and `showButton`.
- **Appearance:** Custom icon with `iconCss`, custom CSS class with `cssClass`, and the `disabled` state.
- **Item rendering:** Custom item markup with `itemTemplate`.
- **Globalization:** Localized texts with `locale`, and right-to-left layout with `enableRtl`.
- **Events:** `created`, `beforeOpen`, `open`, `beforeClose`, `close`, `select`, `search`, `destroyed`.
- **Methods:** `show`, `hide`, `toggle`, `isOpen`, `focusIn`, `recordRecent`, `destroy`.

## Documentation and Navigation Guide

### Getting Started and Installation
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- Vite project setup for Vue 3 (TypeScript)
- Package installation (`@syncfusion/ej2-vue-emoji-picker`)
- Tailwind 3 theme import
- Component registration with `<script setup>`
- Vue 2 setup with the Options API

### Appearance
📄 **Read:** [references/appearance.md](references/appearance.md)
- Custom icon with `iconCss`
- Custom CSS class with `cssClass`
- Disabled state with `disabled`
- Theme support and the CSS classes for styling

### Items and Categories
📄 **Read:** [references/emoji-items.md](references/emoji-items.md)
- Built-in emoji set and its categories
- Custom items with `items`
- Item fields (`value`, `name`, `keywords`, `groupBy`)
- Flat grid without categories
- Special characters

### Search
📄 **Read:** [references/search.md](references/search.md)
- Match order for search text
- Search box keyboard interaction
- Disable search with `enableSearch`

### Popup
📄 **Read:** [references/popup.md](references/popup.md)
- Popup size with `popupWidth` and `popupHeight`
- Custom trigger with `showButton`, `relateTo`, and `toggle`
- Focus on close with `focusOnClose`
- When the popup opens and closes

### Recently Used Emojis
📄 **Read:** [references/recent-emojis.md](references/recent-emojis.md)
- Recent category with `showRecent`
- Persistence with `enablePersistence`
- Adding items with `recordRecent`

### Inserting an Emoji
📄 **Read:** [references/insert-emoji.md](references/insert-emoji.md)
- Insert the selected item into a text area
- Store and restore the caret position
- Return the focus after the popup closes

### Item Template
📄 **Read:** [references/item-template.md](references/item-template.md)
- Custom item markup with `itemTemplate`
- Template fields (`value`, `name`, `keywords`, `groupBy`)

### Localization and Right-to-Left
📄 **Read:** [references/localization.md](references/localization.md)
- Localized texts with `L10n.load` and `locale`
- Localization keys and default English texts
- Right-to-left layout with `enableRtl`

### Accessibility
📄 **Read:** [references/accessibility.md](references/accessibility.md)
- WAI-ARIA attributes for the button, popup, search, toolbar, and grid
- Keyboard interaction for each part of the component
- Right-to-left keyboard behavior

### Events
📄 **Read:** [references/events.md](references/events.md)
- Event list and when each event fires
- Event argument types (`EmojiSelectEventArgs`, `EmojiPickerBeforeOpenCloseEventArgs`, `EmojiPickerOpenCloseEventArgs`, `EmojiSearchEventArgs`)
- Cancel behavior for `beforeOpen`, `beforeClose`, and `select`

### Methods
📄 **Read:** [references/methods.md](references/methods.md)
- `show`, `hide`, `toggle`, `isOpen`, `focusIn`, `recordRecent`, `destroy`
- Calling methods from a template ref

### API Reference
📄 **Read:** [references/api-reference.md](references/api-reference.md)
- Component properties, events, and methods in one table
- Exported types and their fields
- Vue template usage (`ejs-emojipicker`, `EmojiPickerComponent`)

---

## Quick Start

The following example renders the Emoji Picker with the Tailwind 3 theme. It shows the selected emoji in a paragraph. The theme import is needed once for the application. The `<script setup lang="ts">` block imports the component and the event argument type.

Install the packages first:

```bash
npm install @syncfusion/ej2-vue-emoji-picker --save
npm install @syncfusion/ej2-tailwind3-theme --save
```

```vue
<template>
  <div id="container">
    <ejs-emojipicker @select="onSelect"></ejs-emojipicker>
    <p v-if="selected">Selected: {{ selected }}</p>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";
import type { EmojiSelectEventArgs } from "@syncfusion/ej2-vue-emoji-picker";

const selected = ref<string>('');

// Stores the value of the item that the user picked.
const onSelect = (args: EmojiSelectEventArgs): void => {
  selected.value = args.item.value;
};
</script>

<style>
@import "../node_modules/@syncfusion/ej2-tailwind3-theme/styles/emoji-picker/index.css";

#container {
  margin: 50px auto;
}
</style>
```

---

## Key Concepts

### Component Registration
In Vue 3, import `EmojiPickerComponent` and use it in the template as `ejs-emojipicker`. The `<script setup>` block maps the kebab-case tag to the imported name. Do not rely on global registration. The Quick Start shows the import.

### Items
When `items` is not set, the built-in emoji set is used. To show your own items, bind `items` to an array of objects:

- **value:** The character shown in the palette and returned on selection.
- **name:** The tooltip, accessible name, and search text.
- **keywords:** Extra search words.
- **groupBy:** The category name. Items with the same `groupBy` share a category.

### Getting the Selected Item
The `select` event returns `args.item`. Use `args.item.value` to insert the character. The event is the place to act on the selection. The component does not change the content of your page.

### Template Refs
Type a template ref with `InstanceType` of the imported component. Call instance methods through `ej2Instances`:

```vue
<template>
  <div id="container">
    <button class="e-btn" @click="openPicker">Open</button>
    <ejs-emojipicker ref="emojiPicker"></ejs-emojipicker>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";

const emojiPicker = ref<InstanceType<typeof EjsEmojipicker> | null>(null);

// Opens the popup through the Syncfusion instance.
const openPicker = (): void => {
  emojiPicker.value?.ej2Instances.show();
};
</script>
```

### Vue 2
The same component works in Vue 2 with the Options API. Register `EmojiPickerComponent` in the `components` option. See [references/getting-started.md](references/getting-started.md).

---

## Related Documentation

- [Vue Emoji Picker product page](https://www.syncfusion.com/vue-ui-components)
- [Vue Emoji Picker API reference](https://ej2.syncfusion.com/vue/documentation/api/emoji-picker/)
- [Vue Emoji Picker samples](https://ej2.syncfusion.com/vue/demos/#/tailwind3/emoji-picker/overview.html)
- [Themes](https://ej2.syncfusion.com/vue/documentation/appearance/theme)
- [System requirements](https://ej2.syncfusion.com/vue/documentation/system-requirements)
