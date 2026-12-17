# Smart Editing: Slash Commands, Emoji Picker and Mentions in Vue

Inline, keyboard-first insertion in `ejs-richtexteditor-ui`: the `/` command popup (`slashCommandSettings`), the emoji
picker and `:` emoji completion (`emojiSettings`), and `@` mentions (`mentionSettings`). Each feature is an extension that must be
in the `extensions` prop. `standardExtension` contains all three; `basicExtension` contains none of them.

All snippets import from `@syncfusion/ej2-vue-richtexteditor-ui`, which re-exports the extensions, model types and event argument types.

## Table of Contents
- [Extensions required](#extensions-required)
- [Slash commands](#slash-commands)
  - [slashCommandSettings](#slashcommandsettings)
  - [Built-in slash items](#built-in-slash-items)
  - [Configure items and popup size](#configure-items-and-popup-size)
  - [Custom slash items and itemSelect](#custom-slash-items-and-itemselect)
- [Emoji picker](#emoji-picker)
  - [emojiSettings](#emojisettings)
  - [Toolbar, slash and colon entry points](#toolbar-slash-and-colon-entry-points)
  - [Custom emoji set and itemSelect](#custom-emoji-set-and-itemselect)
- [Mentions](#mentions)
  - [mentionSettings](#mentionsettings)
  - [Local data source and fields](#local-data-source-and-fields)
  - [Templates](#templates)
  - [Remote search with filtering](#remote-search-with-filtering)
  - [Mention events](#mention-events)
  - [How mentions are stored](#how-mentions-are-stored)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

## Extensions required

| Feature | Extension handle | Settings prop | Entry points |
| --- | --- | --- | --- |
| Slash commands | `slashCommandExtension` | `slashCommandSettings` | Type `/` |
| Emoji picker | `emojiExtension` | `emojiSettings` | `EmojiPicker` toolbar item, `Emoji` slash item, type `:` |
| Mentions | `mentionExtension` | `mentionSettings` | Type the `mentionChar` (default `@`) |

`standardExtension` already loads all three. With `basicExtension`, add them explicitly:

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions"></ejs-richtexteditor-ui>
</template>

<script setup>
import {
  RichTextEditorUIComponent as EjsRichtexteditorUi,
  basicExtension, slashCommandExtension, emojiExtension, mentionExtension
} from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, slashCommandExtension, emojiExtension, mentionExtension];
</script>
```

Slash items are also filtered by extension: an item whose owning extension is not loaded is dropped from the popup (with a console warning).

## Slash commands

Typing `/` opens a popup of block and insert commands, grouped by type. The user filters by typing (spaces allowed) and picks with
mouse, arrow keys and Enter. On selection, the `/query` text is removed before the command runs.

### slashCommandSettings

Type `SlashCommandSettingsModel` (exported). Bind it with `:slashCommandSettings="slashCommandSettings"`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `(SlashCommandItems \| ISlashCommandItem)[]` | `['Paragraph', 'Emoji', 'Heading 1', 'Heading 2', 'Heading 3', 'Heading 4', 'NumberedList', 'BulletList', 'Checklist', 'Blockquote', 'Table', 'Link', 'Image', 'Collapsible Paragraph', 'Collapsible Heading 1', 'Collapsible Heading 2', 'Collapsible Heading 3', 'Collapsible Heading 4', 'Info', 'Warning', 'Error', 'Success', 'Note']` | Items in order; built-in names and custom objects can be mixed. |
| `popupWidth` | `string \| number` | `'300px'` | Popup width; a number means pixels; percentages allowed. |
| `popupHeight` | `string \| number` | `'320px'` | Popup height. |
| `itemSelect` | callback `(args: SlashCommandItemSelectArgs) => void` | - | Raised when an item is picked. Set it inside the settings object, not as a template event. |

`items`, `popupWidth` and `popupHeight` can be changed at runtime, for example `editor.value.ej2Instances.slashCommandSettings.popupHeight = '500px'`.

### Built-in slash items

`SlashCommandItems` (exported type) and the extension that must be loaded:

| Item | Action | Group | Extension |
| --- | --- | --- | --- |
| `Paragraph`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4` | Converts the block | Basic Block | `formatsExtension` (basic) |
| `Blockquote` | Quote block | Basic Block | `quoteExtension` (basic) |
| `NumberedList`, `BulletList` | List | Basic Block | `listExtension` (basic) |
| `Checklist` | Checklist | Basic Block | `checklistExtension` |
| `Info`, `Warning`, `Error`, `Success`, `Note` | Callout of that variant | Basic Block | `calloutExtension` |
| `Collapsible Paragraph`, `Collapsible Heading 1` ... `Collapsible Heading 4` | Collapsible block | Basic Block | `collapsibleExtension` |
| `Table` | Opens the insert table dialog | Basic Block | `tableExtension` |
| `Link` | Opens the link dialog | Inline | `linkExtension` (basic) |
| `Image` | Opens the insert image dialog | Media | `imageExtension` |
| `Emoji` | Opens the emoji picker at the caret | Inline | `emojiExtension` |

Not available as slash items: `Video`, `Audio`, `CodeBlock`, `HorizontalLine`, `Quote` (the slash name is `Blockquote`), and any
toolbar-only name. Unknown strings are skipped silently. Note: `Video` appears in the internal slash-item extension map but is not a
`SlashCommandItems` member; use a custom item that calls `editor.value.ej2Instances.commands().video()` or opens your own UI.

### Configure items and popup size

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :slashCommandSettings="slashCommandSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const slashCommandSettings = {
  items: ['Paragraph', 'Heading 1', 'Heading 2', 'BulletList', 'NumberedList', 'Checklist', 'Table', 'Image', 'Info', 'Warning'],
  popupWidth: '360px',
  popupHeight: 400
};
</script>
```

To turn slash commands off while keeping `standardExtension`, build the extension list without `slashCommandExtension` (for example
`[basicExtension, tableExtension, ...]`). There is no `enable` property. Setting `items: []` was not verified to suppress the popup.

### Custom slash items and itemSelect

A custom item is an `ISlashCommandItem` (exported):

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | `string` | yes | Label shown and matched while filtering. |
| `command` | `string` | yes | Your identifier; read it in `itemSelect` as `args.itemData.command`. |
| `iconCss` | `string` | yes | Icon classes, e.g. `'e-icons e-signature'` (include `e-icons` for built-in glyphs). |
| `type` | `string` | yes | Group heading. Reuse `'Basic Block'`, `'Inline'` or `'Media'` to join a built-in group, or use your own. |
| `description` | `string` | no | Second line under the label. |

`itemSelect` arguments (`SlashCommandItemSelectArgs`, exported):

| Field | Type | Description |
| --- | --- | --- |
| `itemData` | `ISlashCommandItem` | Selected item (`text`, `command`, `iconCss`, `type`, `description`). For built-in items `command` is the item name, e.g. `'Heading 1'`. |
| `item` | `HTMLLIElement` | The list element. |
| `isInteracted` | `boolean` | `true` for a user selection. |
| `originalEvent` | `MouseEvent \| KeyboardEvent \| TouchEvent` | Triggering event. |
| `cancel` | `boolean` | Set `true` to skip the built-in action. |

Behavior: the editor never runs anything for a custom item; it removes the `/query` text, raises `itemSelect`, and closes the popup.
Your handler does the work, typically with `commands()`. For built-in items, `cancel = true` stops the default action.

Example: a custom slash action that inserts a template. The handler is defined before the settings object and reaches the editor through the template ref.

```vue
<template>
  <ejs-richtexteditor-ui ref="editor" :extensions="extensions" :slashCommandSettings="slashCommandSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const MEETING_NOTES =
  '<h2>Meeting notes</h2>' +
  '<p><strong>Date:</strong> </p>' +
  '<h3>Attendees</h3><ul><li></li></ul>' +
  '<h3>Action items</h3><ul><li></li></ul>';

const editor = ref(null);
const extensions = [standardExtension];

const onItemSelect = (args) => {
  const rte = editor.value.ej2Instances;
  switch (args.itemData.command) {
    case 'meetingNotes':
      rte.commands().insertContent().content(MEETING_NOTES).apply();
      break;
    case 'signature':
      rte.commands().insertContent().content('<p>Best regards,<br>Alex</p>').apply();
      break;
    case 'today':
      rte.commands().insertContent().content(new Date().toLocaleDateString()).apply();
      break;
  }
};

const slashCommandSettings = {
  items: ['Paragraph', 'Heading 1', 'Heading 2', 'BulletList', 'Checklist', 'Table',
    { text: 'Meeting notes', command: 'meetingNotes', iconCss: 'e-icons e-notes', type: 'Templates', description: 'Insert a meeting notes outline' },
    { text: 'Signature', command: 'signature', iconCss: 'e-icons e-signature', type: 'Templates', description: 'Insert your signature' },
    { text: 'Today\'s date', command: 'today', iconCss: 'e-icons e-day', type: 'Inline' }
  ],
  itemSelect: onItemSelect
};
</script>
```

Block a built-in item conditionally:

```js
const userCanUpload = ref(false);

const slashCommandSettings = {
  itemSelect: (args) => {
    if (args.itemData.command === 'Image' && !userCanUpload.value) {
      args.cancel = true;
      alert('You do not have permission to add images.');
    }
  }
};
```

Run a different built-in command from a custom item (for example a code block, which has no slash item):

```js
// { text: 'Code block', command: 'codeBlock', iconCss: 'e-icons e-code-view', type: 'Basic Block' }
// in itemSelect:
if (args.itemData.command === 'codeBlock') {
  editor.value.ej2Instances.commands().codeBlock().apply(); // needs codeBlockExtension
}
```

## Emoji picker

`emojiExtension` adds a categorized, searchable emoji palette with a Special characters group (such as ©, ™, §, ¶) and
colon-triggered completion. It inserts literal Unicode characters.

### emojiSettings

Type `EmojiSettingsModel` (exported).

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `items` | `EmojiItemModel[]` | `[]` | Custom emoji. Empty uses the built-in emoji set. Special characters are always appended. |
| `enableSearch` | `boolean` | `true` | Shows the search box in the picker. |
| `showRecent` | `boolean` | `true` | Shows and records a Recent group (in memory only, never persisted, max 16). |
| `popupWidth` | `string \| number` | `'380px'` | Picker width. |
| `popupHeight` | `string \| number` | `'400px'` | Picker height. |
| `itemSelect` | callback `(args: EmojiItemSelectEventArgs) => void` | - | Raised before an emoji is inserted. |

`EmojiItemModel` (alias of the Syncfusion emoji picker item model) fields used by the editor:

| Field | Type | Description |
| --- | --- | --- |
| `value` | `string` | Character(s) inserted. Items without a non-empty `value` are ignored. |
| `name` | `string` | Display name, used by search and colon completion. |
| `keywords` | `string[]` | Extra search terms. |
| `groupBy` | `string` | Category; items without one go into `'Other'`. |

`EmojiItemSelectEventArgs` (exported): `item: EmojiItemModel`, `cancel: boolean`. Cancelling keeps the picker or colon popup open and does not record the item in Recent.

### Toolbar, slash and colon entry points

1. Toolbar: add `'EmojiPicker'` to `toolbarSettings.items`.
2. Slash: keep `'Emoji'` in `slashCommandSettings.items` (requires `slashCommandExtension` as well). The `/` text is removed and the picker opens at the caret.
3. Colon: type `:` at the start of a block or after a space, then part of a name (`:smile`). Arrow keys move, Enter inserts, Esc/Space/Tab dismisses and keeps the typed text. Colons inside words, times, URLs and email addresses do not trigger it. There is no setting to turn colon completion off separately.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import {
  RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, emojiExtension, slashCommandExtension
} from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, emojiExtension, slashCommandExtension];
const toolbarSettings = { items: ['Bold', 'Italic', '|', 'EmojiPicker'] };
</script>
```

### Custom emoji set and itemSelect

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :emojiSettings="emojiSettings" :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, emojiExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, emojiExtension];

const emojiSettings = {
  items: [
    { value: '👍', name: 'Thumbs up', keywords: ['approve', 'ok'], groupBy: 'Reactions' },
    { value: '❤️', name: 'Heart', keywords: ['love'], groupBy: 'Reactions' },
    { value: '✅', name: 'Done', keywords: ['check', 'complete'], groupBy: 'Status' },
    { value: '⏳', name: 'In progress', keywords: ['wait', 'pending'], groupBy: 'Status' }
  ],
  showRecent: false,
  popupWidth: '320px',
  popupHeight: '300px',
  itemSelect: (args) => {
    if (args.item.value === '👎') {
      args.cancel = true; // block an emoji
    }
  }
};

const toolbarSettings = { items: ['Bold', 'Italic', '|', 'EmojiPicker'] };
</script>
```

There is no `commands()` method for emoji. To insert an emoji programmatically use
`editor.value.ej2Instances.commands().insertContent().content('🎉').apply()`.

## Mentions

Typing the mention character opens a suggestion list. Picking a person inserts an atomic mention that stores the person's id and a
snapshot of the label. The application supplies the people; the editor never derives them from collaboration presence.

### mentionSettings

Type `MentionSettingsModel` (exported).

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `mentionChar` | `string` | `'@'` | Character that opens the popup and is shown before the label. One character per editor. |
| `dataSource` | `{ [key: string]: Object }[]` | `[]` | People (or other entities) that can be mentioned. Can be replaced at runtime. |
| `fields` | `{ text?, value?, kind?, iconCss?, groupBy?, avatarUrl?, color? }` | `{ text: 'text', value: 'value' }` | Field mapping (see below). |
| `itemTemplate` | `string` | `null` | Template string for each suggestion. Display only. |
| `noRecordsTemplate` | `string` | `null` | Template when nothing matches (defaults to localized text). |
| `popupWidth` | `string \| number` | `'300px'` | Popup width. |
| `popupHeight` | `string \| number` | `'300px'` | Popup height. |
| `minLength` | `number` | `0` | Characters after the trigger before searching. |
| `suggestionCount` | `number` | `25` | Maximum suggestions. |
| `allowSpaces` | `boolean` | `true` | Allow spaces in the query (full names). |
| `filterType` | `'Contains' \| 'StartsWith' \| 'EndsWith'` | `'Contains'` | Local matching against `fields.text` (case-insensitive). |
| `filteringDelay` | `number` | `300` | Debounce in ms before `filtering` fires. |
| `pastePolicy` | `'text' \| 'trusted'` | `'text'` | `'text'`: mentions pasted from other sources become plain text (copies within this editor keep structure). `'trusted'`: keep pasted mentions. |
| `unavailableIds` | `string[]` | `[]` | Ids of deleted/deactivated people; their mentions keep the stored label and get the `e-mention-unavailable` class. |
| `filtering` | callback `(args: MentionFilteringEventArgs) => void` | - | Remote search. If not handled, `dataSource` is filtered locally. |
| `mentionSelecting` | callback `(args: MentionSelectingEventArgs) => void` | - | Before insertion; can change `id`/`label`/`kind` or cancel. |
| `mentionInserted` | callback `(args: MentionInsertedEventArgs) => void` | - | After the local user inserted a mention from the popup. |
| `mentionClick` | callback `(args: MentionClickEventArgs) => void` | - | A mention in the content is clicked or activated with Enter. |

The four callbacks live inside the `mentionSettings` object; they are not template events.

### Local data source and fields

| `fields` key | Used for |
| --- | --- |
| `text` | Label stored in the mention and matched by filtering. |
| `value` | Id stored in the mention. |
| `kind` | Optional mention kind stored with the mention (default `'user'`). |
| `iconCss`, `groupBy` | Popup display only (icon, group headers). |
| `avatarUrl`, `color` | Person avatar and color read by other features (e.g. Track Changes); default keys `avatarUrl` and `color`; not shown in the popup. |

```vue
<template>
  <ejs-richtexteditor-ui ref="editor" :extensions="extensions" :mentionSettings="mentionSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, mentionExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);
const extensions = [basicExtension, mentionExtension];

const members = [
  { id: 'u1', name: 'Selma Rose', email: 'selma@example.com', team: 'Design' },
  { id: 'u2', name: 'Maria Garcia', email: 'maria@example.com', team: 'Engineering' },
  { id: 'u3', name: 'Robert Chen', email: 'robert@example.com', team: 'Engineering' }
];

const mentionSettings = {
  dataSource: members,
  fields: { text: 'name', value: 'id', groupBy: 'team' },
  filterType: 'StartsWith',
  suggestionCount: 10
};
</script>
```

Update people at runtime by assigning a new list: `editor.value.ej2Instances.mentionSettings.dataSource = newMembers;`.

### Templates

`itemTemplate` and `noRecordsTemplate` are template strings (not Vue templates or components). Use `${field}` placeholders for data-source fields.

```js
const mentionSettings = {
  dataSource: members,
  fields: { text: 'name', value: 'id' },
  itemTemplate: '<div class="mention-item"><span class="name">${name}</span><span class="email">${email}</span></div>',
  noRecordsTemplate: '<span>No matching team members</span>'
};
```

Nothing in the template is stored in the document; only the id, label and kind are stored.

### Remote search with filtering

`MentionFilteringEventArgs` (exported): `text` (query after the trigger), `signal` (`AbortSignal | null`, aborted when a newer query
supersedes this one), `updateData(items)` (supply matches; ignored if the query is stale), `cancel` (keep current suggestions).

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :mentionSettings="mentionSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, mentionExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, mentionExtension];

const mentionSettings = {
  fields: { text: 'name', value: 'id' },
  minLength: 1,
  filteringDelay: 250,
  filtering: (args) => {
    fetch('/api/users?search=' + encodeURIComponent(args.text), {
      signal: args.signal ?? undefined,
      headers: { Authorization: 'Bearer ' + sessionStorage.getItem('token') }
    })
      .then((response) => response.json())
      .then((users) => args.updateData(users))
      .catch(() => { /* aborted or failed: ignore */ });
  }
};
</script>
```

### Mention events

| Event | Raised | Arguments |
| --- | --- | --- |
| `filtering` | Query changes (debounced by `filteringDelay`) | `text`, `signal`, `updateData`, `cancel` |
| `mentionSelecting` | A suggestion is picked, before insertion | `itemData`, `id`, `label` (without the trigger char), `kind`, `cancel` |
| `mentionInserted` | After the local user inserted from the popup; not for load, paste, undo/redo or remote changes | `id`, `label`, `kind`, `origin` (always `'user'`) |
| `mentionClick` | A mention is clicked or activated with Enter | `id`, `label`, `kind`, `element` (for positioning a card), `originalEvent` |

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :mentionSettings="mentionSettings"></ejs-richtexteditor-ui>
  <div v-if="card" :style="{ position: 'absolute', top: card.top + 'px', left: card.left + 'px' }" @click="card = null">
    Profile of {{ card.id }}
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, mentionExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, mentionExtension];
const card = ref(null);

const members = [
  { id: 'u1', name: 'Selma Rose', active: true },
  { id: 'u2', name: 'Maria Garcia', active: false }
];

const mentionSettings = {
  dataSource: members,
  fields: { text: 'name', value: 'id' },
  unavailableIds: ['u2'],
  mentionSelecting: (args) => {
    if (args.itemData['active'] === false) {
      args.cancel = true; // do not allow mentioning inactive people
    }
  },
  mentionInserted: (args) => {
    console.log('UI hint only: mentioned', args.label, args.id);
  },
  mentionClick: (args) => {
    const rect = args.element.getBoundingClientRect();
    card.value = { id: args.id, top: rect.bottom + window.scrollY, left: rect.left + window.scrollX };
  }
};
</script>
```

Updating a `ref` inside these callbacks re-renders normally; no manual change detection is needed in Vue.

### How mentions are stored

A mention is one atomic inline node holding `id`, `label` and (when not `'user'`) `kind`. In the rendered content it is an element
with class `e-mention-node` and attributes `data-mention-id` and `data-mention-kind`, showing `mentionChar + label`. To notify
people, parse the mention ids from the saved document on the server, check permissions and de-duplicate there; do not rely on
`mentionInserted` (it does not fire for paste, undo/redo or collaboration).

Multiple trigger characters (for example `@` for people and `#` for tickets in the same editor) are not supported: `mentionChar` is a
single string and there is one mention popup per editor. See the use cases below for workarounds.

## Common use cases

1. User tagging in comments: `mentionExtension` + `dataSource` of workspace members, `fields: { text: 'name', value: 'id' }`,
   `itemTemplate` with avatar and email, server-side notification from saved ids.
2. Tagging tickets with `#` instead of people: set `mentionChar: '#'` and a `kind` field so stored mentions are marked as tickets.

   ```js
   const ticketMentions = {
     mentionChar: '#',
     dataSource: [
       { key: 'T-101', title: 'T-101 Login fails on Safari', type: 'ticket' },
       { key: 'T-142', title: 'T-142 Export PDF margins', type: 'ticket' }
     ],
     fields: { text: 'title', value: 'key', kind: 'type' },
     allowSpaces: false,
     mentionClick: (args) => { window.open('/tickets/' + encodeURIComponent(args.id), '_blank'); }
   };
   ```

   You cannot have `@` people and `#` tickets as two popups in one editor. Options: (a) one `#`/`@` source that mixes people and tickets
   with a `kind` field and `groupBy` for headers; (b) a custom slash item "Link ticket" that opens your own picker and inserts a link via
   `commands().insertContent()`.
3. Large directory: `filtering` with `fetch(..., { signal: args.signal })` and `args.updateData(...)`; set `minLength: 1` or `2`.
4. Deactivated users: keep their ids in `unavailableIds`; existing mentions remain but render as unavailable.
5. Custom slash action that inserts a template: custom `ISlashCommandItem` + `itemSelect` calling `commands().insertContent().content(html).apply()` (see above).
6. Restrict block types in a simple editor: `slashCommandSettings.items: ['Paragraph', 'BulletList', 'NumberedList']`.
7. Team reactions palette: `emojiSettings.items` with a small curated list, `showRecent: false`, `EmojiPicker` on the toolbar.
8. Block an emoji or a slash item: `args.cancel = true` in `emojiSettings.itemSelect` or `slashCommandSettings.itemSelect`.

## Pitfalls and troubleshooting

- Nothing happens on `/`, `:` or `@`: the extension is not loaded (`basicExtension` has none of them). Add `slashCommandExtension`, `emojiExtension`, `mentionExtension`, or use `standardExtension`.
- A slash item is missing: its owning extension is not loaded (for example `Table` needs `tableExtension`, `Checklist` needs `checklistExtension`), or the name is not a valid `SlashCommandItems` value (`'Quote'`, `'Video'`, `'CodeBlock'` are not slash items).
- Custom slash item does nothing: the editor never executes custom items; handle `args.itemData.command` in `itemSelect`.
- The `/` text is already removed when `itemSelect` runs for a custom item, and the caret is where the `/` was, so `insertContent` lands in the right place.
- Do not choose `/` or `:` as `mentionChar`; they are used by slash commands and emoji completion.
- The mention trigger needs a space or line start before it; `name@company` does not open the popup.
- `itemTemplate` / `noRecordsTemplate` are template strings, not Vue templates, components or elements.
- Settings callbacks such as `itemSelect` and `mentionClick` live inside the settings objects, not as template events. Arrow functions in `<script setup>` can use the `editor` ref directly.
- Define settings objects once at the top level of `<script setup>`. Changing `fields` (popup keys), `itemTemplate`, `noRecordsTemplate`, `mentionChar`, `minLength`, `suggestionCount`, `allowSpaces` or `filterType` at runtime rebuilds the popup; changing only `kind`, `avatarUrl` or `color` in `fields` does not.
- The `extensions` prop is read once when the editor is created. To apply a different set of extensions, re-create the component with `v-if` or by changing its `:key`.
- `mentionInserted` is not a notification trigger; notify from the server after save.
- Emoji Recent history is in memory only and resets on reload.
- Slash, emoji and mention are configured through the extensions and settings objects only; use the settings callbacks above and the `beforeCommandExecute` / `commandExecuted` events.
