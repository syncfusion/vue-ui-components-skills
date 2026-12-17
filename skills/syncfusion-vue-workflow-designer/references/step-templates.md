# Step Templates Reference

## Table of Contents
- [Overview](#overview)
- [Define a step template](#define-a-step-template)
- [Refresh the template](#refresh-the-template)
- [Behavior and limitations](#behavior-and-limitations)
- [See also](#see-also)

## Overview

A step template replaces the built-in content of every workflow step with your own HTML (e.g. assignee, due date, progress bar). The designer still owns the step node, ports, connections, selection, dragging, and resizing, so the workflow behaves the same with or without a template.

## Define a step template

Set `stepTemplate` to one of:

- **A function** that receives the template arguments and returns an HTML string or an `HTMLElement`. Use it when content depends on step type, settings, or execution state.
- **An HTML string.** May include `${step.label}` and `${state}` expressions, replaced with the step label and its execution state.

The function receives `WorkflowStepTemplateArgs`:

| Property | Type | Description |
|---|---|---|
| `step` | `WorkflowStep` | Step being rendered, with its latest `label`, `props`, `customProps`, size, and appearance. |
| `state` | `WorkflowStepState` | Execution state: `'Idle'` before it runs, `'Running'` while it runs, `'Completed'` or `'Failed'` after. |

Example: label, type, and a status line that changes as the workflow runs.

```vue
<template>
    <div id="app">
        <button type="button" @click="runWorkflow">Run workflow</button>
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            width="100%"
            height="600px"
            :stepTemplate="stepTemplate"
            :getStepDefaults="applyStepDefaults"
            :created="onCreated"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflowDefinition = {
    schemaVersion: '1.0', id: 'template-workflow', name: 'Step template',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 100, y: 200 } },
        { id: 'wait', stepType: 'Delay', label: 'Wait', position: { x: 380, y: 200 }, props: { delayType: 'Fixed', duration: 1, timeUnit: 'Seconds' } },
        { id: 'end', stepType: 'End', label: 'End', position: { x: 660, y: 200 } }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'wait' },
        { id: 'c2', sourceStepId: 'wait', targetStepId: 'end' }
    ]
};

const workflow = ref(null);

function onCreated() {
    const designer = workflow.value.ej2Instances;
    designer.loadWorkflow(workflowDefinition).catch((error) => {
        console.error(error.code, error.message);
    });
}

function stepTemplate(args) {
    const statusText = {
        Idle: 'Not run yet', Running: 'Running', Completed: 'Completed', Failed: 'Failed'
    };
    const card = document.createElement('div');
    card.className = 'step-card step-' + args.state.toLowerCase();
    const title = document.createElement('strong');
    title.textContent = args.step.label; // textContent keeps user-entered labels safe
    const type = document.createElement('span');
    type.textContent = args.step.stepType;
    const status = document.createElement('small');
    status.textContent = statusText[args.state];
    card.append(title, type, status);
    return card;
}

function applyStepDefaults(step) {
    // Give every step room for the template content.
    step.size = { width: 220, height: 96 };
    return step;
}

function runWorkflow() {
    const designer = workflow.value.ej2Instances;
    designer.runWorkflow();
}
</script>

<style>
.step-card { display: flex; flex-direction: column; gap: 2px; padding: 8px 12px; height: 100%; box-sizing: border-box; border-radius: 6px; background: #ffffff; border: 1px solid #d1d1d1; }
.step-card small { color: #616161; }
.step-running { border-color: #0f6cbd; background: #ebf3fc; }
.step-completed { border-color: #107c10; background: #f1faf1; }
.step-failed { border-color: #c50f1f; background: #fdf3f4; }
.step-card.is-selected { border: 2px solid #0f6cbd; }
</style>
```

The template content fills the step node. Style it with your own CSS classes, and set the step size with `getStepDefaults` ([appearance.md](appearance.md#step-defaults)) so the content fits.

> **Note:** Build the content with `textContent`, or escape values before inserting them into an HTML string. Step labels and settings are entered by users and can contain HTML.

## Refresh the template

The template re-renders automatically when a step's settings, size, or appearance change, and when its execution state changes during a run. When content depends on something the designer doesn't track (selected step, application data), call `refreshStepTemplate`. Pass a step identifier to refresh that step, or no arguments to refresh every step.

Example: highlight the selected step by refreshing the previously selected and newly selected steps (`stepTemplate`, `getStepDefaults`, `selectionChanged`, `created` bound on the component; same `workflowDefinition`, `onCreated`, and CSS as above).

```vue
<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

let selectedStepId = '';
const workflow = ref(null);
// workflowDefinition and onCreated as in the previous example

function stepTemplate(args) {
    const card = document.createElement('div');
    card.className = 'step-card' + (args.step.id === selectedStepId ? ' is-selected' : '');
    card.textContent = args.step.label;
    return card;
}

function applyStepDefaults(step) {
    step.size = { width: 220, height: 96 };
    return step;
}

function onSelectionChanged(args) {
    const designer = workflow.value.ej2Instances;
    const previous = selectedStepId;
    selectedStepId = args.selectedItem && args.selectedItem.stepType ? args.selectedItem.id : '';
    if (previous) {
        designer.refreshStepTemplate(previous);
    }
    if (selectedStepId) {
        designer.refreshStepTemplate(selectedStepId);
    }
}
</script>
```

Template binding: `:stepTemplate="stepTemplate" :getStepDefaults="applyStepDefaults" :selectionChanged="onSelectionChanged" :created="onCreated"`.

## Behavior and limitations

- **Applies to every step:** The template replaces content of all steps, including triggers and custom steps. To vary content, check `args.step.stepType` or `args.step.customStepId` in the function.
- **Not saved:** The template is part of the designer configuration, not the workflow. It isn't included in exported JSON.

## See also

- [appearance.md](appearance.md)
- [custom-steps.md](custom-steps.md)
