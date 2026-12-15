# Hierarchy Checkbox in Vue TreeGrid

## Table of Contents
- [When to Use](#when-to-use)
- [Verification Status](#verification-status)
- [Enable the Checkbox Column](#enable-the-checkbox-column)
- [Checkbox Modes](#checkbox-modes)
- [Tri-State Parent Checkboxes](#tri-state-parent-checkboxes)
- [Read and Set Checked Rows](#read-and-set-checked-rows)
- [Events](#events)
- [Key APIs](#key-apis)

## When to Use

Use hierarchy checkboxes when a user selects a branch of a tree at once. For example, a user checks a project and all its tasks, then deletes them.

This feature differs from row selection in `selection.md`. Row selection uses `selectionSettings` and highlights rows. The hierarchy checkbox uses `showCheckbox` on a column and can cascade a check to child rows.

## Verification Status

The Syncfusion Vue TreeGrid docs that were reachable for this skill do not document hierarchy checkboxes. The Selection page covers `selectionSettings.type` and `selectionSettings.mode` only. The doc URLs for a hierarchy checkbox page returned 404, and the Vue API reference returned no readable text.

Everything below comes from the React TreeGrid skill. It is marked **Not verified** where the Vue docs could not confirm it. Check each property name against the Vue API reference (`ej2.syncfusion.com/vue/documentation/api/treegrid`) before you ship it.

## Enable the Checkbox Column

Set `:showCheckbox="true"` on the column that shows the checkbox. Set `hierarchyCheckboxMode` on the TreeGrid. **Not verified** for Vue.

```vue
<template>
  <ejs-treegrid
    ref="treeRef"
    :dataSource="data"
    childMapping="subtasks"
    :treeColumnIndex="1"
    hierarchyCheckboxMode="hierarchy"
    @checkboxChange="onCheckboxChange">
    <e-columns>
      <e-column field="taskID" headerText="Task ID" width="80" :isPrimaryKey="true"></e-column>
      <e-column field="taskName" headerText="Task Name" width="160" :showCheckbox="true"></e-column>
    </e-columns>
  </ejs-treegrid>
</template>

<script setup>
import { ref } from "vue";
import { TreeGridComponent as EjsTreegrid, ColumnDirective as EColumn, ColumnsDirective as EColumns } from "@syncfusion/ej2-vue-treegrid";
import { sampleData } from "./datasource.js";

const data = sampleData;
const treeRef = ref(null);

const onCheckboxChange = (args) => {
  console.log(args.checked);
};
</script>
```

The example puts the checkbox on the tree column, next to the task name.

## Checkbox Modes

Set `hierarchyCheckboxMode` on the TreeGrid. **Not verified** for Vue.

| Mode | Behaviour (from React skill, not verified for Vue) |
|---|---|
| `self` (default) | Only the clicked row changes. Child rows stay as they are. |
| `hierarchy` | A change cascades to every descendant. |
| `filteredHierarchy` | A change cascades only to child rows that pass the active filter. |

The React skill says `autoCheckHierarchy` turns on for `hierarchy` and `filteredHierarchy`, and off for `self`. **Not verified** for Vue.

## Tri-State Parent Checkboxes

The React skill describes three states for each record:

- A parent is checked when all its children are checked.
- A parent is indeterminate when some, but not all, of its children are checked.
- The header checkbox reflects the state of all rows.

The record field `checkboxState` (`check`, `uncheck`, `indeterminate`) and the `aria-checked` values (`true`, `false`, `mixed`) are **Not verified** for Vue.

## Read and Set Checked Rows

Use a template ref to call TreeGrid methods. **Not verified** for Vue.

```vue
<script setup>
import { ref } from "vue";

const treeRef = ref(null);

const showChecked = () => {
  const records = treeRef.value.getCheckedRecords();
  console.log(records.length);
};

const checkFirstTwoRows = () => {
  treeRef.value.selectCheckboxes([0, 1]);
};
</script>
```

`selectCheckboxes` takes row indexes. The React skill says that in `hierarchy` mode, checking a parent also checks its children, and the returned count includes them. **Not verified** for Vue.

## Events

`checkboxChange` fires when a user clicks a hierarchy checkbox or the header checkbox. **Not verified** for Vue.

| Argument | Meaning (from React skill) |
|---|---|
| `checked` | The new checked value |
| `target` | The element that was clicked |
| `rowElement` | The row that was clicked |
| `rowData` | The record for a row. For the header checkbox, the list of checked records. |

## Key APIs

| Name | Kind | Purpose | Vue status |
|---|---|---|---|
| `showCheckbox` | column property | Shows hierarchy checkboxes in the column | Not verified |
| `hierarchyCheckboxMode` | property | `self`, `hierarchy` or `filteredHierarchy` | Not verified |
| `getCheckedRecords()` | method | Returns the checked records | Not verified |
| `selectCheckboxes(indexes)` | method | Checks or unchecks rows by index | Not verified |
| `checkboxChange` | event | Fires on a checkbox click | Not verified |
