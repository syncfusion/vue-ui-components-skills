# Command Column Editing

## Table of Contents
- [When to Use](#when-to-use)
- [Required Modules](#required-modules)
- [Built-in Command Buttons](#built-in-command-buttons)
- [Basic Command Column](#basic-command-column)
- [Custom Command Column](#custom-command-column)

## When to Use

Use this reference when you need to:
- Add CRUD action buttons (Edit, Delete, Save, Cancel) in a dedicated column
- Implement custom command handlers for row actions
- Customize command button appearance and icons
- Handle command clicks with custom logic

Set the [`columns.commands`](https://ej2.syncfusion.com/vue/documentation/api/grid/column#commands) property to show command buttons in a column.

## Required Modules

Inject the `CommandColumn` module (with `Edit`) in `provide`. The doc samples also inject `Page` and `Toolbar`.

```javascript
import { Page, Toolbar, Edit, CommandColumn } from "@syncfusion/ej2-vue-grids";
provide('grid', [Page, Edit, Toolbar, CommandColumn]);
```

> The doc text mentions `CommandColumnService` and `@NgModule.providers`. Those are Angular terms. In Vue use `provide`.

## Built-in Command Buttons

| Command Button | Action |
| --- | --- |
| Edit | Edit the current row. |
| Delete | Delete the current row. |
| Save | Update the edited row. |
| Cancel | Cancel the edited state. |

## Basic Command Column

```vue
<template>
  <ejs-grid :dataSource='data' :editSettings='editSettings' height='310px'>
    <e-columns>
      <e-column field='OrderID' headerText='Order ID' textAlign='Right' :isPrimaryKey='true' width=100 :validationRules='orderIDRules'></e-column>
      <e-column field='CustomerID' headerText='Customer ID' width=120 :validationRules='customerIDRules'></e-column>
      <e-column field='Freight' headerText='Freight' textAlign='Right' editType='numericedit' width=120 format='C2' :validationRules='freightRules'></e-column>
      <e-column field='ShipCountry' headerText='Ship Country' editType='dropdownedit' width=150 :validationRules='shipCountryRules'></e-column>
      <e-column headerText='Commands' width=120 :commands='commands'></e-column>
    </e-columns>
  </ejs-grid>
</template>
<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Page, Toolbar, Edit, CommandColumn } from "@syncfusion/ej2-vue-grids";
import { data } from './datasource.js';
const editSettings = { allowEditing: true, allowDeleting: true };
const orderIDRules = { required: true, number: true };
const freightRules = { required: true, min: 1, max: 1000 };
const customerIDRules = { required: true };
const shipCountryRules = { required: true };
const commands = [
  { type: 'Edit', buttonOption: { cssClass: 'e-flat', iconCss: 'e-edit e-icons' } },
  { type: 'Delete', buttonOption: { cssClass: 'e-flat', iconCss: 'e-delete e-icons' } },
  { type: 'Save', buttonOption: { cssClass: 'e-flat', iconCss: 'e-update e-icons' } },
  { type: 'Cancel', buttonOption: { cssClass: 'e-flat', iconCss: 'e-cancel-icon e-icons' } }
];
provide('grid', [Page, Edit, Toolbar, CommandColumn]);
</script>
```

The primary key column needs `isPrimaryKey: true`. Options API: use `data()` for the values and `provide: { grid: [Page, Edit, Toolbar, CommandColumn] }`.

## Custom Command Column

Define a button without `type`, then handle it in the grid `commandClick` event. `args.rowData` holds the row data. The doc example opens a dialog with the row details.

```vue
<template>
  <ejs-grid :dataSource="data" :editSettings="editSettings" :commandClick="commandClick" height="400px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" isPrimaryKey="true" width="100"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
      <e-column headerText="Commands" width="140" :commands="commands"></e-column>
    </e-columns>
  </ejs-grid>
  <ejs-dialog header="Row Information" :content="dialogContent" showCloseIcon="true" width="400px" :visible="dialogVisible" :close="dialogClose"></ejs-dialog>
</template>
<script setup>
import { ref, provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Page, Toolbar, Edit, CommandColumn } from "@syncfusion/ej2-vue-grids";
import { DialogComponent as EjsDialog } from "@syncfusion/ej2-vue-popups";
const editSettings = { allowEditing: true, allowDeleting: true };
const commands = [{ buttonOption: { content: "Details", cssClass: "e-flat" } }];
const dialogVisible = ref(false);
const dialogContent = ref("");
const commandClick = (args) => {
  dialogContent.value = `<p><b>OrderID:</b> ${args.rowData.OrderID}</p><p><b>CustomerID:</b> ${args.rowData.CustomerID}</p>`;
  dialogVisible.value = true;
};
const dialogClose = () => { dialogVisible.value = false; };
provide("grid", [Page, Edit, Toolbar, CommandColumn]);
</script>
```
