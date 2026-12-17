# Host Integration Reference

## Table of Contents
- [Overview](#overview)
- [Complete a step from your application](#complete-a-step-from-your-application)
- [Notifications](#notifications)
- [Custom steps](#custom-steps)
- [Credentials](#credentials)
- [Intercept requests](#intercept-requests)
- [Edit-time events](#edit-time-events)
- [See also](#see-also)

## Overview

Some steps need work that only your application can do, such as sending an email or updating an internal system. For these steps, the Workflow Designer triggers an event and the step waits until your handler finishes it. Your application can also inspect every outgoing request and respond to workflow changes.

## Complete a step from your application

The `notificationRequested` and `customStepRequested` events pause the step until your handler reports the outcome. Their arguments contain:

| Member | Description |
|---|---|
| `complete(result)` | Finishes the step successfully. The value you pass becomes the response of the step, which later steps can read. |
| `fail(error)` | Fails the step with the given `Error`. The step is reported as failed in the execution log and in the `executionStepFailed` event. |
| `signal` | An `AbortSignal` that's aborted when the run is stopped or the step times out. Pass it to your own requests so they're canceled too. |

Only the first call to `complete` or `fail` takes effect. The step waits until one is called, the step times out, or the run is stopped.

## Notifications

Handle `notificationRequested` to deliver the notifications that Notify steps send, through your email, messaging, or push service. When no handler is bound, Notify steps fail.

```vue
<template>
    <div id="app">
        <button type="button" @click="runWorkflow">Run workflow</button>
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            width="100%"
            height="600px"
            :notificationRequested="onNotificationRequested"
            :created="onCreated"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflowDefinition = {
    schemaVersion: '1.0', id: 'notify-workflow', name: 'Notify customer',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 120, y: 200 } },
        { id: 'notify', stepType: 'Notify', label: 'Notify customer', position: { x: 380, y: 200 }, props: { channel: 'Email', to: 'customer@example.com', subject: 'Order update', message: 'Your order has shipped.' } },
        { id: 'end', stepType: 'End', label: 'End', position: { x: 640, y: 200 } }
    ],
    workflowConnections: [
        // start -> notify -> end (connections as in the execution example)
    ]
};

const workflow = ref(null);

function onCreated() {
    const designer = workflow.value.ej2Instances;
    designer.loadWorkflow(workflowDefinition).catch((error) => {
        console.error(error.code, error.message);
    });
}

function onNotificationRequested(args) {
    // '/api/notify' stands for your application's notification endpoint.
    fetch('/api/notify', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ stepId: args.step.id, notification: args.notification }),
        signal: args.signal
    })
        .then((response) => {
        if (!response.ok) {
            // fetch resolves for HTTP 4xx and 5xx responses, so fail the step explicitly.
            args.fail(new Error('Notification failed with HTTP ' + response.status));
            return;
        }
        args.complete({ sent: true });
    })
        .catch((error) => args.fail(error));
}

function runWorkflow() {
    const designer = workflow.value.ej2Instances;
    designer.runWorkflow();
}
</script>
```

Options API: register `components: { 'ejs-workflowdesigner': WorkflowDesignerComponent }` and put handlers under `methods` (use `this.$refs.workflow.ej2Instances`).

Event arguments (`WorkflowNotificationRequestedEventArgs`), in addition to `complete`, `fail`, `signal`:

| Property | Description |
|---|---|
| `step` | The Notify step that's running. |
| `notification` | Notification settings (`WorkflowNotification`), expressions already resolved. `channel` and `message` are always set; other fields depend on the channel. See [workflow-steps.md](workflow-steps.md#notify). |
| `stepResults` | Results of the steps that ran so far, in run order. |
| `previousStepResult` | Result of the step that ran just before, if any. |

> **Note:** Values from earlier steps are inserted into `args.notification` as they are. Escape them before using them in HTML, such as an email body. Call `fail` for every unsuccessful outcome, including HTTP error responses, so the run reports the failure.

## Custom steps

Handle `customStepRequested` to perform the work of Custom steps. When no handler is bound, Custom steps fail. Arguments (`WorkflowCustomStepRequestedEventArgs`), in addition to `complete`, `fail`, `signal`:

| Property | Description |
|---|---|
| `step` | The Custom step that's running. `step.customStepId` identifies a custom step definition, and `step.props` contains configured values with expressions already resolved. |
| `stepResults` | Results of the steps that ran so far, in run order. |
| `previousStepResult` | Result of the step that ran just before, if any. |

Example: handles a built-in Custom step that creates an invoice and returns the invoice data.

```vue
<template>
    <div id="app">
        <button type="button" @click="runWorkflow">Run workflow</button>
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            width="100%"
            height="600px"
            :customStepRequested="onCustomStepRequested"
            :created="onCreated"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflowDefinition = {
    schemaVersion: '1.0', id: 'custom-workflow', name: 'Custom execution',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 120, y: 200 } },
        { id: 'custom', stepType: 'Custom', label: 'Create invoice', position: { x: 380, y: 200 }, props: { actionType: 'createInvoice', input: { orderId: 'SO-1001' } } },
        { id: 'end', stepType: 'End', label: 'End', position: { x: 640, y: 200 } }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'custom' },
        { id: 'c2', sourceStepId: 'custom', targetStepId: 'end' }
    ]
};

const workflow = ref(null);

function onCreated() {
    const designer = workflow.value.ej2Instances;
    designer.loadWorkflow(workflowDefinition).catch((error) => {
        console.error(error.code, error.message);
    });
}

function onCustomStepRequested(args) {
    const props = args.step.props;
    if (props.actionType !== 'createInvoice') {
        args.fail(new Error('Unsupported action: ' + props.actionType));
        return;
    }
    args.complete({ invoiceId: 'INV-1001', orderId: props.input.orderId });
    alert('Custom execution completed!');
}

function runWorkflow() {
    const designer = workflow.value.ej2Instances;
    designer.runWorkflow();
}
</script>
```

To offer custom steps with their own fields in the step palette, see [custom-steps.md](custom-steps.md).

## Credentials

Keep production secrets on your server. Workflows save only credential names, never secrets.

- API Request steps: add the authentication header in the `beforeRequestSend` event, or route the request through your backend, which adds the credentials.
- AI steps and AI Assist: use the default `'Server'` mode with a backend endpoint that holds the provider key. See [security.md](security.md#ai-connection-mode).

## Intercept requests

`beforeRequestSend` triggers before every request that an API Request step, an AI step, or AI Assist sends. Use it as a single policy point (allow only your hosts, add authentication).

| Property | Description |
|---|---|
| `requestType` | Kind of request: `'ApiRequest'`, `'AI'`, or `'AIAssist'`. |
| `request` | The request about to be sent. Change it in place, e.g. route the URL through your proxy or add headers as `{ key, value }` pairs. |
| `response` | A response you supply yourself, as a value or a promise. When set, no request is sent. |
| `cancel` | Whether to block the request. When `true`, the step fails with code `REQUEST_CANCELLED`. |
| `step` | The step that sends the request. Not set for AI Assist requests. |

Example: block API requests to hosts other than your own API and add an authorization header to allowed requests.

```vue
<template>
    <div id="app">
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            height="500px"
            :beforeRequestSend="onBeforeRequestSend"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

function onBeforeRequestSend(args) {
    if (args.requestType === 'ApiRequest') {
        const request = args.request;
        if (!request.url.startsWith('https://api.mycompany.com/')) {
            args.cancel = true;
            return;
        }
        // getUserToken stands for your application's sign-in code.
        request.headers = (request.headers || []).concat([
            { key: 'Authorization', value: 'Bearer ' + getUserToken() }
        ]);
    }
}
</script>
```

Options API: same body as `onBeforeRequestSend: function (args) { ... }` under `methods`.

## Edit-time events

| Event | Description |
|---|---|
| `created` | Triggers once after the designer has finished rendering. Use it to load the first workflow or call other methods safely. |
| `workflowChanged` | Triggers after the workflow changes, whether from the UI, `loadWorkflow`, or the add, update, and remove methods. Arguments: `workflow` snapshot, `changeType`, `affectedItem`, `changedProperties`. |
| `selectionChanged` | Triggers when the canvas selection changes. `selectedItem` is the selected step, connection, or sticky note, or `null` when cleared. |

`changeType` values:

| Value | Description |
|---|---|
| `StepAdded`, `StepRemoved`, `StepModified` | A step was added, removed, or changed. |
| `ConnectionAdded`, `ConnectionRemoved`, `ConnectionModified` | A connection was added, removed, or changed. |
| `StickyNoteAdded`, `StickyNoteRemoved`, `StickyNoteModified` | A sticky note was added, removed, or changed. |
| `WorkflowImported` | The whole workflow was replaced by `loadWorkflow` or the **Import** command. |
| `WorkflowModified` | The workflow changed in a way that doesn't belong to a single item. |

Example: load a workflow when ready and save a draft on every change.

```vue
<template>
    <div id="app">
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            height="500px"
            :created="onCreated"
            :workflowChanged="onWorkflowChanged"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflow = ref(null);

function onCreated() {
    const designer = workflow.value.ej2Instances;
    // loadDraft stands for your application's load code.
    designer.loadWorkflow(loadDraft());
}

function onWorkflowChanged(args) {
    const designer = workflow.value.ej2Instances;
    console.log('Workflow changed:', args.changeType);
    // saveDraft stands for your application's save code.
    saveDraft(designer.saveWorkflow());
}
</script>
```

## See also

- [custom-steps.md](custom-steps.md)
- [execution.md](execution.md)
- [security.md](security.md)
