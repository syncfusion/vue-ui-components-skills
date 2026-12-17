# Customize the User Interface Reference (Vue)

## Table of Contents
- [Overview](#overview)
- [Top toolbar](#top-toolbar)
- [Canvas toolbar](#canvas-toolbar)
- [Step palette](#step-palette)
- [Property panel](#property-panel)
- [Execution log](#execution-log)
- [Canvas](#canvas)
- [Sticky notes](#sticky-notes)
- [Dimensions](#dimensions)
- [Right-to-left rendering](#right-to-left-rendering)
- [See also](#see-also)

## Overview

Show, hide, and configure each part of the UI: top toolbar, canvas toolbar, step palette, property panel, execution log. You can also configure canvas behavior, size, and RTL. The canvas is always displayed. Examples use composition API (`<script setup>`); for options API, return the same constants from `data()` and register `components: { 'ejs-workflowdesigner': WorkflowDesignerComponent }`.

## Top toolbar

Use `toolbarSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Specifies whether the top toolbar is displayed. |
| `items` | `WorkflowToolbarItem[]` | `['Undo', 'Redo', 'Layout', 'Run', 'ReadOnly', 'Export', 'Import']` | Specifies the commands to display. |

Commands always appear in the order shown below, regardless of array order.

| Command | Description |
|---|---|
| `'Run'` | Runs the workflow from its trigger. While running, it's replaced by **Stop**, which ends the run. |
| `'Layout'` | Arranges all steps automatically into a readable left-to-right layout. |
| `'ReadOnly'` | Switches the workflow between editable and read-only states. |
| `'Undo'` | Reverts the most recent change on the canvas. |
| `'Redo'` | Reapplies the most recently undone change. |
| `'Import'` | Opens a JSON file and replaces the current workflow with it. |
| `'Export'` | Downloads the current workflow as a JSON file. |

Show only `Run`, `Undo`, `Redo`, and `Export`:

```html
<template>
    <ejs-workflowdesigner id="workflow"
        height="500px"
        :toolbarSettings="toolbarSettings"></ejs-workflowdesigner>
</template>

<script setup>
const toolbarSettings = { visible: true, items: ['Run', 'Undo', 'Redo', 'Export'] };
</script>
```

## Canvas toolbar

Floats at the bottom of the canvas. Use `canvasToolbarSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Specifies whether the canvas toolbar is displayed. |
| `items` | `WorkflowCanvasToolbarItem[]` | All commands | Specifies the commands to display. |

| Command | Description |
|---|---|
| `'AddStep'` | Opens the step palette so that the user can add a step. |
| `'AddStickyNote'` | Adds a sticky note to the canvas. |
| `'Select'` | Switches to the selection tool, which selects and moves items. |
| `'Pan'` | Switches to the pan tool, which scrolls the canvas by dragging. |
| `'ZoomOut'` | Decreases the zoom level. |
| `'ZoomIn'` | Increases the zoom level. |
| `'FitToPage'` | Zooms and scrolls the canvas so that the whole workflow is visible. |
| `'ResetZoom'` | Restores the zoom level to 100%. |
| `'Clear'` | Removes all steps, connections, and sticky notes after the user confirms. |

```html
<template>
    <ejs-workflowdesigner id="workflow"
        height="500px"
        :canvasToolbarSettings="canvasToolbarSettings"></ejs-workflowdesigner>
</template>

<script setup>
const canvasToolbarSettings = { items: ['AddStep', 'ZoomOut', 'ZoomIn', 'FitToPage'] };
</script>
```

## Step palette

The panel users pick new steps from. It opens when the user adds a step (the `AddStep` command or a step's add handle) and is collapsed otherwise. Use `stepPaletteSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Specifies whether users can add steps. When `false`, the step palette isn't available and the `AddStep` command is disabled. |
| `triggerSteps` | `WorkflowTriggerStepType[]` | `undefined` | Trigger steps listed: `ManualTrigger`, `ScheduledTrigger`, `WebhookTrigger`, `FormInputTrigger`. When not set, all are listed. An empty array hides the category. |
| `actionSteps` | `WorkflowActionStepType[]` | `undefined` | Action steps listed: `SetVariable`, `Filter`, `Sort`, `ApiRequest`. An empty array hides the category. |
| `flowSteps` | `WorkflowFlowStepType[]` | `undefined` | Flow steps listed: `Delay`, `Condition`, `Switch`, `Loop`. An empty array hides the category. |
| `humanSteps` | `WorkflowHumanStepType[]` | `undefined` | Human steps listed: `Approve`, `Notify`. An empty array hides the category. |
| `aiSteps` | `WorkflowAIStepType[]` | `undefined` | AI steps listed: `AI`. An empty array hides the category. |
| `outputSteps` | `WorkflowOutputStepType[]` | `undefined` | Output steps listed: `Formatter`, `End`. An empty array hides the category. |
| `customSteps` | `WorkflowCustomStepDefinition[]` | `empty array` | Application-defined steps listed in the **Custom** category. The category is hidden when none is defined. |

For details, see [Custom steps](custom-steps.md).

Offer only the manual and form triggers and hide the AI category:

```html
<template>
    <ejs-workflowdesigner id="workflow"
        height="500px"
        :stepPaletteSettings="stepPaletteSettings"></ejs-workflowdesigner>
</template>

<script setup>
const stepPaletteSettings = {
    triggerSteps: ['ManualTrigger', 'FormInputTrigger'],
    aiSteps: []
};
</script>
```

> **Note:** The category settings only change what users can add. Steps of a hidden type already in a workflow, or loaded with `loadWorkflow`, are still displayed and run.

### Show the step palette from code

`toggleStepPalette` opens or closes the palette, for example from your own toolbar button. Call it without an argument to switch, or pass `true` to open and `false` to close. Only the panel's visibility changes; workflow, selection, zoom, and scroll position are kept.

```html
<template>
    <div id="app">
        <button type="button" @click="addStep">Add step</button>
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            height="500px"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflow = ref(null);

function addStep() {
    const designer = workflow.value.ej2Instances;
    designer.toggleStepPalette(true);
}
</script>
```

Calling it with the current state has no effect. Opening also has no effect while the workflow is read-only or running, or when `stepPaletteSettings.visible` is `false`.

## Property panel

Displays the editor of the selected step or connection. Use `propertyPanelSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Specifies whether the property panel is available. When `false`, it never opens, which suits a viewer where users only inspect workflows. |
| `openOnStepSelection` | `boolean` | `false` | Specifies whether the panel opens when the user selects a step with a single click. When `false`, the user double-clicks a step or connection, or presses <kbd>Enter</kbd>, to open it. Once open, it follows the selection. |

```html
<template>
    <ejs-workflowdesigner id="workflow"
        height="500px"
        :propertyPanelSettings="propertyPanelSettings"></ejs-workflowdesigner>
</template>

<script setup>
const propertyPanelSettings = { openOnStepSelection: true };
</script>
```

> **Note:** Selecting a sticky note doesn't open the property panel. Users edit a sticky note directly on the canvas.

## Execution log

Docked below the canvas. During a run it lists progress, status, input, and output of each step; users can select a row to inspect the data at that step. It's collapsed initially; users can expand, search, and clear it. Use `executionLogSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `visible` | `boolean` | `true` | Specifies whether the execution log is displayed. When `false`, runs still work and the [execution events](execution.md#execution-events) are still triggered, so you can show progress in your own UI. |

```html
<template>
    <ejs-workflowdesigner id="workflow"
        height="500px"
        :executionLogSettings="executionLogSettings"></ejs-workflowdesigner>
</template>

<script setup>
const executionLogSettings = { visible: false };
</script>
```

> **Note:** Changing `executionLogSettings` after the designer is rendered rebuilds the log, so entries from earlier runs are cleared.

## Canvas

Use `canvasSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `tool` | `WorkflowTool` | `'SingleSelect'` | Active canvas tool. `'SingleSelect'` selects one item at a time, `'MultipleSelect'` allows several, `'ZoomPan'` scrolls the canvas by dragging. |
| `minZoom` | `number` | `0.2` | Smallest zoom level users can reach, where `1` is 100%. |
| `maxZoom` | `number` | `30` | Largest zoom level users can reach, where `1` is 100%. |
| `showGridLines` | `boolean` | `true` | Whether grid lines are drawn on the canvas. |
| `readonly` | `boolean` | `false` | Whether the workflow is read-only. Users can't edit or import a workflow, but can still run and export it. Read-only mode also locks the property panel and the editing commands of both toolbars. The `ReadOnly` command of the top toolbar toggles this state. |

A read-only viewer without grid lines, top toolbar, or step palette:

```html
<template>
    <ejs-workflowdesigner id="workflow"
        height="500px"
        :canvasSettings="canvasSettings"
        :toolbarSettings="toolbarSettings"
        :stepPaletteSettings="stepPaletteSettings"></ejs-workflowdesigner>
</template>

<script setup>
const canvasSettings = { readonly: true, showGridLines: false };
const toolbarSettings = { visible: false };
const stepPaletteSettings = { visible: false };
</script>
```

## Sticky notes

Add documentation to the canvas, such as the purpose of a branch. They are saved with the workflow and never run. Text supports basic Markdown: headings, bold, italic, inline code, and bulleted lists.

Users add a note with the **Sticky Note** canvas command or <kbd>Shift</kbd> + <kbd>S</kbd>, and double-click a note to edit it. To add one from code, see [Add workflow items](update-workflow.md#add-workflow-items).

## Dimensions

`width` and `height` set the designer size. Both default to `'100%'`.

* A number is treated as pixels (`640` is `'640px'`).
* A string is a CSS length, such as `'800px'`, `'100%'`, or `'80vh'`.

> **Note:** With a percentage height, make sure the parent element has a height. Otherwise the designer has no height to fill.

## Right-to-left rendering

Set `enableRtl` to `true` to display the designer right to left (for example Arabic or Hebrew). Toolbars, panels, and dialogs are mirrored. To translate the text too, see [Localization](localization.md).

```html
<template>
    <ejs-workflowdesigner id="workflow"
        height="500px"
        :enableRtl="true"></ejs-workflowdesigner>
</template>
```

## See also

* [Customize step appearance](appearance.md)
* [Step templates](step-templates.md)
* [Custom steps](custom-steps.md)
