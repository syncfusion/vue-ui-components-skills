# Localization and Right-to-Left in Vue Emoji Picker

## Table of Contents

- [Localization](#localization)
- [Localization keys](#localization-keys)
- [Right-to-left](#right-to-left)

---

## Localization

The texts of the Emoji Picker can be translated to any culture. Load the translated texts for the `emojipicker` module with the `L10n.load` method from `@syncfusion/ej2-base`. Then bind the `locale` property to the culture.

The following example loads German texts and sets `locale` to `de`.

```vue
<template>
  <div id="container">
    <ejs-emojipicker locale="de"></ejs-emojipicker>
  </div>
</template>

<script setup lang="ts">
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";
import { L10n } from '@syncfusion/ej2-base';

// Loads the German texts of the Emoji Picker.
L10n.load({
    'de': {
        'emojipicker': {
            emojiPicker: 'Emoji-Auswahl',
            searchEmoji: 'Emoji suchen',
            noResultsFound: 'Keine Ergebnisse gefunden',
            recentlyUsed: 'Zuletzt verwendet',
            searchResults: 'Suchergebnisse',
            resultsFound: '{0} Ergebnisse gefunden',
            emojiCategories: 'Emoji-Kategorien',
            escToClose: 'Esc zum Schließen',
            other: 'Andere'
        }
    }
});
</script>

<style>
#container {
  margin: 50px auto;
}
</style>
```

> The names of the built-in categories and emojis are not localized. To show them in another language, provide your own items with translated `name`, `keywords`, and `groupBy` values. See [Emoji items and categories](emoji-items.md).

---

## Localization keys

The following table lists the texts of the Emoji Picker and their default English values.

| Locale key | Default text |
|---|---|
| `emojiPicker` | Emoji Picker |
| `searchEmoji` | Search emoji |
| `noResultsFound` | No results found |
| `recentlyUsed` | Recently Used |
| `searchResults` | Search results |
| `resultsFound` | {0} results found |
| `emojiCategories` | Emoji categories |
| `escToClose` | Esc to close |
| `other` | Other |

---

## Right-to-left

To render the Emoji Picker from right to left, bind the `enableRtl` property to `true`. The <kbd>Left Arrow</kbd> and <kbd>Right Arrow</kbd> keys are reversed in the palette too.

```vue
<template>
  <div id="container">
    <ejs-emojipicker :enableRtl="true"></ejs-emojipicker>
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

## See also

- [Accessibility](accessibility.md)
- [Getting started](getting-started.md)
- [API reference](api-reference.md)
