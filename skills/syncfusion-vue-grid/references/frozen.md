# Frozen Columns

## Table of Contents
- [When to Use](#when-to-use)
- [Required Module](#required-module)
- [Freeze Columns](#freeze-columns)
- [Freeze Particular Columns](#freeze-particular-columns)
- [Freeze Direction](#freeze-direction)
- [Frozen Line Color](#frozen-line-color)
- [DatePicker in Frozen Columns](#datepicker-in-frozen-columns)
- [Deprecated Methods](#deprecated-methods)

## When to Use

Use this reference when you need to:
- Keep specific columns visible while scrolling horizontally
- Freeze columns on the left, right, or at a fixed position
- Freeze or unfreeze a single column at runtime
- Style the frozen line

## Required Module

Inject `Freeze`: `provide('grid', [Freeze])`. Options API: `provide: { grid: [Freeze] }`.

## Freeze Columns

`frozenColumns` freezes the first N columns on the left, in the order they are defined.

```vue
<template>
  <ejs-grid :dataSource="data" :frozenColumns="2">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
      <e-column field="Freight" headerText="Freight" format="C2" width="100"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from 'vue';
import { Freeze } from '@syncfusion/ej2-vue-grids';
provide('grid', [Freeze]);
</script>
```

Notes:
- Do not set frozen columns outside the grid view port.
- Frozen grid supports column virtualization.
- Freeze works only for columns visible in the current view.
- `frozenColumns` and `frozenRows` can be used together.
- With frozen columns and column virtualization, touchpad horizontal swipe is not supported. Use the horizontal scrollbar.

## Freeze Particular Columns

`isFrozen` on a column freezes that column on the left, at any position. Change it at runtime with `getColumnByField`, then call `refreshColumns()`.

```vue
<e-column field="CustomerID" headerText="Customer ID" width="120" :isFrozen="true"></e-column>

<script setup>
const change = (args) => {
  grid.value.getColumnByField(args.value).isFrozen = true;
  grid.value.refreshColumns();
};
</script>
```

## Freeze Direction

`column.freeze` sets the side.

| Value | Result |
|---|---|
| `Left` | Frozen on the left. Other columns scroll |
| `Right` | Frozen on the right. Other columns scroll |
| `Fixed` | Locked at its position in the content. Always visible on horizontal scroll |

```vue
<e-column field="ShipCountry" width="120" freeze="Left"></e-column>
<e-column field="CustomerID" width="120" freeze="Right"></e-column>
<e-column field="Freight" width="120" freeze="Fixed"></e-column>
```

- Default (`frozenColumns` or `isFrozen`) freezes on the left.
- Freeze direction is not compatible with `isFrozen` and `frozenColumns`. Do not mix them.
- Change at runtime: set `getColumnByField(field).freeze = 'Right'` then `refreshColumns()`.

## Frozen Line Color

Override the border classes:

```css
.e-grid .e-leftfreeze.e-freezeleftborder { border-right-color: rgb(198, 30, 204); }
.e-grid .e-rightfreeze.e-freezerightborder { border-left-color: rgb(19, 228, 243); }
/* Fixed columns need both sides */
.e-grid .e-fixedfreeze.e-freezeleftborder { border-left-color: rgb(9, 209, 9); }
.e-grid .e-fixedfreeze.e-freezerightborder { border-right-color: rgb(10, 224, 10); }
```

## DatePicker in Frozen Columns

Use the column `edit` property with `create`, `write`, `read` and `destroy`. Inject `Edit`, `Toolbar`, `Freeze`, `Page` as needed.

```vue
<script setup>
import { DatePicker } from '@syncfusion/ej2-calendars';
let datepickerObj;
const dateEdit = {
  create: () => document.createElement('input'),
  read: () => (datepickerObj ? datepickerObj.value : null),
  destroy: () => { if (datepickerObj) datepickerObj.destroy(); },
  write: (args) => {
    datepickerObj = new DatePicker({ value: new Date(args.rowData[args.column.field]) });
    datepickerObj.appendTo(args.element);   // append to the input in the editing row
  }
};
</script>
<e-column field="OrderDate" type="date" format="yMd" :edit="dateEdit"></e-column>

Set `:frozenColumns="2"` on the grid so OrderID and OrderDate stay frozen while you edit.
```

## Deprecated Methods

The grid now uses one table. Rows include all columns. Cells carry `e-leftfreeze`, `e-unfreeze` and `e-rightfreeze` classes.

| Previous | Use now |
|---|---|
| `getMovableRows()` | `getRows()[0].querySelectorAll('.e-unfreeze')` |
| `getFrozenRightRows()` | `getRows()[0].querySelectorAll('.e-rightfreeze')` |
| `getMovableRowByIndex()`, `getFrozenRowByIndex()`, `getFrozenRightRowByIndex()` | `getRowByIndex(1).querySelectorAll('.e-unfreeze')` |
| `getMovableCellFromIndex()`, `getFrozenRightCellFromIndex()` | `getCellFromIndex(1, 1)` |
| `getMovableDataRows()`, `getFrozenRightDataRows()`, `getFrozenDataRows()` | `getDataRows()[0].querySelectorAll('.e-unfreeze')` |

The old Movable/Frozen methods now return the same table row for an index.
