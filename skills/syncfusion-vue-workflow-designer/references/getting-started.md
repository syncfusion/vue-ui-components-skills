# Getting Started Reference

## Table of Contents
- [Prerequisites](#prerequisites)
- [Dependencies](#dependencies)
- [Set up the environment](#set-up-the-environment)
- [Install the package](#install-the-package)
- [Import CSS styles](#import-css-styles)
- [Add the component](#add-the-component)
- [Load a workflow](#load-a-workflow)
- [Run the application](#run-the-application)
- [Destroy the designer](#destroy-the-designer)
- [See also](#see-also)

Create a Workflow Designer in a Vue application, load a workflow into it, and run it.

## Prerequisites

- [Git](https://git-scm.com/downloads)
- [Node.js](https://nodejs.org/en) (latest LTS recommended)
- [Visual Studio Code](https://code.visualstudio.com)

## Dependencies

Installed automatically with the Workflow Designer package:

```
|-- @syncfusion/ej2-workflow-designer
    |-- @syncfusion/ej2-base
    |-- @syncfusion/ej2-diagrams
    |-- @syncfusion/ej2-buttons
    |-- @syncfusion/ej2-inputs
    |-- @syncfusion/ej2-dropdowns
    |-- @syncfusion/ej2-calendars
    |-- @syncfusion/ej2-navigations
    |-- @syncfusion/ej2-popups
    |-- @syncfusion/ej2-interactive-chat
```

## Set up the environment

Use [Vite](https://vitejs.dev/) to create a Vue 3 application:

```bash
npm create vite@latest my-workflow-app -- --template vue
cd my-workflow-app
npm install
```

## Install the package

```bash
npm install @syncfusion/ej2-vue-workflow-designer --save
```

## Import CSS styles

Install the Tailwind 3 theme package:

```bash
npm install @syncfusion/ej2-tailwind3-theme --save
```

Reference it in `src/App.vue`:

```html
<style>
@import "../node_modules/@syncfusion/ej2-tailwind3-theme/styles/workflow-designer/index.css";
</style>
```

> **Note:** `workflow-designer/index.css` includes the styles of the Workflow Designer and every control it uses, so no separate import per dependency is needed. To use another theme, replace the theme package name in the path, e.g. `ej2-fluent2-theme`. See [Themes](https://ej2.syncfusion.com/documentation/appearance/theme).

## Add the component

Import `WorkflowDesignerComponent` from `@syncfusion/ej2-vue-workflow-designer` (tag `ejs-workflowdesigner`).

Composition API (`src/App.vue`):

```html
<template>
    <ejs-workflowdesigner id="workflow" width="100%" height="640px"></ejs-workflowdesigner>
</template>

<script setup>
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';
</script>

<style>
@import "../node_modules/@syncfusion/ej2-tailwind3-theme/styles/workflow-designer/index.css";
</style>
```

Options API (`src/App.vue`):

```html
<template>
    <ejs-workflowdesigner id="workflow" width="100%" height="640px"></ejs-workflowdesigner>
</template>

<script>
import { WorkflowDesignerComponent } from '@syncfusion/ej2-vue-workflow-designer';

export default {
    name: 'App',
    components: {
        'ejs-workflowdesigner': WorkflowDesignerComponent
    }
};
</script>

<style>
@import "../node_modules/@syncfusion/ej2-tailwind3-theme/styles/workflow-designer/index.css";
</style>
```

`width` and `height` accept a number of pixels or any CSS length; both default to `'100%'`.

## Load a workflow

A workflow is a JSON object containing steps, connections, and optional sticky notes. Use the `loadWorkflow` method (via `ref` + `ej2Instances`) to load a definition. This example loads an order-check workflow that reads an order from an API and branches on whether it's paid.

Composition API:

```html
<template>
    <div id="app">
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            width="100%"
            height="640px"
            :created="onCreated"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const paidExpression = '{' + '{$.previousStep.response.body.paid}' + '}';

const workflowDefinition = {
    schemaVersion: '1.0',
    id: 'order-check',
    name: 'Order check',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 100, y: 200 } },
        {
            id: 'getOrder', stepType: 'ApiRequest', label: 'Get order', position: { x: 340, y: 200 },
            props: { method: 'GET', url: 'https://example.com/api/orders/1' }
        },
        {
            id: 'isPaid', stepType: 'Condition', label: 'Is paid?', position: { x: 580, y: 200 },
            props: {
                conditions: [{ field: paidExpression, valueType: 'Boolean', operator: 'IsTrue' }]
            }
        },
        { id: 'done', stepType: 'End', label: 'Done', position: { x: 820, y: 120 } },
        {
            id: 'remind', stepType: 'Notify', label: 'Send reminder', position: { x: 820, y: 280 },
            props: { channel: 'Email', to: 'customer@example.com', message: 'Your order is awaiting payment.' }
        }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'getOrder' },
        { id: 'c2', sourceStepId: 'getOrder', targetStepId: 'isPaid' },
        { id: 'c3', sourceStepId: 'isPaid', sourcePort: 'true', targetStepId: 'done' },
        { id: 'c4', sourceStepId: 'isPaid', sourcePort: 'false', targetStepId: 'remind' }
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

Options API variant: same template and `workflowDefinition`; register the component in `components: { 'ejs-workflowdesigner': WorkflowDesignerComponent }` and define `methods: { onCreated() { const designer = this.$refs.workflow.ej2Instances; designer.loadWorkflow(workflowDefinition).catch(...) } }`.

Notes on the definition:

- `schemaVersion` identifies the JSON format. Keep it `'1.0'` (the value **Export** writes). A workflow without a supported schema version isn't imported.
- `workflowSteps` defines steps. Each has `id`, `stepType`, display `label`, and canvas `position`. See [workflow-steps.md](workflow-steps.md).
- `props` holds step settings, e.g. `method` and `url` of `ApiRequest`.
- The `Condition` step reads the API response with the expression `{{$.previousStep.response.body.paid}}`. See [expressions.md](expressions.md).
- `workflowConnections` links steps. `sourcePort` selects the output port a connection leaves from; on `Condition` it selects the `true` or `false` branch. When not set, the `output` port is used. See [connections.md](connections.md).

## Run the application

```bash
npm run dev
```

Open the local URL to see the workflow. Click **Execute** in the top toolbar or press <kbd>Ctrl</kbd> + <kbd>Enter</kbd>; the execution log shows each step's result.

> **Note:** The sample uses a placeholder URL, so the **Get order** step fails and the log shows the error. For a complete run, use an API that returns a JSON object with a `paid` field and allows CORS from your page.

## Destroy the designer

Call `destroy` when the designer is no longer needed (e.g. the user leaves the page in a SPA). It stops any active run, removes the designer from the page, and releases resources. Call `saveWorkflow` first to keep the current workflow.

Composition API:

```html
<template>
    <div id="app">
        <button type="button" @click="destroyDesigner">Destroy designer</button>
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            height="500px"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflow = ref(null);

function destroyDesigner() {
    const designer = workflow.value.ej2Instances;
    const json = designer.saveWorkflow();
    designer.destroy();
}
</script>
```

Options API: use `methods: { destroyDesigner: function () { const designer = this.$refs.workflow.ej2Instances; const json = designer.saveWorkflow(); designer.destroy(); } }`.

## See also

- [workflow-steps.md](workflow-steps.md)
- [connections.md](connections.md)
- [execution.md](execution.md)
- [user-interface.md](user-interface.md)
