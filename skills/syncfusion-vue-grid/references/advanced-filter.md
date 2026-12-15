# Advanced Filtering in Vue Grid

## Table of Contents
- [When to Use](#when-to-use)
- [Required Modules](#required-modules)
- [Enable Advanced Filtering](#enable-advanced-filtering)
- [Initial Filter](#initial-filter)
- [Hidden Columns](#hidden-columns)
- [Events](#events)
- [Methods](#methods)
- [Options API Difference](#options-api-difference)

## When to Use

Use advanced filtering to build complex filter conditions with several criteria and logical operators (`and` / `or`). The Grid shows a Query Builder dialog for this. Users open it from a **Filter** button in the toolbar.

## Required Modules

Inject `AdvancedFilter` and `Toolbar` (the toolbar item opens the dialog). The docs example also injects `Sort` and `VirtualScroll`, but they are optional.

| Module | Purpose |
|--------|---------|
| `AdvancedFilter` | Query Builder based filtering |
| `Toolbar` | Shows the `AdvancedFilter` toolbar item |

## Enable Advanced Filtering

Set `allowAdvancedFiltering` to `true`. Add `'AdvancedFilter'` to `toolbar`. This adds the **Filter** button that opens the Query Builder dialog.

```vue
<template>
  <ejs-grid ref="grid" :dataSource="data" :enableVirtualization="true" :allowSorting="true"
    height="400" :allowAdvancedFiltering="true" :toolbar="toolbar" :load="load" :rowHeight="45">
    <e-columns>
      <e-column field="TicketID" headerText="Ticket ID" textAlign="Right" width="120" :isPrimaryKey="true"></e-column>
      <e-column field="Title" headerText="Title" width="260"></e-column>
      <e-column field="Priority" headerText="Priority" width="130"></e-column>
      <e-column field="Status" headerText="Status" width="130"></e-column>
      <e-column field="DueDate" headerText="Due Date" width="140" textAlign="Right" format="yMd"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide, ref } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns,
  Sort, Toolbar, VirtualScroll, AdvancedFilter } from "@syncfusion/ej2-vue-grids";
import { ticketdata as data } from "./datasource.js";

const grid = ref(null);
const toolbar = ["AdvancedFilter"];
const load = (args) => {
  if (grid.value.ej2Instances.enableVirtualization) {
    args.enableSeamlessScrolling = true;
  }
};

provide("grid", [Sort, Toolbar, VirtualScroll, AdvancedFilter]);
</script>
```

## Initial Filter

Set `advancedFilterSettings.queryBuilderSettings.rule` to apply a rule when the Grid loads. The rule uses `condition` (`'and'` / `'or'`) and a `rules` array. Each rule has `field`, `label`, `type`, `operator` and `value`.

```vue
<script setup>
const initialAdvancedFilterRule = {
  condition: "and",
  rules: [
    { field: "Status", label: "Status", type: "string", operator: "notequal", value: "Done" },
    { field: "Priority", label: "Priority", type: "string", operator: "equal", value: "High" }
  ]
};

const advancedFilterSettings = {
  queryBuilderSettings: { rule: initialAdvancedFilterRule }
};
</script>
```

Bind it with `:advancedFilterSettings="advancedFilterSettings"`. The example above shows only tickets with priority **High** and status other than **Done**.

## Hidden Columns

By default, hidden columns are not in the Query Builder. Set `advancedFilterSettings.includeHiddenColumns` to `true` to show them and build conditions on their values.

```js
const advancedFilterSettings = { includeHiddenColumns: true };
```

## Events

| Event | When it fires | Notes |
|-------|---------------|-------|
| `advancedFilterOpen` | The dialog opens | Args give the dialog and Query Builder instances |
| `advancedFilterClose` | The dialog closes | Set `cancel = true` to keep the dialog from closing |
| `advancedFilterActionBegin` | Before a filter is applied or cleared | Set `cancel = true` to stop the action. Args include the filter rule, dialog and Query Builder instances |
| `advancedFilterActionComplete` | After a filter is applied or cleared | Set `cancel = true` to keep the dialog open after the action |

## Methods

| Method | Purpose |
|--------|---------|
| `openAdvancedFilterDialog()` | Open the dialog |
| `closeAdvancedFilterDialog()` | Close the dialog |
| `applyAdvancedFilter(rule)` | Apply the given rule to the Grid |
| `clearAdvancedFilter()` | Clear the applied filter and restore the original data view |
| `getAdvancedFilter()` | Get the rule that is currently configured |
| `setAdvancedFilter(rule)` | Set the rule in the Query Builder (does not apply it) |

```vue
<template>
  <button @click="grid.ej2Instances.openAdvancedFilterDialog()">Open dialog</button>
  <button @click="grid.ej2Instances.applyAdvancedFilter(rule)">Apply rule</button>
  <button @click="grid.ej2Instances.setAdvancedFilter(rule)">Set rule</button>
  <button @click="console.log(grid.ej2Instances.getAdvancedFilter())">Get rule</button>
  <button @click="grid.ej2Instances.clearAdvancedFilter()">Clear filter</button>
  <ejs-grid ref="grid" :dataSource="data" :allowAdvancedFiltering="true"
    :advancedFilterSettings="advancedFilterSettings" :toolbar="['AdvancedFilter']">
    <!-- columns -->
  </ejs-grid>
</template>
```

## Options API Difference

Put the modules in a `provide` object, and call methods through `this.$refs.grid.ej2Instances`:

```js
export default {
  components: { "ejs-grid": GridComponent, "e-columns": ColumnsDirective, "e-column": ColumnDirective },
  data: () => ({
    data: ticketdata,
    toolbar: ["AdvancedFilter"],
    advancedFilterSettings: { queryBuilderSettings: { rule: initialAdvancedFilterRule } }
  }),
  methods: {
    openAdvancedFilter() { this.$refs.grid.ej2Instances.openAdvancedFilterDialog(); },
    load(args) {
      if (this.$refs.grid.ej2Instances.enableVirtualization) args.enableSeamlessScrolling = true;
    }
  },
  provide: { grid: [Sort, Toolbar, VirtualScroll, AdvancedFilter] }
};
```
