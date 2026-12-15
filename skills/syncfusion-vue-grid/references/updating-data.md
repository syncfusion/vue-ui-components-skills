# Updating Data Programmatically in Vue Grid

## Table of Contents
- [When to Use](#when-to-use)
- [Method Overview](#method-overview)
- [Cell Value Update](#cell-value-update)
- [Row Data Update](#row-data-update)
- [Data Transition (Add, Edit, Delete Records)](#data-transition-add-edit-delete-records)
- [High Frequency Updates](#high-frequency-updates)
- [Options API Difference](#options-api-difference)
- [Notes](#notes)

## When to Use

Use these methods to change grid data from code, with no user interaction in the grid. Typical cases are live dashboards, server pushes and buttons outside the grid.

Add the `Highlight` module and `enableHighlightOnDataChange` to flash updated cells. See [highlight-changes.md](highlight-changes.md).

## Method Overview

| Method | Sync/Async | Purpose |
| --- | --- | --- |
| `setCellValue(key, field, value)` | Sync | Updates one cell. Applies the change synchronously. |
| `setCellValueAsync(rowKey, field, value, delay?)` | Async | Same update, returns a `Promise` that resolves when the update is complete, including any remote data request. |
| `setRowData(key, data)` | Sync | Updates the data of one row. Applies the change synchronously. |
| `setRowDataAsync(key, value, delay?)` | Async | Same update, returns a `Promise` that resolves when the update is complete, including any remote data request. |
| `addRecord(data?)` | Sync | Starts a new entry. With no data, a blank form opens. |
| `startEdit()` | Sync | Puts the selected row in edit mode. |
| `deleteRecord()` | Sync | Removes the selected row. |
| `addRecordAsync(data)` | Async | Adds a record. Pass the new data object. |
| `updateRowAsync(index, data)` | Async | Updates one row. Pass the row index and the new data object. |
| `deleteRecordAsync(key?, data?)` | Async | Removes a record. Pass the primary key value and the row data. With no arguments it removes the selected row. |

Use an async method when the update involves a server call, or when a following action must wait until it finishes.

> The primary key column must be set with `isPrimaryKey` so the grid can find the row or cell to update.

## Cell Value Update

The `key` is the primary key value of the row.

```vue
<template>
  <ejs-button @click="updateOneCell">Update One Cell</ejs-button>
  <ejs-button @click="updateMultipleCells">Update Multiple Cells</ejs-button>
  <ejs-grid ref="grid" :dataSource="data" :filterSettings="filterSettings" :pageSettings="pageSettings">
    <e-columns>
      <e-column field="TaskNumber" headerText="Task Number" :isPrimaryKey="true" width="120"></e-column>
      <e-column field="Progress" headerText="Progress" width="120"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide, ref } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Sort, Filter, Page } from "@syncfusion/ej2-vue-grids";
import { ButtonComponent as EjsButton } from "@syncfusion/ej2-vue-buttons";
import { tasksData } from "./datasource.js";

const grid = ref(null);
const data = tasksData;
const filterSettings = { type: "Excel" };
const pageSettings = { pageSize: 8, pageCount: 4 };

const updateOneCell = () => {
  grid.value.ej2Instances.setCellValue(tasksData[2].TaskNumber, "Progress", Math.random());
};

const updateMultipleCells = async () => {
  const gridInstance = grid.value.ej2Instances;
  const updates = [0, 1, 3].map((i) => ({ key: tasksData[i].TaskNumber, field: "Progress", value: Math.random() }));
  for (const u of updates) {
    await gridInstance.setCellValueAsync(u.key, u.field, u.value, 0);
  }
};

provide("grid", [Sort, Filter, Page]);
</script>
```

## Row Data Update

```javascript
const gridInstance = grid.value.ej2Instances;

// Sync: update the "Cost" of row ITEM-1002
gridInstance.setRowData("ITEM-1002", { ItemID: "ITEM-1002", Cost: 12.5 });

// Async: update several rows and wait for all of them
await Promise.all(
  ["ITEM-1001", "ITEM-1002", "ITEM-1003"].map((id) =>
    gridInstance.setRowDataAsync(id, { ItemID: id, Cost: 15 }, 0)
  )
);
```

## Data Transition (Add, Edit, Delete Records)

Inject `Edit` and turn on the edit settings.

```vue
<template>
  <ejs-grid ref="grid" :dataSource="data" :editSettings="editSettings" :pageSettings="pageSettings" :filterSettings="filterSettings">
    <e-columns>
      <e-column field="SaleID" headerText="Sale ID" :isPrimaryKey="true" width="110"></e-column>
      <e-column field="ProductName" headerText="Product" width="150"></e-column>
      <e-column field="UnitsSold" headerText="Units" width="100"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide, ref } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Sort, Filter, Page, Edit } from "@syncfusion/ej2-vue-grids";
import { productSalesDetails } from "./datasource.js";

const grid = ref(null);
const data = productSalesDetails;
const filterSettings = { type: "Excel" };
const pageSettings = { pageSize: 8, pageCount: 4 };
const editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true };

// Sync
const addRecord = () => grid.value.ej2Instances.addRecord({ SaleID: "S-900", ProductName: "Smart Lamp", UnitsSold: 4 });
const deleteRecord = () => grid.value.ej2Instances.deleteRecord();   // removes the selected row

// Async
const addRecordAsync = async () => {
  const g = grid.value.ej2Instances;
  const records = [
    { SaleID: "S-901", ProductName: "Smart Watch", UnitsSold: 12 },
    { SaleID: "S-902", ProductName: "Gaming Laptop", UnitsSold: 6 }
  ];
  await Promise.all(records.map((r) => g.addRecordAsync(r)));
};

const updateRecordAsync = async () => {
  const g = grid.value.ej2Instances;
  const row = g.getCurrentViewRecords()[1];
  await g.updateRowAsync(1, { SaleID: row.SaleID, ProductName: "Phone Pro", UnitsSold: 3 });
};

const deleteRecordAsync = async () => {
  await grid.value.ej2Instances.deleteRecordAsync();   // removes the selected row
};

provide("grid", [Sort, Filter, Page, Edit]);
</script>
```

## High Frequency Updates

For many updates in a short time, compare `setCellValue` (sync) with `setCellValueAsync` (async). The doc sample updates the visible rows of a virtual-scroll grid and measures both with `performance.now()`.

```javascript
const gridInstance = grid.value.ej2Instances;
const visible = gridInstance.getCurrentViewRecords();

// Sync
visible.forEach((s) => gridInstance.setCellValue(s.StationID, "Revenue", updates.get(s.StationID)));

// Async: wait for every update
await Promise.all(
  visible.map((s) => gridInstance.setCellValueAsync(s.StationID, "Revenue", updates.get(s.StationID), 0))
);
```

The sample grid uses `:enableVirtualization="true"`, `height="480"`, a column with `:isPrimaryKey="true"` and `provide('grid', [VirtualScroll])`.

## Options API Difference

- Get the instance with `this.$refs.grid.ej2Instances` and call the same methods.
- Inject modules with `provide: { grid: [Sort, Filter, Page, Edit] }`.

## Notes

- Async methods return a `Promise`. Use `await` or `Promise.all`.
- `delay?` is optional. The doc samples pass `0`.
- Without `isPrimaryKey`, the grid cannot locate the row or cell.
