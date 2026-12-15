# Adaptive UI

## Table of Contents
- [When to Use This Guide](#when-to-use-this-guide)
- [Enable Adaptive UI](#enable-adaptive-ui)
- [Adaptive Dialogs](#adaptive-dialogs)
- [Vertical Row Rendering](#vertical-row-rendering)
- [Adaptive Layout on Small Screens Only](#adaptive-layout-on-small-screens-only)
- [Related References](#related-references)

## When to Use This Guide

Use this reference when the grid must work on small screens. Adaptive UI changes the filter, sort, column chooser, column menu and edit dialogs. It can also show each row as a vertical list.

Examples use Vue 3 Composition API (`<script setup>`, `provide('grid', [...])`). For the Options API, put handlers in `methods`, data in `data()`, and use `provide: { grid: [...] }`. Reach the grid through `this.$refs.grid.ej2Instances`.

## Enable Adaptive UI

Set `enableAdaptiveUI` to `true`. The grid then renders the adaptive layout for its dialogs and can render rows vertically.

| Property | Values | Purpose |
|---|---|---|
| `enableAdaptiveUI` | `true` / `false` | Turns on the adaptive layout. Needed for vertical rows. |
| `rowRenderingMode` | `Horizontal` (default), `Vertical` | Row layout. |
| `adaptiveUIMode` | `Both` (default), `Mobile` | Where the adaptive layout renders. `Mobile` limits it to small screens. |
| `adaptiveDlgTarget` | HTMLElement | Element that holds the adaptive dialogs. Set it in the `load` event. |

> The column menu works only when `rowRenderingMode` is `Horizontal`.

## Adaptive Dialogs

The docs wrap the grid in an `e-mobile-content` element. The `load` event sets `adaptiveDlgTarget` to that element, so the dialogs open inside it.

```vue
<template>
  <div class="e-mobile-content">
    <ejs-grid ref="grid" :dataSource="data" height="100%" :enableAdaptiveUI="true"
      :allowPaging="true" :allowSorting="true" :allowFiltering="true"
      :editSettings="editSettings" :toolbar="toolbar" :filterSettings="filterSettings" :load="load">
      <e-columns>
        <e-column field="SNO" headerText="S NO" width="150" :isPrimaryKey="true" :validationRules="orderidrules"></e-column>
        <e-column field="Model" headerText="Model Name" width="200" editType="dropdownedit" :validationRules="customeridrules"></e-column>
        <e-column field="Developer" headerText="Developer" width="200" :validationRules="customeridrules" :filter="menuFilter"></e-column>
        <e-column field="AndroidVersion" headerText="Android Version" width="200" :filter="checkboxFilter"></e-column>
      </e-columns>
    </ejs-grid>
  </div>
</template>

<script setup>
import { provide, ref } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Filter, Sort, Edit, Toolbar, Page } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

const grid = ref(null);
const orderidrules = { required: true, number: true };
const customeridrules = { required: true };
const editSettings = { allowAdding: true, allowEditing: true, allowDeleting: true, mode: "Dialog" };
const toolbar = ["Add", "Edit", "Delete", "Update", "Cancel", "Search"];
const filterSettings = { type: "Excel" };
const menuFilter = { type: "Menu" };
const checkboxFilter = { type: "CheckBox" };

const load = () => {
  grid.value.ej2Instances.adaptiveDlgTarget = document.getElementsByClassName("e-mobile-content")[0];
};
provide("grid", [Filter, Sort, Edit, Toolbar, Page]);
</script>
```

Options API: register `ejs-grid`, `e-columns`, `e-column` in `components`, put `load` in `methods` (use `this.$refs.grid.ej2Instances`), and use `provide: { grid: [Filter, Sort, Edit, Toolbar, Page] }`.

## Vertical Row Rendering

Set `rowRenderingMode` to `Vertical`. `enableAdaptiveUI` must be `true`. The default is `Horizontal`. Change it at run time with `grid.value.ej2Instances.rowRenderingMode = "Vertical"`.

The docs example uses a DropDownList to switch between the two modes:

```vue
<template>
  <ejs-dropdownlist index="0" width="150" :dataSource="dropDownData" :change="changeAlignment"></ejs-dropdownlist>
  <div class="e-mobile-content">
    <ejs-grid ref="grid" :dataSource="data" height="100%" :enableAdaptiveUI="true"
      :allowPaging="true" :allowSorting="true" :allowFiltering="true"
      :editSettings="editSettings" :toolbar="toolbar" :filterSettings="filterSettings" :load="load">
      <e-columns>
        <e-column field="SNO" headerText="S NO" width="150" :isPrimaryKey="true" :validationRules="orderidrules"></e-column>
        <e-column field="Model" headerText="Model Name" width="200" editType="dropdownedit" :validationRules="customeridrules"></e-column>
        <e-column field="Developer" headerText="Developer" width="200" :validationRules="customeridrules" :filter="menuFilter"></e-column>
        <e-column field="AndroidVersion" headerText="Android Version" width="200" :filter="checkboxFilter"></e-column>
      </e-columns>
      <e-aggregates>
        <e-aggregate>
          <e-columns>
            <e-column type="Count" field="Model" :footerTemplate="'sumTemplate'"></e-column>
            <template v-slot:sumTemplate="{ data }"><span>Total Models: {{ data.Count }}</span></template>
          </e-columns>
        </e-aggregate>
      </e-aggregates>
    </ejs-grid>
  </div>
</template>

<script setup>
import { provide, ref } from "vue";
import { DropDownListComponent as EjsDropdownlist } from "@syncfusion/ej2-vue-dropdowns";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, AggregateDirective as EAggregate, AggregatesDirective as EAggregates, Filter, Sort, Edit, Toolbar, Page, Aggregate } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

const grid = ref(null);
const orderidrules = { required: true, number: true };
const customeridrules = { required: true };
const editSettings = { allowAdding: true, allowEditing: true, allowDeleting: true, mode: "Dialog" };
const toolbar = ["Add", "Edit", "Delete", "Update", "Cancel", "Search"];
const filterSettings = { type: "Excel" };
const menuFilter = { type: "Menu" };
const checkboxFilter = { type: "CheckBox" };
const dropDownData = [
  { text: "Horizontal", value: "Horizontal" },
  { text: "Vertical", value: "Vertical" }
];

const load = () => {
  grid.value.ej2Instances.adaptiveDlgTarget = document.getElementsByClassName("e-mobile-content")[0];
};
const changeAlignment = (args) => {
  grid.value.ej2Instances.rowRenderingMode = args.value;
};
provide("grid", [Filter, Sort, Edit, Toolbar, Page, Aggregate]);
</script>
```

Features that work in vertical rendering:
- Paging, including the page size dropdown
- Sorting
- Filtering
- Selection
- Dialog editing
- Aggregate
- Infinite scroll
- Toolbar items for Add, Filter, Sort, Edit, Delete, Search and a toolbar template, when their feature is on. A three-dot icon holds ColumnChooser, Print, PdfExport, ExcelExport and CsvExport, when those are on.

## Adaptive Layout on Small Screens Only

By default, `enableAdaptiveUI: true` renders the adaptive layout on mobile and on desktop. Set `adaptiveUIMode` to `Mobile` to limit it to small screens. `rowRenderingMode` applies to the adaptive layout based on `adaptiveUIMode`.

```vue
<template>
  <div class="e-mobile-content">
    <ejs-grid ref="grid" id="Grid" :dataSource="data" height="100%" :enableAdaptiveUI="true"
      adaptiveUIMode="Mobile" :allowPaging="true" :allowSorting="true" :allowFiltering="true"
      :allowGrouping="true" :allowExcelExport="true" :allowPdfExport="true" :showColumnChooser="true"
      :editSettings="editSettings" :toolbar="toolbar" :filterSettings="filterSettings"
      :selectionSettings="selectionSettings" :load="load" :toolbarClick="toolbarClick">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="120" textAlign="Right" :isPrimaryKey="true"></e-column>
        <e-column field="CustomerID" headerText="Customer Name" width="160" :validationRules="customeridrules"></e-column>
        <e-column field="Freight" headerText="Freight" width="150" format="C2" textAlign="Right" editType="numericedit"></e-column>
        <e-column field="OrderDate" headerText="Order Date" width="200" :format="dateFormat" textAlign="Right" editType="datepickeredit"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" width="150" editType="dropdownedit"></e-column>
      </e-columns>
    </ejs-grid>
  </div>
</template>

<script setup>
import { provide, ref } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Filter, Sort, Edit, Toolbar, Page, ColumnChooser, Group, ExcelExport, PdfExport } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

const grid = ref(null);
const customeridrules = { required: true };
const dateFormat = { type: "dateTime", format: "M/d/y hh:mm a" };
const editSettings = { allowAdding: true, allowEditing: true, allowDeleting: true, mode: "Dialog" };
const toolbar = ["Add", "Edit", "Delete", "Update", "Cancel", "Search", "ColumnChooser", "ExcelExport", "PdfExport"];
const filterSettings = { type: "Excel" };
const selectionSettings = { type: "Multiple" };

const load = () => {
  grid.value.ej2Instances.adaptiveDlgTarget = document.getElementsByClassName("e-mobile-content")[0];
};
const toolbarClick = (args) => {
  switch (args.item.id) {
    case "Grid_pdfexport":
      grid.value.pdfExport();
      break;
    case "Grid_excelexport":
      grid.value.excelExport();
      break;
  }
};
provide("grid", [Filter, Sort, Edit, Toolbar, Page, ColumnChooser, Group, ExcelExport, PdfExport]);
</script>
```

Options API: put `load` and `toolbarClick` in `methods`. Call `this.$refs.grid.pdfExport()` and `this.$refs.grid.excelExport()` in `toolbarClick`.

## Related References

- [rows.md](rows.md) for row templates and row styling
- [columns.md](columns.md) for `hideAtMedia` on columns
- [selection.md](selection.md) for row selection
- [module.md](module.md) for the modules to inject
</content>
