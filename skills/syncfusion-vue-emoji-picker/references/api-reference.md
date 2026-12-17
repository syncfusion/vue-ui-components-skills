# Vue Emoji Picker API Reference

## Table of Contents

- [Component and tag](#component-and-tag)
- [Properties](#properties)
- [Events](#events)
- [Methods](#methods)
- [Types](#types)
- [Item model](#item-model)

---

## Component and tag

| Item | Value |
|---|---|
| npm package | `@syncfusion/ej2-vue-emoji-picker` |
| Vue 3 import | `import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";` |
| Template tag | `<ejs-emojipicker>` |
| Type-only import | `import type { EmojiSelectEventArgs } from "@syncfusion/ej2-vue-emoji-picker";` |

---

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `items` | `EmojiPickerItemModel[]` | Built-in emoji set | The items shown in the palette. See [Emoji items](emoji-items.md). |
| `enableSearch` | `boolean` | `true` | Shows the search box. See [Search](search.md). |
| `showRecent` | `boolean` | `true` | Shows the **Recently Used** category. See [Recently used emojis](recent-emojis.md). |
| `enablePersistence` | `boolean` | `false` | Keeps the recent items in the local storage. Inherited from the base component. See [Recently used emojis](recent-emojis.md). |
| `popupWidth` | `string \| number` | `'auto'` | The width of the popup. See [Popup](popup.md). |
| `popupHeight` | `string \| number` | `'auto'` | The height of the popup. See [Popup](popup.md). |
| `showButton` | `boolean` | `true` | Shows the built-in button. Set to `false` to use a custom trigger. See [Popup](popup.md). |
| `relateTo` | `HTMLElement \| string` | `null` | The element, or a CSS selector, that the popup is positioned relative to. See [Popup](popup.md). |
| `focusOnClose` | `boolean` | `true` | Moves the focus back to the Emoji Picker when the popup closes. See [Popup](popup.md). |
| `iconCss` | `string` | `'e-icons e-emoji'` | The CSS classes of the button icon. See [Appearance](appearance.md). |
| `cssClass` | `string` | `''` | CSS classes added to the button and the popup. See [Appearance](appearance.md). |
| `disabled` | `boolean` | `false` | Disables the Emoji Picker. See [Appearance](appearance.md). |
| `itemTemplate` | `string \| Function` | `null` | The template of each item. See [Item template](item-template.md). |
| `locale` | `string` | Inherited | The culture of the texts. Inherited from the base component. See [Localization](localization.md). |
| `enableRtl` | `boolean` | Inherited | Renders the component from right to left. Inherited from the base component. See [Localization](localization.md). |

---

## Events

| Event | Arguments | Description |
|---|---|---|
| `created` | `Event` | Fires when the Emoji Picker is rendered. |
| `beforeOpen` | `EmojiPickerBeforeOpenCloseEventArgs` | Fires before the popup opens. Can be canceled. |
| `open` | `EmojiPickerOpenCloseEventArgs` | Fires after the popup opens. |
| `beforeClose` | `EmojiPickerBeforeOpenCloseEventArgs` | Fires before the popup closes. Can be canceled. |
| `close` | `EmojiPickerOpenCloseEventArgs` | Fires after the popup closes. |
| `select` | `EmojiSelectEventArgs` | Fires when an item is selected. Can be canceled. |
| `search` | `EmojiSearchEventArgs` | Fires when the search text changes. |
| `destroyed` | `Event` | Fires when the Emoji Picker is destroyed. |

In the template, bind each event with `@`, such as `@select="onSelect"` or `@before-open="onBeforeOpen"`. See [Events](events.md).

---

## Methods

Call the methods through the `ej2Instances` property of a typed template ref. See [Methods](methods.md).

| Method | Return type | Description |
|---|---|---|
| `show()` | `void` | Opens the popup. |
| `hide()` | `void` | Closes the popup. |
| `toggle()` | `void` | Opens the popup when it is closed, and closes it when it is open. |
| `isOpen()` | `boolean` | Returns `true` when the popup is open. |
| `focusIn()` | `void` | Sets the focus to the Emoji Picker. |
| `recordRecent(item)` | `void` | Adds an `EmojiPickerItemModel` to the recent items. |
| `destroy()` | `void` | Removes the Emoji Picker and its popup from the page. |

---

## Types

Import these types with `import type`. They are not needed at run time.

**EmojiSelectSource** (type alias)

`'Category' | 'Recent' | 'Search'`. It gives the place where the item was selected.

**EmojiSelectEventArgs**

| Field | Type | Description |
|---|---|---|
| `item` | `EmojiPickerItemModel` | The selected item. |
| `element` | `HTMLElement` | The element of the selected item. |
| `source` | `EmojiSelectSource` | Where the item was selected. |
| `event` | `Event` | The event that selected the item. Optional. |
| `cancel` | `boolean` | Set to `true` to cancel the selection. Optional. |

**EmojiPickerBeforeOpenCloseEventArgs**

| Field | Type | Description |
|---|---|---|
| `element` | `HTMLElement` | The popup element. |
| `event` | `Event` | The event that opens or closes the popup. |
| `cancel` | `boolean` | Set to `true` to cancel the action. Optional. |

**EmojiPickerOpenCloseEventArgs**

| Field | Type | Description |
|---|---|---|
| `element` | `HTMLElement` | The popup element. |

**EmojiSearchEventArgs**

| Field | Type | Description |
|---|---|---|
| `query` | `string` | The search text. |
| `items` | `EmojiPickerItemModel[]` | The items that match the search text. |

---

## Item model

**EmojiPickerItemModel**

| Field | Type | Description |
|---|---|---|
| `value` | `string` | The character shown in the palette and returned on selection. |
| `name` | `string` | The tooltip, accessible name, and search text. |
| `keywords` | `string[]` | Extra search words. |
| `groupBy` | `string` | The category name. Items with the same value share a category. |

---

## See also

- [Getting started](getting-started.md)
- [Events](events.md)
- [Methods](methods.md)
- [Vue Emoji Picker API documentation](https://ej2.syncfusion.com/vue/documentation/api/emoji-picker/)
