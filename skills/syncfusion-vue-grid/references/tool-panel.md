# Tool Panel (Side Bar) in the Vue Grid

## Table of Contents
- [When to Use](#when-to-use)
- [Enable the Tool Panel](#enable-the-tool-panel)
- [Required Modules](#required-modules)
- [Tool Panel Settings](#tool-panel-settings)
- [Columns and Filters Panels](#columns-and-filters-panels)
- [Edit Panel](#edit-panel)
- [Custom Panel](#custom-panel)

## When to Use

Use the tool panel when users need column visibility, filters, bulk edits or custom content in a side bar inside the Grid. Each panel opens from a button on the side bar.

## Enable the Tool Panel

Set `enableToolPanel` to `true` and list the panels in `toolPanelSettings.toolPanels`. The built-in panels are `Columns`, `Filters` and `Edit`. A `Custom` panel renders your own content through `template`.

Each entry in `toolPanels` is a panel name such as `'Columns'`, or an object. For built-in panels the object needs only `type`; `id` and `headerText` are optional. A `Custom` panel also needs `template`.

> **CRITICAL:** The tool panel needs the `SideBar` module in addition to the modules of the panels you use. Provide them through `provide`. A missing module causes no error. The panel or its features just do not work.

## Required Modules

| Panel | Modules to provide |
| --- | --- |
| `Columns` | `SideBar`, `ColumnChooser` (add `Reorder` for reordering, `Group` and `Aggregate` for the row group and values areas) |
| `Filters` | `SideBar`, `Filter` |
| `Edit` | `SideBar`, `Edit`, `Selection` |
| `Custom` | `SideBar` |

## Tool Panel Settings

| Property | Description |
| --- | --- |
| `toolPanels` | Panels shown in the side bar, in order. |
| `position` | `Left` or `Right`. |
| `type` | `Push` opens the side bar beside the Grid and shrinks the Grid content. `Over` opens it on top without resizing. |
| `width` | Side bar width in pixels. |

## Columns and Filters Panels

The Columns panel lists the columns with checkboxes. Clear a checkbox to hide a column. The Filters panel lists every filterable column. Expand a column, set the filter and apply it. Add `Columns` and `Filters` to `toolPanels`, set `allowFiltering` to `true` and provide `ColumnChooser` and `Filter`.

**Reorder columns.** Set `allowReordering` to `true` on the Grid and in `columnChooserSettings`, and provide `Reorder`. Drag a column in the panel to move it in the Grid.

**Group and aggregate by drag and drop.** With `Group`, `Aggregate` and `allowGrouping`, the Columns panel also shows:
- **Row Groups:** drop a column to group by it. Remove it to ungroup.
- **Values:** drop a column to add an aggregate. Pick the type, such as Sum or Average, from the menu on the item.

```html
<template>
  <ejs-grid :dataSource='data' height='320px' :enableToolPanel='true' :toolPanelSettings='toolPanelSettings' :allowFiltering='true' :allowGrouping='true' :allowReordering='true' :columnChooserSettings='columnChooserSettings'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' width='140' textAlign='Right'></e-column>
      <e-column field='CustomerID' headerText='Customer ID' width='140'></e-column>
      <e-column field='ShipCity' headerText='Ship City' width='140'></e-column>
      <e-column field='ShipCountry' headerText='Ship Country' width='140'></e-column>
      <e-column field='Freight' headerText='Freight' width='140' textAlign='Right' format='C2'></e-column>
    </e-columns>
  </ejs-grid>
</template>
<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Filter, Reorder, ColumnChooser, Group, Aggregate, SideBar } from "@syncfusion/ej2-vue-grids";
import { data } from './datasource.js';

const toolPanelSettings = { position: 'Right', width: 300, toolPanels: ['Columns', 'Filters'] };
const columnChooserSettings = { allowReordering: true };
provide('grid', [Filter, Reorder, ColumnChooser, Group, Aggregate, SideBar]);
</script>
```

**Options API:** register the components in `components`, keep the settings in `data()` and use `provide: { grid: [Filter, Reorder, ColumnChooser, Group, Aggregate, SideBar] }`.

## Edit Panel

The Edit panel updates the selected records. Select one or more rows, change a value in the panel and it applies to all selected rows. It needs:
- `editSettings.allowEditing: true`
- `isPrimaryKey` on a column
- `selectionSettings.type: 'Multiple'`
- `'Edit'` in `toolPanels`
- the `Edit` and `Selection` modules

```html
<ejs-grid :dataSource='data' height='320px' :enableToolPanel='true' :toolPanelSettings='toolPanelSettings' :editSettings='editSettings' :selectionSettings='selectionSettings'>
  <e-columns>
    <e-column field='EmployeeID' headerText='Employee ID' width='140' textAlign='Right' :isPrimaryKey='true'></e-column>
    <e-column field='Name' headerText='Name' width='140'></e-column>
    <e-column field='Salary' headerText='Salary' width='140' textAlign='Right' format='C0'></e-column>
  </e-columns>
</ejs-grid>
```

```js
const toolPanelSettings = { position: 'Right', width: 300, toolPanels: ['Edit', 'Columns'] };
const editSettings = { allowEditing: true, mode: 'Normal' };
const selectionSettings = { type: 'Multiple' };
provide('grid', [Edit, Selection, ColumnChooser, SideBar]);
```

## Custom Panel

Add an object with `type: 'Custom'` and put the content in `template`. `id` and `headerText` are optional.

```js
const toolPanelSettings = {
  position: 'Left',
  width: 300,
  toolPanels: ['Columns', { type: 'Custom', template: '#customPanelTemplate' }]
};
provide('grid', [ColumnChooser, SideBar]);
```

See the [Vue Grid tool panel documentation](https://help.syncfusion.com/grid-sdk/vue/data-grid/tool-panel) for full samples.
