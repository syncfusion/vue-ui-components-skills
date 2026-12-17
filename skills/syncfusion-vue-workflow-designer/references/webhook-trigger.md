# Webhook Trigger (Vue)

## Table of Contents
- [Configure the trigger](#configure-the-trigger)
- [Forward a webhook to the designer](#forward-a-webhook-to-the-designer)
- [Errors](#errors)

A Webhook Trigger step starts the workflow when an external system calls your backend, for example when an online store reports a new order. The Workflow Designer runs in the browser and doesn't receive HTTP requests itself. Your backend verifies the request and forwards it to the page, for example over SignalR or WebSockets, and the page passes it to `triggerWebhook`.

## Configure the trigger

The settings of the `WebhookTrigger` step describe the request your backend expects and the response it returns. Your backend receives and verifies the HTTP request, then forwards its payload and the trigger identifiers to the designer.

| Setting | Description |
|---|---|
| `method` | Expected HTTP method, such as `'POST'`, for your backend endpoint. |
| `path` | Expected request path, such as `'orders/created'`, for your backend endpoint. |
| `authMode` | How your backend authenticates the request: `'None'`, `'Basic'`, `'ApiKeyHeader'`, `'Bearer'`, `'HmacSha256'`, or `'Custom'`. |
| `authRef`, `authHeaderName`, `authSignatureHeaderName` | Details your backend uses to verify the request: the credential name (**Credential Reference**), the API key header name, and the signature header name. The designer doesn't verify requests itself. |
| `responseMode`, `responseCode`, `responseBody` | Response your backend returns to the caller. Set `responseMode` to `'Immediate'` to return the response as soon as the webhook is accepted. |
| `payloadSchema` | Fields the payload is expected to contain, displayed as **Payload Schema**. They appear in the variable picker before the first run. |

## Forward a webhook to the designer

Pass the message to `triggerWebhook`. It returns a promise that resolves with the `WorkflowExecutionResult` when the run ends. The example receives the message over a SignalR connection.

Composition API:

```html
<template>
    <div id="app">
        <ejs-workflowdesigner ref="workflow" id="workflow" height="500px"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflow = ref(null);

async function onWorkflowWebhookTriggered(message) {
    const designer = workflow.value.ej2Instances;
    try {
        const result = await designer.triggerWebhook(message);
        console.log('Run finished:', result.status);
    } catch (error) {
        console.error(error.code);
    }
}

// connection is your application's SignalR hub connection.
onMounted(() => connection.on('WorkflowWebhookTriggered', onWorkflowWebhookTriggered));
onBeforeUnmount(() => connection.off('WorkflowWebhookTriggered', onWorkflowWebhookTriggered));
</script>
```

Options API:

```html
<script>
import { WorkflowDesignerComponent } from '@syncfusion/ej2-vue-workflow-designer';

export default {
    name: 'App',
    components: {
        'ejs-workflowdesigner': WorkflowDesignerComponent
    },
    mounted: function () {
        // connection is your application's SignalR hub connection.
        connection.on('WorkflowWebhookTriggered', this.onWorkflowWebhookTriggered);
    },
    beforeDestroy: function () {
        connection.off('WorkflowWebhookTriggered', this.onWorkflowWebhookTriggered);
    },
    methods: {
        onWorkflowWebhookTriggered: async function (message) {
            const designer = this.$refs.workflow.ej2Instances;
            try {
                const result = await designer.triggerWebhook(message);
                console.log('Run finished:', result.status);
            } catch (error) {
                console.error(error.code);
            }
        }
    }
};
</script>
```

The message (`WorkflowWebhookTriggerMessage`) contains:

| Property | Description |
|---|---|
| `workflowId` | Required. `id` of the loaded workflow; guards against starting the wrong workflow. |
| `triggerId` | Required. Identifier of the Webhook Trigger step to start from. |
| `payload` | Data your backend passes for the run. Steps can read it through `$.input.response`. |
| `authenticated` | Whether your backend has verified the request. Required when the trigger's `authMode` isn't `'None'`. |

The payload becomes the response of the Webhook Trigger step. For example, the `orderId` field of the payload of a trigger with identifier `orderCreated` is read with `{{$.nodes["orderCreated"].response.orderId}}`.

## Errors

When a webhook can't start a run, the promise rejects with a `WorkflowError` whose `code` is:

| Code | Description |
|---|---|
| `WEBHOOK_INVALID_MESSAGE` | The message, its `workflowId`, or its `triggerId` is missing. |
| `WEBHOOK_IDS_REQUIRED` | The `workflowId` or `triggerId` is empty. |
| `WEBHOOK_WORKFLOW_MISMATCH` | The `workflowId` doesn't match the loaded workflow. |
| `RUN_IN_PROGRESS` | Another run is active. |
| `WEBHOOK_TRIGGER_NOT_FOUND` | No Webhook Trigger step has the given identifier. |
| `WEBHOOK_AUTH_REQUIRED` | The trigger requires authentication, and `authenticated` isn't `true`. |

> **Important:** The designer trusts the `authenticated` flag, so verify the signature or credentials on your backend before you set it. Webhooks that arrive during a run are rejected with `RUN_IN_PROGRESS`; if every event must run, queue the webhooks on your backend.
