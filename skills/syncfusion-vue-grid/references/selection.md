# Selection

## Table of Contents

- [When to Use This Skill](#when-to-use-this-skill)
- [Overview](#overview)
- [Selection Settings](#selection-settings)
- [Critical Rule](#critical-rule)
- [Row Selection](#row-selection)
- [Cell Selection](#cell-selection)
- [Column Selection](#column-selection)
- [Checkbox Selection](#checkbox-selection)
- [Selection Events](#selection-events)

## When to Use This Skill

Use this skill when you need to:
- Enable row selection for single or multiple records.
- Enable cell selection for individual cells or cell ranges.
- Enable column selection for whole-column interactions.
- Render checkbox selection for bulk actions.
- Persist selection across paging or data refresh.
- Select rows, cells, or columns programmatically.
- Conditionally block selection for specific rows.
- Handle row, cell, and column selection events.

## Overview

The Syncfusion EJ2 Vue Grid supports row, cell, and column selection. Configure `selectionSettings` to choose single or multiple selection and to control behaviors such as checkbox-only selection, column selection, and persistent selection.

Selection is enabled by default, and the grid uses `mode: 'Row'` with `type: 'Single'` unless you override those values. Users select with mouse clicks, the arrow keys, or touch. To disable selection, set `allowSelection` to `false`.

The selection module (`SelectionService`) is loaded by default. Do not inject it.

With `type: 'Multiple'`, hold CTRL and click to pick several rows, cells, or columns. Hold SHIFT and click to select a range.

Examples use the Composition API. For the Options API, use `this.$refs.grid.ej2Instances` in `methods` and `data()` for settings. Methods such as `selectRow` can be called on the grid ref directly. Column methods are shown on `selectionModule`.

## Selection Settings

Common `selectionSettings` properties:
- `mode`: `'Row' | 'Cell' | 'Both'` — selects rows, cells, or both. Default is `Row`.
- `type`: `'Single' | 'Multiple'` — selects one item or many. Default is `Single`.
- `allowColumnSelection`: `true | false` — enables column header selection.
- `checkboxOnly`: `true | false` — allows selection only on checkbox clicks. It also restricts selecting or deselecting rows or cells by clicking them.
- `checkboxMode`: `'Default' | 'ResetOnRowClick'` — controls how checkboxes behave.
- `persistSelection`: `true | false` — keeps selection across paging and refresh. Default `false`.
- `enableSimpleMultiRowSelection`: `true | false` — enables single-click multi-row selection.
- `enableToggle`: `true | false` — lets users click a selected item again to deselect it. Default `true`.
- `cellSelectionMode`: `'Flow' | 'Box' | 'BoxWithBorder'` — controls cell range selection shape. Default `Flow`.
- `isRowSelectable`: callback to conditionally allow selection per row.

You can also pre-select a row during initial rendering with the `selectedRowIndex` property.

Change a setting at runtime:

```js
grid.value.ej2Instances.selectionSettings.type = "Multiple";
grid.value.ej2Instances.selectionSettings.mode = "Both";
```

### Selection type and mode

- `Single`: one row, cell, or column at a time.
- `Multiple`: many. Needed for CTRL and SHIFT selection.
- `Row`: rows only. `Cell`: cells only. `Both`: rows and cells together.
- Row selection needs `mode` `Row` or `Both`. Cell selection needs `Cell` or `Both`.

### Touch

Tapping a row selects it. For multi-selection, tap a row, tap the popup that appears, then tap more rows (or rows and cells). Multi-selection needs `type: 'Multiple'`.

## Prevent Deselection and Control Toggling

Only what the docs describe:

| Need | How |
|---|---|
| Stop a click on a selected item from deselecting it | `enableToggle` controls click-to-deselect. It defaults to `true`. With it on, clicking a selected row, cell, or column unselects it. It applies to all selection types. The docs do not show an `enableToggle: false` sample. |
| Multi-selection and a plain click | With multi-selection on, the first click on a selected row (no CTRL) clears the multi-selection. A second click on the same row unselects it. |
| Allow selection only through checkboxes | `checkboxOnly: true`. Clicking rows or cells no longer selects or deselects them. |
| Cancel a deselection | Handle `rowDeselecting`, `cellDeselecting`, or `columnDeselecting`. They fire just before deselecting and let you decide whether to deselect. The column example sets `args.cancel = true` in `columnDeselecting`. |
| Keep selection across paging and refresh | `persistSelection: true` (see below) |
| Stop a row from being selected at all | `isRowSelectable` or `args.isSelectable = false` in `rowDataBound` (see Checkbox Selection) |

```js
const columnDeselecting = (args) => {
  if (args.column.field === "Freight") args.cancel = true;
};
```

### Persist selection

```js
const selectionSettings = { type: "Multiple", mode: "Both", persistSelection: true, allowColumnSelection: true };
```

- Define one column as primary key (`isPrimaryKey`). Persist selection needs it.
- Only supported for `Multiple` type.
- Not supported for cell selection.

### Clear all selection

`clearSelection()` removes row, cell, and column selection. In `Both` mode, call `clearCellSelection()` and `clearRowSelection()` separately. Use `clearColumnSelection()` for columns.

```js
grid.value.clearSelection();
```

## Critical Rule

### Rule 1: Selection APIs Work by Default Unless Disabled

Selection is enabled by default. Do not disable selection unless you explicitly want to block selection behavior.

```vue
<template>
  <ejs-grid :dataSource="data" :selectionSettings="selectionSettings">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns } from '@syncfusion/ej2-vue-grids';

const selectionSettings = {
  mode: 'Row',
  type: 'Multiple'
};
</script>
```

```javascript
// ✅ Works when selection is enabled by default
this.$refs.grid.selectRow(0);
this.$refs.grid.selectRows([0, 2, 4]);
this.$refs.grid.selectAll();
this.$refs.grid.clearSelection();
```

```vue
<!-- ❌ Avoid disabling selection if you still need selection APIs -->
<ejs-grid :dataSource="data" :allowSelection="false">
  <e-columns>
    <e-column field="OrderID"></e-column>
  </e-columns>
</ejs-grid>
```

## Row Selection

Row selection allows users to select one or more rows.

### Enable row selection

```vue
<template>
  <ejs-grid :dataSource="data" :selectionSettings="selectionSettings">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
const selectionSettings = {
  mode: 'Row',
  type: 'Multiple'
};
</script>
```

### Single row selection

```javascript
const selectionSettings = {
  mode: 'Row',
  type: 'Single'
};
```

### Multiple row selection

```javascript
const selectionSettings = {
  mode: 'Row',
  type: 'Multiple'
};
```

### Select a row at initial render

```vue
<ejs-grid :dataSource="data" :selectedRowIndex="1" :selectionSettings="selectionSettings">
  <e-columns>
    <e-column field="OrderID" headerText="Order ID" width="120"></e-column>
    <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
  </e-columns>
</ejs-grid>
```

### Multiple row selection by single click

```javascript
const selectionSettings = {
  mode: 'Row',
  type: 'Multiple',
  enableSimpleMultiRowSelection: true
};
```

### Select rows programmatically

```javascript
this.$refs.grid.selectRow(2);
this.$refs.grid.selectRows([0, 3, 5]);
this.$refs.grid.selectRowsByRange(1, 4);
```

### Select rows based on a condition

```javascript
const isRowSelectable = (data) => data.Status !== 'Cancelled';
```

### Get selected row indexes and records

```javascript
const selectedIndexes = this.$refs.grid.getSelectedRowIndexes();
const selectedRecords = this.$refs.grid.getSelectedRecords();
```

### Persist row selection across pages

```javascript
const selectionSettings = {
  mode: 'Row',
  type: 'Multiple',
  persistSelection: true
};
```

### Clear row selection programmatically

```javascript
this.$refs.grid.clearRowSelection();
```

`clearRowSelection` works with `Single` and `Multiple` types.

### Deselect rows programmatically

```javascript
grid.value.ej2Instances.selectionModule.deselectRow(2);
grid.value.ej2Instances.selectionModule.deselectRows([1, 3]);
```

### Select a row on any page

Combine `pagerModule.goToPage(page)` and `selectRow(index)`. Re-select in `actionComplete` so the row stays selected after paging.

```javascript
const actionComplete = () => grid.value.selectRow(indexInPage);
grid.value.ej2Instances.pagerModule.goToPage(page);
```

### Select rows based on data

Collect row indexes in `rowDataBound` (`args.row.getAttribute("data-rowindex")`), then call `selectRows(indexes)` in `dataBound` and reset the array.

### Selected records across pages

Set `persistSelection: true` with a primary key column. `getSelectedRecords()` then returns records from all pages. `getSelectedRows()` returns the selected row elements.

### Pass selected records to a server

Send `grid.getSelectedRecords()` with `fetch` (or `Ajax` from `@syncfusion/ej2-base`) as JSON.

```javascript
const rows = JSON.stringify(grid.value.ej2Instances.getSelectedRecords());
await fetch(url, { method: "POST", headers: { "Content-Type": "application/json" }, body: rows });
```

### Row selection event timing

| Event | When |
|---|---|
| `rowSelecting` | Before a row is selected. Set `args.cancel = true` to block. |
| `rowSelected` | After a row is selected |
| `rowDeselecting` | Just before a selected row is deselected |
| `rowDeselected` | After a row is deselected |

### Row selection events

```vue
<template>
  <ejs-grid
    :dataSource="data"
    :selectionSettings="selectionSettings"
    :rowSelecting="rowSelecting"
    :rowSelected="rowSelected"
    :rowDeselecting="rowDeselecting"
    :rowDeselected="rowDeselected">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
const selectionSettings = { mode: 'Row', type: 'Multiple' };

const rowSelecting = (args) => {
  if (args.data.CustomerID === 'VINET') {
    args.cancel = true;
  }
};

const rowSelected = (args) => {
  console.log('Row selected', args.data);
};

const rowDeselecting = (args) => {
  console.log('Row deselecting', args.data);
};

const rowDeselected = (args) => {
  console.log('Row deselected', args.data);
};
</script>
```

## Cell Selection

Cell selection allows users to select individual cells or ranges of cells.

### Enable cell selection

```javascript
const selectionSettings = {
  mode: 'Cell',
  type: 'Multiple'
};
```

### Cell selection modes

```javascript
const selectionSettings = {
  mode: 'Cell',
  type: 'Multiple',
  cellSelectionMode: 'Box' // 'Flow' | 'Box' | 'BoxWithBorder'
};
```

| Mode | Behavior |
|---|---|
| `Flow` | Default. Selects from the start index to the end index, including all cells in between across rows. |
| `Box` | Selects the cells inside the start and end column and row range. |
| `BoxWithBorder` | Like `Box`, with a border around the selected range. |

Cell selection ranges need `mode` `Cell` or `Both` and `type: 'Multiple'`. `selectCellsByRange` selects a box with `Box`. With `Flow` it also selects the other cells of the selected rows.

`clearCellSelection` works with `Single` and `Multiple`. `getSelectedRowCellIndexes()` returns `{ rowIndex, cellIndexes }` items.

### Select cells programmatically

```javascript
this.$refs.grid.selectCell({ rowIndex: 1, cellIndex: 2 });
this.$refs.grid.selectCells([{ rowIndex: 0, cellIndexes: [1, 3] }]);
this.$refs.grid.selectCellsByRange(
  { rowIndex: 0, cellIndex: 1 },
  { rowIndex: 2, cellIndex: 3 }
);
```

### Get selected cell indexes

```javascript
const selectedCellIndexes = this.$refs.grid.getSelectedRowCellIndexes();
```

### Clear cell selection programmatically

```javascript
this.$refs.grid.clearCellSelection();
```

### Cell selection events

```vue
<template>
  <ejs-grid
    :dataSource="data"
    :selectionSettings="selectionSettings"
    :cellSelecting="cellSelecting"
    :cellSelected="cellSelected"
    :cellDeselecting="cellDeselecting"
    :cellDeselected="cellDeselected">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
const selectionSettings = { mode: 'Cell', type: 'Multiple' };

const cellSelecting = (args) => {
  if (args.data.ShipCountry === 'France') {
    args.cancel = true;
  }
};

const cellSelected = (args) => {
  console.log('Cell selected', args.data);
};

const cellDeselecting = (args) => {
  console.log('Cell deselecting', args.data);
};

const cellDeselected = (args) => {
  console.log('Cell deselected', args.data);
};
</script>
```

## Column Selection

Column selection allows users to select whole columns through the header.

### Enable column selection

```javascript
const selectionSettings = {
  allowColumnSelection: true,
  type: 'Multiple'
};
```

### Select columns programmatically

```javascript
this.$refs.grid.selectColumn(1);
this.$refs.grid.selectColumns([0, 2]);
this.$refs.grid.selectColumnsByRange(1, 3);
this.$refs.grid.selectColumnWithExisting(2);
```

### Clear column selection programmatically

```javascript
this.$refs.grid.clearColumnSelection();
```

`clearColumnSelection` works with `Single` and `Multiple`.

Notes from the docs:
- `selectColumn(index)` needs `allowColumnSelection: true` and `type: 'Single'`.
- `selectColumns([..])` needs `allowColumnSelection: true` and `type: 'Multiple'`. Call `clearColumnSelection()` first to replace the selection.
- `selectColumnsByRange(start, end)` selects a continuous range.
- `selectColumnWithExisting(index)` adds a column to the current selection.
- The column methods are shown on `grid.value.ej2Instances.selectionModule`.

Column event args: `args.column.field`, `args.headerCell`. `columnSelecting` and `columnDeselecting` accept `args.cancel`.

### Column selection CSS

```css
.e-grid .e-columnselection { background-color: #aec2ec; }
```

### Column selection events

```vue
<template>
  <ejs-grid
    :dataSource="data"
    :selectionSettings="selectionSettings"
    :columnSelecting="columnSelecting"
    :columnSelected="columnSelected"
    :columnDeselecting="columnDeselecting"
    :columnDeselected="columnDeselected">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
const selectionSettings = { allowColumnSelection: true, type: 'Multiple' };

const columnSelecting = (args) => {
  if (args.column.field === 'CustomerID') {
    args.cancel = true;
  }
};

const columnSelected = (args) => {
  console.log('Column selected', args.column.field);
};

const columnDeselecting = (args) => {
  console.log('Column deselecting', args.column.field);
};

const columnDeselected = (args) => {
  console.log('Column deselected', args.column.field);
};
</script>
```

## Checkbox Selection

Checkbox selection renders row checkboxes inside a checkbox column.

### Enable checkbox selection

```vue
<template>
  <ejs-grid :dataSource="data" :selectionSettings="selectionSettings">
    <e-columns>
      <e-column type="checkbox" width="50"></e-column>
      <e-column field="OrderID" headerText="Order ID" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
const selectionSettings = {
  mode: 'Row',
  type: 'Multiple'
};
</script>
```

### Checkbox selection modes

```javascript
const selectionSettings = {
  mode: 'Row',
  type: 'Multiple',
  checkboxMode: 'ResetOnRowClick' // 'Default' | 'ResetOnRowClick'
};
```

### Checkbox mode values

- `Default`: click rows one by one to select several. The row checkbox also checks.
- `ResetOnRowClick`: clicking a row resets the earlier selection. Use CTRL for multiple and SHIFT for a range.

### Single row in checkbox mode

Use `checkboxMode: 'ResetOnRowClick'`, and clear in `rowSelecting` when a checkbox is clicked. `ResetOnRowClick` resets on row clicks, not on checkbox clicks.

```javascript
const selectionOptions = { checkboxMode: 'ResetOnRowClick' };
const rowSelecting = (args) => {
  if (args.target && args.target.classList.contains('e-icons')) grid.value.clearSelection();
};
```

### Restrict selection to checkbox clicks

```javascript
const selectionSettings = {
  mode: 'Row',
  type: 'Multiple',
  checkboxOnly: true
};
```

By default a click on the row or on its checkbox selects. With `checkboxOnly: true`, only the checkbox selects. To persist selection, set `persistSelection` and a primary key column.

### Hide the header select-all checkbox

```vue
<e-column type="checkbox" width="50">
  <template #headerTemplate></template>
</e-column>
```

### Prevent specific rows from being selected

```javascript
const selectionSettings = { type: 'Multiple' };

const rowDataBound = (args) => {
  args.isSelectable = args.data.Status !== 'Cancelled';
};
```

`rowDataBound` fires per row after binding. Set `args.isSelectable = false` to block selection of that row.

### Use `isRowSelectable` for partial selection

```javascript
const isRowSelectable = (data, columns) => data.Status !== 'Cancelled';
```

Pass it as `:isRowSelectable="isRowSelectable"`. It returns `true` for selectable rows. For local data it runs once over all items when the grid loads. For remote data it runs on the rows of the current page at first render, and again after each action such as paging, filtering, or sorting. The docs sample uses `persistSelection: true` with a primary key and a `type="checkbox"` column.

### Selection CSS

```css
.e-grid td.e-selectionbackground { background-color: #00b7ea; }      /* selected row */
.e-grid td.e-cellselectionbackground { background-color: #00b7ea; }  /* selected cell */
.e-grid .e-columnselection { background-color: #aec2ec; }            /* selected column */
```

### Persist checkbox selection across pages

```javascript
const selectionSettings = {
  mode: 'Row',
  type: 'Multiple',
  persistSelection: true
};
```

## Selection Events

Use these events to validate or respond to selection changes:
- `rowSelecting`, `rowSelected`, `rowDeselecting`, `rowDeselected`
- `cellSelecting`, `cellSelected`, `cellDeselecting`, `cellDeselected`
- `columnSelecting`, `columnSelected`, `columnDeselecting`, `columnDeselected`

```vue
<template>
  <ejs-grid
    :dataSource="data"
    :selectionSettings="selectionSettings"
    :rowSelecting="onRowSelecting"
    :cellSelected="onCellSelected"
    :columnDeselected="onColumnDeselected">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
const selectionSettings = { mode: 'Row', type: 'Multiple' };

const onRowSelecting = (args) => {
  if (args.data.CustomerID === 'VINET') {
    args.cancel = true;
  }
};

const onCellSelected = (args) => {
  console.log('Cell selected', args.data);
};

const onColumnDeselected = (args) => {
  console.log('Column deselected', args.column.field);
};
</script>
```
