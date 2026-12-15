# Rows

## Table of Contents
- [When to Use](#when-to-use)
- [Customize Row Styles](#customize-row-styles)
- [Row Height](#row-height)
- [Full Width Rows](#full-width-rows)
- [Row Hover](#row-hover)
- [Empty Record Mode](#empty-record-mode)
- [Row Number Column](#row-number-column)
- [Frozen Rows](#frozen-rows)
- [Add a Row Programmatically](#add-a-row-programmatically)
- [Show or Hide a Row Externally](#show-or-hide-a-row-externally)
- [Get Row Data and Elements](#get-row-data-and-elements)
- [Row Template](#row-template)
- [Detail Template](#detail-template)
- [Row Drag and Drop](#row-drag-and-drop)
- [Row Spanning](#row-spanning)
- [Row Pinning](#row-pinning)
- [Row Selection](#row-selection)
- [Related References](#related-references)

## When to Use

Use this reference to style rows, set row heights, template rows, expand detail rows, drag rows, span cells across rows, pin rows to the top, or select rows.

Examples use Vue 3 Composition API (`<script setup>`, `provide('grid', [...])`). For the Options API, put handlers in `methods`, data in `data()`, and use `provide: { grid: [...] }`. Reach the grid through `this.$refs.grid.ej2Instances`.

## Customize Row Styles

### Using the rowDataBound event

`rowDataBound` fires for every row when it is bound. Add a CSS class to `args.row`.

```vue
<template>
  <ejs-grid :dataSource="data" :enableHover="false" :allowSelection="false" :height="315" :rowDataBound="rowDataBound">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="100"></e-column>
      <e-column field="Freight" headerText="Freight" textAlign="Right" format="C2" width="80"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

const rowDataBound = (args) => {
  if (args.data["Freight"] < 30) args.row.classList.add("below-30");
  else if (args.data["Freight"] < 80) args.row.classList.add("below-80");
  else args.row.classList.add("above-80");
};
</script>

<style>
.below-30 { background-color: rgb(211, 225, 248); }
.below-80 { background-color: rgb(163, 236, 217); }
.above-80 { background-color: rgb(220, 248, 177); }
</style>
```

The `queryCellInfo` event also customizes cells. It fires for every cell.

### Using CSS

| Target | CSS class |
|---|---|
| Alternate rows | `.e-grid .e-altrow` |
| Selected row | `.e-grid .e-row .e-selectionbackground` |

```css
.e-grid .e-altrow { background-color: #fafafa; }
.e-grid .e-row .e-selectionbackground { background-color: #f9920b; }
```

### Using methods

| Method | Returns |
|---|---|
| `getRowByIndex(index)` | Row element at the index |
| `getRowIndexByPrimaryKey(key)` | Row index for a primary key value or row data |
| `getRows()` | All row elements |
| `getRowInfo(target)` | Row data and index for a row or cell element |
| `getSelectedRowIndexes()` | Indexes of selected rows |
| `getSelectedRows()` | Selected row elements |

```js
// In the dataBound event
const customizeRows = () => {
  grid.value.getRowByIndex(2).style.background = "rgb(193, 228, 234)";
};
```

## Row Height

| Property | Purpose |
|---|---|
| `rowHeight` | Height of every row, including header and footer rows. Not for single cells. |
| `headerRowHeight` | Height of the header row |
| `footerRowHeight` | Height of the footer row (needs `aggregates`, inject `Aggregate`) |
| `args.rowHeight` in `rowDataBound` | Height of one row |
| `setRowHeight` callback | Per-row height from row data. Needs `enableDomVirtualization` and the `DomVirtualization` module. |

```vue
<ejs-grid :dataSource="data" :height="270" :headerRowHeight="50" :footerRowHeight="50" :rowHeight="100" :aggregates="aggregates">
```

Per-row height:

```js
const rowDataBound = (args) => {
  if (args.data["OrderID"] === 10249) args.rowHeight = 90;
};
```

Dynamic height with DOM virtualization. The callback returns pixels and does not change the data source.

```vue
<ejs-grid :dataSource="data" :enableDomVirtualization="true" height="400px" :setRowHeight="setRowHeight">
```

```js
import { DomVirtualization } from "@syncfusion/ej2-vue-grids";

function setRowHeight(row) {
  if (row.data.priority === "Critical") return 60;
  if (row.data.priority === "High") return 50;
  return 36;
}
provide("grid", [DomVirtualization]);
```

Notes:
- Virtual scrolling does not support different row heights. The docs suggest checking the row data in `rowDataBound`, then setting the height on `args.row` with `setAttribute`.
- Change `rowHeight` at runtime with `grid.value.ej2Instances.rowHeight = 60`.

## Full Width Rows

Set `args.colSpan` in `queryCellInfo` so one cell covers the row.

```js
const queryCellInfo = (args) => {
  if (args.column.field === "Name" && isFullWidthStatus(args.data.Status)) {
    args.colSpan = 12;
    args.cell.classList.add("full-width-row");
  }
};
```

## Row Hover

`enableHover` defaults to `true`. It applies to the whole grid, not to single rows or columns.

```js
grid.value.ej2Instances.enableHover = false;
```

### Row info on hover

Use `rowDataBound` with `getRowInfo(e.target)`.

```js
const rowDataBound = (args) => {
  args.row.addEventListener("mouseover", (e) => {
    const info = grid.value.getRowInfo(e.target);
    console.log(info.row.className, info.rowIndex);
  });
};
```

Caveat: `getRowInfo` only works inside the `rowDataBound` event as shown. Elsewhere it errors.

## Empty Record Mode

`emptyRecordMode` sets how the empty-record row shows when there is no data.

| Value | Behavior |
|---|---|
| `Sticky` | Row stays visible while scrolling |
| `Normal` | Row scrolls with the content |

```vue
<ejs-grid :dataSource="[]" emptyRecordMode="Sticky">
```

## Row Number Column

Set `type="RowNumber"` on a column. It is read-only and needs no data field. Numbers update after paging, sorting, filtering, and grouping.

```vue
<e-column type="RowNumber" textAlign="Center"></e-column>
```

## Frozen Rows

Set `frozenRows` to keep the top rows fixed while the rest scrolls vertically. Inject `Freeze`.

```vue
<ejs-grid :dataSource="data" height="315" :frozenRows="2" :allowSelection="false" :enableHover="false">
```

```js
import { Freeze } from "@syncfusion/ej2-vue-grids";
provide("grid", [Freeze]);
grid.value.ej2Instances.frozenRows = 3; // change at runtime
```

- Do not set frozen rows outside the grid viewport.
- Frozen grids support row virtualization.
- `frozenColumns` and `frozenRows` can be used together.
- Frozen line color:

```css
.e-grid .e-frozenrow-border { background-color: rgb(5, 114, 47); }
```

- A validation message in a frozen part (Left, Right, Fixed) blocks scrolling until the message is cleared.

### Deprecated methods

| Previous | Use now |
|---|---|
| `getMovableRows()`, `getFrozenRightRows()` | `getRows()`. Pick cells with `.e-unfreeze` (movable), `.e-rightfreeze`, `.e-leftfreeze`. |
| `getMovableRowByIndex()`, `getFrozenRowByIndex()`, `getFrozenRightRowByIndex()` | `getRowByIndex()` |
| `getMovableCellFromIndex()`, `getFrozenRightCellFromIndex()` | `getCellFromIndex()` |
| `getMovableDataRows()`, `getFrozenRightDataRows()`, `getFrozenDataRows()` | `getDataRows()` |
| `getMovableColumnHeaderByIndex()`, `getFrozenRightColumnHeaderByIndex()`, `getFrozenLeftColumnHeaderByIndex()` | `getColumnHeaderByIndex()` |

## Add a Row Programmatically

Use `addRecord(data, index)`. Inject `Edit` and set `editSettings`. If you omit `index`, the row is added at the end. Pass `0` to add at the top.

```js
import { Edit } from "@syncfusion/ej2-vue-grids";
const editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true };
grid.value.addRecord({ OrderID: 10500, CustomerID: "ABCDE", ShipCity: "Paris", Freight: 12.5, ShipName: "Island Trading" }, 0);
provide("grid", [Edit]);
```

## Show or Hide a Row Externally

Use `getRowsObject()` to find rows and `getRowByIndex()` to set `style.display`.

```js
let hiddenRows = [];
const onCheckBoxChange = (args) => {
  const rows = grid.value.ej2Instances.getRowsObject();
  if (args.checked) {
    rows.forEach((r) => {
      if (r.data.CustomerID === "VINET") {
        grid.value.getRowByIndex(r.index).style.display = "none";
        hiddenRows.push(r.index);
      }
    });
  } else {
    hiddenRows.forEach((i) => (grid.value.getRowByIndex(i).style.display = ""));
    hiddenRows = [];
  }
};
```

## Get Row Data and Elements

| Method | Use |
|---|---|
| `getRowByIndex(i)` | Row element |
| `getRowIndexByPrimaryKey(key)` | Index from primary key or row data |
| `getRowInfo(target)` | Row info from a cell element |
| `getRows()` | All row elements. Combine with `getRowInfo` for data. |
| `getSelectedRowIndexes()` | Selected indexes. Combine with `getRowByIndex` and `getRowInfo`. |
| `getSelectedRows()` | Selected row elements. Use `getRowInfo` for data. |

## Row Template

`rowTemplate` replaces the default row. Pass the slot name as a string and define a slot that returns a `<tr>`. Add one `<e-column>` per template `<td>` so headers line up.

```vue
<template>
  <ejs-grid :dataSource="data" height="335" :rowTemplate="'rowTemplate'" width="auto">
    <e-columns>
      <e-column headerText="Employee Image" width="150" textAlign="Center"></e-column>
      <e-column headerText="Employee Details" width="300" textAlign="Center"></e-column>
    </e-columns>
    <template v-slot:rowTemplate="{ data }">
      <tr>
        <td class="rowphoto"><img class="photo" :src="'/images/' + data.EmployeeID + '.png'" :alt="data.EmployeeID" /></td>
        <td class="details">{{ data.FirstName }} {{ data.LastName }} - {{ data.Title }}</td>
      </tr>
    </template>
  </ejs-grid>
</template>
```

- `columns.format` does not apply inside a row template. Write a function and call it in the template:

```js
import { Internationalization } from "@syncfusion/ej2-base";
const instance = new Internationalization();
const format = (value) => instance.formatDate(value, { skeleton: "yMd", type: "date" });
```

```vue
<td>{{ format(data.BirthDate) }}</td>
```

### Render Syncfusion controls in a row template

Put Syncfusion controls in the `<td>` cells. Pass each control its value from `data`.

```vue
<template>
  <ejs-grid :dataSource="data" :rowTemplate="'rowTemplate'">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="120"></e-column>
      <e-column field="Quantity" headerText="Quantity" width="170"></e-column>
      <e-column field="ShipAddress" headerText="Ship Address" width="170"></e-column>
      <e-column field="OrderDate" headerText="Order Date" width="120"></e-column>
      <e-column headerText="Order Status" width="120"></e-column>
    </e-columns>
    <template v-slot:rowTemplate="{ data }">
      <tr>
        <td class="rows"><ejs-chiplist width="50" :text="data.OrderID"></ejs-chiplist></td>
        <td class="rows"><ejs-numerictextbox width="150" :value="data.Quantity"></ejs-numerictextbox></td>
        <td class="rows">{{ data.ShipAddress }}</td>
        <td class="rows"><ejs-datepicker width="150" :value="data.OrderDate"></ejs-datepicker></td>
        <td class="rows">
          <ejs-dropdownlist width="150" :value="data.OrderStatus" :dataSource="dropData" :popupHeight="150" :popupWidth="150"></ejs-dropdownlist>
        </td>
      </tr>
    </template>
  </ejs-grid>
</template>

<script setup>
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns } from "@syncfusion/ej2-vue-grids";
import { ChipListComponent as EjsChiplist } from "@syncfusion/ej2-vue-buttons";
import { DatePickerComponent as EjsDatepicker } from "@syncfusion/ej2-vue-calendars";
import { DropDownListComponent as EjsDropdownlist } from "@syncfusion/ej2-vue-dropdowns";
import { NumericTextBoxComponent as EjsNumerictextbox } from "@syncfusion/ej2-vue-inputs";
import { employeeData } from "./datasource.js";
const data = employeeData;
const dropData = ["Order Placed", "Processing", "Delivered"];
</script>
```

### Render a chart in a row template

Give each chart a unique `id`. Inject `ColumnSeries` and `Category` for the chart.

```vue
<template>
  <ejs-grid :dataSource="data" height="400" :rowTemplate="'rowTemplate'" width="auto">
    <e-columns>
      <e-column field="Name" headerText="Employee Name" width="150"></e-column>
      <e-column field="Designation" headerText="Designation" width="150"></e-column>
      <e-column field="Team" headerText="Team(s)" width="150"></e-column>
      <e-column headerText="Employee Performance" width="300" textAlign="Center"></e-column>
    </e-columns>
    <template v-slot:rowTemplate="{ data }">
      <tr :style="{ maxHeight: '159px' }">
        <td><div>{{ data.Name }}</div></td>
        <td><div>{{ data.Designation }}</div></td>
        <td><div>{{ data.Team }}</div></td>
        <td>
          <ejs-chart :id="'chart-container-' + data.EmployeeID" :primaryXAxis="primaryXAxis" :dataSource="getChartData(data.EmployeeID)" height="150">
            <e-series-collection>
              <e-series type="Column" xName="month" yName="performance" name="Performance"></e-series>
            </e-series-collection>
          </ejs-chart>
        </td>
      </tr>
    </template>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns } from "@syncfusion/ej2-vue-grids";
import { ChartComponent as EjsChart, SeriesCollectionDirective as ESeriesCollection, SeriesDirective as ESeries, ColumnSeries, Category } from "@syncfusion/ej2-vue-charts";
import { employeeData, employeePerformanceData } from "./datasource.js";
const data = employeeData;
const primaryXAxis = { valueType: "Category" };
const getChartData = (employeeID) => {
  const employeePerformance = employeePerformanceData.find((emp) => emp.EmployeeID === employeeID);
  return employeePerformance ? employeePerformance.chartData : [];
};
provide("chart", [ColumnSeries, Category]);
</script>
```

Limitations. Row template is not compatible with: filtering, paging, sorting, searching, RTL, export, context menu, state persistence, selection, grouping, editing, frozen rows and columns, virtual and infinite scrolling, column chooser, column menu, detail row, foreign key column, resizing, reordering, aggregates, clipboard, adaptive view.

## Detail Template

Inject `DetailRow`. Set `detailTemplate` to a slot name. The slot gets the row `data`.

```vue
<template>
  <ejs-grid :dataSource="data" height="315" width="auto" :detailTemplate="'detailTemplate'">
    <e-columns>
      <e-column field="FirstName" headerText="First Name" width="140"></e-column>
      <e-column field="Country" headerText="Country" width="150"></e-column>
    </e-columns>
    <template v-slot:detailTemplate="{ data }">
      <div>{{ data.FirstName }} {{ data.LastName }}</div>
    </template>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, DetailRow } from "@syncfusion/ej2-vue-grids";
provide("grid", [DetailRow]);
</script>
```

### Render a custom component or grid in the detail row

Put a `<div class="custom-grid">` in the detail template. Handle `detailDataBound` (args: `DetailDataBoundEventArgs`, with `data` and `detailElement`) and create the grid there.

```vue
<template>
  <ejs-grid :dataSource="employeeData" height="315" width="auto" :detailDataBound="detailDataBound" :detailTemplate="'detailTemplate'">
    <e-columns>
      <e-column field="FirstName" headerText="First Name" width="140"></e-column>
      <e-column field="Country" headerText="Country" width="150"></e-column>
    </e-columns>
    <template v-slot:detailTemplate>
      <div class="custom-grid"></div>
    </template>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, DetailRow, Grid } from "@syncfusion/ej2-vue-grids";
import { data as orders, employeeData } from "./datasource.js";

const detailDataBound = (args) => {
  const detail = new Grid({
    dataSource: orders.filter((o) => o.EmployeeID === args.data.EmployeeID),
    columns: [
      { field: "OrderID", headerText: "Order ID", width: 110 },
      { field: "CustomerID", headerText: "Customer Name", width: 140 },
      { field: "ShipCountry", headerText: "Ship Country", width: 150 }
    ]
  });
  detail.appendTo(args.detailElement.querySelector(".custom-grid"));
};
provide("grid", [DetailRow]);
</script>
```

### Expand by an external button

Call `detailRowModule.expand(index)`. Detail rows are collapsed by default.

```js
grid.value.ej2Instances.detailRowModule.expand(rowIndex);
```

### Custom expand icon

```css
.e-grid .e-icon-grightarrow::before { content: "\e7a9"; }
.e-grid .e-icon-gdownarrow::before { content: "\e7fe"; }
```

Limitations. Detail template is not supported with: frozen rows and columns, immutable mode, virtual scrolling, print, row template, row spanning, column spanning, lazy load grouping, state persistence. See [hierarchical-binding.md](hierarchical-binding.md) for hierarchy grids and detail row events.

## Row Drag and Drop

Inject `RowDD`. Set `allowRowDragAndDrop` (default `false`). A drag icon appears in the row.

```vue
<ejs-grid :dataSource="data" :allowRowDragAndDrop="true" :selectionSettings="{ type: 'Multiple' }" height="400">
```

```js
import { RowDD, Page } from "@syncfusion/ej2-vue-grids";
provide("grid", [RowDD, Page]);
```

### Drag to another grid or component

Set `rowDropSettings.targetID` to the target's id. For two grids, point each at the other. Give each grid an `id`.

```vue
<ejs-grid id="Grid" :dataSource="data" :allowRowDragAndDrop="true" :rowDropSettings="{ targetID: 'DestGrid' }" :selectionSettings="{ type: 'Multiple' }">
<ejs-grid id="DestGrid" :dataSource="destData" :allowRowDragAndDrop="true" :rowDropSettings="{ targetID: 'Grid' }" :selectionSettings="{ type: 'Multiple' }">
```

For a custom component (for example a TreeGrid), handle `rowDrop`, set `args.cancel = true`, then move the data. `rowDrop` fires on a drop on a custom component whether or not the drop succeeds.

```js
const onRowDrop = (args) => {
  if (args.target.closest(".e-treegrid")) {
    args.cancel = true;
    const rowIndex = args.target.closest(".e-row") ? args.target.closest(".e-row").rowIndex : 0;
    args.data.forEach((rec) => {
      treegrid.value.addRecord(rec, rowIndex);
      grid.value.deleteRecord("taskID", rec);
    });
  }
};
provide("grid", [RowDD, Page, GridEdit]);
provide("treegrid", [RowDD, Page, TreeGridEdit]);
```

### Drag without drag icons

Set `rowDropSettings.targetID` to the grid's own id. The grid renders no helper icon. Cancel `rowDrop` and call `reorderRows(fromIndexes, toIndex)`.

```js
const rowDrop = (args) => {
  args.cancel = true;
  const value = [];
  for (let r = 0; r < args.rows.length; r++) value.push(args.fromIndex + r);
  grid.value.reorderRows(value, args.dropIndex);
};
```

### Events

| Event | Fires |
|---|---|
| `rowDragStartHelper` | On click on the drag icon or a row. Customize the drag element. Set `args.cancel = true` to block a drag. |
| `rowDragStart` | When dragging starts |
| `rowDrag` | Continuously while dragging |
| `rowDrop` | When the drag element is dropped on a target. `args.cancel` prevents the default action. |

Notes and limitations:
- Selection must be enabled so users can select rows first. For multiple rows, set `selectionSettings.type: 'Multiple'`.
- A single row can be dragged in the same grid without row selection.
- Not supported with virtual scrolling or frozen rows and columns.
- No built-in support with row template, detail template, or hierarchy grid.
- Inject `Selection` too if you use the drag events sample (`[RowDD, Page, Selection]`).

## Row Spanning

### Using queryCellInfo

Set `args.rowSpan` (and `args.colSpan`) in `queryCellInfo`. They can be used together. To skip spanning on a page, check `requestType` in the event args.

```js
const queryCellInfo = (args) => {
  if (args.data.EmployeeID === 10001) {
    if (args.column.field === "EmployeeName") args.rowSpan = 2;
    else if (args.column.field === "1:00") { args.colSpan = 3; args.rowSpan = 2; }
  }
};
```

The docs example sets `isPrimaryKey` on the `EmployeeID` column.

Limitations:
- `updateCell` does not support row spanning.
- Not compatible with: virtual scrolling, infinite scrolling, grouping, row drag and drop, autofill, inline editing, batch editing, CRUD.

### Using enableRowSpan

Set `enableRowSpan="true"` on the grid. It merges vertically adjacent cells with matching data, with no `queryCellInfo` code. To stop merging for a column, set `enableRowSpan` to `false` on that column.

```vue
<ejs-grid :dataSource="telecastData" :enableRowSpan="true" :enableHover="false" :allowSelection="false" :allowSorting="true"
  :allowTextWrap="true" :textWrapSettings="{ wrapMode: 'Content' }" gridLines="Both" height="450" width="auto">
  <e-columns>
    <e-column field="Channel" headerText="Channel" width="150" freeze="Left" :isPrimaryKey="true"></e-column>
    <e-column field="Program1AM" headerText="1 AM" width="110" :allowSorting="false"></e-column>
  </e-columns>
</ejs-grid>
```

```js
provide("grid", [Freeze, Sort]);
```

Limitations for `enableRowSpan`: virtualization, infinite scrolling, lazy load grouping, row drag and drop, column virtualization, detail template, editing, export, foreign key, hierarchy grid.

## Row Pinning

Set the `isRowPinned` callback. It gets each row's data and returns `true` to pin. It runs only at initial render. Pinned rows sit in a fixed region above the content. The grid's content height is unchanged.

```vue
<ejs-grid :dataSource="data" :isRowPinned="isRowPinned" height="200px">
  <e-columns>
    <e-column field="TaskID" headerText="Task ID" :isPrimaryKey="true" width="100"></e-column>
    <e-column field="Priority" headerText="Priority" width="120"></e-column>
    <e-column field="Status" headerText="Status" width="150"></e-column>
  </e-columns>
</ejs-grid>
```

```js
const isRowPinned = (data) => !!(data && data.Status === "Open" && data.Priority === "Critical");
provide("grid", []);
```

Required: a primary key column (`isPrimaryKey: true`) to map pinned rows to records.

| Topic | Behavior |
|---|---|
| Paging | Pinned rows are not counted in `pageSize`. With `pageSize` 10 and 2 pinned rows, 2 stay on top and 10 more show below. They stay fixed across pages. |
| Selection | Pinned rows select like normal rows. Their state syncs with the data rows by primary key, across paging, sorting, filtering, mouse, keyboard, and checkbox. `selectionSettings.persistSelection` is enabled automatically. |
| Filtering | Both the pinned area and the content show only matching rows. |
| Sorting | Pinned rows reorder by the same rules and stay on top. |
| CRUD | Edits and deletes sync between the pinned row and the original row. Inject `Edit`, `Toolbar`. |
| Dynamic pin | Context menu items `PinRow` and `UnpinRow`. Set `contextMenuItems: ['PinRow', 'UnpinRow']` and inject `ContextMenu`. |

```js
const contextMenuItems = ["PinRow", "UnpinRow"];
provide("grid", [Page, ContextMenu]);
```

Limitations. Row pinning is not compatible with: column and row spanning, row template, detail template, row drag and drop, grouping, aggregate, cell selection, frozen rows, Excel and PDF export, adaptive UI.

## Row Selection

Row selection lets users pick one or more rows with the mouse or arrow keys. Set `selectionSettings.mode` to `Row` or `Both`. Set `type` to `Single` or `Multiple`.

### Single row selection

```vue
<template>
  <ejs-grid :dataSource="data" :selectionSettings="selectionOptions">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="120" textAlign="Right"></e-column>
      <e-column field="CustomerID" headerText="Customer Name" width="150"></e-column>
      <e-column field="ShipCountry" headerText="Ship Country" width="150"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";
const selectionOptions = { mode: "Row", type: "Single" };
</script>
```

### Multiple row selection

Set `type` to `Multiple`. Inject `Page` if you use paging.

```vue
<ejs-grid :dataSource="data" :allowPaging="true" :selectionSettings="{ mode: 'Row', type: 'Multiple' }">
```

```js
import { Page } from "@syncfusion/ej2-vue-grids";
provide("grid", [Page]);
```

To select several rows with one click each, without Ctrl or Shift, set `enableSimpleMultiRowSelection` to `true`. Click a selected row again to clear it.

```js
grid.value.ej2Instances.selectionSettings.enableSimpleMultiRowSelection = true;
```

### Select rows in code

| Method or property | Use |
|---|---|
| `selectedRowIndex` | Select one row at initial render, for example `:selectedRowIndex="1"` |
| `selectRow(index)` | Select the row at an index on the current page |
| `selectRows(indexes)` | Select several rows by index |
| `clearRowSelection()` | Clear all row selection. Works with `Single` or `Multiple`. |
| `selectionModule.deselectRow(index)` | Deselect one row |
| `getSelectedRowIndexes()` | Indexes of selected rows |
| `getSelectedRecords()` | Data for selected rows |

```js
grid.value.ej2Instances.selectRow(3);
grid.value.ej2Instances.clearRowSelection();
grid.value.ej2Instances.selectionModule.deselectRow(0);
```

- To select a row on another page, change the page with `pagerModule.goToPage(page)`, then call `selectRow`. Do this after the page change finishes, for example in `actionComplete`.
- To keep selected records across pages, set `selectionSettings.persistSelection: true`. Set a primary key column (`isPrimaryKey: true`) for it to work.

### Row selection events

| Event | Fires |
|---|---|
| `rowSelecting` | Before a row is selected. Set `args.cancel = true` to block it. |
| `rowSelected` | After a row is selected |
| `rowDeselecting` | Just before a selected row is deselected. Run checks here. |
| `rowDeselected` | After a selected row is deselected |

```js
const rowSelecting = (args) => {
  if (args.data.CustomerID === "VINET") args.cancel = true;
};
```

### Selected row background

Override `.e-selectionbackground` to change the selected row color.

```css
.e-grid td.e-selectionbackground {
  background-color: #00b7ea;
}
```

Options API: the same settings go in `data()` (for example `selectionOptions: { mode: "Row", type: "Single" }`), and the grid methods are called through `this.$refs.grid.ej2Instances`.

## Related References

- [selection.md](selection.md) for row selection
- [grouping.md](grouping.md) for grouped rows
- [hierarchical-binding.md](hierarchical-binding.md) for hierarchy grids
