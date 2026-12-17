# Appearance Reference

## Table of Contents
- [Overview](#overview)
- [Step defaults](#step-defaults)
- [Appearance properties](#appearance-properties)
- [Connection defaults](#connection-defaults)
- [Default behavior](#default-behavior)
- [Custom step appearance](#custom-step-appearance)
- [See also](#see-also)

## Overview

Change how steps and connections look without changing workflow logic. Step defaults give steps a common size, colors, and icon; connection defaults set line shape, colors, and arrowheads. Both are callbacks: each receives a copy of a step or connection and returns it with the defaults set, so you can decide the look from its type, settings, or ports.

## Step defaults

`getStepDefaults` assigns default `size` and `appearance` values to steps. It's applied to every step: steps users add, steps loaded with `loadWorkflow`, and steps added with `addWorkflowItem`. Only the `size` and `appearance` of the returned step are read.

Example: one size for every step, colored by category.

```vue
<template>
    <div id="app">
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            width="100%"
            height="600px"
            :getStepDefaults="applyStepDefaults"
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

function applyStepDefaults(step) {
    step.size = { width: 180, height: 76 };
    if (step.stepType.indexOf('Trigger') !== -1) {
        step.appearance = { fill: '#ebf3fc', strokeColor: '#0f6cbd', strokeWidth: 2 };
    }
    else if (step.stepType === 'Condition' || step.stepType === 'Switch') {
        step.appearance = { fill: '#fff9f5', strokeColor: '#ca5010', strokeWidth: 2 };
    }
    return step;
}
</script>
```

Options API variant: register `components: { 'ejs-workflowdesigner': WorkflowDesignerComponent }` and put the functions under `methods`.

### Appearance properties

`appearance` (`WorkflowStepAppearance`); unset properties keep the built-in look.

| Property | Type | Default | Description |
|---|---|---|---|
| `fill` | `string` | `''` | Background color of the step. |
| `strokeColor` | `string` | `''` | Border color of the step. |
| `strokeWidth` | `number` | `1` | Border width, in pixels. |
| `textColor` | `string` | `''` | Color of the step text. |
| `iconCss` | `string` | `''` | CSS class of the step icon; replaces the built-in icon of the step type. |

`size` (`WorkflowSize`) has `width` and `height` in pixels. Set a size when content needs more room, e.g. with a [step template](step-templates.md).

## Connection defaults

`getConnectionDefaults` assigns default `type`, `style`, `sourceDecorator`, and `targetDecorator` to connections. Use it for a consistent look, or to style a connection by the port it leaves from.

| Value | Description |
|---|---|
| `type` | Line shape: `'Straight'`, `'Orthogonal'`, or `'Bezier'`. |
| `style` | Line colors with `strokeColor` and `strokeWidth`. |
| `sourceDecorator` | Shape drawn where the connection starts: `'None'`, `'Arrow'`, `'OpenArrow'`, `'Circle'`, or `'Diamond'`. |
| `targetDecorator` | Shape drawn where the connection ends, same values as `sourceDecorator`. |

Example: curved connections with an arrowhead, green for the `true` branch and orange for the `false` branch of Condition steps (same `workflowDefinition`, `workflow` ref and `onCreated` as above; bind `:getConnectionDefaults="applyConnectionDefaults"`).

```vue
<script setup>
function applyConnectionDefaults(connection) {
    connection.type = 'Bezier';
    connection.targetDecorator = 'Arrow';
    if (connection.sourcePort === 'true') {
        connection.style = { strokeColor: '#107c10', strokeWidth: 2 };
    }
    else if (connection.sourcePort === 'false') {
        connection.style = { strokeColor: '#ca5010', strokeWidth: 2 };
    }
    else {
        connection.style = { strokeColor: '#8a8886', strokeWidth: 2 };
    }
    return connection;
}
</script>
```

> **Note:** During a run, the connections the run follows are highlighted. This highlight takes priority while displayed, and the connection returns to its default style afterward.

## Default behavior

- **Precedence:** A value set on the step or connection itself wins over the default, and a default wins over the built-in value. E.g. a `type` saved on a connection isn't replaced by `getConnectionDefaults`.
- **Saved values:** Resolved step defaults are written to the steps, so they're included in the exported workflow. The callbacks themselves are never saved.
- **Changing the callbacks:** When you assign a new callback after the designer is rendered, values that came from the previous callback are evaluated again; values set on the items themselves are kept.

Example: switch all connections to straight lines at run time.

```vue
<template>
    <div id="app">
        <button type="button" @click="useStraightConnections">Use straight connections</button>
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            height="500px"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflow = ref(null);

function useStraightConnections() {
    const designer = workflow.value.ej2Instances;
    designer.getConnectionDefaults = (connection) => {
        connection.type = 'Straight';
        return connection;
    };
    designer.dataBind();
}
</script>
```

Options API: same body in `methods.useStraightConnections` using `this.$refs.workflow.ej2Instances`.

## Custom step appearance

Custom step definitions have their own `size` and `appearance` properties that apply to new steps created from the definition. See [custom-steps.md](custom-steps.md#define-a-custom-step).

## See also

- [step-templates.md](step-templates.md)
- [connections.md](connections.md)
- [user-interface.md](user-interface.md)
