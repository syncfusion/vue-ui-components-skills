# Grouping in Vue Grid

## Table of Contents
- [When to Use](#when-to-use)
- [Enable Grouping](#enable-grouping)
- [groupSettings Properties](#groupsettings-properties)
- [Initial Group](#initial-group)
- [Prevent Grouping for Specific Columns](#prevent-grouping-for-specific-columns)
- [Hide the Drop Area](#hide-the-drop-area)
- [Show the Grouped Column](#show-the-grouped-column)
- [Reorder Grouped Columns](#reorder-grouped-columns)
- [Sort Grouped Columns](#sort-grouped-columns)
- [Group with Paging](#group-with-paging)
- [Group by Format](#group-by-format)
- [Show Grouped Rows Based on Page Size](#show-grouped-rows-based-on-page-size)
- [Collapse All at Initial Render](#collapse-all-at-initial-render)
- [Expand Groups by Level](#expand-groups-by-level)
- [Group or Ungroup Externally](#group-or-ungroup-externally)
- [Expand or Collapse Externally](#expand-or-collapse-externally)
- [Clear Grouping](#clear-grouping)
- [Grouping Events](#grouping-events)
- [Caption Template](#caption-template)
- [Lazy Load Grouping](#lazy-load-grouping)
- [Styling Grouped Rows](#styling-grouped-rows)
- [Limitations](#limitations)
- [Related References](#related-references)

## When to Use

Use grouping to organize rows into a hierarchy that users can expand and collapse. Users drag column headers into the group drop area. You can also group in code.

Examples use Vue 3 Composition API (`<script setup>`, `provide('grid', [...])`). For the Options API, put settings in `data()`, handlers in `methods`, use `provide: { grid: [...] }`, and reach the grid with `this.$refs.grid.ej2Instances`.

## Enable Grouping

Inject the `Group` module and set `allowGrouping` to `true`.

```vue
<template>
  <ejs-grid :dataSource="data" :allowGrouping="true" height="267px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
      <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Group } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

provide("grid", [Group]);
</script>
```

Columns can be grouped and ungrouped with `groupColumn` and `ungroupColumn`. To block grouping for one column, set `columns.allowGrouping` to `false`.

## groupSettings Properties

| Property | Purpose |
|---|---|
| `columns` | Array of field names to group by at start |
| `showDropArea` | Show or hide the group drop area |
| `showGroupedColumn` | Keep grouped columns visible (default hidden) |
| `allowReordering` | Let users drag grouped column badges to reorder |
| `captionTemplate` | Custom group caption (`${headerText}`, `${key}`, `${count}`, `${field}`) |
| `disablePageWiseAggregates` | Set `false` to compute aggregates and counts across all pages |
| `enableLazyLoading` | Lazy load grouping (needs `LazyLoadGroup`) |
| `defaultExpanded` | Open groups down to a level (`1`, `2`, ...), `-1` to open all, `0` to close all |
| `isGroupOpenByDefault` | Callback that decides, per group, whether it starts open |
| `enableSticky` | Keep the caption of the current group at the top while scrolling (needs a grid `height`) |

## Initial Group

```js
const groupOptions = { columns: ["CustomerID", "ShipCity"] };
```

```vue
<ejs-grid :dataSource="data" :allowGrouping="true" :groupSettings="groupOptions" height="300px">
```

To group by many columns, list them in `groupSettings.columns`. Order sets the hierarchy: first `CustomerID`, then `ShipCity` inside each.

## Prevent Grouping for Specific Columns

```vue
<e-column field="CustomerID" headerText="Customer ID" :allowGrouping="false" width="100"></e-column>
```

The column header cannot be dragged to the drop area.

## Hide the Drop Area

```js
const groupOptions = { showDropArea: false, columns: ["CustomerID", "ShipCity"] };
grid.value.ej2Instances.groupSettings.showDropArea = true; // toggle at runtime
```

Grouping still works through `groupColumn` and `ungroupColumn`. By default the drop area shows only when at least one column can be grouped.

## Show the Grouped Column

By default a grouped column is hidden. Keep it visible:

```js
const groupOptions = { showGroupedColumn: true, columns: ["CustomerID", "ShipCity"] };
```

## Reorder Grouped Columns

Grouped columns follow the order they were added. Set `allowReordering` to let users drag badges. The data hierarchy updates.

```js
const groupSettings = { columns: ["ShipCity"], allowReordering: true };
```

## Sort Grouped Columns

Groups sort ascending by default. For descending at initial grouping, set `sortSettings` with `Descending` and inject `Sort`.

```vue
<ejs-grid :dataSource="data" :allowGrouping="true" :allowSorting="true" :sortSettings="sortOptions" :groupSettings="groupSettings" height="300px">
```

```js
const sortOptions = { columns: [{ field: "CustomerID", direction: "Descending" }] };
const groupSettings = { columns: ["CustomerID"] };
provide("grid", [Group, Sort]);
```

## Group with Paging

With paging, aggregates and item counts use the current page by default. Group footers and caption summaries show only visible page data. Set `groupSettings.disablePageWiseAggregates` to `false` to include all pages.

```js
const groupSettings = { columns: ["ShipCity"], disablePageWiseAggregates: false };
provide("grid", [Group, Page]);
```

Caveat: with remote data, this option sends two requests: one for grouped data, one for aggregates and total counts.

## Group by Format

For numeric and date columns, set `enableGroupByFormat` on the column to group by the formatted value (for example by month, or by currency amount).

```vue
<e-column field="OrderDate" headerText="Order Date" format="yMMM" :enableGroupByFormat="true" width="100" type="date"></e-column>
<e-column field="Freight" headerText="Freight" format="C2" :enableGroupByFormat="true" width="80"></e-column>
```

```js
const groupOptions = { columns: ["OrderDate", "Freight"] };
```

## Show Grouped Rows Based on Page Size

By default `pageSize` counts grid rows, not grouped rows. To page by groups, override `Data.prototype.generateQuery`:

```js
import { Group, Page, Data } from "@syncfusion/ej2-vue-grids";

const oldGenerateQuery = Data.prototype.generateQuery;
Data.prototype.generateQuery = function () {
  const query = oldGenerateQuery.call(this, true);
  if (Data.prototype.hasOwnProperty("pageQuery")) {
    Data.prototype["pageQuery"].call(this, query);
  }
  return query;
};
const pageOptions = { pageSize: 5 };
const groupOptions = { columns: ["ShipCountry"] };
provide("grid", [Group, Page]);
```

## Collapse All at Initial Render

Call `groupModule.collapseAll()` once in `dataBound`.

```js
let initial = true;
const dataBound = () => {
  if (initial) {
    grid.value.ej2Instances.groupModule.collapseAll();
    initial = false;
  }
};
```

`groupCollapseAll()` in `dataBound` works too. Use collapse all only for a limited number of records, since collapsing every group takes time. For large data use [lazy load grouping](#lazy-load-grouping). The same applies to `groupExpandAll`.

See also [expand-group-by-level.md](expand-group-by-level.md).

## Expand Groups by Level

Use `groupSettings.defaultExpanded` to open groups down to one level. Levels start at `1` for the first grouped column. A number opens all groups down to that level and keeps deeper groups closed. `-1` opens all groups, and `0` closes all of them.

```vue
<template>
  <div id="app">
    <ejs-grid :dataSource="data" :allowGrouping="true" :groupSettings="groupSettings" height="400px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
        <e-column field="CustomerName" headerText="Customer Name" width="160"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="140"></e-column>
        <e-column field="ShipCountry" headerText="Ship Country" width="140"></e-column>
        <e-column field="Freight" headerText="Freight" textAlign="Right" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  </div>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Group } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

const groupSettings = { columns: ["ShipCountry", "ShipCity"], defaultExpanded: 1 };
provide("grid", [Group]);
</script>
```

In this example the `ShipCountry` groups open and the `ShipCity` groups stay closed. For the Options API, put `groupSettings` in `data()`.

### Open Groups with a Callback

`isGroupOpenByDefault` runs for each group caption. Return `true` to open the group or `false` to keep it closed. The argument has `field`, `key` and `level`. Group keys repeat under different parents, so check `level` with `key`. When this callback is set, it takes precedence over `defaultExpanded` for the groups it checks.

```js
const groupSettings = {
  columns: ["Category", "Region"],
  isGroupOpenByDefault: (args) => args.level === 1 && args.key === "Beverages"
};
```

### Keep the Group Caption Visible

Set `enableSticky` to `true` to keep the caption of the current group at the top of the content area while the user scrolls. The grid needs a fixed `height` for this to work.

```js
const groupSettings = { columns: ["state", "portfolioType"], defaultExpanded: 1, enableSticky: true };
```

## Group or Ungroup Externally

```js
grid.value.ej2Instances.groupColumn("CustomerID");
grid.value.ej2Instances.ungroupColumn("CustomerID");
```

## Expand or Collapse Externally

All groups:

```js
grid.value.ej2Instances.groupExpandAll();
grid.value.ej2Instances.groupCollapseAll();
```

One group: pass the group caption element to `groupModule.expandCollapseRows`. It toggles the group's state.

```js
const onToggle = (groupedRowIndex) => {
  const rows = Array.from(
    grid.value.ej2Instances.getContentTable().querySelectorAll(".e-recordplusexpand, .e-recordpluscollapse")
  );
  const el = rows[groupedRowIndex];
  if (el) grid.value.ej2Instances.groupModule.expandCollapseRows(el);
};
```

## Clear Grouping

```js
grid.value.ej2Instances.clearGrouping();
```

## Grouping Events

| Event | Fires |
|---|---|
| `actionBegin` | Before a grouping action. Has the field name and `requestType`. Set `args.cancel = true` to cancel. |
| `actionComplete` | After the action. Use for post-processing. |

For grouping, `args.requestType` is `"grouping"` and `args.columnName` holds the column.

```js
const actionBegin = (args) => {
  if (args.requestType === "grouping" && args.columnName === "OrderID") args.cancel = true;
};
const actionComplete = (args) => {
  if (args.requestType === "grouping") console.log("grouped", args.columnName);
};
```

## Caption Template

`groupSettings.captionTemplate` customizes the group caption text. The data object has `field`, `headerText`, `key`, and `count`. It can include HTML such as icons or images.

```js
const groupOptions = {
  columns: ["CustomerID", "ShipCity"],
  captionTemplate: '<span class="groupItems"> ${headerText} - ${key} : ${count} Items </span>'
};
```

Options API: put the same object in `data()`.

### Variables Available in Caption Template

The caption template reads these values from each group:

- `${headerText}`: Header text of the grouped column.
- `${key}`: Group value, such as a city name.
- `${count}`: Number of records in the group.
- `${field}`: Field name of the grouped column.

### Render a component in the caption

Put a placeholder element in the template and create the component in `dataBound`.

```js
import { ChipList } from "@syncfusion/ej2-buttons";

const groupOptions = { columns: ["CustomerID"], captionTemplate: '<div class="groupChip">${key}</div>' };
const dataBound = () => {
  const caps = document.getElementsByClassName("groupChip");
  for (let i = 0; i < caps.length; i++) new ChipList({}).appendTo(caps[i]);
};
```

### Localize caption text

Use `L10n.load()` and `setCulture()` from `@syncfusion/ej2-base`. Keys under `grid`: `GroupDropArea`, `Item`, `Items`, `GroupCaption`.

```js
import { L10n, setCulture } from "@syncfusion/ej2-base";

setCulture("ar");
L10n.load({
  ar: { grid: { GroupDropArea: "...", Item: "...", Items: "...", GroupCaption: "..." } }
});
```

## Lazy Load Grouping

Only top-level group captions render, collapsed. Child rows load when a group expands. Set `groupSettings.enableLazyLoading` to `true` and inject `Group` and `LazyLoadGroup`.

```vue
<ejs-grid :dataSource="data" :allowPaging="true" :allowGrouping="true" :groupSettings="groupSettings" height="255px">
```

```js
import { Page, Group, LazyLoadGroup } from "@syncfusion/ej2-vue-grids";

const groupSettings = { enableLazyLoading: true, columns: ["ProductName", "CustomerName"] };
provide("grid", [Page, Group, LazyLoadGroup]);
```

### With infinite scrolling

Set `enableLazyLoading` and `enableInfiniteScrolling`. Set a grid `height`. Inject `Group`, `LazyLoadGroup`, `InfiniteScroll`. `enableInfiniteScrolling` is optional.

```js
provide("grid", [Group, LazyLoadGroup, InfiniteScroll]);
```

### With virtual scrolling

Set `enableLazyLoading` and virtual scrolling (the sample uses `:enableVirtualScrolling="true"`). Set a grid `height`. Inject `Group`, `LazyLoadGroup`, `VirtualScroll`.

```js
provide("grid", [Group, LazyLoadGroup, VirtualScroll]);
```

### Server side

Use `UrlAdaptor` with `DataManager`. Besides the normal request, the grid sends:

| Property | Meaning |
|---|---|
| `isLazyLoad` | `true` for lazy load grouping, to tell it apart from default grouping |
| `onDemandGroupInfo` | Expanded caption row details: `level`, `skip`, `take`, and the `filter` query of child records |

On the server read both from `DataManagerRequest` (`IsLazyLoad`, `OnDemandGroupInfo`). When `IsLazyLoad` is true, run grouping with `PerformGrouping`, then sorting, then skip and take using `OnDemandGroupInfo` (or `dm.Skip` and `dm.Take` when it is null). Do sorting after grouping for best performance.

### Lazy load limitations

- The browser's element height limit caps the number of records loaded.
- Only `UrlAdaptor` and `JsonAdaptor` are supported.
- Not compatible with: batch editing, row template, print, row drag and drop in a collapsed group, `expandAll` method, column virtualization, hierarchical grid, detail template, row and cell spanning.
- Programmatic selection is not supported.
- Drag selection, cell selection (box and flow), and row selection do not work in the collapsed state.
- Clipboard is not supported when groups are collapsed.

## Styling Grouped Rows

| Element | CSS |
|---|---|
| Drop area (group header) | `.e-grid .e-groupdroparea` |
| Expand and collapse icons | `.e-grid .e-icon-gdownarrow::before` and `.e-grid .e-icon-grightarrow::before` (set `content`) |
| Caption row | `.e-grid .e-groupcaption` |
| Expand and collapse icon cells | `.e-grid .e-recordplusexpand`, `.e-grid .e-recordpluscollapse` |
| Indent cell | `.e-grid .e-indentcell` |

```css
.e-grid .e-groupdroparea { background-color: #132f49; }
.e-grid .e-icon-gdownarrow::before { content: "\e7c9"; }
.e-grid .e-icon-grightarrow::before { content: "\e80f"; }
.e-grid .e-groupcaption { background-color: #deecf9; }
.e-grid .e-recordplusexpand,
.e-grid .e-recordpluscollapse { background-color: #deecf9; }
.e-grid .e-indentcell { background-color: #deecf9; }
```

## Limitations

Grouping is not compatible with autofill. Row pinning and row template are also not compatible with grouping (see [rows.md](rows.md)).

## Related References

- [expand-group-by-level.md](expand-group-by-level.md)
- [aggregates.md](aggregates.md) for group footers and caption aggregates
- [Exporting grouped records](https://help.syncfusion.com/grid-sdk/vue/data-grid/excel-export/excel-export-options#exporting-grouped-records) in the Vue Grid Excel export docs
- [sorting.md](sorting.md)
- [paging.md](paging.md)
