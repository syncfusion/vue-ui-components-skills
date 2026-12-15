# Printing

## Table of Contents
- [When to Use](#when-to-use)
- [Enable Printing](#enable-printing)
- [Print Toolbar](#print-toolbar)
- [Print Modes](#print-modes)
- [Print Customization](#print-customization)
- [Print Events](#print-events)
- [Limitations](#limitations)

## When to Use

Use this reference when you need to:
- Enable grid printing functionality
- Print all pages, the current page or selected rows
- Print hierarchy and master-detail grids
- Add a title, keep styles or print other components with the grid
- Show or hide columns while printing
- Handle print events

## Enable Printing

Add `Print` to the `toolbar` property and inject the `Toolbar` module. The toolbar then shows a Print item.

### Basic Printing
```vue
<template>
  <ejs-grid :dataSource="data" :toolbar="toolbar" height="272px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Toolbar } from "@syncfusion/ej2-vue-grids";
import { provide } from 'vue';

const toolbar = ['Print'];
provide('grid', [Toolbar]);
</script>
```

Options API: put `toolbar: ['Print']` in `data()` and use `provide: { grid: [Toolbar] }`.

### Print with an External Button
Call the `print` method on the grid instance.

```vue
<template>
  <div style="padding-bottom: 20px">
    <ejs-button cssClass="e-danger" v-on:click="onClick">Print</ejs-button>
  </div>
  <ejs-grid ref="grid" :dataSource="data" height="280px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
      <e-column field="ShipName" headerText="Ship Name" width="150"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { ref } from 'vue';
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns } from "@syncfusion/ej2-vue-grids";
import { ButtonComponent as EjsButton } from "@syncfusion/ej2-vue-buttons";
import { data } from "./datasource.js";

const grid = ref(null);
const onClick = () => {
  grid.value.ej2Instances.print();
};
</script>
```

Options API: `this.$refs.grid.ej2Instances.print()`.

### Page Setup
Layout, paper size and margins cannot be set in JavaScript. Users set them in the browser print dialog.

## Print Toolbar

```vue
<script setup>
const toolbar = ['Add', 'Edit', 'Delete', 'Print', 'ExcelExport', 'PdfExport'];
</script>
```

## Print Modes

`printMode` is a grid property (not part of `pageSettings`).

| Value | Behavior |
|---|---|
| `AllPages` | Default. Prints all pages. |
| `CurrentPage` | Prints only the visible page. |

Needs `Page` and `Toolbar` injected when paging is on.

```vue
<ejs-grid ref="grid" :dataSource="data" :allowPaging="true" :pageSettings="{ pageSize: 6 }"
  :toolbar="['Print']" printMode="CurrentPage">
```

Change it at run time: `grid.value.ej2Instances.printMode = 'CurrentPage'`.

### Print Only Selected Records
Replace the print grid body in the `beforePrint` event.

```vue
<template>
  <ejs-grid ref="grid" :dataSource="data" :pageSettings="pageSettings" :selectionSettings="selectionSettings"
    :beforePrint="beforePrint" :allowPaging="true" :toolbar="toolbar">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
      <e-column field="ShipName" headerText="Ship Name" width="150"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide, ref } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Toolbar, Page } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

const toolbar = ["Print"];
const pageSettings = { pageSize: 6 };
const selectionSettings = { type: "Multiple" };
const grid = ref(null);

const beforePrint = (args) => {
  let rows = grid.value.ej2Instances.getSelectedRows();
  if (rows.length) {
    args.element["ej2_instances"][0].getContent().querySelector("tbody").remove();
    const tbody = document.createElement("tbody");
    rows = [...rows];
    rows.forEach((r) => tbody.appendChild(r.cloneNode(true)));
    args.element["ej2_instances"][0].getContentTable().appendChild(tbody);
  }
};

provide("grid", [Page, Toolbar]);
</script>
```

Inject `Page` and `Toolbar`. The `beforePrint` handler replaces the print grid rows with the selected rows.

## Print Customization

### Print Hierarchy Grid
Use the `hierarchyPrintMode` grid property. Inject `DetailRow`, `Toolbar` and `Page`.

| Mode | Behavior |
|---|---|
| `Expanded` | Default. Parent grid with expanded child grids. |
| `All` | Parent grid with all child grids, expanded or not. |
| `None` | Parent grid only. |

```vue
<ejs-grid :dataSource="employeeData" :childGrid="childGrid" :toolbar="['Print']" :hierarchyPrintMode="hierarchyPrintMode">
```

#### Print Expanded Children from Other Pages
By default only expanded children on the current page print. To include other pages, keep the expanded state on paging and merge it into the print grid:

- In `actionBegin` (when `args.requestType === 'paging'`), save the expanded rows of `args.previousPage` using `getPrintGridModel(gridRow.childGrid, 'Expanded')`.
- In `load`, register `grid.ej2Instances.on('printGrid-Init', handler)`.
- In the handler, set `args.printgrid.expandedRows = extend({}, savedRows, args.printgrid.expandedRows)`.

Import `getPrintGridModel` from `@syncfusion/ej2-vue-grids` and `extend` from `@syncfusion/ej2-base`. Use `hierarchyPrintMode="Expanded"`. The expanded index is `gridRow.index + page * pageSize - pageSize` when paging is on.

### Print Master-Detail Grid
Only the master prints by default. Append the detail grid in `beforePrint`:

```javascript
const beforePrint = (args) => {
  const customEle = document.createElement('div');
  customEle.innerHTML = document.getElementsByClassName('e-statustext')[0].innerHTML +
    grid.value.ej2Instances.element.innerHTML;
  customEle.appendChild(document.createElement('br'));
  args.element.append(customEle);
};
```

Inject `Toolbar` (and `Print`) on the master grid.

### Add a Title
```javascript
const beforePrint = (args) => {
  const div = document.createElement('div');
  div.innerHTML = 'Title here';
  div.style.textAlign = 'center';
  div.style.fontSize = '25px';
  args.element.insertBefore(div, args.element.childNodes[0]);
};
```

### Retain Grid Styles
Add a `<style>` element to `document.head` in `beforePrint`. Use `!important` rules for `.e-grid .e-headercell`, `.e-grid .e-row .e-rowcell` and `.e-grid .e-altrow .e-rowcell`.

### Print Grid with Other Components
Clone the other component in `beforePrint` and append it to `args.element`:

```javascript
const beforePrint = (args) => {
  args.element.appendChild(chart.value.$el.cloneNode(true));
};
```

In the sample, `printMode="CurrentPage"` is used. The chart data is updated in `dataBound` and in `actionComplete` for paging with `getCurrentViewRecords()`.

### Show or Hide Columns While Printing
Change `column.visible` in `toolbarClick`, then reset it in `printComplete`.

```vue
<script setup>
const toolbarClick = () => {
  for (const column of grid.value.ej2Instances.columns) {
    if (column.field === 'CustomerID') column.visible = true;
    else if (column.field === 'ShipCity') column.visible = false;
  }
};
const printComplete = () => {
  for (const column of grid.value.ej2Instances.columns) {
    if (column.field === 'CustomerID') column.visible = false;
    else if (column.field === 'ShipCity') column.visible = true;
  }
};
</script>
```

Bind them as `:toolbarClick="toolbarClick"` and `:printComplete="printComplete"`.

### Many Columns
If columns are cut off, the user changes the Scale option in the browser print panel.

## Print Events

| Event | Use |
|---|---|
| `beforePrint` | Runs before print. `args.element` is the print grid element. Edit it to add titles, rows, styles or other components. |
| `printComplete` | Runs after print. Reset changes here. |
| `toolbarClick` | Runs on toolbar click. Can change columns before print. |
| `load` / `actionBegin` | Used to keep expanded state across pages. |

## Limitations

- Printing many rows at once can slow or hang the browser.
- Row and column virtualization do not work during print.
- For big data, export to Excel, CSV or PDF and print from a desktop app.
