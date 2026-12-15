# Searching

## Table of Contents
- [When to Use](#when-to-use)
- [Enable Search](#enable-search)
- [Initial Search](#initial-search)
- [Search Operators](#search-operators)
- [Search by External Button](#search-by-external-button)
- [Search Specific Columns](#search-specific-columns)
- [Search on Each Keystroke](#search-on-each-keystroke)
- [Search Based on Column Formatting](#search-based-on-column-formatting)
- [Search with Multiple Keywords](#search-with-multiple-keywords)
- [Ignore Accent](#ignore-accent)
- [Highlight Search Text](#highlight-search-text)
- [Clear Search](#clear-search)
- [Search Events](#search-events)
- [Options API Difference](#options-api-difference)

## When to Use

Use this reference to let users find records across the Grid. It covers the toolbar search box, the `search` method, search settings, and custom search patterns.

## Enable Search

Inject the `Search` module. Add the `Search` item to `toolbar` (this also needs the `Toolbar` module). The search box appears in the toolbar. The docs also refer to `allowSearching` as a column-level property (`columns.allowSearching`).

```vue
<template>
  <ejs-grid :dataSource="data" :toolbar="toolbarOptions" height="272px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="80"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
      <e-column field="Freight" headerText="Freight" textAlign="Right" format="C" width="80"></e-column>
      <e-column field="ShipCountry" headerText="Ship Country" width="100"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Toolbar, Search } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

const toolbarOptions = ["Search"];
provide("grid", [Toolbar, Search]);
</script>
```

> The clear icon shows in the search box when it is focused, or after one character is typed. One click clears the text and the search results.

## Initial Search

Set `searchSettings` to search when the Grid first renders.

| Property | Description |
|----------|-------------|
| `fields` | Fields to search. By default all bound columns are searched |
| `operator` | Operator for the search. Default `contains` |
| `key` | The search text |
| `ignoreCase` | Case-insensitive search when true |
| `ignoreAccent` | Ignore diacritics (accents) when true |

```vue
<ejs-grid :dataSource="data" :searchSettings="searchOptions" :toolbar="toolbarOptions" height="272px">
  <!-- columns -->
</ejs-grid>

<script setup>
const toolbarOptions = ["Search"];
const searchOptions = { fields: ["CustomerID"], operator: "contains", key: "Ha", ignoreCase: true, ignoreAccent: true };
provide("grid", [Toolbar, Search]);
</script>
```

## Search Operators

`searchSettings.operator` defaults to `contains`.

| Operator | Description |
|----------|-------------|
| `startswith` | Value begins with the key |
| `endswith` | Value ends with the key |
| `contains` | Value contains the key |
| `wildcard` | One or more patterns using `*` |
| `like` | A single pattern using `%` |
| `equal` | Value equals the key |
| `notequal` | Value does not equal the key |

Change it at run time:

```vue
const change = (args) => {
  grid.value.ej2Instances.searchSettings.operator = args.value;
};
```

## Search by External Button

Call `grid.search(text)` from your own button. The `Toolbar` module is not needed.

```vue
<template>
  <ejs-textbox ref="textbox" placeholder="Search" width="250px"></ejs-textbox>
  <ejs-button id="search" v-on:click="search">Search</ejs-button>
  <ejs-grid ref="grid" :dataSource="data" height="262px">
    <!-- columns -->
  </ejs-grid>
</template>

<script setup>
import { provide, ref } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Search } from "@syncfusion/ej2-vue-grids";
import { ButtonComponent as EjsButton } from "@syncfusion/ej2-vue-buttons";
import { TextBoxComponent as EjsTextbox } from "@syncfusion/ej2-vue-inputs";

const grid = ref(null);
const textbox = ref(null);
const search = () => {
  grid.value.search(textbox.value.$el.value);
};
provide("grid", [Search]);
</script>
```

## Search Specific Columns

By default all visible columns are searched. Limit it with `searchSettings.fields`:

```vue
const searchOptions = { fields: ["CustomerID", "Freight", "ShipCity"] };
```

## Search on Each Keystroke

Bind `keyup` on the search input in the `created` event. The input id is the Grid element id plus `_searchbar`.

```vue
<ejs-grid ref="grid" id="grid" :dataSource="data" :toolbar="toolbarOptions" :created="created" height="262px">
  <!-- columns -->
</ejs-grid>

<script setup>
const created = () => {
  document.getElementById(grid.value.$el.id + "_searchbar").addEventListener("keyup", (event) => {
    grid.value.search(event.target.value);
  });
};
provide("grid", [Search, Toolbar]);
</script>
```

## Search Based on Column Formatting

Search uses the raw cell data by default. To search the formatted text, cancel the search in `actionBegin` (when `requestType` is `searching`). Bind `actionBegin` and `keyPressed` on the grid. Convert the search string with `grid.valueFormatterService.fromView(searchString, column.getParser(), column.type)` for each column. Build an `OR` `Predicate` (`contains`) and set `grid.query = new Query().where(predicate)`. In `keyPressed`, when Enter is pressed on an empty `.e-search` box, cancel and reset `grid.query = new Query()`.

```vue
import { Query, Predicate } from "@syncfusion/ej2-data";

const actionBegin = (args) => {
  if (args.requestType == "searching") {
    args.cancel = true;
    setTimeout(() => {
      const gridObj = document.getElementById("grid").ej2_instances[0];
      let predicate = null;
      gridObj.getColumns().forEach((col) => {
        const val = gridObj.valueFormatterService.fromView(args.searchString, col.getParser(), col.type);
        if (val) {
          predicate = predicate == null
            ? new Predicate(col.field, "contains", val, true, true)
            : predicate.or(col.field, "contains", val, true, true);
        }
      });
      gridObj.query = new Query().where(predicate);
    }, 200);
  }
};

const keyPressed = (args) => {
  if (args.key == "Enter" && args.target && args.target.closest(".e-search") && args.target.value == "") {
    args.cancel = true;
    grid.value.query = new Query();
  }
};
```

## Search with Multiple Keywords

Split the search string on a comma in `actionBegin` (`requestType` `searching`). Build an `OR` predicate for each keyword over the columns. Set `grid.query`, clear `searchSettings.key`, and call `grid.refresh()`. In `actionComplete`, write the original text back into the search box (`<gridId>_searchbar`) after the refresh. Reset `grid.query = new Query()` and refresh when the search box is emptied (Enter or Backspace on empty value).

```vue
const actionBegin = (args) => {
  if (args.requestType === "searching") {
    const keys = args.searchString.split(",");
    if (keys.length > 1 && grid.value.ej2Instances.searchSettings.key !== "") {
      values = args.searchString;
      let predicate = null;
      keys.forEach((key) => {
        grid.value.ej2Instances.getColumns().forEach((col) => {
          const p = new Predicate(col.field, "contains", key, true);
          predicate = predicate ? predicate.or(p) : p;
        });
      });
      grid.value.ej2Instances.query = new Query().where(predicate);
      grid.value.ej2Instances.searchSettings.key = "";
      valueAssign = true;
      removeQuery = true;
      grid.value.ej2Instances.refresh();
    }
  }
};
```

## Ignore Accent

Set `searchSettings.ignoreAccent` to `true`. By default the search does not ignore diacritics. It works only for characters outside the ASCII range, and can slightly slow search. Combine it with `fields`, `operator` and `ignoreCase`.

```vue
const change = (args) => {
  grid.value.ej2Instances.searchSettings.ignoreAccent = args.checked;
};
```

## Highlight Search Text

Keep the search text in `actionBegin` (`requestType` `searching`). In `queryCellInfo`, wrap the match in a `span` with a CSS class.

```vue
<ejs-grid ref="grid" :dataSource="data" :toolbar="toolbarOptions" :actionBegin="actionBegin" :queryCellInfo="queryCellInfo" height="272px">
  <!-- columns -->
</ejs-grid>

<script setup>
let key = "";
const actionBegin = (args) => {
  if (args.requestType === "searching") key = args.searchString.toLowerCase();
};
const queryCellInfo = (args) => {
  if (key !== "") {
    const cellContent = args.data[args.column.field];
    const parsed = cellContent.toString().toLowerCase();
    if (parsed.includes(key)) {
      let i = 0;
      let searchStr = "";
      while (i < key.length) {
        searchStr += cellContent.toString()[parsed.indexOf(key[i])];
        i++;
      }
      args.cell.innerHTML = args.cell.innerText.replaceAll(searchStr, "<span class='customcss'>" + searchStr + "</span>");
    }
  }
};
</script>

<style>
.customcss { background-color: yellow; }
</style>
```

## Clear Search

- The clear icon in the search box clears the text and results.
- From an external button, set `searchSettings.key` to an empty string.

```vue
const clear = () => {
  grid.value.ej2Instances.searchSettings.key = "";
};
```

## Search Events

The `actionBegin` event fires with `requestType` `searching` when a search starts. `args.searchString` holds the search text. Set `args.cancel = true` to stop the default search and run your own (see Search Based on Column Formatting).

For the multiple keyword flow, `actionComplete` runs after the refresh (`requestType` `refresh`). Use it to restore the search box text and to clear the query when the box is empty.

```vue
const actionBegin = (args) => {
  if (args.requestType === "searching") console.log("Search started:", args.searchString);
};
```

## Options API Difference

Register modules in a `provide` object, and read the instance with `this.$refs.grid.ej2Instances` (or `this.$refs.grid.search(...)`):

```js
export default {
  components: { "ejs-grid": GridComponent, "e-columns": ColumnsDirective, "e-column": ColumnDirective },
  data() { return { data, toolbarOptions: ["Search"], searchOptions: { operator: "contains" } }; },
  methods: {
    change(args) { this.$refs.grid.ej2Instances.searchSettings.operator = args.value; }
  },
  provide: { grid: [Toolbar, Search] }
};
```

## See Also

- Wildcard and LIKE patterns: see the Filtering reference ([filtering.md](filtering.md)).
- Find and highlight in cells: [find-and-highlight.md](find-and-highlight.md).
