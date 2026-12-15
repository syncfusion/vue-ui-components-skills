# Columns

## Table of Contents
- [When to Use](#when-to-use)
- [Column Data Types](#column-data-types)
- [Column Width](#column-width)
- [Column Formatting](#column-formatting)
- [Text Alignment](#text-alignment)
- [Boolean as Checkbox](#boolean-as-checkbox)
- [AutoFit Columns](#autofit-columns)
- [Lock Columns](#lock-columns)
- [Show or Hide Columns](#show-or-hide-columns)
- [Control Actions Per Column](#control-actions-per-column)
- [Manipulating Columns](#manipulating-columns)
- [Responsive Columns](#responsive-columns)
- [Field Mapping](#field-mapping)
- [Column Rendering](#column-rendering)
- [Column Templates](#column-templates)
- [Column Headers](#column-headers)
- [Foreign Key Columns](#foreign-key-columns)
- [Column Chooser](#column-chooser)
- [Column Menu](#column-menu)
- [Column Reordering](#column-reordering)
- [Column Resizing](#column-resizing)
- [Column Spanning](#column-spanning)
- [Row Spanning](#row-spanning)

## When to Use

Use this reference when:
- **Defining columns** with specific data types, formatting, and width
- **Binding columns** to data fields, including nested properties
- **Creating custom column experiences** with templates and rendering
- **Managing column visibility** with column chooser, menu or methods
- **Organizing columns** through reordering and resizing
- **Spanning cells** across multiple columns
- **Displaying related data** with foreign key columns

Frozen columns are in [frozen.md](frozen.md). Header CSS styling is in [style-and-appearance.md](style-and-appearance.md). Command columns are in [command-column.md](command-column.md).

Composition API samples use `<script setup>` with `provide('grid', [...])`. In the Options API use `provide: { grid: [...] }` and `this.$refs.grid.ej2Instances` for the grid instance.

## Column Data Types

Set `type` on `e-column`. The type picks the default format and the filter dialog.

| Type | Meaning |
|---|---|
| `string` | Default when `type` is not set |
| `number` | Numeric data, supports number formats |
| `boolean` | Boolean data, shows checkboxes |
| `date` | Date data, supports date formats |
| `datetime` | Date and time data |
| `checkbox` | Checkbox column for row selection |

```vue
<e-column field="OrderID" type="number" width="150" textAlign="Right"></e-column>
<e-column field="Freight" type="number" format="C2" width="150"></e-column>
<e-column field="OrderDate" type="date" format="yMd" width="120"></e-column>
```

- If `type` is not set, the grid reads it from the first record of `dataSource`.
- If the first record has a null or blank value for a column, set `type` for that column. The grid uses the type to pick the filter dialog.
- **boolean vs checkbox**: use `boolean` to bind and edit boolean values. Use `checkbox` for selecting whole rows.
- A `checkbox` column makes `selectionSettings` type `Multiple` (default behavior).
- With more than one `checkbox` column, selecting one column's checkbox also checks the others.

## Column Width

`width` accepts pixels (`100`), percentage (`25%`) or `auto`.

```vue
<e-column field="OrderID" width="auto"></e-column>
<e-column field="OrderDate" width="25%"></e-column>
<e-column field="CustomerID" width="100"></e-column>
<e-column field="Description" width="200" :minWidth="100" :maxWidth="400"></e-column>
```

Rules:
- Grid width is split by the sum of column widths (800px grid with 4 columns and no widths gives 200px each).
- Columns without width share the remaining space equally.
- Percentage widths follow the grid container size.
- Minimum width when resizing is 10px unless `minWidth` is set.
- A horizontal scrollbar appears when the total width exceeds the grid.
- Hidden columns (for example through the column chooser) give their width back, and the other columns fill the space.
- A parent with a fixed width sets the grid width. Without a fixed width the grid adapts to the available space.
- `auto` width follows the cell content. Overflow is truncated with an ellipsis.

## Column Formatting

Use `format` for a built-in string, a format object or a custom function.

| Format | Meaning |
|---|---|
| `N`, `N2` | Numeric. The number is the precision |
| `C`, `C2` | Currency. The number is the precision |
| `P`, `P2` | Percentage. Input range is 0 to 1 (`0.2` shows as `20%`) |

```vue
<script setup>
const formatOptions = { type: 'date', format: 'dd/MM/yyyy' };
const shipFormat = { type: 'dateTime', format: 'dd/MM/yyyy hh:mm a' };
const skeletonFormat = { type: 'date', skeleton: 'short' };          // 7/4/96
const numberFormatOptions = { format: '##.0000' };                    // custom number
const dateFormatOptions = { type: 'Date', format: "EEE, MMM d, 'yyyy" }; // custom date
</script>
<e-column field="Freight" format="C2" type="number"></e-column>
<e-column field="OrderDate" :format="formatOptions"></e-column>
```

- Examples: `dd/MM/yyyy` gives `04/07/1996`. `dd.MM.yyyy` gives `04.07.1996`. `MM/dd/yyyy hh:mm:ss a` gives `07/04/1996 12:00:00 AM`.
- Formatting uses the Internationalization library. Default locale is `en-US`.
- Available codes depend on the column type. Use a format valid for the type.
- You can pass a custom function to `format` instead of a string.

### Format by locale

Set the grid `locale`, load the CLDR data and L10n text, then use a format object. See [globalization.md](globalization.md).

```vue
<script setup>
import { L10n, setCulture, setCurrencyCode } from '@syncfusion/ej2-base';
setCulture('de-DE');
setCurrencyCode('EUR');
L10n.load({ 'de-DE': { grid: { EmptyRecord: 'Keine Aufzeichnungen angezeigt' } } });
const dateFormatOptions = { type: 'date', format: 'dd-MMM-yy' };
</script>
<ejs-grid :dataSource="data" locale="de-DE"> ... </ejs-grid>
```

### Format a template column value

Format inside the template component.

```vue
<script setup>
import { createApp } from 'vue';
const app = createApp();
const columnTemplate = () => ({
  template: app.component('columnTemplate', {
    template: `<div>{{ formatDate(data.OrderDate) }}</div>`,
    methods: { formatDate(d) { return new Date(d).toLocaleDateString('en-US', { day: '2-digit', month: 'short', year: 'numeric' }); } }
  })
});
</script>
<e-column field="OrderDate" :template="columnTemplate" width="150"></e-column>
```

## Text Alignment

`textAlign` (`Left`, `Right`, `Center`, `Justify`) aligns the cell content only. Use `headerTextAlign` for the header. Set both to align header and content.

Change at runtime, then refresh:

```vue
const change = (args) => {
  grid.value.ej2Instances.columns.forEach(col => { col.textAlign = args.value; });
  grid.value.refreshColumns();
};
```

## Boolean as Checkbox

`displayAsCheckBox` shows boolean values as checkboxes (checked is `true`). It only applies to boolean values.

```vue
<e-column field="Verified" headerText="Verified" displayAsCheckBox="true" width="150"></e-column>
```

To hide the checkbox in a blank row, check the row data in `rowDataBound` and clear the cell:

```vue
const rowDataBound = (args) => {
  const keys = Object.keys(args.data);
  const empty = keys.filter(k => args.data[k] == null || args.data[k] === '').length;
  if (empty === keys.length) {
    grid.value.columns.forEach((col, i) => { if (col.displayAsCheckBox) args.row.children[i].innerHTML = ''; });
  }
};
```

## AutoFit Columns

Double-click the resizer in a header to fit the column to its widest content. Set `allowResizing` to `true` and inject `Resize`.

```vue
<script setup>
import { provide, ref } from 'vue';
import { Resize } from '@syncfusion/ej2-vue-grids';
const grid = ref(null);
const dataBound = () => grid.value.autoFitColumns(['OrderDate', 'CustomerID']);   // fit on first render
provide('grid', [Resize]);
</script>
```

| Call | Result |
|---|---|
| `autoFitColumns()` | Fit all columns |
| `autoFitColumns(['A', 'B'])` | Fit these fields |
| `autoFitColumns(['A', 'B'], 1, 3)` | Measure only rows 1 to 3 (start and end index). The widest content of that range or the header text sets the width |

**AutoFit with empty space**: `:autoFit="true"` keeps the widths defined on the columns, so empty space stays when the total is less than the grid. A column with no width still fills the grid width.

```vue
<ejs-grid :dataSource="data" :allowResizing="true" :autoFit="true" width="850px">
  <e-columns>
    <e-column field="OrderID" minWidth="100" width="150" maxWidth="200"></e-column>
    <e-column field="ShipCity" :allowResizing="false" width="150"></e-column>
  </e-columns>
</ejs-grid>
```

**AutoFit after column chooser changes**: call `autoFitColumns()` in `actionComplete` when `args.requestType === 'columnstate'`. Inject `Resize`, `ColumnChooser`, `Toolbar`.

```vue
const actionComplete = (args) => { if (args.requestType === 'columnstate') grid.value.autoFitColumns(); };
provide('grid', [Resize, ColumnChooser, Toolbar]);
```

## Lock Columns

`:lockColumn="true"` locks a column. It moves to the first position and cannot be reordered. Inject `Reorder`.

```vue
<ejs-grid :dataSource="data" :allowReordering="true" :allowSelection="false">
  <e-columns>
    <e-column field="ShipCity" width="90" :lockColumn="true" :customAttributes="{ class: 'customcss' }"></e-column>
  </e-columns>
</ejs-grid>
```

## Show or Hide Columns

**Property**: `:visible="false"` hides the column in the UI only. The data stays in the data source. The hidden width is not part of the grid width. For a permanent hide, keep `visible` false or remove the column.

**Methods**: `showColumns` and `hideColumns` take column names and a second argument, `'headerText'` or `'field'`.

```vue
grid.value.ej2Instances.showColumns('CustomerID', 'field');
grid.value.ej2Instances.hideColumns('Customer ID', 'headerText');
```

## Control Actions Per Column

Column-level switches: `allowEditing`, `allowFiltering`, `allowGrouping`, `allowSorting`, `allowReordering`, `allowResizing`, `allowSearching`. The matching module (`Edit`, `Filter`, `Group`, `Sort`, `Reorder`, `Resize`) and grid switch must be on.

```vue
<e-column field="CustomerID" :allowEditing="false"></e-column>
<e-column field="Freight" :allowFiltering="false"></e-column>
<e-column field="OrderDate" :allowGrouping="false" :allowSorting="false"></e-column>
```

For cell styling see [cell.md](cell.md).

## Manipulating Columns

Access columns:

| Method | Returns |
|---|---|
| `getColumns()` | All columns |
| `getColumnByField('ProductName')` | Column for the field |
| `getColumnByUid(uid)` | Column for the UID |
| `getVisibleColumns()` | Visible columns |
| `getForeignKeyColumns()` | Foreign key columns |
| `getColumnFieldNames()` | Field names of all columns |

UIDs are generated by the grid and can change when the grid refreshes.

Update, add or remove columns: change the `columns` array, then call `refreshColumns()`.

```vue
const updateColumns = () => {
  const g = grid.value.ej2Instances;
  g.columns[0].textAlign = 'Center';
  g.columns[2].visible = false;
  g.columns[1].customAttributes = { class: 'customcss' };
  g.refreshColumns();
};
const addColumn = () => {
  const g = grid.value.ej2Instances;
  g.columns.push({ field: 'ShipCity', headerText: 'Ship City', width: 120 });
  g.refreshColumns();
};
const removeColumn = () => {
  const g = grid.value.ej2Instances;
  g.columns.pop();            // or splice for a specific column
  g.refreshColumns();
};
```

## Responsive Columns

`hideAtMedia` takes a media query. The column shows only while the query matches.

```vue
<e-column field="OrderID" width="120" hideAtMedia="(min-width: 700px)"></e-column>
<e-column field="CustomerID" width="140" hideAtMedia="(max-width: 700px)"></e-column>
```

## Field Mapping

`field` maps the data source value to the column. If the field is missing from the data, the cells are empty. Set `field` on a template column when you need CRUD, filtering or searching.

```vue
<e-column field="OrderID" headerText="Order ID" width="100"></e-column>
<e-column field="Customer.Name" headerText="Customer Name" width="150"></e-column>
```

Dot notation reads nested data (`{ OrderID: 10248, Customer: { Name: 'Vinet Inc.' } }`).
- Remote data: add an `expand` query in the grid `query` property to load the nested object.
- Arrays of objects are also supported with a dotted field.
- For a complex column as a foreign key column, see the how-to page `complex-column-as-foreign-key-column`.

## Column Rendering

**Manual**: `e-columns` with `e-column` children (`field`, `headerText`, `type`, `width`). Columns act as the data source schema. Sorting, filtering and grouping use them.

**Auto-generated**: omit `e-columns`: `<ejs-grid :dataSource="data"></ejs-grid>`.
- The type comes from the first record.
- Large data sets slow down auto generation. Define columns manually or set `enableColumnVirtualization`.
- With editing, set a primary key in `dataBound`. Set type, format and width for auto columns there too.

```vue
<script setup>
const dataBound = () => {
  grid.value.ej2Instances.columns[0].isPrimaryKey = true;   // or getColumnByField('OrderID').isPrimaryKey = true
};
provide('grid', [Edit, Page]);
</script>
<ejs-grid :dataSource="data" :editSettings="editSettings" :dataBound="dataBound"></ejs-grid>
```

**v-for**:

```vue
<e-columns>
  <e-column v-for="col in columns" :key="col.field" :field="col.field" :headerText="col.headerText"
            :width="col.width" :type="col.type" :format="col.format"></e-column>
</e-columns>
```
To change data source or columns later, use `changeDataSource` (see [data-binding.md](data-binding.md)).

**valueAccessor**: function `(field, data)` that returns the display value. Use it for joined fields, arrays of objects and expression columns.

```vue
const currencyFormatter = (field, data) => `${data[field]}€`;
const concatenateFields = (field, data) => `${data.ShipCity}, ${data.ShipRegion}`;
const fullName = (field, data) => data.Name.map(n => n.FirstName + ' ' + n.LastName).join(', ');
const calories = (field, data) => data.Protein * 4 + data.Fat * 9 + data.Carbohydrate * 4;
<e-column headerText="Calories" :valueAccessor="calories" width="100"></e-column>
```
A heavy `valueAccessor` over many rows is slow. Use virtualization.

**Serial number**: in `rowDataBound`, compute from `pageSettings.pageSize`, `pageSettings.currentPage` and the row index, then set the cell `innerHTML`.

## Column Templates

Bind a slot by name with `:template="'name'"`. The slot gets `{ data }` (the row record).

```vue
<ejs-grid :dataSource="data">
  <e-columns>
    <e-column headerText="Employee Image" width="150" :template="'imageTemplate'"></e-column>
    <e-column field="FirstName" headerText="Name" :template="'linkTemplate'"></e-column>
  </e-columns>
  <template v-slot:imageTemplate="{ data }">
    <img :src="'./images/' + data.EmployeeID + '.png'" :alt="data.EmployeeID" />
  </template>
  <template v-slot:linkTemplate="{ data }">
    <a href="#" @click="onClick(data.FirstName)">{{ data.FirstName }}</a>
  </template>
</ejs-grid>
```

- Template columns are for display. Set `field` to use sorting, filtering or editing.
- Components you can render in a template: Sparkline (line chart), ColorPicker, DropDownList, ChipList, ProgressBar, RadioButton, Button.
- **Condition template**: use `v-if` in the slot (for example show a checkbox only when `data.Discontinued` is true).
- **Get the row from a template element**: pass `data` to the handler (`@click="showDetails(data)"`).
- Edit templates use the column `edit` property (`create`, `read`, `write`, `destroy`). See [editing.md](editing.md).

## Column Headers

- Header text defaults to `field`. `headerText` overrides it. No `field` and no `headerText` gives an empty header.
- `headerTemplate` works like a column template: `:headerTemplate="'customerTemplate'"` with `<template v-slot:customerTemplate="{ data }">` (`data.headerText` is available). Any HTML or component works. It applies to columns that have a header element.
- `headerTextAlign`: `Left` (default), `Center`, `Right`, `Justify`. It does not change cell content (use `textAlign`). It works for stacked sub headers too.

```vue
grid.value.ej2Instances.columnModel.forEach(col => { col.headerTextAlign = args.value; });
grid.value.refreshHeader();
```

**Stacked headers**: nest columns with `columns`. Set `headerText` on the parent. `headerTemplate` can be set on parent and children.

```vue
<script setup>
const orderColumns = [
  { field: 'OrderDate', headerText: 'Order Date', type: 'Date', format: 'yMd', width: 130, headerTemplate: 'datetemplate' },
  { field: 'Freight', headerText: 'Freight ($)', width: 120, format: 'C1' }
];
</script>
<e-columns>
  <e-column field="OrderID" width="120"></e-column>
  <e-column headerText="Order Details" :columns="orderColumns"></e-column>
</e-columns>
```

**Auto wrap**: `:allowTextWrap="true"` and `textWrapSettings.wrapMode`: `Both` (default), `Header`, `Content`. Set column widths so wrapping works.
- Without a column width, wrapping follows the grid width.
- Text with no spaces does not wrap.
- Cell content with HTML tags may not wrap. Use `headerTemplate` or `template`.

**Header height**: CSS `.e-grid .e-headercell { height: 130px; }`, or loop `grid.getHeaderContent().querySelectorAll('.e-headercell')` and set `style.height`. `getHeaderTable()` returns the header table. You cannot go below the default 42px with `e-columnheader`.

**Change header text at runtime**: set `headerText` on the column, then call `refreshHeader()`.

```vue
const column = grid.value.getColumnByField('CustomerID');
column.headerText = 'New Header Text';
grid.value.refreshHeader();
```

| Method | Returns |
|---|---|
| `getColumnByField`, `getColumnByUid` | Column object |
| `getColumnHeaderByField`, `getColumnHeaderByIndex`, `getColumnHeaderByUid` | Header element (edit `textContent`). Use the UID one for template headers without `field` |
| `getColumnIndexByField`, `getColumnIndexByUid` | Index |

- `headerCellInfo` event args: `cell` (use `cell.column`) and `node` (DOM element). It fires for each header cell.
- `headerValueAccessor`: function `(field, column)` run each time the header renders. Set `column.headerText` inside it. Use it only for text. Use `headerCellInfo` for DOM work. Call `refreshHeader()` to re-run it.
- To change all headers, loop `grid.columnModel`, set `headerText`, call `refreshHeader()`.
- `refreshHeader()` updates only the header. `refresh()` updates the whole grid.

**Header text orientation**: add a class through `customAttributes`, rotate the header div, then set the header cell height to the text width.

```css
.orientationcss .e-headercelldiv { transform: rotate(90deg); }
```
```vue
<script setup>
const setHeaderHeight = () => {
  const w = document.querySelector('.orientationcss > div').scrollWidth;
  document.querySelectorAll('.e-headercell').forEach(c => { c.style.height = w + 'px'; });
};
</script>
<ejs-grid :created="setHeaderHeight"> <e-column field="Freight" :customAttributes="{ class: 'orientationcss' }"></e-column> </ejs-grid>
```

**Header tooltip**: wrap the grid in `ejs-tooltip` with `target=".e-headertext"`. In its `beforeRender`, set `tooltip.content` from `args.target.innerText`. The `headerCellInfo` event can also be used.

**Header styles**:
- CSS: `.e-grid .e-headercell { background-color: #a2d6f4; }`
- Per column: `:customAttributes="{ class: 'customcss' }"` with `.e-grid .e-headercell.customcss { ... }`
- Methods in `dataBound`: `getColumnHeaderByIndex(0).style.color = 'green'`, `getColumnHeaderByField`, `getColumnHeaderByUid`, `getColumnIndexByField`, `getColumnIndexByUid`.
- Event: `if (args.cell.column.field == 'OrderDate') args.node.classList.add('customcss')` in `headerCellInfo`.

**Get header elements**: `getHeaderContent()` (header div), `getHeaderTable()` (header table), `getColumnHeaderByUid`, `getColumnHeaderByIndex`, `getColumnHeaderByField`.

## Foreign Key Columns

Inject `ForeignKey`. The column shows a value from a second data source.

| Property | Meaning |
|---|---|
| `dataSource` | Foreign data source (array or `DataManager`) |
| `field` | Key field in the grid data |
| `foreignKeyField` | Key field in the foreign data. Uses `field` when not set |
| `foreignKeyValue` | Field of the foreign data to display |

```vue
<script setup>
import { provide } from 'vue';
import { ForeignKey } from '@syncfusion/ej2-vue-grids';
import { data, employeeData } from './datasource.js';
provide('grid', [ForeignKey]);
</script>
<ejs-grid :dataSource="data">
  <e-columns>
    <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
    <e-column field="EmployeeID" headerText="Employee Name" :dataSource="employeeData"
              foreignKeyField="EmployeeID" foreignKeyValue="FirstName" width="150"></e-column>
  </e-columns>
</ejs-grid>
```

Remote data: use a `DataManager` for the column `dataSource`.

```vue
const employeeData = new DataManager({ url: 'https://services.syncfusion.com/vue/production/api/employees', adaptor: new WebApiAdaptor(), crossDomain: true });
```

- With remote data, sorting and grouping use `foreignKeyField`, not `foreignKeyValue`.
- Edit: a DropDownList by default. Use the column `edit` property (`create`, `read`, `write`) for another editor such as AutoComplete. In `read`, convert the text back to the key (`new DataManager(employeeData).executeLocal(new Query().where('FirstName', 'equal', value))`).
- Filter UI: dropdown by default. Use column `filter.ui` (`create`, `read`, `write`) with `filterSettings.type: 'Menu'`. Needs `Filter`.
- Filter bar: set `filterBarTemplate` (`create`, `write`, `read`). Needs `Filter`.
- Aggregates are not supported by default. Set `customAggregate` on the aggregate column and use `getForeignData` (from `@syncfusion/ej2-grids`) in it.
- To show foreign key values in a column template, set `:template` and read the value in it.
- Several foreign key columns can be in one grid, with editing.

### Foreign key edit template

Set `column.edit` to replace the default DropDownList. This sample uses an AutoComplete. `read` turns the typed name back into the key.

```vue
<ejs-grid ref="grid" :dataSource="data" :editSettings="editoption" :toolbar="toolbar" height="270px">
  <e-columns>
    <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="100"></e-column>
    <e-column field="EmployeeID" headerText="Employee Name" :dataSource="employeeData" foreignKeyValue="FirstName" :edit="edit" width="120"></e-column>
    <e-column field="Freight" headerText="Freight" textAlign="Center" format="C2" width="80"></e-column>
  </e-columns>
</ejs-grid>

<script setup>
import { provide } from 'vue';
import { createElement } from '@syncfusion/ej2-base';
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Edit, Toolbar, ForeignKey } from '@syncfusion/ej2-vue-grids';
import { AutoComplete } from '@syncfusion/ej2-dropdowns';
import { DataManager, Query } from '@syncfusion/ej2-data';
import { data, employeeData } from './datasource.js';
const toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];
const editoption = { allowEditing: true };
let autoComplete;
const edit = {
  create: () => createElement('input'),
  read: () => {
    const value = new DataManager(employeeData).executeLocal(new Query().where('FirstName', 'equal', autoComplete.value));
    return value.length && value[0]['EmployeeID'];
  },
  destroy: () => autoComplete.destroy(),
  write: (args) => {
    autoComplete = new AutoComplete({
      dataSource: employeeData,
      fields: { value: args.column.foreignKeyValue },
      value: args.foreignKeyData[0][args.column.foreignKeyValue]
    });
    autoComplete.appendTo(args.element);
  }
};
provide('grid', [Edit, ForeignKey, Toolbar]);
</script>
```

## Column Chooser

Set `:showColumnChooser="true"` and inject `ColumnChooser`. Add `'ColumnChooser'` to `toolbar` (inject `Toolbar`) to show the button. The dialog lists `headerText`, or `field` if there is no header text.

```vue
<script setup>
import { provide } from 'vue';
import { ColumnChooser, Toolbar } from '@syncfusion/ej2-vue-grids';
provide('grid', [ColumnChooser, Toolbar]);
</script>
<ejs-grid :dataSource="data" :showColumnChooser="true" :toolbar="['ColumnChooser']"> ... </ejs-grid>
```

| Option | Where | Purpose |
|---|---|---|
| `:showInColumnChooser="false"` | column | Hide the column from the dialog |
| `columnChooserSettings.operator` | grid | Search operator. Default `startsWith`. Example `contains` |
| `columnChooserSettings.ignoreAccent` | grid | `true` to include diacritics in search |
| `columnChooserSettings.enableSearching` | grid | Search box. On by default. `false` disables. Can change at runtime |
| `columnChooserSettings.template` / `headerTemplate` / `footerTemplate` | grid | Slot names for content, header, footer |
| `beforeOpenColumnChooser` | event | Set `args.sortDirection` or `args.selectedColumns` |

Methods on `grid.columnChooserModule`: `openColumnChooser(x, y)`, `hideDialog()`, `changeColumnVisibility({ visibleColumns, hiddenColumns })`.

```vue
const show = () => grid.value.ej2Instances.columnChooserModule.openColumnChooser(100, 40);   // external button
const beforeOpenColumnChooser = (args) => {
  args.sortDirection = 'Ascending';                       // None, Ascending, Descending. Chooser list only
  // args.selectedColumns = ['CustomerID', 'Freight'];    // show only these columns
};
```

Size the dialog with CSS:
```css
.e-grid .e-dialog.e-ccdlg { height: 500px; width: 200px; }
.e-grid .e-ccdlg .e-cc-contentdiv { height: 200px; width: 230px; }
```

Template: the content slot gets `data.columns`.

```vue
<script setup>
const columnChooserSettings = { enableSearching: true, template: 'template', headerTemplate: 'headerTemplate', footerTemplate: 'footerTemplate' };
</script>
<ejs-grid :showColumnChooser="true" :columnChooserSettings="columnChooserSettings" :toolbar="['ColumnChooser']">
  <template v-slot:template="{ data }"> <!-- for example ejs-treeview with checkboxes --> </template>
  <template v-slot:headerTemplate><span>Column Options</span></template>
  <template v-slot:footerTemplate>
    <ejs-button @click="apply">Apply</ejs-button>
    <ejs-button @click="close">Close</ejs-button>
  </template>
</ejs-grid>
```
In the doc sample, Apply calls `changeColumnVisibility`, Close calls `hideDialog()`, and the TreeView uses `nodeClicked` and `keyPress` to toggle checkboxes. The list shows stacked columns grouped by parent.

You can also open it from the column menu with the `ColumnChooser` item (see [Column Menu](#column-menu)).

## Column Menu

Set `:showColumnMenu="true"` and inject `ColumnMenu`. Add the modules for the items you show (`Sort`, `Group`, `Filter`, `Resize`).

| Default item | Action |
|---|---|
| `SortAscending`, `SortDescending` | Sort the column |
| `Group`, `Ungroup` | Group or ungroup the column |
| `AutoFit`, `AutoFitAll` | Fit this column or all columns |
| `ColumnChooser` | Column visibility |
| `Filter` | Filter option, based on `filterSettings.type` |

```vue
<script setup>
provide('grid', [Group, Sort, Resize, ColumnMenu, Page, Filter]);
const groupOptions = { showGroupedColumn: true };
const filterSettings = { type: 'CheckBox' };
</script>
<ejs-grid :dataSource="data" :allowPaging="true" :allowGrouping="true" :allowSorting="true" :allowFiltering="true"
          :showColumnMenu="true" :groupSettings="groupOptions" :filterSettings="filterSettings"> ... </ejs-grid>
```

- Disable for one column: `:showColumnMenu="false"` on the column.
- Choose or add items with `:columnMenuItems` (`columnMenuItemModel` objects). Handle clicks in `columnMenuClick`.
- Hide an item for a column in `columnMenuOpen`: loop `args.items` and set `item.hide`.
- Nested menu: an item with `items` (can nest again).
- Events: `columnMenuOpen` (before it opens) and `columnMenuClick` (on click).
- Icon CSS: `.e-grid .e-columnheader .e-icons.e-columnmenu::before { content: "\e725"; }`

```vue
const columnMenuItems = ['SortAscending', 'SortDescending', 'Group', 'Ungroup', 'Filter',
  { text: 'Clear Sorting', id: 'gridclearsorting' },
  { text: 'Sub Menu', items: [
    { text: 'Option 1', id: 'option1' },
    { text: 'Nested Sub Menu', items: [{ text: 'Nested Option 1', id: 'nestedoption1' }] }
  ] }];
const columnMenuClick = (args) => { if (args.item.id === 'gridclearsorting') grid.value.clearSorting(); };
const columnMenuOpen = (args) => {
  for (const item of args.items) item.hide = item.text === 'Filter' && args.column.field === 'OrderID';
};
```

## Column Reordering

Set `:allowReordering="true"` and inject `Reorder`. Drag a header to a new position.

```vue
provide('grid', [Reorder]);
<ejs-grid :dataSource="data" :allowReordering="true"> ... </ejs-grid>
```

- Prevent for one column: `:allowReordering="false"` on the column.
- Data order follows column order. Update any code that depends on it.
- A `lockColumn` column cannot be reordered.

External reordering (the grid `allowReordering` must be `true`):

| Method | Arguments |
|---|---|
| `reorderColumnByIndex(fromIndex, toIndex)` | Move by index |
| `reorderColumnByTargetIndex(fieldName or [fieldNames], toIndex)` | Move one or many fields to an index |
| `reorderColumns(fromFName or [fromFNames], toFName)` | Move field(s) to the position of a field |
| `reorderColumnByModel(fromColumn, toColumn)` | Column objects. `fromColumn` goes before `toColumn`. Works with stacked headers |

```vue
grid.value.reorderColumnByIndex(1, 3);
grid.value.reorderColumnByTargetIndex(['OrderID', 'CustomerID'], 3);
grid.value.reorderColumns(['ShipCity', 'ShipRegion'], 'OrderID');
```

Events: `columnDragStart`, `columnDrag` (fires continuously), `columnDrop`. Args have `column`. Use them to style headers while dragging.

## Column Resizing

Set `:allowResizing="true"` and inject `Resize`. Drag the right edge of a header (left edge in RTL).

```vue
provide('grid', [Resize]);
const resizeSettings = { mode: 'Auto' };      // Normal or Auto
<ejs-grid :dataSource="data" :allowResizing="true" :resizeSettings="resizeSettings"> ... </ejs-grid>
```

| Option | Purpose |
|---|---|
| column `allowResizing` | `false` disables resize for that column (also for a stacked column) |
| column `minWidth`, `maxWidth` | Limits. Used only on user resize, not on window resize |
| `resizeSettings.mode` | `Normal`: no fit, so empty space or a scrollbar. `Auto`: columns expand or shrink to fill the grid |
| `resizeSettings.resizeStep` | Width change per key press |
| `autoFit` | In `Normal` mode keeps leftover space. In `Auto` mode ignores it |

- `width` is the starting width. Manual resizing overrides it.
- Stop a resize with `args.cancel = true` in `resizeStart`.
- Resizing a stacked header resizes its child columns together.
- Keyboard: focus the resize handle, then `Alt + →` decreases and `Alt + ←` increases the width by `resizeStep`.
- Touch: tap the header right edge, then drag the floating handler. Autofit is in the column menu.
- Resize externally: set `getColumnByField('X').width`, then `refreshColumns()`.
- Change mode at runtime: `grid.value.ej2Instances.resizeSettings = { mode: 'Auto' }`.
- Events: `resizeStart`, `resizing`, `resizeStop`. Args have `column`, widths, index and the original event. `resizing` fires many times, so keep it light.

```vue
const resizeStart = (args) => { if (args.column.field === 'OrderID') args.cancel = true; };
const resizeStop = (args) => { grid.value.getColumnHeaderByField(args.column.field).classList.add('customcss'); };
```

## Column Spanning

Set `args.colSpan` in `queryCellInfo`. It merges adjacent cells horizontally.

```vue
const queryCellInfo = (args) => {
  if (args.data.EmployeeID === 10001 && args.column.field === '9:00') args.colSpan = 2;
};
<ejs-grid :dataSource="data" :queryCellInfo="queryCellInfo"> ... </ejs-grid>
```

- `queryCellInfo` runs before the cell is added to the grid. You can change the spanned cell border color there too.
- Auto spanning: `:enableColumnSpan="true"` merges adjacent cells with matching data. Set `:enableColumnSpan="false"` on a column to skip it. The doc sample injects `Freeze` and `Sort`.
- Limits of `queryCellInfo` spanning: `updateCell` is not supported. Not compatible with virtual scrolling, infinite scrolling, grouping or autofill.
- Limits of `enableColumnSpan`: virtualization, infinite scrolling, lazy load grouping, row drag and drop, column virtualization, detail template, editing, export, foreign key, hierarchy grid.

## Row Spanning

Set `args.rowSpan` in `queryCellInfo` to merge a cell with the cells below it. The spanned cell covers the number of rows you set.

```vue
<script setup>
import { provide } from 'vue';
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Freeze, Sort } from '@syncfusion/ej2-vue-grids';
import { telecastData } from './datasource.js';

const queryCellInfo = (args) => {
  if (args.data.EmployeeID === 10001 && args.column.field === 'EmployeeName') {
    args.rowSpan = 2;
  }
};
provide('grid', [Freeze, Sort]);
</script>
<ejs-grid :dataSource="telecastData" :queryCellInfo="queryCellInfo" :allowSorting="true">
  <e-columns>
    <e-column field="EmployeeID" headerText="Employee ID" width="150" :isPrimaryKey="true"></e-column>
    <e-column field="EmployeeName" headerText="Employee Name" width="200"></e-column>
  </e-columns>
</ejs-grid>
```

- `rowSpan` and `colSpan` work together. Set both on one cell to merge it in two directions.
- Use `enableRowSpan` on the grid to merge cells with matching data in adjacent rows. No `queryCellInfo` code is needed. Set `:enableRowSpan="false"` on a column to skip it.
- To turn off spanning for one grid page, check `requestType` in the `queryCellInfo` arguments.
- Options API: use `provide: { grid: [Freeze, Sort] }` and pass `queryCellInfo` as a method.
