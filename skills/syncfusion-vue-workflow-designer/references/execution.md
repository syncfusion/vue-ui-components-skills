# Execution Reference

## Table of Contents
- [Overview](#overview)
- [Run a workflow](#run-a-workflow)
- [Run methods](#run-methods)
- [Execution result](#execution-result)
- [Execution events](#execution-events)
- [Execution speed](#execution-speed)
- [Execution log](#execution-log)
- [Limits](#limits)
- [See also](#see-also)

## Overview

The Workflow Designer runs workflows in the browser, so users can test a workflow while they build it. Users start a run from the toolbar, and your code can start, stop, and monitor runs with methods and events.

## Run a workflow

- **Execute** toolbar command or <kbd>Ctrl</kbd> + <kbd>Enter</kbd> runs the whole workflow. While running, **Execute** is replaced by **Stop**, and <kbd>Ctrl</kbd> + <kbd>Enter</kbd> stops the run.
- Users can also execute a single selected step (e.g. to check its settings). Only that step runs; the run doesn't continue to the steps connected after it.

## Run methods

| Method | Description |
|---|---|
| `runWorkflow` | Validates the workflow and runs it from a trigger. Returns a promise that resolves with the `WorkflowExecutionResult` when the run ends. |
| `stopWorkflow` | Stops the run in progress. The `executionCompleted` event is then triggered with `result.status` set to `'Stopped'`. |
| `triggerWebhook` | Starts a run from a Webhook Trigger step with a webhook message that your backend received. See [webhook-trigger.md](webhook-trigger.md). |

`runWorkflow` optional arguments:
- `context`: input data for the run, such as values a manual trigger needs. See [expressions.md](expressions.md#provide-input-data).
- `triggerId`: the trigger to start from, when the workflow has more than one.

Composition API (access the instance with `ref` + `ej2Instances`):

```vue
<template>
    <div id="app">
        <button type="button" @click="runWorkflow">Run workflow</button>
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            height="500px"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflow = ref(null);

function runWorkflow() {
    const designer = workflow.value.ej2Instances;
    designer.runWorkflow().then((result) => {
        console.log(result.status); // 'Completed', 'Failed', 'Stopped', or 'Cancelled'
        result.stepResults.forEach((step) => {
            console.log(step.id, step.response); // Each step that ran, in run order
        });
    });
}
</script>
```

Options API variant: register `components: { 'ejs-workflowdesigner': WorkflowDesignerComponent }`, put the function under `methods`, and use `this.$refs.workflow.ej2Instances`.

When validation finds errors, the workflow doesn't run: the run ends with status `'Failed'` and `result.error.type` is `'Validation'`. To check beforehand, call `validateWorkflow` ([validation.md](validation.md)).

> **Note:** Only one run can be active at a time. Calling `runWorkflow` while a run is in progress returns a rejected promise.

Full example: loads a Manual Trigger, Delay, and End step; the **Run workflow** button calls `runWorkflow`.

```vue
<template>
    <div id="app">
        <button type="button" @click="runWorkflow">Run workflow</button>
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            width="100%"
            height="600px"
            :created="onCreated"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflowDefinition = {
    schemaVersion: '1.0', id: 'execution-workflow', name: 'Run workflow',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 120, y: 200 } },
        { id: 'delay', stepType: 'Delay', label: 'Wait', position: { x: 380, y: 200 }, props: { delayType: 'Fixed', duration: 1, timeUnit: 'Seconds' } },
        { id: 'end', stepType: 'End', label: 'End', position: { x: 640, y: 200 } }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'delay' },
        { id: 'c2', sourceStepId: 'delay', targetStepId: 'end' }
    ]
};

const workflow = ref(null);

function onCreated() {
    const designer = workflow.value.ej2Instances;
    designer.loadWorkflow(workflowDefinition).catch((error) => {
        console.error(error.code, error.message);
    });
}

function runWorkflow() {
    const designer = workflow.value.ej2Instances;
    designer.runWorkflow();
}
</script>

<style>
@import "../node_modules/@syncfusion/ej2-tailwind3-theme/styles/workflow-designer/index.css";
</style>
```

## Execution result

`WorkflowExecutionResult` is returned by `runWorkflow` and `triggerWebhook`, and passed to the `executionCompleted` event.

| Property | Description |
|---|---|
| `status` | Final status of the run: `'Completed'`, `'Failed'`, `'Stopped'`, or `'Cancelled'`. |
| `stepResults` | Steps that ran, in run order, each with `id`, `stepType`, `label`, and `response`. A step that ran more than once (e.g. inside a loop) appears once per run. |
| `visitedConnectionIds` | Identifiers of the connections the run followed, in order. |
| `lastStep` | Result of the last step that ran. |
| `error` | Error that ended the run, when it failed, with `type`, `code`, `message`, and the related `stepId`. |

| Status | Description |
|---|---|
| `'Completed'` | Every path of the run finished. |
| `'Failed'` | A step failed, or the workflow didn't pass validation. For a validation failure, `result.error.type` is `'Validation'`, and `result.error.details` lists the validation messages. |
| `'Stopped'` | The user clicked **Stop**, or your code called `stopWorkflow`. |
| `'Cancelled'` | The run was canceled before one of its steps ran. |

## Execution events

| Event | Description |
|---|---|
| `executionStarted` | Triggers when a run starts, after the workflow passes validation. Its `workflow` argument contains the workflow being run. |
| `executionStepStarted` | Triggers when the run reaches a step, before it runs. Arguments: `step`, `stepResults` so far, `previousStepResult`, `incomingConnection`, `outgoingConnections`. |
| `executionStepCompleted` | Triggers after a step completes. `response` is the step's response, `outputPort` identifies the port the run continues from, and `followedConnection` is the connection selected from that port. `followedConnection` is `undefined` when there is no connection on the selected output, such as for an End step. |
| `executionStepFailed` | Triggers when a step fails. `error` contains the `code` and `message` of the failure. |
| `executionCompleted` | Triggers once when a run ends, whatever the outcome, including a stopped run and a run that doesn't start because validation found errors. `result` contains the `WorkflowExecutionResult`. |

> **Note:** The arguments of the step events are copies, so changing them doesn't change the run.

Example logging failed steps and the final status (same `workflowDefinition`, `workflow` ref, `onCreated` and `runWorkflow` as above):

```vue
<template>
    <div id="app">
        <button type="button" @click="runWorkflow">Run workflow</button>
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            width="100%"
            height="600px"
            :executionStepFailed="onExecutionStepFailed"
            :executionCompleted="onExecutionCompleted"
            :created="onCreated"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
// ...imports, workflowDefinition, workflow ref, onCreated, runWorkflow as above...

function onExecutionStepFailed(args) {
    console.warn(args.step.label, args.error.code, args.error.message);
}

function onExecutionCompleted(args) {
    console.log('Run finished:', args.result.status);
    if (args.result.error) {
        console.error(args.result.error.type, args.result.error.message);
    }
}
</script>
```

## Execution speed

The `stepDelay` property of `executionSettings` sets the pause, in milliseconds, before each step runs. Default `550`.

- Higher value slows the run (demonstrations, training).
- Lower value shortens the pause.
- `0` runs without a pause, and Delay steps complete without waiting (automated tests). Negative values are treated as `0`.

```vue
<template>
    <ejs-workflowdesigner id="workflow"
        :executionSettings="executionSettings"></ejs-workflowdesigner>
</template>

<script setup>
const executionSettings = { stepDelay: 1000 };
</script>
```

Options API: return `executionSettings` from `data`.

`executionSettings` also sets `aiConnectionMode`, which controls how AI steps and AI Assist reach the AI provider. See [security.md](security.md#ai-connection-mode).

## Execution log

The log lists the status, input, and output of each step during a run. Users can select a row to inspect data at that step, and search or clear the log. To hide it, see [user-interface.md](user-interface.md#execution-log).

A condition that runs with a value of the wrong type fails its step with `CONDITION_TYPE_MISMATCH` or `CONDITION_INVALID_VALUE`; the error shows in the log. See [workflow-steps.md](workflow-steps.md#value-types).

## Limits

- **Step execution limit:** At most 10,000 step executions per run. Every time a step runs counts (a Loop running three steps for each of 100 items adds 300). On reaching the limit the run ends with status `'Failed'` and `result.error.code` is `'STEP_LIMIT'`. For Recurring and Cron schedules, the count restarts at each occurrence. The limit can't be changed; to stay below it, set the `maxIterations` setting of Loop steps.
- **Browser lifetime:** Runs happen in the browser and end when the page is closed or reloaded.
- **One run at a time.**

## See also

- [host-integration.md](host-integration.md)
- [validation.md](validation.md)
- [expressions.md](expressions.md)
