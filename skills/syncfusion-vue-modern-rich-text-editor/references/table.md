# Tables in Vue Modern Rich Text Editor

## Table of Contents

- [Overview](#overview)
- [Inserting Tables](#inserting-tables)
- [Table Operations](#table-operations)
- [Configuration](#configuration)
- [Required Extension and Items](#required-extension-and-items)
- [Table Commands from Code](#table-commands-from-code)
- [Column Resize Notes](#column-resize-notes)
- [Pitfalls](#pitfalls)
- [Example](#example)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [API References](#api-references)

---

## Overview

The Modern Rich Text Editor provides table creation and editing through:
- **Toolbar:** `Table` button for quick insertion
- **Slash Commands:** `/table` command
- **Quick Toolbar:** Context-sensitive toolbar that appears when a table is selected
- **Keyboard shortcut:** <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd>

Users can insert tables, add or delete rows and columns, manage header rows, format cells and delete the table.

---

## Inserting Tables

### Via Toolbar

1. Place cursor where you want to insert a table
2. Click the **Table** button in the toolbar
3. Hover over the **3×10 grid** (the preview shows sizes such as "3 x 2") and click to insert, or click **Insert Table** to open the dialog
4. The table is inserted at the cursor position

### Insert Table Dialog

- Custom number of rows (1–100) and columns (1–50)
- Optional header row

### Via Slash Command

```
Type: /table
Press: Enter
```

`Table` is in the default slash command items (needs `slashCommandExtension`). Slash insertion uses the same table insertion flow as the toolbar.

---

## Table Operations

Open the Quick Toolbar by selecting inside a table.

| Group | Action | Quick toolbar item |
| --- | --- | --- |
| Rows | Insert Row Before / After, Delete Row (and Header Row switch) | `Row` (dropdown) |
| Columns | Insert Column Before / After, Delete Column (and Header Column switch) | `Column` (dropdown) |
| Header | Toggle the header row | `Header` |
| Header | Toggle the header column | `ColumnHeader` |
| Cell formatting | Cell background color | `CellBackgroundColor` (color picker) |
| Cell formatting | Left, Center, Right, Justify | `Align` (dropdown) |
| Cell formatting | Top, Middle, Bottom | `VerticalAlign` (dropdown) |
| Table styles | Dashed Borders, Alternate Rows | `Styles` (dropdown) |
| Merge / split | Merge Cells, Merge Right/Left/Above/Below, Horizontal/Vertical Split | `MergeCells` (split button) |
| Dialogs | Cell Properties dialog | `CellProperties` |
| Dialogs | Table Properties dialog | `TableProperties` |
| Delete | Delete the entire table | `Remove` |

The old names `InsertRowBefore`, `InsertColumnAfter`, `DeleteRow`, `DeleteTable`, `TableCellProperties` are not quick toolbar items in this editor.

---

## Configuration

### tableSettings

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `resize` | `boolean` | `true` | Enables or disables table resize drag handles |

```js
const toolbarSettings = {
  items: ['Table']
};

const tableSettings = {
  resize: true
};
```

`minWidth`, `maxWidth`, `minHeight`, `maxHeight` and `width` do not exist in `tableSettings`.

### Quick Toolbar Configuration

Configure the items with `quickToolbarSettings.table`.

**Default configuration:**

```js
const quickToolbarSettings = {
  table: ['Row', 'Column', '|', 'CellBackgroundColor', 'Align', 'VerticalAlign', 'Styles', '|', 'Remove']
};
```

`Header`, `ColumnHeader`, `MergeCells`, `CellProperties` and `TableProperties` are not in the default list; add them to `quickToolbarSettings.table`:

```js
const quickToolbarSettings = {
  table: ['Row', 'Column', '|', 'MergeCells', 'CellBackgroundColor', 'Align', 'VerticalAlign', '|',
    'CellProperties', 'TableProperties', 'Styles', '|', 'Remove']
};
```

See [toolbar.md](toolbar.md) for custom quick-toolbar items.

---

## Required Extension and Items

| What | Value |
| --- | --- |
| Extension | `tableExtension` (in `standardExtension`, **not** in `basicExtension`) |
| Toolbar item | `'Table'` (not in the default toolbar; add it) |
| Slash command item | `'Table'` (in the default slash items; needs `slashCommandExtension`) |
| Shortcut action | `table` (default `ctrl+shift+e`, Cmd+Shift+E on macOS); override with the top-level prop `:keyBindings="{ table: 'ctrl+alt+t' }"` |

Presets never change the toolbar, so add `'Table'` to `toolbarSettings.items` even with `standardExtension`. With `basicExtension` use `const extensions = [basicExtension, tableExtension];` and bind `:extensions="extensions"`. The `extensions` prop is read once at creation; to change it later, remount with `v-if` or a changed `:key`.

---

## Table Commands from Code

`editor.value.ej2Instances.commands().table()` returns a `TableCommandBuilder`. Call one configuring method, then `apply()` (returns a promise of `CommandExecutedEventArgs`). The cursor must be inside a table for all but `insertTable`.

| Builder method | Arguments | Command name raised |
| --- | --- | --- |
| `insertTable(payload)` | `{ rows: number; columns: number; withHeaderRow?: boolean }` | `insertTable` |
| `insertRowBefore()` / `insertRowAfter()` | - | `insertRowBefore` / `insertRowAfter` |
| `deleteRow()` | - | `deleteRow` |
| `insertColumnLeft()` / `insertColumnRight()` | - | `insertColumnBefore` / `insertColumnAfter` |
| `deleteColumn()` | - | `deleteColumn` |
| `toggleHeaderRow()` / `toggleHeaderColumn()` | - | `toggleHeaderRow` / `toggleHeaderColumn` |
| `cellBackground(color)` | `string` | `tableCellBackground` |
| `horizontalAlign(value)` | `'left' \| 'center' \| 'right' \| 'justify'` | `setTableCellHorizontalAlign` |
| `verticalAlign(value)` | `'top' \| 'middle' \| 'bottom'` | `setTableCellVerticalAlign` |
| `remove()` | - | `deleteTable` |

```js
const editorInstance = editor.value.ej2Instances;
editorInstance.commands().table().insertTable({ rows: 3, columns: 4, withHeaderRow: true }).apply();
editorInstance.commands().table().insertRowAfter().apply();
editorInstance.commands().table().cellBackground('#E0F2FE').apply();
editorInstance.commands().table().horizontalAlign('center').apply();
editorInstance.commands().table().remove().apply();
```

Merge, split, table styles, table properties and cell properties have no builder method. They are UI-only and run as the `mergeCells` (`{ direction?: 'top' | 'right' | 'bottom' | 'left' }`), `splitCell` (`{ direction?: 'horizontal' | 'vertical' }`), `toggleTableStyle` (`{ style: 'dashedBorders' | 'alternateRows' }`), `setTableProperties` and `tableCellProperties` commands, which you can observe or cancel in `beforeCommandExecute`.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :beforeCommandExecute="onBeforeCommand"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const onBeforeCommand = (args) => {
  if (args.command === 'insertTable') {
    args.value = { ...args.value, rows: Math.min(args.value.rows, 20), columns: Math.min(args.value.columns, 8) };
  }
  if (args.command === 'deleteTable' && args.isInteracted) {
    args.cancel = true;
  }
};
</script>
```

`args.source` is `'dialog'` for the grid popup and dialogs, `'quickToolbar'` for the header switches and `'api'` for `commands()` calls.

---

## Column Resize Notes

- `tableSettings.resize` is the only table setting; there is no default width, style or max size setting.
- It is read when the table extension is bound, so set it before the editor is created.
- Table column resizing does not raise `resizeStart`, `resizing` or `resizeStop`; those fire for images, videos and the editor resize grip only.
- To insert a table with content, use `commands().insertContent().content('<table>...</table>').apply()`; there is no API to fill cells.

---

## Pitfalls

- No Table button: add `'Table'` to `toolbarSettings.items` and load `tableExtension`.
- Quick toolbar shows nothing: check `quickToolbarSettings.enable` is not `false` and `quickToolbarSettings.table` has items.
- Wrong builder names: use `insertColumnLeft()` / `insertColumnRight()`; there is no `insertColumnBefore()`, `mergeCells()`, `splitCell()` or `tableProperties()` builder method.
- Use the `'Table'` toolbar item, `tableExtension` and `beforeCommandExecute` / `commandExecuted` for command hooks.

---

## Example

Complete example with table support:

```vue
<template>
  <ejs-richtexteditor-ui
    :extensions="extensions"
    :toolbarSettings="toolbarSettings"
    :tableSettings="tableSettings"
    :quickToolbarSettings="quickToolbarSettings"
    placeholder="Insert a table with /table command or toolbar...">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, basicExtension, tableExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [basicExtension, tableExtension];

const toolbarSettings = {
  items: ['Table']
};

const tableSettings = {
  resize: false
};

const quickToolbarSettings = {
  table: [
    'Header', 'Row', 'Column', '|',
    'CellBackgroundColor', 'Align', 'VerticalAlign', '|',
    'Remove'
  ]
};
</script>
```

---

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd> (macOS: <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd>) | Open the Insert Table popup/dialog |
| **Arrow Keys** | Navigate within the table grid selector (when the popup is open) |
| **Enter** | Insert table with selected dimensions (when the popup is open) |
| **Escape** | Close the table popup or dialog |

---

## API References

### TableSettings

Configures the table insertion behavior. `TableSettingsModel` is the matching interface.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `resize` | `boolean` | `true` | Enables table resize drag handles when new tables are inserted into the editor |

- [TableSettings](https://ej2.syncfusion.com/vue/documentation/api/richtexteditor-ui/tablesettings)
- [TableSettingsModel](https://ej2.syncfusion.com/vue/documentation/api/richtexteditor-ui/tablesettingsmodel)

### TableQuickToolbarItem

Source: <https://ej2.syncfusion.com/vue/documentation/api/richtexteditor-ui/tablequicktoolbaritem>

Documented members: `Row`, `Column`, `Header`, `CellBackgroundColor`, `VerticalAlign`, `Align`, `Remove`, `|` (separator), `CustomToolbarItem`. The source also supports `ColumnHeader`, `Styles`, `MergeCells`, `CellProperties` and `TableProperties` (see [Table Operations](#table-operations)).

---

## Related Documentation

- [Getting Started](getting-started.md)
- [Features](features.md)
- [Editor Methods](editor-methods.md)
- [Toolbar](toolbar.md)
