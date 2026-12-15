# Filtering in Vue Grid

## Table of Contents
- [When to Use](#when-to-use)
- [Basic Filtering](#basic-filtering)
- [Filter Bar](#filter-bar)
- [Filter Menu](#filter-menu)
- [Excel-Like Filters](#excel-like-filters)
- [Checkbox Filters](#checkbox-filters)
- [Filter Configuration](#filter-configuration)
- [Diacritics Filter](#diacritics-filter)
- [Filter Styling (CSS)](#filter-styling-css)
- [Filtering Events](#filtering-events)
- [Common Filtering Patterns](#common-filtering-patterns)

## When to Use

Use filtering to allow users to selectively view data based on specific criteria. This powerful feature enables users to narrow down large datasets and focus on the information they need, enhancing data analysis and decision-making. Syncfusion Grid supports multiple filtering approaches: Filter Bar (inline text inputs), Filter Menu (dropdown with operators), Excel-like Filters (checkbox lists), and Checkbox Filters for categorical data.

## Basic Filtering

Enable filtering by setting the `allowFiltering` property to true and inject the Filter module:

```vue
<template>
  <ejs-grid :dataSource='data' :allowFiltering='true' :filterSettings='filterOptions' height='273px'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100></e-column>
      <e-column field='CustomerID' headerText='Customer ID' width=120></e-column>
      <e-column field='ShipCity' headerText='Ship City' width=100></e-column>
      <e-column field='ShipName' headerText='Ship Name' width=100></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from 'vue';
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Filter } from "@syncfusion/ej2-vue-grids";
import { data } from './datasource.js';

const filterOptions = { type: 'FilterBar' };

provide('grid', [Filter]);
</script>
```

### Disable Filtering for Specific Columns

```vue
<e-column 
  field='OrderID' 
  headerText='Order ID' 
  textAlign='Right' 
  :allowFiltering='false' 
  width=100
/>
```

### Filter Modes

Control when filters are applied: **Default** (after clicking OK) or **Immediate** (instant live update as you check/uncheck items) with Excel or CheckBox filtering.

#### Default Mode

Apply filters only after user clicks OK button. Best for large datasets and performance.

**When to Use:**
- Large datasets (10k+ rows) — single filter action is more efficient than multiple updates
- Power users need to preview selections before applying
- Complex multi-column filtering scenarios
- Performance-critical applications

```vue
<template>
  <ejs-grid :dataSource='data' :allowFiltering='true' :filterSettings='filterOptions'>
    <e-columns>
      <e-column field='Status' headerText='Status' width=100></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from 'vue';
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Filter } from "@syncfusion/ej2-vue-grids";
import { data } from './datasource.js';

const filterOptions = {  type: 'Excel', mode: 'Default' };

provide('grid', [Filter]);
</script>
```

#### Immediate Mode

Update results instantly as user checks/unchecks items. Best for quick exploratory filtering and small datasets.

**When to Use:**
- Small to medium datasets (< 10k rows) — instant feedback is responsive
- Quick exploratory filtering and data discovery
- Mobile apps — eliminates extra click on OK button
- End users unfamiliar with traditional filter dialogs

```vue
<template>
  <ejs-grid :dataSource='data' :allowFiltering='true' :filterSettings='filterOptions'>
    <e-columns>
      <e-column field='Status' headerText='Status' width=100></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from 'vue';
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Filter } from "@syncfusion/ej2-vue-grids";
import { data } from './datasource.js';

const filterOptions = {  type: 'CheckBox', mode: 'Immediate' };

provide('grid', [Filter]);
</script>
```

### Initial Filters

Set default filters in `filterSettings.columns`. Each item is a predicate with `field`, `operator`, `value`, `matchCase` and `predicate` (`'and'` / `'or'`). Same-column items with `predicate: 'or'` give multiple values for one column:

```vue
const filterOptions = {
  type: 'Excel',
  columns: [
    { field: 'CustomerID', matchCase: false, operator: 'startswith', predicate: 'or', value: 'VINET' },
    { field: 'CustomerID', matchCase: false, operator: 'startswith', predicate: 'or', value: 'HANAR' },
    { field: 'OrderID', matchCase: false, operator: 'lessThan', predicate: 'or', value: 10250 }
  ]
};
```

Slot form:

```vue
<template>
  <ejs-grid :dataSource='data' :allowFiltering='true' height='273px'>
    <e-columns>
      <!-- columns -->
    </e-columns>
    <e-filter-settings 
      :columns='[
        { field: "OrderID", matchCase: false, operator: "equal", value: "10248" },
        { field: "CustomerID", matchCase: false, operator: "contains", value: "VINET" }
      ]'>
    </e-filter-settings>
  </ejs-grid>
</template>
```

### Initial Filter with Multiple Values

Apply multiple filters to the same or different columns:

```vue
const filterOptions = {
  columns: [
    { field: 'OrderID', matchCase: false, operator: 'equal', value: '10248' },
    { field: 'CustomerID', matchCase: false, operator: 'contains', value: 'VINET' }
  ]
};
```

---

## Filter Bar

With `allowFiltering` true, a filter bar row renders next to the header. Each column gets an input. The expressions you can type depend on the column type (see below). Inject the `Filter` module.

```vue
const filterOptions = { type: 'FilterBar' };
```

> If `filterSettings.type` is not set, it defaults to **FilterBar**.

### Filter Bar Modes

`filterSettings.mode` has two values:

- **OnEnter**: filtering starts only when the Enter key is pressed. Users can change criteria several times first.
- **Immediate**: filtering applies as the criteria are typed. Gives a live preview.

```vue
const filterOptions = { 
  type: 'FilterBar',
  mode: 'OnEnter'  // or 'Immediate'
};
```

### Display Filter Text in Pager

Set `filterSettings.showFilterBarStatus` to show the applied filter text in the pager. Needs the `Page` module:

```vue
const filterOptions = { 
  type: 'FilterBar',
  showFilterBarStatus: true
};
provide('grid', [Filter, Page]);
```

### Show or Hide Filter Bar Operator

Set `filterSettings.showFilterBarOperator` to let users change the operator in the filter bar cell. The default operator for string columns is `startsWith`.

```vue
const filterOptions = { 
  type: 'FilterBar',
  showFilterBarOperator: true
};
```

### Filter Bar Expressions

Manual filter operators (when typing in filter cells):

| Operator | Expression | Meaning | Column Type |
|----------|-----------|---------|------------|
| = | =value | equal | Number |
| != | !=value | notequal | Number |
| > | >value | greaterthan | Number |
| < | <value | lessthan | Number |
| >= | >=value | greaterthanorequal | Number |
| <= | <=value | lessthanorequal | Number |
| * | *value | startswith | String |
| % | %value | endswith | String |
| N/A | N/A | Always = for Date | Date |
| N/A | N/A | Always = for Boolean | Boolean |

### Filter Bar Template with Custom Component

Use `column.filterBarTemplate` to replace the default text box with DropDownList, NumericTextBox, DatePicker, ComboBox, MultiSelect and similar components. The template object has `create` (returns the element) and `write` (builds the component). Filter from the component's `change` handler with `filterByColumn` and `removeFilteredColsByField`.

```vue
<e-column field="CustomerID" headerText="Customer ID" width="120" :filterBarTemplate="templateOptionsDropDown"></e-column>

<script setup>
import { DropDownList } from '@syncfusion/ej2-dropdowns';

const templateOptionsDropDown = {
  create() {
    const dropdown = document.createElement('select');
    dropdown.id = 'CustomerID';
    ['All', ...data.map(d => d.CustomerID)].forEach((v) => {
      const option = document.createElement('option');
      option.value = v;
      option.innerText = v;
      dropdown.appendChild(option);
    });
    return dropdown;
  },
  write() {
    new DropDownList({
      change: (e) => {
        if (e.value === 'All') grid.value.ej2Instances.removeFilteredColsByField('CustomerID');
        else grid.value.ej2Instances.filterByColumn('CustomerID', 'equal', e.value);
      }
    }).appendTo('#CustomerID');
  }
};
</script>
```

In `write(args)`, `args.column` and `args.value` are available. For a template component inside a column cell, find the column name with `parentsUntil(args.element, 'e-filtertext').id.replace('_filterBarcell', '')` (`parentsUntil` is exported from `@syncfusion/ej2-vue-grids`).

For a MultiSelect, build an `OR` `Predicate` of the selected values and set the Grid `dataSource` from `new DataManager(data).executeLocal(new Query().where(predicate))`. When nothing is selected, restore the full data.

### Prevent Filtering for a Column

Set `:allowFiltering="false"` on the column. Its filter bar cell is not rendered.

### Hide Filter Bar for Template Column

The filter bar is disabled for template columns by default. To hide the cell, set an empty `filterTemplate` in the `load` event:

```vue
const load = () => {
  grid.value.ej2Instances.columns[2].filterTemplate = '<span></span>';
}
```

Options API: `this.$refs.grid.$el.ej2_instances[0].columns[2].filterTemplate = '<span></span>';`

---

## Filter Menu

Set `filterSettings.type` to `Menu` (and `allowFiltering` true) to show a filter dialog with operators for each column type. Setting `columns.allowFiltering` to false prevents the menu for that column.

```vue
const filterOptions = { type: 'Menu' };
```

### Customizing Filter Menu Operators List

Use `filterSettings.operators` to define your own operator lists. Keys: `stringOperator`, `numberOperator`, `dateOperator`, `booleanOperator`.

```vue
const filterOptions = {
  type: 'Menu',
  operators: {
    stringOperator: [
      { value: 'startsWith', text: 'Starts With' },
      { value: 'endsWith', text: 'Ends With' },
      { value: 'contains', text: 'Contains' },
      { value: 'equal', text: 'Equal' },
      { value: 'notEqual', text: 'Not Equal' }
    ],
    numberOperator: [
      { value: 'equal', text: 'Equal' },
      { value: 'notEqual', text: 'Not Equal' },
      { value: 'greaterThan', text: 'Greater Than' },
      { value: 'lessThan', text: 'Less Than' }
    ],
    dateOperator: [
      { value: 'equal', text: 'Equal' },
      { value: 'notEqual', text: 'Not Equal' },
      { value: 'greaterThan', text: 'After' },
      { value: 'lessThan', text: 'Before' }
    ],
    booleanOperator: [
      { value: 'equal', text: 'Equal' },
      { value: 'notEqual', text: 'Not Equal' }
    ]
  }
}
```

The column needs `type='date'` (with `format='yMd'`) for the date list, and `:displayAsCheckBox='true'` for a boolean column.

To change operators per column at open time, set `args.filterModel.customFilterOperators.numberOperator` in `actionBegin` (see Filter Menu Events).

### Troubleshoot Filter Menu Operators

The menu picks operators from the data type of the first record. If the first value is null or empty, the wrong list can show. Fix it by:

- Setting `type` on each column (for example `type='number'`, `type='string'`).
- Handling null or empty values in the data.
- Making sure column types match the real data types.

### Hide the Default Filter Icon (Filtering by Method)

When you filter only through `filterByColumn` / `clearFiltering`, hide the header icon:

```css
.e-filtermenudiv.e-icons.e-icon-filter {
    display: none;
}
```

### Show 24-Hour Time Format in Filter Dialog

The filter dialog shows 12-hour time (AM/PM) for date or datetime columns by default. Set the column `type` to `datetime` with `format: 'M/d/y HH:mm'`. Then in `actionComplete`, when `requestType` is `filterAfterOpen`, set the DateTimePicker `timeFormat` to `HH:mm`. The picker element id is `'dateui-' + column.uid`.

```vue
<e-column field="OrderDate" headerText="Order Date" width="180" type="datetime" :format="formatoptions" textAlign="Right"></e-column>

const formatoptions = { type: 'dateTime', format: 'M/d/y HH:mm' };

const actionComplete = (args) => {
  if (args.requestType === 'filterAfterOpen') {
    const columnObj = grid.value.getColumnByField(args.columnName);
    if (columnObj.type === 'datetime') {
      const dateObj = document.getElementById('dateui-' + columnObj.uid)['ej2_instances'][0];
      dateObj.timeFormat = 'HH:mm';
    }
  }
};
```

### Date Range Menu Filter

Date or datetime columns in the filter menu can show a date range filter. Set `dateRanges` on the column's `filter` object.

| Property | Description |
| --- | --- |
| `dateRanges.enablePresets` | `true` shows preset ranges such as Today, This Month and Last Month. |
| `dateRanges.presetMode` | `Default` shows the built-in presets. `Custom` shows only `customPresetRanges`. `Both` shows both. |
| `dateRanges.customPresetRanges` | Array of `{ label, start, end }` objects. `label`, `start` and `end` are all required. |

The column setting needs `type: 'date'` (or `'datetime'`) and `filterSettings.type: 'Menu'`. The `dateRanges` values can change at run time. Update `column.filter` for the date column, then call `refreshColumns()`.

```html
<template>
  <div id="app">
    <ejs-grid ref="grid" :dataSource='data' :allowPaging='true' :allowFiltering='true' :filterSettings='filterOptions'>
      <e-columns>
        <e-column field='OrderID' headerText='Order ID' textAlign='Right' width='120'></e-column>
        <e-column field='CustomerID' headerText='Customer ID' width='150'></e-column>
        <e-column field='OrderDate' headerText='Order Date' width='150' type='date' format='yMd' :filter='orderDateFilter'></e-column>
        <e-column field='Freight' headerText='Freight' width='120' format='C2' textAlign='Right'></e-column>
        <e-column field='ShipCountry' headerText='Ship Country' width='150'></e-column>
      </e-columns>
    </ejs-grid>
  </div>
</template>

<script setup>
import { provide, ref } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Filter, Page } from "@syncfusion/ej2-vue-grids";
import { data } from './datasource.js';

provide('grid', [Page, Filter]);

const grid = ref(null);
const filterOptions = { type: 'Menu' };
const customRanges = [
  { label: 'Yesterday', start: new Date(new Date().setDate(new Date().getDate() - 1)), end: new Date(new Date().setDate(new Date().getDate() - 1)) },
  { label: 'Today', start: new Date(), end: new Date() },
  { label: 'Last 5 Days', start: new Date(new Date().setDate(new Date().getDate() - 4)), end: new Date() },
  { label: 'Next 5 Days', start: new Date(), end: new Date(new Date().setDate(new Date().getDate() + 4)) }
];
const orderDateFilter = {
  dateRanges: { enablePresets: false, presetMode: 'Default', customPresetRanges: [] }
};
</script>
```

To change the presets at run time, set `column.filter` on the column, then refresh:

```javascript
const updateDateRangeSettings = (enablePresets, presetMode, useCustom) => {
  const column = grid.value.getColumnByField('OrderDate');
  column.filter = {
    dateRanges: {
      enablePresets,
      presetMode,
      customPresetRanges: useCustom ? customRanges : []
    }
  };
  grid.value.refreshColumns();
};
```

In the Options API, keep `customRanges` in `data()`, call `this.$refs.grid.getColumnByField('OrderDate')`, and use `provide: { grid: [Page, Filter] }`.

### Customize Default Input Component

Use `column.filter.params` to change the settings of the default input component for a column type. To stop autofill in the string AutoComplete, set `params: { autofill: false }`.

```vue
<e-column field='OrderID' headerText='Order ID' :filter='filterParams' textAlign='Right' width=100></e-column>

const filterParams = {
  params: { showSpinButton: false }  // For numeric columns
};
```

| Column Type | Default Component | Example Param |
|------------|------------------|----------------|
| String | AutoComplete | `{ params: { autofill: false }}` |
| Number | NumericTextBox | `{ params: { showSpinButton: false }}` |
| Boolean | DropDownList | `{ params: { sortOrder:'Ascending'}}` |
| Date | DatePicker | `{ params: { weekNumber: true }}` |
| DateTime | DateTimePicker | `{ params: { showClearButton: true }}` |

### Custom Component in Filter Menu

By default the menu uses AutoComplete (string), NumericTextBox (number) and DropDownList (boolean). Replace it with `column.filter.ui`, which has three functions:

- `create`: creates the custom component (append it to `args.target`).
- `write`: wires the component to the current filter. `args.filteredValue` holds the value.
- `read`: reads the value and filters. Use `args.fltrObj.filterByColumn(args.column.field, args.operator, value)`.

```vue
<e-column field='CustomerID' headerText='Customer ID' :filter='filter' width=120></e-column>

<script setup>
import { DropDownList } from "@syncfusion/ej2-dropdowns";
import { DataManager } from "@syncfusion/ej2-data";
import { createElement } from "@syncfusion/ej2-base";

let dropInstance = null;
const filter = {
  ui: {
    create: function (args) {
      const flValInput = createElement('input', { className: 'flm-input' });
      args.target.appendChild(flValInput);
      dropInstance = new DropDownList({
        dataSource: new DataManager(data),
        fields: { text: 'CustomerID', value: 'CustomerID' },
        placeholder: 'Select a value',
        popupHeight: '200px'
      });
      dropInstance.appendTo(flValInput);
    },
    write: function (args) {
      dropInstance.value = args.filteredValue;
    },
    read: function (args) {
      args.fltrObj.filterByColumn(args.column.field, args.operator, dropInstance.value);
    }
  }
};
</script>
```

### Filter by Multiple Keywords

Render a `MultiSelect` (CheckBox mode) in the filter menu. Inject `CheckBoxSelection` in the Grid `provide` list and call `MultiSelect.Inject(CheckBoxSelection)`. In `read`, clear the column filter first, then filter with `contains` and the selected array. In `write`, restore the selected values from `filterSettings.columns`.

```vue
import { MultiSelect, CheckBoxSelection } from "@syncfusion/ej2-dropdowns";
MultiSelect.Inject(CheckBoxSelection);

const filterSettings = { type: 'Menu' };
let dropInstance = null;

const filter = {
  ui: {
    create: function (args) {
      const flValInput = createElement('input', { className: 'flm-input' });
      args.target.appendChild(flValInput);
      dropInstance = new MultiSelect({
        dataSource: new DataManager(data),
        fields: { text: 'OrderID', value: 'OrderID' },
        placeholder: 'Select a value',
        popupHeight: '200px',
        allowFiltering: true,
        mode: 'CheckBox'
      });
      dropInstance.appendTo(flValInput);
    },
    write: function () {
      const filteredValue = [];
      grid.value.ej2Instances.filterSettings.columns.forEach((item) => {
        if (item.field === 'OrderID' && item.value) filteredValue.push(item.value);
      });
      if (filteredValue.length > 0) dropInstance.value = filteredValue;
    },
    read: function (args) {
      grid.value.ej2Instances.removeFilteredColsByField(args.column.field);
      args.fltrObj.filterByColumn(args.column.field, 'contains', dropInstance.value);
    }
  }
};

provide('grid', [Filter, CheckBoxSelection]);
```

### Filter Menu Events

`actionBegin` and `actionComplete` give `requestType` values: `filtering`, `filterBeforeOpen` (dialog before open) and `filterAfterOpen` (dialog after open).

```vue
const actionBegin = (args) => {
  if (args.requestType === 'filterBeforeOpen' && args.columnType === "number") {
    args.filterModel.customFilterOperators.numberOperator = [
      { value: "equal", text: "Equal" },
      { value: "notequal", text: "Not Equal" }
    ];
  }
  if (args.requestType === 'filtering' && args.currentFilteringColumn === 'ShipCity') {
    args.cancel = true;  // block filtering for this column
  }
};

const actionComplete = (args) => {
  if (args.requestType === 'filterAfterOpen') {
    args.filterModel.dlgDiv.querySelector('.e-dlg-content').style.background = '#eeeaea';
    args.filterModel.dlgDiv.querySelector('.e-footer-content').style.background = '#30b0ce';
  }
};
```

---

## Excel-Like Filters

An Excel-like dialog for text, number, date and boolean filters. It also has sort options, a search box for values, and a clear-filter action. Useful for large datasets. Inject `Filter` (and `Page` if paging).

```vue
const filterOptions = { type: 'Excel' };
```

### Checkbox Filtering

Set `filterSettings.type` to `CheckBox` to filter by checkbox selections. Best for categorical columns.

### Add Current Selection to Filter

By default, filtering a column again clears the earlier filtered values. When the user searches in the checkbox filter search box, an **Add current selection to filter** option appears. It keeps the previous values.

```vue
<template>
  <ejs-grid ref="grid" :dataSource="data" :allowPaging='true' :pageSettings='pageSettings' :allowFiltering="true" :filterSettings="filterOptions" height="200px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="80"></e-column>
      <e-column field="CustomerID" headerText="CustomerID" width="90"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Filter, Page } from "@syncfusion/ej2-vue-grids";

const filterOptions = { type: "CheckBox" };
const pageSettings = { pageSize: 6 };

provide('grid', [Filter, Page]);
</script>
```

### Customize Filter Choice Count

Control the number of distinct values in the checkbox list. Default is 1000. The dialog takes distinct values from the first 1000 bound records. Other records are reachable through the dialog search. Set `filterChoiceCount` in `actionBegin` when `requestType` is `filterchoicerequest` or `filtersearchbegin`.

> A high count can delay the dialog opening. Keep the value limited.

```vue
const actionBegin = (args) => {
  if (args.requestType === 'filterChoiceRequest' || args.requestType === 'filterSearchBegin') {
    args.filterChoiceCount = 3000;  // Display up to 3000 distinct values
  }
};
```

### Render Checkbox List On-Demand

Without this, only the first 1000 sorted unique items can be scrolled in the dialog (search and filtering still use all unique items). Set `filterSettings.enableInfiniteScrolling` to `true` to load more on scroll. Only new items are requested.

| Property | Default | Notes |
|----------|---------|-------|
| `enableInfiniteScrolling` | false | Turns on on-demand loading |
| `itemsCount` | 50 | Items fetched per request. Keep below 300, or whitespace appears from DOM cost |
| `loadingIndicator` | `Shimmer` | Or `Spinner`. Shown while data is fetched |

```vue
const filterSettings = { 
  type: 'Excel', 
  enableInfiniteScrolling: true,
  itemsCount: 40,
  loadingIndicator: 'Spinner'
};
```

### Show Template in Checkbox List Data

Set `column.filter.itemTemplate` to a function that returns `{ template: component }`. In the template, `data` is the item. Use it for icons or custom text (for example "Delivered" / "Not Delivered" for a boolean column).

```vue
<e-column field="CategoryName" headerText="Category Name" :filter="columnFilterSettings" width="120"></e-column>

<script setup>
import { createApp } from "vue";
const app = createApp();
const itemTemplate = app.component('itemTemplate', {
  data: () => ({ categoryIcons: { Beverages: 'fas fa-coffee', Seafood: 'fas fa-fish' } }),
  template: `<div><span :class="this.categoryIcons[data.CategoryName]"></span> {{data.CategoryName}}</div>`
});
const columnFilterSettings = {
  type: "Excel",
  itemTemplate: function () { return { template: itemTemplate }; }
};
</script>
```

### Bind Custom Remote Datasource for Excel/Checkbox Filtering

Assign a `DataManager` (or pre-fetched data) to `args.filterModel.options.dataSource` in `actionBegin` when `requestType` is `filterBeforeOpen`. You can also set `column.dataSource`.

```vue
const actionBegin = function(args) {
  if (args.requestType === "filterBeforeOpen") {
    args.filterModel.options.dataSource = new DataManager({
      url: 'url',
      adaptor: new WebApiAdaptor()
    });
  }
};
```

### Customize Excel Filter Dialog Using CSS

Hide the context menu (the Number/Text/Date Filters entry):

```css
.e-grid .e-excelfilter .e-contextmenu-wrapper {
  display: none;  /* Hide context menu */
}
```

### Hide Sorting Options in Filter Dialog

The Excel dialog has ascending and descending sort items by default. Hide them with CSS:

```css
.e-excel-ascending,
.e-excel-descending,
.e-separator.e-excel-separator {
  display: none;
}
```

---

## Filter Configuration

### Change Default Filter Operator

Defaults: `startsWith` for string, `equal` for number, `equal` for boolean. Change a column's default with `column.filter.operator`:

```vue
<e-column 
  field='Freight'
  headerText='Freight'
  width=80
  :filter='{ operator: "greaterThan" }'>
</e-column>
```

To change it at run time, set `column.filter = { operator: value }` on `grid.getColumnByField(field)`, then call `grid.refresh()`.

### Filter Operators

Set the operator with `operator` in `filterSettings.columns` (or `filterByColumn`).

| Operator | Description | Types |
|----------|-------------|-------|
| `startsWith` | Begins with value | String |
| `endsWith` | Ends with value | String |
| `contains` | Contains value | String |
| `doesnotstartwith` | Does not begin with value | String |
| `doesnotendwith` | Does not end with value | String |
| `doesnotcontain` | Does not contain value | String |
| `equal` | Equal to value | String, Number, Boolean, Date |
| `notEqual` | Not equal to value | String, Number, Boolean, Date |
| `greaterThan` | Greater than | Number, Date |
| `greaterThanOrEqual` | Greater than or equal | Number, Date |
| `lessThan` | Less than | Number, Date |
| `lessThanOrEqual` | Less than or equal | Number, Date |
| `isnull` | Value is null | String, Number, Date |
| `isnotnull` | Value is not null | String, Number, Date |
| `isempty` | Value is empty | String |
| `isnotempty` | Value is not empty | String |
| `between` | Between start and end values | Number, Date |
| `in` | Matches any of the selected values | String, Number, Date |
| `notin` | Matches none of the selected values | String, Number, Date |

### Case Sensitivity

Set `filterSettings.enableCaseSensitivity` to `true` or `false` to control whether filtering respects case.

```vue
const filterSettings = { enableCaseSensitivity: true };
```

### Enable Different Filter Type for Each Column

Set `column.filter = { type: 'Menu' | 'CheckBox' | 'Excel' }` on `grid.getColumnByField(field)` and call `grid.refresh()`. The grid-level `filterSettings.type` is the default for all columns.

```vue
<ejs-grid 
  ref='grid' 
  :dataSource='data' 
  :allowFiltering='true' 
  :filterSettings='filterOptions' 
  :dataBound='dataBound' 
  height='273px'>
  <e-columns>
    <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=100></e-column>
    <e-column field='CustomerID' headerText='Customer ID' width=120></e-column>
  </e-columns>
</ejs-grid>

const filterOptions = { type: 'Menu' };

const dataBound = function () {
  const fieldData = grid.value.getColumnFieldNames();
  // Allow changing filter type per column
};
```

### Prevent Filtering for Specific Columns

```vue
<e-column 
  field='OrderID'
  headerText='Order ID'
  :allowFiltering='false'
  width=100>
</e-column>
```

---

## Diacritics Filter

Enable or disable diacritic-sensitive filtering (accented characters):

```vue
const filterOptions = { 
  type: 'FilterBar',
  ignoreAccent: false  // Respect diacritics (accents like é, ñ, ü)
};
```

Set via `filterSettings.ignoreAccent`. The docs example sets `ignoreAccent: true` on a grid with accented data. The docs text describes the default and the true value in conflicting ways, so test the behavior on your data.

---

## Filtering Events

### Handle Filtering Operations

```vue
const actionBegin = (args) => {
  if (args.requestType === 'filtering') {
    // Perform actions before filtering
    console.log('Filtering starting');
  }
};

const actionComplete = (args) => {
  if (args.requestType === 'filtering') {
    // Perform actions after filtering
    console.log('Filtering completed');
  }
};
```

### Get Filtered Records

Call `grid.getFilteredRecords()` to get an array of the records that match the current filters.

Or read the `FilterEventArgs` properties in `actionComplete`:

```vue
const actionComplete = (args) => {
  if (args.requestType === 'filtering') {
    // Access filtered columns
    const columns = args.columns;
    
    // Access current filter object
    const currentFilter = args.currentFilterObject;
    
    // Access currently filtering column
    const filteringColumn = args.currentFilteringColumn;
  }
};
```

### Clear Filtering Using Methods

Remove all filter conditions and reset the grid:

```vue
const clearFilter = () => {
  grid.value.ej2Instances.clearFiltering();
};
```

---

## Common Filtering Patterns

### Wildcard and LIKE Operators

Both work on string columns.

**Wildcard** uses `*`. Works where all search options are available.

| Pattern | Meaning |
|---------|---------|
| `a*b` | Starts with "a" and ends with "b" |
| `a*` | Starts with "a" |
| `*b` | Ends with "b" |
| `*a*` | Has "a" in it |

**LIKE** uses `%` with a single pattern. Supported in the Filter Menu, the Filter Bar with `showFilterBarOperator` enabled, and the Custom Filter of the Excel filter.

| Pattern | Meaning |
|---------|---------|
| `%ab%` | Contains "ab" |
| `ab%` | Ends with "ab" (as the docs state) |
| `%ab` | Starts with "ab" (as the docs state) |

### Filter by Column Name with Multiple Values

`filterByColumn(field, operator, value)` accepts an array as `value` to match several values:

```javascript
gridInstance.filterByColumn('OrderID', 'equal', 10248);
gridInstance.filterByColumn('CustomerID', 'equal', ['VINET', 'TOMSP', 'ERNSH']);
```

Call `clearFiltering()` first when you want to replace earlier filters.

### Programmatic Filter with Predicate

Create complex filter conditions:

```javascript
const predicate = new Predicate('Freight', '>', 50)
  .and('ShipCountry', 'equal', 'USA');

gridInstance.filter(predicate);
```

### Server-Side Filtering

Use DataManager with remote adaptors:

```vue
<template>
  <ejs-grid :dataSource="dataManager" :allowFiltering="true">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
      <e-column field="Freight" headerText="Freight" width="100"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
const dataManager = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor()
});
</script>
```

### Advanced Filter Scenarios

#### Filter ENUM Columns

Steps from the docs:

1. Render a DropDownList in the column `filterTemplate`.
2. Bind the enum list to the DropDownList.
3. Use the column `template` to show enum values as readable text.
4. In the DropDownList `change` event, call `filterByColumn` (or `clearFiltering` for "All").

```vue
<e-column field="Type" headerText="Type" :template="'dropdownTemplate'" :filterTemplate="'dropDownFilterTemplate'" width=130></e-column>
...
<template v-slot:dropDownFilterTemplate>
  <ejs-dropdownlist cssClass='e-fltrtemp-focus' :dataSource="filterDropData"
    :fields="fields" :change="onTypeFilterChange"></ejs-dropdownlist>
</template>

const onTypeFilterChange = (args) => {
  if (args.value == 'All') grid.value.ej2Instances.clearFiltering();
  else grid.value.ej2Instances.filterByColumn("Type", "contains", FileType[args.value]);
};
```

#### Perform Filter Using Custom Condition

```vue
const customFilterCondition = () => {
  const predicate = new Predicate('Freight', '>', 100)
    .and('CustomerID', 'contains', 'V');
  grid.value.ej2Instances.filter(predicate);
};
```

---

## Filter Styling (CSS)

Override these classes to restyle filter UI.

| Element | Selector |
|---------|----------|
| Filter bar cell | `.e-grid .e-filterbarcell` |
| Filter bar input | `.e-grid .e-filterbarcell .e-input-group input.e-input` |
| Filter bar input focus | `.e-grid .e-filterbarcell .e-input-group.e-input-focus` |
| Filter bar clear icon | `.e-grid .e-filterbarcell .e-input-group .e-clear-icon::before` (set `content`, e.g. `'\e72c'`) |
| Header filter icon | `.e-grid .e-icon-filter::before` (set `content`, e.g. `'\e81e'`) |
| Filter dialog content | `.e-grid .e-filter-popup .e-dlg-content` |
| Filter dialog footer | `.e-grid .e-filter-popup .e-footer-content` |
| Filter dialog input | `.e-grid .e-filter-popup .e-input-group input.e-input` |
| Filter dialog button | `.e-grid .e-filter-popup .e-btn` |
| Excel dialog number filters | `.e-grid .e-filter-popup .e-contextmenu-wrapper ul` |

```css
.e-grid .e-filterbarcell { background-color: #045fb4; }
.e-grid .e-filter-popup .e-dlg-content { background-color: #deecf9; }
```

## See Also

- For Query Builder based filtering, see [advanced-filter.md](advanced-filter.md).
