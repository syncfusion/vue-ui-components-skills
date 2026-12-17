# Add, Update, and Remove Workflow Items Reference (Vue)

## Table of Contents
- [Overview](#overview)
- [Add workflow items](#add-workflow-items)
- [Update workflow items](#update-workflow-items)
- [Remove workflow items](#remove-workflow-items)
- [Respond to changes](#respond-to-changes)
- [See also](#see-also)

## Overview

The Workflow Designer changes the workflow from code, without exporting and importing it. Each method works on steps, connections, and sticky notes, identified by their unique `id`. Get the instance with `workflow.value.ej2Instances` (composition API) or `this.$refs.workflow.ej2Instances` (options API).

| Method | Description |
|---|---|
| `addWorkflowItem` | Adds a step, connection, or sticky note and returns `true` when it's added. |
| `updateWorkflowItem` | Changes the properties of an existing item and returns `true` when it's updated. |
| `removeWorkflowItem` | Removes an item, and the connections of a removed step, and returns `true` when it's removed. |

Each successful call triggers the `workflowChanged` event, whose `changeType` identifies the change, such as `StepAdded` or `ConnectionRemoved`. See [Edit-time events](host-integration.md#edit-time-events).

## Add workflow items

`addWorkflowItem` adds one item. The type is detected from its properties:

* An object with a `stepType` is added as a step.
* An object with a `sourceStepId` and a `targetStepId` is added as a connection.
* Any other object is added as a sticky note.

This example adds a Notify step after an existing step `approve`, connects it, and documents it with a sticky note.

```html
<template>
    <div id="app">
        <button type="button" @click="addNotification">Add notification</button>
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            height="500px"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflow = ref(null);

function addNotification() {
    const designer = workflow.value.ej2Instances;
    const added = designer.addWorkflowItem({
        id: 'notifyRequester',
        stepType: 'Notify',
        label: 'Notify requester',
        position: { x: 760, y: 200 },
        props: { channel: 'Email', to: 'requester@contoso.com', subject: 'Request approved', message: 'Your request was approved.' }
    });
    if (added) {
        designer.addWorkflowItem({ id: 'toNotify', sourceStepId: 'approve', sourcePort: 'approved', targetStepId: 'notifyRequester' });
        designer.addWorkflowItem({ id: 'notifyNote', content: 'Sends the approval email.', position: { x: 760, y: 80 } });
    }
}
</script>
```

Options API variant: register `components: { 'ejs-workflowdesigner': WorkflowDesignerComponent }`, put the same function body in `methods: { addNotification() { const designer = this.$refs.workflow.ej2Instances; ... } }`.

Add a step before the connections that use it, because a connection is added only when both of its steps exist. New steps receive the values of [`getStepDefaults`](appearance.md#step-defaults), new connections those of [`getConnectionDefaults`](appearance.md#connection-defaults).

The method ignores the item and returns `false` when:

* The workflow is read-only.
* The `id` is missing, already used by another item, or contains characters other than letters, digits, `_`, and `-`. See [Identifier rules](workflow-steps.md#identifier-rules).
* A connection can't be added, for example because its source or target step doesn't exist.

> **Note:** The method checks identifiers and connection endpoints only. Call `validateWorkflow` after adding items to check the rest, such as required settings and connection rules. See [Validation](validation.md).

## Update workflow items

`updateWorkflowItem` changes an existing step, connection, or sticky note.

| Argument | Type | Description |
|---|---|---|
| `id` | `string` | Specifies the identifier of the item to update. |
| `changes` | `Partial<WorkflowStep>`, `Partial<WorkflowConnection>`, or `Partial<WorkflowStickyNote>` | Specifies the properties to change. Properties that aren't included keep their values. |
| `silent` | `boolean` | Optional. When `true`, the `workflowChanged` event isn't triggered. The item is still updated. |

### Update a step

```html
<template>
    <div id="app">
        <button type="button" @click="updateOrder">Update order request</button>
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            height="500px"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflow = ref(null);

function updateOrder() {
    const designer = workflow.value.ej2Instances;
    const updated = designer.updateWorkflowItem('getOrder', {
        label: 'Get order details',
        props: { method: 'GET', url: 'https://api.mycompany.com/orders/1' }
    });
    if (!updated) {
        console.error('The workflow item could not be updated.');
    }
}
</script>
```

> **Note:** The update is shallow. A nested object, such as `props` or `position`, replaces the existing value instead of being merged. Include every nested value you want to keep. Above, the step's whole `props` object is replaced with the given `method` and `url`.

### Update a connection

```html
<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflow = ref(null);

function updateConnection() {
    const designer = workflow.value.ej2Instances;
    designer.updateWorkflowItem('toApproved', { label: 'Approved', type: 'Straight' });
}
</script>
```

(Template: a button with `@click="updateConnection"` and the same `ejs-workflowdesigner ref="workflow"` as above.)

### Update a sticky note

```html
<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflow = ref(null);

function updateNote() {
    const designer = workflow.value.ej2Instances;
    designer.updateWorkflowItem('orderNote', {
        content: 'Orders are processed by the fulfillment team.',
        position: { x: 420, y: 180 }
    });
}
</script>
```

### Update behavior

* **Return value:** `true` when updated; `false` when no item has the given identifier or the workflow is read-only.
* **Identifiers:** The `id` of an item can't be changed. An `id` in `changes` is ignored.
* **Switch branches:** Renaming a branch of a Switch step while the workflow is idle also updates the connections that leave through that branch, so they stay attached to the renamed port.
* **During a run:** Updates are allowed, for example to change settings of a step that hasn't run yet; the new settings are used when the run reaches the step. The structure can't change during a run, so `stepType` on a step and `sourceStepId`, `targetStepId`, and `sourcePort` on a connection are ignored. Updates made during a run aren't added to the undo history.

## Remove workflow items

`removeWorkflowItem` removes the step, connection, or sticky note with the given identifier. Removing a step also removes every connection attached to it.

```html
<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflow = ref(null);

function removeNotification() {
    const designer = workflow.value.ej2Instances;
    const removed = designer.removeWorkflowItem('notifyRequester');
}
</script>
```

It returns `false`, and the workflow is unchanged, when the workflow is read-only, no item has the given identifier, or the removal is canceled.

## Respond to changes

Unless `silent` is set for an update, every successful call triggers `workflowChanged`. Its arguments:

* `changeType` identifies the kind of change, such as `StepAdded`, `StepModified`, or `ConnectionRemoved`.
* `affectedItem` contains the item that was added, changed, or removed.
* `changedProperties` lists the changed properties with previous and new values, for updates.
* `workflow` contains a snapshot of the whole workflow after the change.

See [Edit-time events](host-integration.md#edit-time-events).

## See also

* [Workflow steps](workflow-steps.md)
* [Connections and ports](connections.md)
* [Import and export](import-export.md)
