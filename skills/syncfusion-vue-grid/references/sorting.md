# Sorting in Vue Grid

## Table of Contents
- [When to Use](#when-to-use)
- [Basic Sorting](#basic-sorting)
- [Sort Direction](#sort-direction)
- [Multi-Column Sorting](#multi-column-sorting)
- [Foreign Key Sorting](#foreign-key-sorting)
- [Custom Sort Comparers](#custom-sort-comparers)
- [Culture-Based Sorting](#culture-based-sorting)
- [Programmatic Sorting](#programmatic-sorting)
- [Sort Events](#sort-events)
- [Touch and Gesture Sorting](#touch-and-gesture-sorting)
- [Sort Icon Customization](#sort-icon-customization)
- [Common Sorting Patterns](#common-sorting-patterns)

## When to Use

Use sorting to let users order rows by one or more columns, in ascending or descending order. Sorting helps users spot patterns and find records quickly. The Grid supports single-column and multi-column sorting, custom comparers, culture-based sorting, and touch sorting.

## Basic Sorting

Set `allowSorting` to `true` on the Grid. Then inject the `Sort` module. Clicking a column header sorts that column. Each click switches the order between ascending and descending.

```vue
<template>
  <ejs-grid :dataSource="data" :allowSorting="true" height="315px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="90" textAlign="Right"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
      <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
      <e-column field="ShipName" headerText="Ship Name" width="120"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Sort } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

provide("grid", [Sort]);
</script>
```

In the Options API, register the module in the component's `provide` option instead: `provide: { grid: [Sort] }`.

### Disable Sorting for Specific Columns

Set `allowSorting` to `false` on a column to stop users from sorting it. The other columns keep sorting.

```vue
<e-column field="CustomerID" headerText="Customer ID" :allowSorting="false" width="100"></e-column>
```

---

## Sort Direction

### Initial Sort Direction

By default, the Grid does not sort rows when it first renders. Set `sortSettings.columns` to sort on load. Each entry takes a `field` and a `direction` of `Ascending` or `Descending`.

```vue
<template>
  <ejs-grid :dataSource="data" :allowSorting="true" :sortSettings="sortOptions" height="315px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="90" textAlign="Right"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
      <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
      <e-column field="ShipName" headerText="Ship Name" width="120"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Sort } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

const sortOptions = {
  columns: [
    { field: "OrderID", direction: "Ascending" },
    { field: "ShipCity", direction: "Descending" }
  ]
};

provide("grid", [Sort]);
</script>
```

> The sort set in `sortSettings.columns` overrides sorting that users apply by clicking headers.

### Sort Order

Clicking a header the first time sorts ascending. The second click sorts descending. A third click clears the sort. The Grid does not offer an option to change the first direction.

---

## Multi-Column Sorting

Set both `allowSorting` and `allowMultiSorting` to `true`. Users then hold **Ctrl** and click headers to sort several columns at once. To clear the sort on one column, press **Shift** and click its header. Set `allowMultiSorting` to `false` to turn multi-column sorting off. `allowSorting` must stay `true` for multi-column sorting to work.

```vue
<template>
  <ejs-grid :dataSource="data" :allowSorting="true" :allowMultiSorting="true" height="315px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="90" textAlign="Right"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
      <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
      <e-column field="ShipName" headerText="Ship Name" width="120"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Sort } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

provide("grid", [Sort]);
</script>
```

To start with several sorts applied, combine `allowMultiSorting` with `sortSettings.columns`:

```vue
<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Sort } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

const sortOptions = {
  columns: [
    { field: "CustomerID", direction: "Ascending" },
    { field: "ShipCity", direction: "Ascending" }
  ]
};

provide("grid", [Sort]);
</script>
```

---

## Foreign Key Sorting

A foreign key column shows text from a related data source. Set three properties on the column: `dataSource` (the related rows), `foreignKeyField` (the key in the current row) and `foreignKeyValue` (the text to show). Inject the `ForeignKey` module together with `Sort`.

```vue
<template>
  <ejs-grid :dataSource="data" :allowSorting="true" height="315px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="90" textAlign="Right"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" foreignKeyField="CustomerID" foreignKeyValue="ContactName" :dataSource="customerData" width="100"></e-column>
      <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
      <e-column field="ShipName" headerText="Ship Name" width="120"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Sort, ForeignKey } from "@syncfusion/ej2-vue-grids";
import { data, foreignkeyData } from "./datasource.js";

const customerData = foreignkeyData;

provide("grid", [Sort, ForeignKey]);
</script>
```

**Local data:** the Grid sorts by the text in `foreignKeyValue` (here, `ContactName`).

**Remote data:** the Grid sorts by `foreignKeyField`. It sends the field name to the server in the request, for example `$orderby=CustomerID`. The server must do the sort and return the sorted rows. Build the grid and foreign data sources with `DataManager` and `ODataV4Adaptor`.

---

## Custom Sort Comparers

Set `sortComparer` on a column to replace the default sort for that column. The function works like the `Array.sort` comparer. It returns -1, 0 or 1.

```vue
<template>
  <ejs-grid :dataSource="data" :allowSorting="true" height="315px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="90" textAlign="Right"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" :sortComparer="sortComparer" width="100"></e-column>
      <e-column field="Freight" headerText="Freight" format="C2" width="80"></e-column>
      <e-column field="ShipName" headerText="Ship Name" width="120"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Sort } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

const sortComparer = (reference, comparer) => {
  if (reference < comparer) return -1;
  if (reference > comparer) return 1;
  return 0;
};

provide("grid", [Sort]);
</script>
```

### Display Null Values Always at Bottom

By default, null values appear at the top when sorting descending and at the bottom when sorting ascending. To keep nulls at the bottom in both directions, save the sort direction in `actionBegin` when `requestType` is `sorting`. Then read that direction in `sortComparer`.

```vue
<template>
  <ejs-grid :dataSource="data" :allowSorting="true" :actionBegin="actionBegin" height="315px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
      <e-column field="OrderDate" headerText="Order Date" format="yMd" :sortComparer="sortComparer" width="120"></e-column>
      <e-column field="ShipCountry" headerText="Ship Country" width="150"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Sort } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

let action;

const actionBegin = (args) => {
  if (args.requestType === "sorting") action = args.direction;
};

const sortComparer = (reference, comparer) => {
  const sortAsc = action === "Ascending";
  if (sortAsc && reference === null) return 1;
  if (sortAsc && comparer === null) return -1;
  if (!sortAsc && reference === null) return -1;
  if (!sortAsc && comparer === null) return 1;
  return reference - comparer;
};

provide("grid", [Sort]);
</script>
```

---

## Culture-Based Sorting

Set the Grid `locale` property to a culture code. Then give each column that needs locale rules a `sortComparer`. The comparer receives a third argument, `sortOrder`. Load the CLDR data with `loadCldr` before you set the culture.

The example below uses Arabic (`ar`) and Qatari riyal (`QAR`).

```vue
<template>
  <ejs-grid :dataSource="data" :allowSorting="true" :locale="locale" height="315px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="90" textAlign="Right" :sortComparer="sortComparer"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="100" :sortComparer="sortComparer"></e-column>
      <e-column field="Freight" headerText="Freight" format="C2" textAlign="Right" width="80" :sortComparer="sortComparer"></e-column>
      <e-column field="OrderDate" headerText="OrderDate" type="date" :format="formatOptions" textAlign="Right" width="120" :sortComparer="sortComparer"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Sort } from "@syncfusion/ej2-vue-grids";
import { loadCldr, setCulture, setCurrencyCode } from "@syncfusion/ej2-base";
import * as currencies from "./currencies.json";
import * as cagregorian from "./ca-gregorian.json";
import * as numbers from "./numbers.json";
import * as timeZoneNames from "./timeZoneNames.json";
import * as numberingSystems from "./numberingSystems.json";
import { data } from "./datasource.js";

loadCldr(cagregorian, currencies, numbers, timeZoneNames, numberingSystems);
setCulture("ar");
setCurrencyCode("QAR");

const locale = "ar";
const formatOptions = { type: "date", format: "yyyy/MMM/dd" };

const sortComparer = (reference, comparer, sortOrder) => {
  const referenceDate = new Date(reference);
  const comparerDate = new Date(comparer);
  if (typeof reference === "number" && typeof comparer === "number") {
    return sortOrder === "Ascending" ? comparer - reference : reference - comparer;
  }
  if (!isNaN(referenceDate.getTime()) && !isNaN(comparerDate.getTime())) {
    return sortOrder === "Ascending" ? comparerDate.getTime() - referenceDate.getTime() : referenceDate.getTime() - comparerDate.getTime();
  }
  const intlCollator = new Intl.Collator(undefined, { sensitivity: "variant", usage: "sort" });
  const result = intlCollator.compare(String(reference), String(comparer));
  return sortOrder === "Ascending" ? -result : result;
};

provide("grid", [Sort]);
</script>
```

---

## Programmatic Sorting

Call Grid methods from your own buttons or code. Get the Grid instance through a template `ref`, then call the method on `ej2Instances`.

| Method | Parameters | What it does |
|--------|------------|--------------|
| `sortColumn` | `columnName`, `direction`, `isMultiSort` | Sorts a column. Pass `true` for `isMultiSort` to keep existing sorts. |
| `removeSortColumn` | `field` | Removes the sort on one column. |
| `clearSorting` | none | Clears the sort on all columns. |

```vue
<template>
  <div>
    <ejs-button @click="addSortColumn">Add sort column</ejs-button>
    <ejs-button @click="removeSortColumn">Remove sort column</ejs-button>
    <ejs-button @click="clearSort">Clear sorting</ejs-button>
    <ejs-grid ref="grid" :dataSource="data" :allowSorting="true" height="315px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="90" textAlign="Right"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  </div>
</template>

<script setup>
import { provide, ref } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Sort } from "@syncfusion/ej2-vue-grids";
import { ButtonComponent as EjsButton } from "@syncfusion/ej2-vue-buttons";
import { data } from "./datasource.js";

const grid = ref(null);

const addSortColumn = () => {
  grid.value.ej2Instances.sortColumn("CustomerID", "Ascending", true);
};

const removeSortColumn = () => {
  grid.value.ej2Instances.removeSortColumn("CustomerID");
};

const clearSort = () => {
  grid.value.clearSorting();
};

provide("grid", [Sort]);
</script>
```

---

## Sort Events

The Grid raises two events around sorting:

- `actionBegin` runs before the sort. Set `args.cancel` to `true` to stop it.
- `actionComplete` runs after the sort.

For sorting, `args.requestType` is `"sorting"`. `args.columnName` is the sorted column, and `args.direction` is the sort direction.

```vue
<template>
  <div>
    <p style="color: red;">{{ message }}</p>
    <ejs-grid :dataSource="data" :allowSorting="true" :actionBegin="actionBegin" :actionComplete="actionComplete" height="315px">
      <e-columns>
        <e-column field="OrderID" headerText="Order ID" width="90" textAlign="Right"></e-column>
        <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
        <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
        <e-column field="ShipName" headerText="Ship Name" width="120"></e-column>
      </e-columns>
    </ejs-grid>
  </div>
</template>

<script setup>
import { provide, ref } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Sort } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

const message = ref("");

const actionBegin = (args) => {
  if (args.requestType === "sorting" && args.columnName === "OrderID") {
    args.cancel = true;
    message.value = args.requestType + " action cancelled for " + args.columnName + " column";
  }
};

const actionComplete = (args) => {
  message.value = args.requestType + " action completed for " + args.columnName + " column";
};

provide("grid", [Sort]);
</script>
```

---

## Touch and Gesture Sorting

On touch devices, tapping a column header sorts that column. The Grid then shows a popup for multi-column sorting. Tap the popup, and then tap other headers to add them to the sort.

The popup appears only when both `allowSorting` and `allowMultiSorting` are `true`.

```vue
<template>
  <ejs-grid :dataSource="data" :allowSorting="true" :allowMultiSorting="true" height="315px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="100" textAlign="Right"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
    </e-columns>
  </ejs-grid>
</template>
```

---

## Sort Icon Customization

Override the `.e-icon-ascending` and `.e-icon-descending` classes with a `content` value. Use Syncfusion icon codes that match your theme. The icon codes come from the Syncfusion icon list for your theme.

### Sort Icons

```css
.e-grid .e-icon-ascending::before {
  content: '\e7a3';  /* ascending icon code */
}

.e-grid .e-icon-descending::before {
  content: '\e7b6';  /* descending icon code */
}
```

The sorting guide shows other codes as examples: `\e306` and `\e304`, and `\e822` and `\e7fe`. Pick codes that exist in your theme's icon font.

### Multi-Sort Number Badge

When several columns are sorted, each header shows a number. Style that number with `.e-sortnumber`:

```css
.e-grid .e-sortnumber {
  background-color: #deecf9;
  font-family: cursive;
}
```

---

## Common Sorting Patterns

### Sort and Reset Behavior

Clear all sorts, then apply a new one:

```vue
const sortAndReset = () => {
  grid.value.clearSorting();
  grid.value.ej2Instances.sortColumn("OrderID", "Ascending");
};
```

### Dynamic Sort Based on User Preference

Apply a saved sort when the user picks a preference:

```vue
const userPreference = {
  sortField: "CustomerID",
  sortDirection: "Ascending"
};

const applyUserPreferenceSort = () => {
  grid.value.ej2Instances.sortColumn(userPreference.sortField, userPreference.sortDirection);
};
```
