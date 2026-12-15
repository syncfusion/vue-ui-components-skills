# Status Bar in the Vue Grid

## Table of Contents
- [When to Use](#when-to-use)
- [Enable the Status Bar](#enable-the-status-bar)
- [Built-in Panels](#built-in-panels)
- [Selected Cell Aggregates](#selected-cell-aggregates)
- [Value Formatting](#value-formatting)
- [Custom Panel](#custom-panel)

## When to Use

Use the status bar to show live grid information such as row counts, selected row count and aggregates of selected cells. It updates when data, filtering or selection changes. Read a rendered panel at runtime with `getStatusPanel(key)`.

## Enable the Status Bar

Set `enableStatusBar` to `true`, configure `statusBarSettings.items`, and provide the `StatusBar` module. The panels depend on other features, so provide `Filter`, `Selection` and `Sort` when you use them.

```html
<ejs-grid :dataSource="data" :allowFiltering="true" :filterSettings="filterSettings" :allowSorting="true"
  :allowSelection="true" :selectionSettings="selectionSettings"
  :enableStatusBar="true" :statusBarSettings="statusBarSettings" height="320px">
  <e-columns>
    <e-column field="ProductID" headerText="Product ID" width="120" textAlign="Right" :isPrimaryKey="true"></e-column>
    <e-column field="ProductName" headerText="Product Name" width="160"></e-column>
    <e-column field="SellingPrice" headerText="Selling Price" width="140" format="C2" textAlign="Right"></e-column>
  </e-columns>
</ejs-grid>
```

```js
import { Filter, Selection, Sort, StatusBar } from "@syncfusion/ej2-vue-grids";

const filterSettings = { type: "Excel" };
const selectionSettings = { mode: "Row", type: "Multiple" };
const statusBarSettings = {
  items: [
    { key: "totalRows", type: "TotalRowCount", position: "Left" },
    { key: "filteredRows", type: "FilteredRowCount", position: "Left" },
    { key: "filteredTotalRows", type: "TotalAndFilteredRowCount", position: "Right" },
    { key: "selectedCount", type: "SelectedRowCount", position: "Center" }
  ]
};
provide("grid", [Filter, Selection, Sort, StatusBar]);
```

**Options API:** keep the settings in `data()` and use `provide: { grid: [Filter, Selection, Sort, StatusBar] }`.

## Built-in Panels

Each item has a `key` (used with `getStatusPanel(key)`), a `type`, a `position` (`Left`, `Center` or `Right`) and optional `statusPanelParams`.

| Type | Shows |
| --- | --- |
| `TotalRowCount` | Total rows in the Grid. |
| `FilteredRowCount` | Rows after filtering. |
| `TotalAndFilteredRowCount` | Both counts. |
| `SelectedRowCount` | Number of selected rows. |
| `SelectedCellAggregates` | Aggregates of the selected cells. |
| `Custom` | Your own content. |

## Selected Cell Aggregates

Set `selectionSettings.mode` to `'Cell'` with `type: 'Multiple'`. List the aggregates in `statusPanelParams.aggregateFunctions`: `Sum`, `Avg`, `Min`, `Max` or `Count`.

```js
const selectionSettings = { mode: "Cell", type: "Multiple" };
const statusBarSettings = {
  items: [{
    key: "selectedAgg",
    type: "SelectedCellAggregates",
    position: "Right",
    statusPanelParams: { aggregateFunctions: ["Avg", "Sum", "Max"] }
  }]
};
```

## Value Formatting

Format a panel value with `statusPanelParams.valueFormatter`.

```js
const statusBarSettings = {
  items: [{
    key: "totalRows",
    type: "TotalRowCount",
    position: "Left",
    statusPanelParams: { valueFormatter: (params) => params.value.toLocaleString() }
  }]
};
```

## Custom Panel

Use `type: "Custom"` and return an element from `statusPanelParams.template`. The template receives a panel context.

```js
const statusBarSettings = {
  items: [{
    key: "custom",
    type: "Custom",
    position: "Right",
    statusPanelParams: {
      template: (context) => {
        const panel = document.createElement("div");
        panel.textContent = "Total Revenue: " + context.totalCount;
        return panel;
      }
    }
  }]
};
```

See the [Vue Grid status bar documentation](https://help.syncfusion.com/grid-sdk/vue/data-grid/status-bar) for full samples.
