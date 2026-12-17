# AI Assist Reference (Vue)

## Table of Contents
- [Overview](#overview)
- [Configure AI Assist](#configure-ai-assist)
- [Server mode](#server-mode)
- [Direct mode](#direct-mode)
- [AI Assist events](#ai-assist-events)
- [See also](#see-also)

## Overview

AI Assist generates a workflow, or changes the current one, from a natural-language prompt typed in the AI Assist panel, such as "Send a Slack message when a new order arrives". It is disabled by default; set `aiAssistSettings.enabled` to `true` to display its panel.

## Configure AI Assist

Use the `aiAssistSettings` property.

| Property | Type | Default | Description |
|---|---|---|---|
| `enabled` | `boolean` | `false` | Specifies whether AI Assist is available. When `false`, the AI Assist button isn't displayed and no AI Assist requests are made. |
| `promptSuggestions` | `string[]` | `null` | Specifies example prompts displayed in the panel, which help users write their first request. |
| `server.url` | `string` | `''` | Specifies your backend endpoint, which AI Assist posts its requests to in Server mode. |
| `direct.provider` | `WorkflowAIAssistProvider` | `null` | Specifies the AI provider used in Direct mode: `'Gemini'`, `'OpenAI'`, or `'Claude'`. |
| `direct.model` | `string` | `''` | Specifies the model name used in Direct mode. |
| `direct.apiKey` | `string` | `''` | Specifies the provider key used in Direct mode. It's exposed to everyone who uses the page. |

Users can also change these settings with the settings button in the AI Assist panel.

The mode depends on the `aiConnectionMode` property of `executionSettings`:

| `aiConnectionMode` | Description |
|---|---|
| `'Server'` (default) | The designer posts each request to your backend at `server.url`. Your backend calls the AI provider and keeps the API key. Use this mode in production. |
| `'Direct'` | The browser calls the provider set in `direct`. Use this mode for development only. |

## Server mode

The designer posts each request to your backend. Use the `beforeRequestSend` event to add your authentication header.

```html
<template>
    <div id="app">
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            height="500px"
            :aiAssistSettings="aiAssistSettings"
            :beforeRequestSend="onBeforeRequestSend"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const aiAssistSettings = {
    enabled: true,
    server: { url: 'https://api.mycompany.com/workflow-ai' },
    promptSuggestions: ['Send a Slack message when a new order arrives']
};

function onBeforeRequestSend(args) {
    if (args.requestType === 'AIAssist') {
        // getUserToken stands for your application's sign-in code.
        args.request.headers = [{ key: 'Authorization', value: 'Bearer ' + getUserToken() }];
    }
}
</script>
```

Options API variant: register `components: { 'ejs-workflowdesigner': WorkflowDesignerComponent }`, return `aiAssistSettings` from `data()`, and put `onBeforeRequestSend` in `methods`.

Your endpoint receives a JSON request and returns a JSON response.

Request:

```json
{
  "promptQuery": "System: ...\n\nUser: ...",
  "responseFormat": "JSON",
  "desiredFields": [],
  "memoryMessages": []
}
```

Response:

```json
{
  "text": "...",
  "content": {},
  "provider": "OpenAI",
  "model": "gpt-4o"
}
```

* `promptQuery` holds the system instructions and the user's prompt. `responseFormat` is `'Text'`, `'JSON'`, or `'Markdown'`. `memoryMessages` holds earlier messages of the conversation, each with a `role` and `content`.
* Return the structured answer in `content`, the text answer in `text`, or both. `provider` and `model` are optional and are displayed in the designer.
* On failure, return a non-2xx status with `{ "error": "message" }`.

> **Note:** AI steps with a **Server URL** post the same request format to their own endpoint, so one backend can serve both AI steps and AI Assist.

## Direct mode

The browser calls the AI provider itself. Set `executionSettings.aiConnectionMode` to `'Direct'` and configure `aiAssistSettings.direct`.

```html
<template>
    <ejs-workflowdesigner id="workflow"
        height="500px"
        :executionSettings="executionSettings"
        :aiAssistSettings="aiAssistSettings"></ejs-workflowdesigner>
</template>

<script setup>
const executionSettings = { aiConnectionMode: 'Direct' };
const aiAssistSettings = {
    enabled: true,
    direct: { provider: 'Gemini', model: 'gemini-2.5-flash', apiKey: 'YOUR_DEVELOPMENT_KEY' }
};
</script>
```

Options API variant: return `executionSettings` and `aiAssistSettings` from `data()`.

> **Warning:** A key used in Direct mode is exposed to everyone who uses the page. Use Direct mode only for development, and Server mode in production. Many providers also block direct browser calls through CORS.

## AI Assist events

| Event | Description |
|---|---|
| `aiAssistCompleted` | Triggers after AI Assist generates a workflow, validates it, and applies it to the canvas. Its `workflow` argument contains the applied workflow, for example to save it or to show a confirmation. |
| `aiAssistFailed` | Triggers when an AI Assist request fails and won't be retried. Its `error` argument describes the failure, and the current workflow is left unchanged. |

```html
<template>
    <div id="app">
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            height="500px"
            :aiAssistSettings="aiAssistSettings"
            :aiAssistCompleted="onAIAssistCompleted"
            :aiAssistFailed="onAIAssistFailed"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const aiAssistSettings = { enabled: true, server: { url: 'https://api.mycompany.com/workflow-ai' } };

function onAIAssistCompleted(args) {
    console.log('Generated workflow with', args.workflow.workflowSteps.length, 'steps');
}

function onAIAssistFailed(args) {
    console.error('AI Assist failed:', args.error);
}
</script>
```

## See also

* [Intercept requests](host-integration.md#intercept-requests)
* [Security considerations](security.md)
