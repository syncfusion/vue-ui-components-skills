# Undo and Redo Editing in the Vue Grid

## Table of Contents
- [When to Use](#when-to-use)
- [Enable Undo and Redo](#enable-undo-and-redo)
- [Limit the Undo and Redo Stack](#limit-the-undo-and-redo-stack)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Batch Editing](#batch-editing)

## When to Use

Use undo and redo to revert and reapply cell edits, row additions and row deletions. It works in Normal (inline), Dialog, Batch and cell editing modes. Provide the `Edit` and `Toolbar` modules.

## Enable Undo and Redo

Set `editSettings.enableUndoRedo` to `true`, then add `'Undo'` and `'Redo'` to the toolbar. Both items are disabled when there is nothing to undo or redo.

```html
<ejs-grid :dataSource='data' :editSettings='editSettings' :toolbar='toolbar' height='273px'>
  <e-columns>
    <e-column field='OrderID' headerText='Order ID' width=120 textAlign='Right' :isPrimaryKey='true' :validationRules='OrderIDRules'></e-column>
    <e-column field='CustomerID' headerText='Customer ID' width=140></e-column>
    <e-column field='Freight' headerText='Freight' width=120 editType='numericedit' format='C2' textAlign='Right'></e-column>
  </e-columns>
</ejs-grid>
```

```js
const editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Normal', enableUndoRedo: true, undoRedoLimit: 10 };
const toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Undo', 'Redo'];
const OrderIDRules = { required: true, number: true };
provide('grid', [Edit, Toolbar]);
```

**Options API:** keep the settings in `data()` and use `provide: { grid: [Edit, Toolbar] }`.

## Limit the Undo and Redo Stack

`editSettings.undoRedoLimit` sets the maximum number of stored edit actions. The oldest action is removed when the limit is reached. The default is `20`.

## Keyboard Shortcuts

With `enableUndoRedo: true`, the shortcuts work even when the toolbar has no `Undo` or `Redo` items.

| Shortcut | Action |
| --- | --- |
| Ctrl + Z | Undo the last edit action. |
| Ctrl + Y or Ctrl + Shift + Z | Redo the last undone action. |

On macOS, use Cmd instead of Ctrl.

## Batch Editing

Set `mode: 'Batch'`, `enableUndoRedo: true` and `enableBatchUndoRedo: true`. Batch changes stay pending until a batch save. With `enableBatchUndoRedo`, `Undo` and `Redo` stay available after the batch is saved to the data source.

| Property | Behavior |
| --- | --- |
| `enableUndoRedo` | Enables undo and redo for editing actions. |
| `enableBatchUndoRedo` | Extends undo and redo to batch edits, including after the batch is saved. |

```js
const editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Batch', enableUndoRedo: true, enableBatchUndoRedo: true };
```

See the [undo redo editing documentation](https://help.syncfusion.com/grid-sdk/vue/data-grid/editing/undo-redo-editing) for full samples.
