# Import and Export Reference (Vue)

## Table of Contents
- [Overview](#overview)
- [Export](#export)
- [Import](#import)
- [Import error codes](#import-error-codes)
- [See also](#see-also)

## Overview

Workflows are saved and loaded as JSON, so you can store them in a database, version them, or run them on your own server. A workflow has `id`, `name`, `workflowSteps`, `workflowConnections`, `stickyNotes`. Exported JSON also contains `schemaVersion` identifying its format; keep it unchanged when you store the JSON.

## Export

`saveWorkflow` returns the current workflow as a JSON string (for example from your own **Save** button).

```html
<template>
    <div id="app">
        <button type="button" @click="saveWorkflow">Export workflow</button>
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            height="500px"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflow = ref(null);

function saveWorkflow() {
    const designer = workflow.value.ej2Instances;
    const json = designer.saveWorkflow();
    // myApi stands for your application's save endpoint.
    myApi.save(json);
}
</script>
```

Options API variant: register `components: { 'ejs-workflowdesigner': WorkflowDesignerComponent }`, and in `methods` use `this.$refs.workflow.ej2Instances.saveWorkflow()`.

Users can also download the workflow as JSON with the **Export** toolbar command or <kbd>Ctrl</kbd> + <kbd>S</kbd>.

### Values removed on export

To keep credentials out of saved files:

* **AI steps:** the `apiKey` setting. In `'Direct'` mode, users must enter the key again after an import.
* **API Request and Notify steps:** values of request headers that normally carry credentials: `Authorization`, `Proxy-Authorization`, `Cookie`, `X-API-Key`, `API-Key`, `X-Auth-Token`, and any header whose name contains `secret`, `token`, or `password`. The header names are kept.

The credential name in `authRef` is kept, because it isn't a secret.

> **Warning:** Other settings are exported as entered. Don't type secrets into other fields, such as the fields of [custom steps](custom-steps.md); add credentials in your application instead.

## Import

`loadWorkflow` replaces the current workflow with one loaded from a JSON string, a workflow object, or a `File`. It returns a promise that resolves when the workflow is loaded. This example imports a file the user selects.

```html
<template>
    <div id="app">
        <input type="file" @change="onFileChange" />
        <ejs-workflowdesigner ref="workflow" id="workflow" height="500px"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflow = ref(null);

function onFileChange(event) {
    const designer = workflow.value.ej2Instances;
    const file = event.target.files[0];
    if (file) {
        designer.loadWorkflow(file).catch((error) => {
            console.error(error.code, error.message);
        });
    }
}
</script>
```

Options API variant: same template; `methods: { onFileChange(event) { const designer = this.$refs.workflow.ej2Instances; ... } }`.

Users can also import a JSON file with the **Import** toolbar command or <kbd>Ctrl</kbd> + <kbd>O</kbd>.

On success: any active run is stopped, the workflow is replaced, the canvas is fitted to the page, and the `workflowChanged` event triggers with the `WorkflowImported` change type. On failure the promise rejects with a `WorkflowImportError` and the current workflow is left unchanged; its `code` tells you why.

## Import error codes

| Code | Description |
|---|---|
| `IMPORT_INVALID_JSON` | The input isn't valid JSON. |
| `IMPORT_TOO_LARGE` | The file or JSON is larger than 5 MB. |
| `IMPORT_UNSUPPORTED_VERSION` | The JSON doesn't have a supported `schemaVersion` value. Workflows exported by the Workflow Designer always have one. |
| `IMPORT_IDS` | A step, connection, or sticky note has an empty or duplicated identifier. |
| `IMPORT_INVALID` | The JSON doesn't have the shape of a workflow, for example `workflowSteps` isn't an array. |
| `IMPORT_INVALID_STRUCTURE` | The workflow has a structural error, such as a cycle. The `messages` property of the error lists the problems. See [Validation on import](validation.md#validation-on-import). |

> **Note:** To change one step, connection, or sticky note after the workflow is loaded, use the methods in [Add, update, and remove workflow items](update-workflow.md) instead of importing the whole workflow again.

## See also

* [Validation](validation.md)
* [Security considerations](security.md)
