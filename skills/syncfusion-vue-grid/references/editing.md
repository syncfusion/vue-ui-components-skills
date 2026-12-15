# Editing in Vue Grid

## Table of Contents
- [When to Use](#when-to-use)
- [Enabling Editing](#enabling-editing)
- [Edit Modes](#edit-modes)
- [Edit Types](#edit-types)
  - [Default Edit Types](#default-edit-types)
  - [Customize Editors with edit.params](#customize-editors-with-editparams)
  - [NumericTextBox](#numerictextbox)
  - [DropDownList](#dropdownlist)
  - [CheckBox](#checkbox)
  - [DatePicker and DateTimePicker](#datepicker-and-datetimepicker)
  - [Access Editor Instances](#access-editor-instances)
  - [Custom Editors with editTemplate](#custom-editors-with-edittemplate)
- [Inline Editing](#inline-editing)
- [Dialog Editing](#dialog-editing)
- [Batch Editing](#batch-editing)
- [Template Editing](#template-editing)
- [Server Persistence](#server-persistence)
- [Editing Style](#editing-style)
- [Advanced Editing](#advanced-editing)

## When to Use

Use the editing feature when you need to allow users to dynamically insert, delete, and update records directly within the grid. This feature enables CRUD (Create, Read, Update, Delete) operations seamlessly. Choose between inline editing (Normal/Default mode) for quick cell edits, Dialog mode for form-based editing, Batch mode for bulk updates, or Template mode for custom forms. Use server adaptors to persist changes to your database.

## Enabling Editing

Enable CRUD by configuring `editSettings` with a primary key column (`isPrimaryKey: true`):

```vue
const editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Normal' };
const toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel'];

<!-- Primary key required for edit/delete -->
<e-column field='OrderID' :isPrimaryKey='true' width=100></e-column>
<e-column field='Freight' editType='numericedit' format='C2' width=100></e-column>
<e-column field='ShipCountry' editType='dropdownedit' width=120></e-column>
```

## Edit Modes

**Normal (Inline):** Edit cells directly | **Dialog:** Form dialog | **Batch:** Multi-row edit, save together | **Cell:** Edit cells individually

```javascript
// Normal Mode (inline editing)
const editSettings = { mode: 'Normal', allowEditing: true, allowAdding: true, allowDeleting: true };

// Cell Mode (inline cell editing)
const editSettings = { mode: 'Cell', allowEditing: true, allowAdding: true, allowDeleting: true };

// Dialog Mode (form-based)
const editSettings = { mode: 'Dialog', allowEditing: true, allowAdding: true, allowDeleting: true };

// Batch Mode (bulk editing)
const editSettings = { mode: 'Batch', allowEditing: true, allowAdding: true, allowDeleting: true };

// Dialog with custom template
const editSettings = { mode: 'Dialog', template: 'dialogTemplate' };
```

## Edit Types

Valid values: **stringedit** (default) | **numericedit** | **dropdownedit** | **booleanedit** | **datepickeredit** | **datetimepickeredit**. For anything else use `editTemplate`.

### Default Edit Types

Set the column `editType` property. If you do not set it, the column uses `stringedit` (TextBox).

| Edit Type | Component | Used for |
| --- | --- | --- |
| `stringedit` | TextBox | string columns |
| `numericedit` | NumericTextBox | integer, double, float, short, byte, long, decimal columns |
| `dropdownedit` | DropDownList | string columns |
| `booleanedit` | CheckBox | boolean columns |
| `datepickeredit` | DatePicker | date columns |
| `datetimepickeredit` | DateTimePicker | date-time columns |

```vue
<e-column field="CustomerName" editType="stringedit"></e-column>
<e-column field="Freight" editType="numericedit"></e-column>
<e-column field="ShipCountry" editType="dropdownedit"></e-column>
<e-column field="OrderDate" editType="datepickeredit"></e-column>
<e-column field="OrderTime" editType="datetimepickeredit"></e-column>
<e-column field="Verified" editType="booleanedit"></e-column>
```

> Names such as `textedit`, `checkboxedit`, `maskedtextedit`, `richtextedit` and `defaultedit` are not edit types. For MaskedTextBox, RichTextEditor and similar, use `editTemplate`.

### Customize Editors with edit.params

Pass component properties through the column `edit` property as `{ params: { ... } }`. See the API of each component for valid properties.

| Edit Type | Example params |
| --- | --- |
| `stringedit` | `{ showClearButton: true }` |
| `numericedit` | `{ decimals: 2, value: 5 }` |
| `dropdownedit` | `{ value: 'Germany' }` |
| `booleanedit` | `{ checked: true }` |
| `datepickeredit` | `{ format: 'dd.MM.yyyy' }` |
| `datetimepickeredit` | `{ value: new Date() }` |

```vue
<e-column field="CustomerID" :edit="stringParams"></e-column>

<script setup>
const stringParams = { params: { showClearButton: true } };
</script>
```

**Customize an editor:** `:edit="{ params: { validateDecimalOnType: true, decimals: 0, format: 'N' } }"`

### NumericTextBox

Restrict input to whole numbers with `validateDecimalOnType` and `decimals`. `validateDecimalOnType` is `false` by default. `decimals` is shown as 2 by default.

```vue
const numericParams = { params: { validateDecimalOnType: true, decimals: 0, format: 'N' } };
```

### DropDownList

```vue
// Common params
const dropDownParams = { params: { showClearButton: true, popupHeight: 120 } };

// Filtering in the popup
const filterParams = { params: { allowFiltering: true } };

// Custom data source: set a new query as well
import { Query, DataManager } from '@syncfusion/ej2-data';
const customParams = {
  params: {
    dataSource: new DataManager(country),
    fields: { text: 'countryName', value: 'countryName' },
    query: new Query(),
    actionComplete: () => false
  }
};
```

Open the popup when the cell is focused: set a flag in a `mouseup` listener (added in `load`), call `selectRow` and `startEdit`, then in `actionComplete` (`requestType === 'beginEdit'`) get the instance and call `showPopup()`:

```vue
const onActionComplete = (args) => {
  if (args.requestType === 'beginEdit' && isDropDown) {
    isDropDown = false;
    const dropDownObj = args.form.querySelector('.e-dropdownlist')['ej2_instances'][0];
    dropDownObj.element.focus();
    dropDownObj.showPopup();
  }
};
```

### CheckBox

```vue
<e-column field="Verified" :displayAsCheckBox="true" editType="booleanedit" :edit="booleanParams"></e-column>
const booleanParams = { params: { disabled: true } };
```

### DatePicker and DateTimePicker

```vue
const datePickerParams = { params: { showClearButton: false, showTodayButton: false } };
const dateTimePickerParams = { params: { showClearButton: false, format: 'MM-dd-yyyy hh:mm aa', start: 'Year' } };
```

Set a minimum date per row. Change `column.edit.params` in `actionBegin` when `requestType === 'beginEdit'`:

```vue
const actionBegin = (args) => {
  if (args.requestType === 'beginEdit') {
    const minDate = args.rowData['OrderDate'];
    grid.value.ej2Instances.getColumns().forEach((column) => {
      if (column.field === 'OrderDate') column.edit.params = { min: minDate };
    });
  }
};
```

### Access Editor Instances

Read the editor object from its element with the `ej2_instances` property. Do this in `actionComplete` for `beginEdit` or `add`.

```vue
const onActionComplete = (args) => {
  if (args.requestType === 'beginEdit' || args.requestType === 'add') {
    const numeric = args.row.querySelector('.e-numerictextbox');
    if (numeric) {
      const inst = numeric['ej2_instances'][0];
      inst.min = 1;
      inst.max = 1000;
    }
    const dd = args.row.querySelector('.e-dropdownlist');
    if (dd) dd['ej2_instances'][0].showPopup();
  }
};
```

### Custom Editors with editTemplate

Use the column `editTemplate` for any other component. It takes a template string or an element ID. Custom components in the template need two-way value binding so the grid gets the change.

```vue
<e-column field="ShipAddress" :editTemplate="'editTemplate'" :disableHtmlEncode="false" :valueAccessor="valueAccessor">
  <template v-slot:editTemplate>
    <ejs-textarea id="ShipAddress" :multiline="true" :focus="onFocus" :value="orderData.ShipAddress"></ejs-textarea>
  </template>
</e-column>
```

```vue
import { TextAreaComponent as EjsTextarea } from '@syncfusion/ej2-vue-inputs';
let orderData = ref(null);

const actionBegin = (args) => {
  if (args.requestType === 'beginEdit' || args.requestType === 'add') orderData.value = Object.assign({}, args.rowData);
  if (args.requestType === 'save') orderData.value['ShipAddress'] = args.data['ShipAddress'];
};

// Show line breaks in the display cell
const valueAccessor = (field, data) =>
  data.ShipAddress !== undefined ? data.ShipAddress.split('\n').join('<br>') : '';

// Stop Enter from saving the row while typing in the text area
const onFocus = (args) => {
  args.event.target.addEventListener('keydown', (e) => { if (e.key === 'Enter') e.stopPropagation(); });
};
```

- With a text area, **Shift+Enter** moves to the next line. **Enter** saves the record by default.
- Options API difference: put the handlers in `methods`, the state in `data()`, and use `provide() { return { grid: [Edit, Toolbar] }; }`.
- Other editors (AutoComplete, MaskedTextBox, ComboBox, TimePicker, MultiSelect, RichTextEditor, Upload, DropDownList with item template) use the same `editTemplate` pattern. Their full samples were not read for this file.

## Inline Editing

Enable inline (Normal) editing to edit cells directly in the grid. Key features include default values, multi-row selection, persistent empty rows, single-click editing, and conditional row locking.

### Inline Editing Features

```javascript
// Display default values for new records
const columns = [
  { field: 'CustomerID', defaultValue: 'HANAR' },
  { field: 'Freight', editType: 'numericedit', defaultValue: 1 },
  { field: 'ShipCountry', editType: 'dropdownedit', defaultValue: 'France' }
];

// Delete multiple rows with selection
const selectOptions = { type: 'Multiple' };
const toolbar = ['Delete'];

// Add new row at top/bottom with persistent empty row
const editSettings = { 
  newRowPosition: 'Top',  // or 'Bottom'
  showAddNewRow: true,    // Always show empty row for new records
  showDeleteConfirmDialog: true
};

// Single-click edit in Normal mode: use startEdit / endEdit (not editCell)
const load = () => {
  grid.value.ej2Instances.element.addEventListener('mouseup', function (e) {
    const instance = this.ej2_instances[0];
    if (e.target.classList.contains('e-rowcell')) {
      if (instance.isEdit) instance.endEdit();
      const index = parseInt(e.target.getAttribute('Index'));
      instance.selectRow(index);
      instance.startEdit();
    }
  });
};

// Focus a chosen cell when a row enters edit: remember the field in recordDoubleClick
let fieldName = '';
const recordDoubleClick = (args) => {
  fieldName = grid.value.ej2Instances.getColumnByIndex(args.cellIndex).field;
};
const actionComplete = (e) => {
  if (e.requestType === 'beginEdit') {
    e.form.elements[grid.value.ej2Instances.element.getAttribute('id') + fieldName].focus();
  }
};

// Calculate a column from other edited columns (Normal mode): edit params change
const calculateTotalCost = () => {
  const form = grid.value.ej2Instances.element.querySelector('form').ej2_instances[0];
  const price = parseFloat(form.getInputElement('UnitPrice').value);
  const stock = parseFloat(form.getInputElement('UnitsInStock').value);
  form.getInputElement('TotalCost').value = (price * stock).toFixed(2);
};
const priceParams = { params: { change: calculateTotalCost } }; // use as :edit on numeric columns
// Make the target column :allowEditing="false"

// Show a blank add-row always (Normal mode only)
// editSettings = { allowAdding: true, showAddNewRow: true, newRowPosition: 'Top' }
// Save with Enter or the toolbar Update button.

// Prevent edit/delete for specific rows
const actionBegin = (args) => {
  if ((args.requestType === "beginEdit" || args.requestType === "delete") && args.rowData["Role"] === "Admin") {
    args.cancel = true;  // Block edit/delete
  }
};

// Move focus to specific field after edit begins
const actionComplete = (args) => {
  if (args.requestType === 'beginEdit') {
    args.form.elements.namedItem('CustomerID').focus();
  }
};

// Programmatic CRUD actions (Normal and Dialog modes)
grid.value.ej2Instances.addRecord();            // no args = empty row; addRecord(data, index) adds data at index (default 0)
grid.value.ej2Instances.startEdit();            // a row must be selected first
grid.value.ej2Instances.deleteRecord();         // a row must be selected first
grid.value.ej2Instances.updateRow(0, { OrderID: 10249, CustomerID: 'TOMSP' }); // row index + data
grid.value.ej2Instances.setCellValue(10249, 'CustomerID', 'UPDATED'); // primary key value, field, value
grid.value.ej2Instances.saveBulkChanges({ ShipCity: 'Tokyo' }, grid.value.ej2Instances.getCurrentViewRecords().slice(0, 3), () => grid.value.ej2Instances.refresh());
```

- `setCellValue` changes the UI only. It does not save to the data source. Use it for unbound or calculated columns.
- Cancel add, edit or delete in `actionBegin` by checking `requestType` (`beginEdit`, `add`, `save`, `delete`) and setting `args.cancel = true`. For delete, read `args.data[0]`.
- `showDeleteConfirmDialog` is `false` by default.
- `showAddNewRow` limits: Normal mode only; with Virtual or Infinite scroll the blank row stays at the top even if `newRowPosition` is `Bottom`; not compatible with column virtualization.
- `newRowPosition: 'Bottom'` works in Normal and Batch modes. Top-added rows are inserted at the bottom after save.
- Options API difference: use `this.$refs.grid.ej2Instances` and `provide: { grid: [...] }`.

## Dialog Editing

```javascript
const editSettings = { mode: 'Dialog', allowEditing: true, allowAdding: true, allowDeleting: true };

// Customize dialog appearance and buttons
const actionComplete = (args) => {
  if (args.requestType === 'beginEdit' || args.requestType === 'add') {
    // Customize appearance
    args.dialog.showCloseIcon = false;
    args.dialog.height = 300;
    args.dialog.header = args.requestType === 'beginEdit' ? 'Edit Record' : 'Add New Record';
    
    // Custom buttons
    args.dialog.buttons = [
      { buttonModel: { content: 'Discard', cssClass: 'e-primary' }, click: () => grid.value.ej2Instances.editModule.closeEdit() },
      { buttonModel: { content: 'Submit', cssClass: 'e-success' }, click: () => grid.value.ej2Instances.editModule.endEdit() }
    ];
  }
};

// Rename the default Save/Cancel buttons with localization
import { L10n } from '@syncfusion/ej2-base';
L10n.load({ 'en-US': { grid: { SaveButton: 'Submit', CancelButton: 'Discard' } } });
// The dialog has a max-height based on window height (about 658px on 1920x1080).
// Dialog width can be set too: args.dialog.width = 300;
// Custom button CSS target: .e-footer-content .e-btn.e-primary.custom-button-style

// Dialog template from a separate .vue file (Options API): editSettings.template is a function
// template: function () { return { template: createApp({}).component('Dialog', DialogTemplate) }; }
// In that template the row data is the `data` prop; use data.isAdd to disable the key field on edit.
// Wizard-style dialog: use mode 'Dialog' + template; hide the footer in actionComplete
// (args.dialog.element.querySelector('.e-footer-content').classList.add('e-hide')),
// validate per step with args.form.ej2_instances[0].validate(element.name),
// and call grid ej2Instances.endEdit() on the last step.

// Show/hide columns conditionally in dialog (also set visible = true on 'add')
const actionBegin = (args) => {
  grid.value.ej2Instances.columns.forEach(col => {
    if (args.requestType === 'beginEdit') {
      col.visible = col.field !== 'ShipCountry';  // Hide ShipCountry on edit
    } else if (args.requestType === 'save') {
      col.visible = col.field === 'ShipCountry';  // Show ShipCountry on save
    }
  });
};
```

## Batch Editing

Edit multiple rows, save all together:

```javascript
const editSettings = { 
  mode: 'Batch', 
  allowEditing: true, allowAdding: true, allowDeleting: true,
  showConfirmDialog: true,
  showDeleteConfirmDialog: true
};

// Auto-update a dependent column: custom numeric editor (create/read/write/destroy)
// whose change handler calls grid.updateCell(rowIndex, 'TotalCost', value).
// Block the calculated column: cellEdit with args.columnName === 'TotalCost' -> args.cancel = true
const priceParams = {
  create: () => { priceElem = document.createElement('input'); return priceElem; },
  read: () => priceObj.value,
  destroy: () => priceObj.destroy(),
  write: (args) => {
    const gridObj = getComponent('Grid1', 'grid');           // grid needs id="Grid1"
    const rowData = args.rowData;
    const rowIndex = gridObj.getRowInfo(args.row).rowIndex;
    priceObj = new NumericTextBox({
      value: args.rowData[args.column.field],
      change: (a) => gridObj.updateCell(rowIndex, 'TotalCost', a.value * rowData['UnitsInStock'])
    });
    priceObj.appendTo(priceElem);
  }
};
// import { NumericTextBox } from '@syncfusion/ej2-inputs'; import { getComponent } from '@syncfusion/ej2-base';

// Prevent edit for specific cell values
const cellEdit2 = (args) => {
  if (args.value === 'France') args.cancel = true;
};

// Cancel by action in Batch mode
const cellEdit3 = (args) => { if (args.rowData['Role'] === 'Employee') args.cancel = true; };       // edit
const beforeBatchAdd = (args) => { if (!isAddable) args.cancel = true; };                            // add
const beforeBatchDelete = (args) => { if (args.rowData['Role'] === 'Employee') args.cancel = true; }; // delete

// Save all batch changes
grid.value.ej2Instances.editModule.batchSave();

// Save immediately after each cell: cellSaved event calls batchSave().
// Set showConfirmDialog: false to skip the confirm dialog (needs mode 'Batch').

// Single-click with arrow key navigation (docs: click listener in `created`, keydown listener in `load`;
// arrow keys call editCell on the neighbour cell; left arrow skips the primary key column)
const created = () => {
  grid.value.ej2Instances.getContentTable().addEventListener('click', (args) => {
    if (args.target.classList.contains('e-rowcell')) {
      grid.value.ej2Instances.editModule.editCell(
        parseInt(args.target.getAttribute('index')),
        grid.value.ej2Instances.getColumnByIndex(parseInt(args.target.getAttribute('aria-colindex'))-1).field
      );
    }
  });
};
```

Batch notes:
- Double-click a cell to edit. TAB moves to the next cell. Enter moves to the next row cell.
- `showConfirmDialog` defaults to `true` and only works in Batch mode. If `false`, no save/cancel confirm shows, but a delete confirm still shows when `showDeleteConfirmDialog` is on.
- With `newRowPosition: 'Bottom'`, TAB on the last cell creates a new row below.
- Events: `cellEdit`, `cellSaved`, `beforeBatchAdd`, `beforeBatchDelete`.

## Cell Mode

Set `mode: 'Cell'` with `allowEditing: true`. Each cell edits on its own. Set `isPrimaryKey` on the unique column.

```javascript
const editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Cell' };
const toolbar = ['Add', 'Delete', 'Update', 'Cancel'];
// Block a column
const actionBegin = (args) => { if (args.requestType === 'beginEdit' && args.columnName === 'Total') args.cancel = true; };
// Recalculate after save
const actionComplete = (args) => {
  if (args.action === 'edit' && args.requestType === 'save' && (args.columnName === 'Quantity' || args.columnName === 'Price')) {
    grid.value.ej2Instances.updateCell(args.index, 'Total', args.data.Quantity * args.data.Price);
  }
};
```

## Template Editing

Custom form editing with Vue templates:

```vue
<!-- Template definition -->
<template v-slot:dialogTemplate="{ data }">
  <div class="form-group">
    <!-- Use isAdd property to detect new vs edit -->
    <input v-model="data.OrderID" type="text" :disabled="!data.isAdd" />
  </div>
</template>
```

```javascript
const editSettings = { mode: 'Dialog', template: 'dialogTemplate' };

// Render custom dropdown editor in template
const actionComplete = (args) => {
  if (args.requestType === 'beginEdit' || args.requestType === 'add') {
    new DropDownList({
      value: args.rowData.ShipCountry,
      dataSource: countryData,
      fields: { text: 'ShipCountry', value: 'ShipCountry' }
    }, args.form.elements.namedItem('ShipCountry'));
    args.form.elements.namedItem('CustomerID').focus();  // Set focus
  }
};

// Get values from custom editor
const actionBegin = (args) => {
  if (args.requestType === 'save') {
    args.data.Freight = parseFloat(args.form.querySelector('#Freight').ej2_instances[0].value);
  }
};

// Manage form validation
const actionComplete2 = (args) => {
  if (args.requestType === 'beginEdit' || args.requestType === 'add') {
    args.form.ej2_instances[0].removeRules();  // Clear default validation
    args.form.ej2_instances[0].addRules('Freight', { max: 500 });  // Add custom rules
  }
};
```

## Server Persistence

Use DataManager adaptors to persist changes:

```javascript
import { DataManager, UrlAdaptor, WebApiAdaptor, ODataV4Adaptor, RemoteSaveAdaptor, GraphQLAdaptor } from "@syncfusion/ej2-data";

// UrlAdaptor or WebApiAdaptor (same structure)
const data = new DataManager({
  url: 'url',
  adaptor: new WebApiAdaptor(),
  insertUrl: 'url/insert',
  updateUrl: 'url/update',
  removeUrl: 'url/delete'
});

// OData v4
const data2 = new DataManager({
  url: 'url',
  adaptor: new ODataV4Adaptor()
});

// RemoteSaveAdaptor (client-side operations, server-side CRUD)
const data3 = new DataManager({
  url: 'url',
  adaptor: new RemoteSaveAdaptor(),
  insertUrl: '.../insert',
  updateUrl: '.../update',
  removeUrl: '.../delete'
});

// GraphQL
const data4 = new DataManager({
  url: 'url',
  adaptor: new GraphQLAdaptor({ query: 'query GetOrders { Orders { OrderID CustomerID } }' })
});

// Handle CRUD events and errors
const actionBegin = (args) => {
  if (args.requestType === 'save') console.log('Saving:', args.data);
  if (args.requestType === 'delete') console.log('Deleting:', args.data);
};

const actionFailure = (args) => {
  console.log('Error:', args.error);
};
```

## Edit Basics and Caveats

- Inject the `Edit` module. Add `Toolbar` for toolbar items.
- Set `allowEditing`, `allowAdding`, `allowDeleting` in `editSettings`, and `isPrimaryKey: true` on one column.
- Start edit by double-click, or select a row and click **Edit**. Add with the toolbar **Add** or an external button that calls `addRecord`.
- `isIdentity: true` makes a column read-only for edit and add.
- A primary key column is not editable while editing a row. Set `columns.allowEditing` to `false` to block any other column. It can change at runtime: `grid.value.getColumnByField('X').allowEditing = false`.
- Keys: **Insert** adds a row, **Delete** deletes the selected row.
- To block a row use `actionBegin` (`args.cancel = true`). To block a cell use `cellEdit`.
- Without `isPrimaryKey`, edit and delete act on the first row only.

### Customize the delete confirmation dialog

Set `showDeleteConfirmDialog: true`. Change texts with `L10n.load` (`OKButton`, `CancelButton`, `ConfirmDelete` under `grid`). Change dialog properties in `toolbarClick`:

```javascript
const toolbarClick = (args) => {
  if (args.item.text === 'Delete') {
    const dialogObj = grid.value.ej2Instances.editModule.dialogObj;
    dialogObj.header = 'Delete Confirmation Dialog';
    dialogObj.showCloseIcon = true;
  }
};
```

### Boolean column with single click

Render a CheckBox in a column `template`. In its `change`, call `updateRow(grid.value.ej2Instances.getRowIndexByPrimaryKey(data.OrderID), { ...data, Verified: args.checked })`.

### Enum and foreign key columns (editTemplate)

Use `editTemplate` with a DropDownList (enum) or ComboBox (foreign key). Keep a copy of the row in `actionBegin` and write the value back on save:

```javascript
const actionBegin = (args) => {
  if (args.requestType === 'beginEdit' || args.requestType === 'add') orderData.value = Object.assign({}, args.rowData);
  if (args.requestType === 'save') args.data.EmployeeID = orderData.value.EmployeeID;
};
```

Foreign key columns use `foreignKeyField`, `foreignKeyValue`, `:dataSource` and need the `ForeignKey` module.

### Complex (nested) column

Use `field="Name.FirstName"`. In a custom editTemplate input, set `name="Name___FirstName"` (three underscores) instead of the dot.

### External CRUD

Methods: `addRecord` (no data shows the add form), `startEdit` (selected row), `deleteRecord` (selected row), `endEdit` (save), `closeEdit` (cancel). Call them from a separate Toolbar component (`clicked` event, `args.item.id`). For an external form, use `rowSelected` to fill the form, then `updateRow(grid.value.getSelectedRowIndexes()[0], formData)`. Only `Edit` is needed in `provide`.

### Always-editable column

Render an input in a column `template`, bind `keyup` in the grid `created` event, and save with `updateRow`.

## Editing Style

Style the editing elements with CSS. Toolbar styling is in [toolbar.md](toolbar.md).

### Edited and Added Row

```css
.e-grid .e-editedrow table, .e-grid .e-addedrow table { background-color: #62b2eb; }
```

`.e-editedrow` is the edited row. `.e-addedrow` is the added row.

### Edit Input

Inline or normal edit form (`.e-gridform` is the form):

```css
.e-grid .e-gridform .e-rowcell .e-input-group .e-input.e-field { font-family: cursive; color: rgb(214, 33, 123); }
```

Dialog edit mode (`.e-float-input` is the floating input):

```css
.e-gridform .e-rowcell .e-float-input .e-field { font-family: cursive; }
```

### Edit Dialog

```css
.e-edit-dialog .e-dlg-header-content { background-color: #deecf9; }
```

### Command Column Buttons

```css
.e-grid .e-delete::before, .e-grid .e-cancel-icon::before { color: #f51717; }
.e-grid .e-edit::before, .e-grid .e-update::before { color: #077005; }
```

Classes: `.e-edit`, `.e-delete`, `.e-update`, `.e-cancel-icon`.

## Advanced Editing

### Column restrictions and custom editors

```vue
<!-- Disable editing for specific column -->
<e-column field="OrderID" :allowEditing="false" width="100"></e-column>

<!-- Foreign key with ComboBox -->
<e-column field="EmployeeID" headerText="Employee Name">
  <template v-slot:editTemplate="{ data }">
    <ejs-combobox id="EmployeeID" :dataSource="employeeData" :value="data.EmployeeID"></ejs-combobox>
  </template>
</e-column>

<!-- Nested data edit (use underscore for nested properties) -->
<e-column field="Name.FirstName" editType="textedit">
  <template v-slot:editTemplate="{ data }">
    <input name="Name__FirstName" v-model="data.Name.FirstName" />
  </template>
</e-column>

<!-- Enum/Select column -->
<e-column field="Status" editType="dropdownedit">
  <template v-slot:editTemplate="{ data }">
    <select v-model="data.Status"><option>Active</option><option>Inactive</option></select>
  </template>
</e-column>

<!-- Boolean column with single-click toggle -->
<e-column field="Verified" type="boolean" :displayAsCheckBox="true">
  <template v-slot:template="{ data }">
    <ejs-checkbox :checked="data.Verified" :change="() => toggleBoolean(data)"></ejs-checkbox>
  </template>
</e-column>
```

### External form & keyboard operations

```javascript
// External form editing
const handleRowSelect = (args) => populateFormWithData(args.rowData);
const saveExternalForm = () => grid.value.ej2Instances.updateRow(selectedRowIndex, getFormData());

// Keyboard shortcuts: Insert (add) | Delete (delete) | Tab (next cell) | Enter (save) | Esc (cancel)
// IMPORTANT: Ensure isPrimaryKey=true on primary column; edit/delete fail on first row without it
```

### Undo/Redo for Batch Editing

It automatically tracks all changes (cell edits, row additions, and row deletions) and allows users to revert or reapply them before saving.

- **Undo**: Reverts the last change (edit, add, or delete operation) — Press **Ctrl + Z**
- **Redo**: Restores an undo action — Press **Ctrl + Y**
- Works automatically when `enableUndoRedo: true` is set in edit settings
- Undo/Redo buttons appear in the toolbar when added
- Default stack limit: 20 actions (controlled by `undoRedoLimit` property)

#### Enable Undo/Redo

```vue
<template>
    <div id="app">
      <ejs-grid :dataSource='data' :editSettings='editSettings' :toolbar='toolbar' height='265'>
        <e-columns>
          <e-column field='ID' headerText='ID' textAlign='Right' :isPrimaryKey='true' width='120'></e-column>
          <e-column field='VendorA' headerText='Vendor A (units)' textAlign='Right' width='160' editType='numericedit'></e-column>
        </e-columns>
      </ejs-grid>
    </div>
</template>
<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Page, Toolbar, Edit } from "@syncfusion/ej2-vue-grids";
import { inventoryStoreData } from './datasource.js';

const data = inventoryStoreData;
const editSettings = { allowEditing: true, mode: 'Batch', enableUndoRedo: true };
const toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Undo', 'Redo'];

provide('grid', [Page, Edit, Toolbar]);
</script>
```

#### Control Undo/Redo Stack Limit

The `undoRedoLimit` property controls the maximum number of undo and redo actions stored in the stack. Only applies to batch editing. Default value is `20` actions.

```vue
const editOptions: EditSettingsModel = { allowEditing: true, mode: 'Batch', enableUndoRedo: true, undoRedoLimit: 50 }; // Increase to 50 actions (default is 20)
```

### Cancel Cell Editing Based on Condition

Cancel the edit operations for particular a cell based on specific conditions.

```vue
<template>
  <ejs-grid
    :dataSource="data"
    :editSettings="{ mode: 'Cell', allowEditing: true }"
    :actionBegin="handleActionBegin"
  >
    <!-- columns -->
    <e-columns>
      <!-- column definitions -->
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Edit } from "@syncfusion/ej2-vue-grids";
import { data } from './datasource.js';

const data = data;
const handleActionBegin = (args) => {
  if (args.requestType === 'beginEdit') {
    // Prevent editing completed orders
    if (args.rowData.Status === 'Completed') {
      args.cancel = true;
      alert('Cannot edit completed orders');
    }

    // Prevent editing specific columns
    if (args.columnName === 'OrderID') {
      args.cancel = true;
    }
  }
};

provide('grid', [Edit]);
</script>
```

### Single-Click Cell Editing

Enable cell editing with a single click instead of double-click:

```vue
<template>
  <ejs-grid
    ref="grid"
    :dataSource="data"
    :editSettings="{ mode: 'Cell', allowEditing: true }"
    :onClick="onClick"
  >
    <!-- columns -->
    <e-columns>
      <!-- column definitions -->
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { ref, provide } from 'vue';
import {
  GridComponent as EjsGrid,
  ColumnDirective as EColumn,
  ColumnsDirective as EColumns,
  Edit
} from '@syncfusion/ej2-vue-grids';
import { data } from './datasource.js';

const grid = ref(null);

const onClick = (args) => {
  const target = args.target;

  if (target.classList.contains('e-rowcell')) {
    // Cell mode (docs): use the row index of the parent tr
    const rowIndex = target.closest('tr').rowIndex;
    const colIndex = parseInt(target.getAttribute('aria-colindex')) - 1;

    grid.value.ej2Instances.editModule.editCell(
      rowIndex,
      grid.value.ej2Instances.getColumnByIndex(colIndex).field
    );
  }
};
// The docs attach this listener in the `created` event on getContentTable().

provide('grid', [Edit]);
</script>
```
