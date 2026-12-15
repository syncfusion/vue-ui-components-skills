# Aggregates

## Table of Contents
- [When to Use](#when-to-use)
- [Basic Aggregates](#basic-aggregates)
- [Aggregate Types](#aggregate-types)
- [Footer Aggregates](#footer-aggregates)
- [Group Aggregates](#group-aggregates)
- [Custom Aggregates](#custom-aggregates)
- [Reactive Aggregates](#reactive-aggregates)
- [Multiple Aggregates](#multiple-aggregates)

## When to Use

Use this reference when you need to:
- Display summary calculations in grid footers or groups
- Calculate totals, averages, counts, max/min values
- Configure aggregates for grouped or ungrouped data
- Create custom aggregate functions
- Show aggregates in group captions
- Implement footer summary rows

## Basic Aggregates

Display summary calculations:

```vue
<template>
  <ejs-grid :dataSource="data" :allowPaging="true" :allowGrouping="true" :groupSettings="groupSettings">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
      <e-column field="Freight" headerText="Freight" format="C2" width="100"></e-column>
    </e-columns>

    <e-aggregates>
      <e-aggregate>
        <e-columns>
          <e-column type="Sum" field="Freight" format="C2"></e-column>
          <e-column type="Count" field="OrderID"></e-column>
        </e-columns>
      </e-aggregate>
    </e-aggregates>
  </ejs-grid>
</template>

<script setup>
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, AggregateDirective as EAggregate, AggregatesDirective as EAggregates, Page, Group, Aggregate } from "@syncfusion/ej2-vue-grids";
import { provide } from 'vue';

const groupSettings = {
  columns: ['ShipCountry']
};

provide('grid', [Page, Group, Aggregate]);
</script>
```

## Aggregate Types

Built-in types, set with the `type` property of the aggregate column. The docs list these seven:

| Type | Result |
|------|--------|
| `Sum` | Total of numeric values |
| `Average` | Average of numeric values |
| `Count` | Number of records |
| `Min` | Smallest value |
| `Max` | Largest value |
| `TrueCount` | Number of `true` values in a boolean column |
| `FalseCount` | Number of `false` values in a boolean column |

```vue
<e-column type="Sum" field="Freight" format="C2"></e-column>
<e-column type="Count" field="OrderID"></e-column>
<e-column type="TrueCount" field="Verified"></e-column>
```

## Footer Aggregates

The footer aggregate value covers all rows in the grid. Use `footerTemplate` to render it. Pass a function that returns a component. The component reads the value by its type name, such as `data.Sum`.

```vue
<template>
  <ejs-grid :dataSource="data" height="210px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="right" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      <e-column field="Freight" width="150"></e-column>
      <e-column field="ShipName" headerText="Ship Name" width="150"></e-column>
    </e-columns>
    <e-aggregates>
      <e-aggregate>
        <e-columns>
          <e-column type="Sum" field="Freight" :footerTemplate="footerSum"></e-column>
        </e-columns>
      </e-aggregate>
      <e-aggregate>
        <e-columns>
          <e-column type="Max" field="Freight" :footerTemplate="footerMax"></e-column>
        </e-columns>
      </e-aggregate>
    </e-aggregates>
  </ejs-grid>
</template>

<script setup>
import { provide, createApp } from "vue";
import { GridComponent as EjsGrid, ColumnsDirective as EColumns, ColumnDirective as EColumn, AggregateDirective as EAggregate, AggregatesDirective as EAggregates, Aggregate } from "@syncfusion/ej2-vue-grids";
import { data } from './datasource.js';

const app = createApp();
const footerSum = function () {
  return { template: app.component('sumTemplate', {
    template: `<span>Sum: {{data.Sum}}</span>`,
    data () { return { data: {} }; }
  }) };
};
const footerMax = function () {
  return { template: app.component('maxTemplate', {
    template: `<span>Max: {{data.Max}}</span>`,
    data () { return { data: {} }; }
  }) };
};

provide('grid', [Aggregate]);
</script>
```

Options API: put `footerSum` and `footerMax` in `data()` and register the same components. The docs show this form too.

Each aggregate column needs `field` and `type`.

Totals scope:
- Local data: the total covers the whole dataset.
- Remote data: the total covers only the current page records.

Where values show:
- `footerTemplate` sets the footer cell.
- `groupFooterTemplate` sets the group footer cell.
- `groupCaptionTemplate` sets the group caption cell.

### Format the Aggregate Value

Set the `format` property on the aggregate column. The format applies before the template renders the value.

```vue
<e-column type="Sum" field="Freight" format="C2" :footerTemplate="footerSum"></e-column>
<e-column type="Max" field="Freight" format="N0" :footerTemplate="footerMax"></e-column>
```

### Place Aggregates at the Top

By default, the footer sits at the bottom of the grid. To move it to the top of the header, append the footer content to the header content in the `dataBound` event:

```vue
<ejs-grid ref="grid" :dataSource="data" height="210px" :dataBound="dataBound">
```

```javascript
import { ref } from 'vue';

const grid = ref(null);
const dataBound = () => {
  const g = grid.value.ej2Instances;
  g.getHeaderContent().append(g.getFooterContent());
};
```

Options API: use `this.$refs.grid.ej2Instances` inside a `methods` entry named `dataBound`.

### Style Aggregates

Use CSS to change the look of the aggregate row:

```css
/* Aggregate root element */
.e-grid .e-gridfooter {
  font-family: cursive;
}

/* Aggregate cells in the summary row */
.e-grid .e-summaryrow .e-summarycell {
  background-color: #deecf9;
}
```

## Group Aggregates

Group aggregates show values for each group. The group footer cell sits at the bottom of each group. The group caption cell sits at the top.

- `groupFooterTemplate` renders the value in the group footer.
- `groupCaptionTemplate` renders the value in the group caption.

```vue
<template>
  <ejs-grid :dataSource="data" height="290px" :allowGrouping="true" :groupSettings="groupOptions">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="right" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      <e-column field="Freight" format="C2" width="150"></e-column>
      <e-column field="ShipCountry" headerText="Ship Country" width="150"></e-column>
    </e-columns>
    <e-aggregates>
      <e-aggregate>
        <e-columns>
          <e-column type="Sum" field="Freight" format="C2" :groupFooterTemplate="groupFooterSum"></e-column>
        </e-columns>
      </e-aggregate>
      <e-aggregate>
        <e-columns>
          <e-column type="Average" field="Freight" format="C2" :groupCaptionTemplate="groupCaptionAvg"></e-column>
        </e-columns>
      </e-aggregate>
    </e-aggregates>
  </ejs-grid>
</template>

<script setup>
import { provide, createApp } from "vue";
import { GridComponent as EjsGrid, ColumnsDirective as EColumns, ColumnDirective as EColumn, AggregateDirective as EAggregate, AggregatesDirective as EAggregates, Group, Aggregate } from "@syncfusion/ej2-vue-grids";
import { data } from './datasource.js';

const app = createApp();
const groupOptions = { showDropArea: false, columns: ['ShipCountry'] };
const groupFooterSum = function () {
  return { template: app.component('groupSumTemplate', {
    template: `<span>Sum: {{data.Sum}}</span>`,
    data () { return { data: {} }; }
  }) };
};
const groupCaptionAvg = function () {
  return { template: app.component('groupAvgTemplate', {
    template: `<span>Average: {{data.Average}}</span>`,
    data () { return { data: {} }; }
  }) };
};

provide('grid', [Group, Aggregate]);
</script>
```

Options API: move `groupOptions`, `groupFooterSum` and `groupCaptionAvg` into `data()`, and add `provide: { grid: [Group, Aggregate] }`.

Notes:
- Set `allowGrouping` to `true` on the grid.
- Set `showGroupedColumn` to `true` in `groupSettings` to keep grouped columns visible after grouping.
- Group totals use the current page records for each group by default.

### Disable Page-Wise Aggregates

With paging, group totals use the current page only. To use all grouped data, set `disablePageWiseAggregates` to `true`:

```javascript
const groupOptions = {
  showDropArea: false,
  columns: ['ShipCountry'],
  disablePageWiseAggregates: true
};
```

Use this option with `allowPaging` set to `true` and `allowGrouping` set to `true`.

## Custom Aggregates

A custom aggregate runs your own function. Set `type` to `Custom` and pass the function to `customAggregate`. Read the result in the template with the key `Custom`, as in `data.Custom`.

The grid calls the function in two ways:
- Total aggregation: the function gets the whole dataset as `data`. The records are in `data.result`. It also gets the aggregate column object.
- Group aggregation: the function gets the current group details and the aggregate column object.

```vue
<template>
  <ejs-grid :dataSource="data" height="268px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="right" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      <e-column field="Freight" format="C2" width="150"></e-column>
      <e-column field="ShipCountry" headerText="Ship Country" width="150"></e-column>
    </e-columns>
    <e-aggregates>
      <e-aggregate>
        <e-columns>
          <e-column columnName="ShipCountry" type="Custom" :customAggregate="customAggregateFn" :footerTemplate="footerTemplate"></e-column>
        </e-columns>
      </e-aggregate>
    </e-aggregates>
  </ejs-grid>
</template>

<script setup>
import { provide, createApp } from "vue";
import { GridComponent as EjsGrid, ColumnsDirective as EColumns, ColumnDirective as EColumn, AggregateDirective as EAggregate, AggregatesDirective as EAggregates, Aggregate } from "@syncfusion/ej2-vue-grids";
import { data } from './datasource.js';

const app = createApp();
const customAggregateFn = (data) => data.result.filter((item) => item.ShipCountry === 'Brazil').length;
const footerTemplate = function () {
  return { template: app.component('customFooterTemplate', {
    template: `<span>Brazil Count: {{data.Custom}}</span>`,
    data () { return { data: {} }; }
  }) };
};

provide('grid', [Aggregate]);
</script>
```

### Count Distinct Values

The docs count distinct values with `DataUtil.distinct`. The function reads `this.data`, so write it as a `function`, not an arrow function. The docs use this form in both APIs:

```javascript
import { DataUtil } from '@syncfusion/ej2-data';

const customAggregateFn = function () {
  const distinct = DataUtil.distinct(this.data, 'ShipCountry', true);
  return distinct.length;
};
```

Pass it with `:customAggregate="customAggregateFn"` and `type="Custom"`. The template reads `data.Custom`.

## Reactive Aggregates

Reactive aggregates update when the data changes. How they update depends on the edit mode.

### Batch Editing: Automatic Update

In batch mode, footer, group footer and group caption aggregates refresh each time a cell is saved. No extra code is needed. Inject `Edit` and `Toolbar` to use batch editing with the toolbar.

```vue
<template>
  <ejs-grid :dataSource="data" height="290px" allowPaging="true" allowGrouping="true"
    :groupSettings="groupOptions" :toolbar="toolbarOptions" :editSettings="editSettings">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" textAlign="right" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      <e-column field="Freight" format="C2" editType="numericedit" width="150"></e-column>
      <e-column field="ShipCountry" headerText="Ship Country" width="150"></e-column>
    </e-columns>
    <e-aggregates>
      <e-aggregate>
        <e-columns>
          <e-column type="Sum" field="Freight" format="C2" :footerTemplate="footerSum"></e-column>
        </e-columns>
      </e-aggregate>
    </e-aggregates>
  </ejs-grid>
</template>

<script setup>
import { provide, createApp } from "vue";
import { GridComponent as EjsGrid, ColumnsDirective as EColumns, ColumnDirective as EColumn, AggregateDirective as EAggregate, AggregatesDirective as EAggregates, Page, Group, Aggregate, Toolbar, Edit } from "@syncfusion/ej2-vue-grids";
import { data } from './datasource.js';

const app = createApp();
const groupOptions = { showDropArea: false, columns: ['ShipCountry'] };
const toolbarOptions = ['Delete', 'Update', 'Cancel'];
const editSettings = { allowEditing: true, allowDeleting: true, mode: 'Batch' };
const footerSum = function () {
  return { template: app.component('batchSumTemplate', {
    template: `<span>Sum: {{data.Sum}}</span>`,
    data () { return { data: {} }; }
  }) };
};

provide('grid', [Page, Group, Aggregate, Edit, Toolbar]);
</script>
```

Adding a new record to a grouped grid does not refresh the aggregates.

### Inline and Dialog Editing: Manual Refresh

Inline and dialog modes do not update aggregates on their own. Call `aggregateModule.refresh(record)` yourself. Two steps:

1. Save the record being edited in `actionBegin` when `requestType` is `beginEdit`.
2. In the editor's `change` handler, write the new value into that record and refresh it.

```vue
<template>
  <ejs-grid ref="grid" :dataSource="data" height="290px" allowPaging="true"
    :toolbar="toolbarOptions" :editSettings="editSettings" :actionBegin="actionBegin">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" isPrimaryKey="true" textAlign="right" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      <e-column field="Freight" format="C2" editType="numericedit" :edit="numericParams" width="150"></e-column>
      <e-column field="ShipCountry" headerText="Ship Country" width="150"></e-column>
    </e-columns>
    <e-aggregates>
      <e-aggregate>
        <e-columns>
          <e-column type="Sum" field="Freight" format="C2" :footerTemplate="footerSum"></e-column>
        </e-columns>
      </e-aggregate>
    </e-aggregates>
  </ejs-grid>
</template>

<script setup>
import { provide, ref, createApp } from "vue";
import { GridComponent as EjsGrid, ColumnsDirective as EColumns, ColumnDirective as EColumn, AggregateDirective as EAggregate, AggregatesDirective as EAggregates, Page, Aggregate, Toolbar, Edit } from "@syncfusion/ej2-vue-grids";
import { data } from './datasource.js';

const grid = ref(null);
const app = createApp();
let selectedRecord = {};

const toolbarOptions = ['Delete', 'Update', 'Cancel'];
const editSettings = { allowEditing: true, allowDeleting: true, mode: 'Inline' };

const actionBegin = function (args) {
  if (args.requestType === 'beginEdit') {
    selectedRecord = args.rowData;
  }
};
const changeFn = function (args) {
  selectedRecord['Freight'] = args.value;
  grid.value.ej2Instances.aggregateModule.refresh(selectedRecord);
};
const numericParams = { params: { change: changeFn } };
const footerSum = function () {
  return { template: app.component('inlineSumTemplate', {
    template: `<span>Sum: {{data.Sum}}</span>`,
    data () { return { data: {} }; }
  }) };
};

provide('grid', [Page, Aggregate, Edit, Toolbar]);
</script>
```

Options API: use `this.$refs.grid.ej2Instances` in `changeFn`, and put `changeFn` and `actionBegin` in `methods`. Set `numericParams` in `data()` with `change: this.changeFn`.

## Multiple Aggregates

### Several Types on One Column

Set `type` to an array to show more than one value for a column. Read each value in the template by its type name.

```javascript
const aggregates = [
  {
    columns: [
      {
        type: ['Sum', 'Max', 'Min'],
        field: 'Freight',
        columnName: 'Freight',
        format: 'C2',
        footerTemplate: 'Sum: ${Sum}, Min: ${Min}, Max: ${Max}'
      }
    ]
  }
];
```

Pass the array to the grid with `:aggregates="aggregates"`. Provide `Aggregate` in the grid's `provide`.

### Several Aggregate Groups

Add more `e-aggregate` blocks to show aggregates for other columns:

```vue
<e-aggregates>
  <e-aggregate>
    <e-columns>
      <e-column type="Sum" field="Freight" format="C2"></e-column>
      <e-column type="Average" field="Freight" format="C2"></e-column>
      <e-column type="Max" field="Freight" format="C2"></e-column>
      <e-column type="Count" field="OrderID"></e-column>
    </e-columns>
  </e-aggregate>
  <e-aggregate>
    <e-columns>
      <e-column type="Sum" field="Quantity"></e-column>
    </e-columns>
  </e-aggregate>
</e-aggregates>
```
