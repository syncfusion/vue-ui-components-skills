# Connections and Ports (Vue)

## Table of Contents
- [Connection properties](#connection-properties)
- [Input port](#input-port)
- [Output ports](#output-ports)
- [Create connections interactively](#create-connections-interactively)
- [Connection rules](#connection-rules)

A connection links an output port of one step to the input port of another. Connections define the order in which steps run: a run starts at a trigger and follows the connections from step to step. Each connection is a `WorkflowConnection` object in the `workflowConnections` array of the workflow.

## Connection properties

| Property | Type | Description |
|---|---|---|
| `id` | `string` | Unique identifier of the connection. See [Identifier rules](workflow-steps.md#identifier-rules). |
| `sourceStepId` | `string` | Identifier of the step the connection starts from. |
| `targetStepId` | `string` | Identifier of the step the connection ends at. |
| `sourcePort` | `string` | Output port the connection leaves from, such as `'true'` on a Condition step. Defaults to `'output'`. |
| `label` | `string` | Text displayed on the connection, for example to describe a branch. |
| `type` | `WorkflowConnectionType` | Line shape: `'Straight'`, `'Orthogonal'`, or `'Bezier'`. Defaults to `'Orthogonal'`. |

To set the colors and arrowheads of connections, see [Connection defaults](appearance.md#connection-defaults).

## Input port

Every step except a trigger has exactly one input port. A connection always enters its target step through this port, so you choose only the target with `targetStepId`. Trigger steps have no input port.

## Output ports

The output ports of a step depend on its type. `sourcePort` selects one of them.

| Step type | Output ports |
|---|---|
| `Condition` | `true` and `false`, for the result of the condition rules. |
| `Switch` | One port for each branch name, plus the port named by `defaultBranch` (`default` unless changed), used when no branch matches. |
| `Loop` | `loop`, which runs once for each item, and `done`, which runs after the last item. |
| `Approve` | `approved` and `declined`, for the reviewer's decision. |
| `End` | None. An End step ends its path. |
| All other steps | `output`. |

The following example connects the `true` and `false` output ports of a Condition step to different End steps (Composition API):

```html
<template>
    <div id="app">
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
    schemaVersion: '1.0', id: 'condition-workflow', name: 'Condition branches',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 100, y: 220 } },
        { id: 'check', stepType: 'Condition', label: 'Check value', position: { x: 350, y: 220 }, props: { conditions: [{ field: 10, valueType: 'Number', operator: 'GreaterThan', value: 5 }] } },
        { id: 'yes', stepType: 'End', label: 'True', position: { x: 620, y: 120 } },
        { id: 'no', stepType: 'End', label: 'False', position: { x: 620, y: 320 } }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'check' },
        { id: 'c2', sourceStepId: 'check', sourcePort: 'true', targetStepId: 'yes' },
        { id: 'c3', sourceStepId: 'check', sourcePort: 'false', targetStepId: 'no' }
    ]
};

const workflow = ref(null);

function onCreated() {
    const designer = workflow.value.ej2Instances;
    designer.loadWorkflow(workflowDefinition).catch((error) => {
        console.error(error.code, error.message);
    });
}
</script>

<style>
@import "../node_modules/@syncfusion/ej2-tailwind3-theme/styles/workflow-designer/index.css";
</style>
```

The Options API variant (`app.vue`) registers `WorkflowDesignerComponent` in `components` as `ejs-workflowdesigner` and reads the instance with `this.$refs.workflow.ej2Instances`.

## Create connections interactively

Users don't draw connections by hand. They use the add handle of a step's output port, or the insert handle of an existing connection, to add a step from the step palette. The designer adds the new step with its connections in place. To add connections from code, use [`addWorkflowItem`](update-workflow.md#add-workflow-items).

## Connection rules

* **One connection for each output port:** An output port can lead to only one step. To do several things after a step, connect the steps one after another.
* **No connections into triggers:** A connection can't end at a trigger step.
* **No self-connections or duplicates:** A step can't connect to itself, and the same connection can't be added twice.
* **Valid endpoints and ports:** Both ends must be existing steps, and the connection must use an output port the source step supports.
* **No cycles:** A connection can't lead back to an earlier step. To repeat steps, use a [Loop](workflow-steps.md#loop) step.

A workflow that breaks these rules can't run. [Validation](validation.md) lists each problem, with the affected step or connection, in the execution log and in the result of `validateWorkflow`.

> **Note:** When you import a workflow, self-connections, duplicate connections, missing endpoints, invalid ports, cycles, and connections into triggers reject the file. A second connection from the same output port doesn't reject the file; the workflow is loaded, and validation reports the problem.
