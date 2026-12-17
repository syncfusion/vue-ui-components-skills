# Skills and Connectors in AI AssistView

Skills and connectors replace the former prompt-editor `mentions` feature. Typing `@` in the prompt input opens the connector list, typing `/` opens the skill list, and users manage both in the **Skills & connectors** view.

## Table of Contents
- [Properties](#properties)
- [Events](#events)
- [Data Shapes](#data-shapes)
- [Usage](#usage)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `connectors` | `Connector[]` | `[]` | Tool groups the assistant can use. Shown in the `@` menu and in the Skills & connectors view. When empty, the provider's connectors are used. |
| `skills` | `Skill[]` | `[]` | Skills offered with `/` in the prompt input. |
| `mcpServers` | `McpServer[]` | `[]` | Remote MCP servers the model can use. When set, replaces the provider's `mcpServers` option. |
| `allowCustomConnectors` | `boolean` | `false` | Lets users add their own remote MCP servers in the Skills & connectors view. The provider must support MCP. |
| `composerTools` | `ComposerTool[]` | `[]` | Toggles of the prompt input `+` menu (`{ id, name, icon, description }`). Selected tool ids are sent with the prompt. |
| `promptPlaceholder` | `string` | — | Text of the empty prompt input; use it to tell users that `@` and `/` are available. |

## Events

| Event | Arguments | Fires when |
|-------|-----------|------------|
| `mentionSelect` | `cancel`, `event`, `isInteracted`, `itemData`, `name` | A skill, tool or connector is selected in the `@` / `/` menu. Set `cancel` to `true` to stop the selection. |
| `customConnectorAdd` | `connectorName`, `url`, `headers`, `status` (`connected` / `needs_auth` / `error`), `cancel` | A user adds a remote MCP server and the provider has no `connect` method. The connector is listed unless the event is canceled. |
| `promptRequest` | `prompt`, `mentions` (list of mentioned item ids), `tools`, `quote`, ... | The prompt is sent. Use `args.mentions` to add context for mentioned connectors or skills. |

## Data Shapes

- **Connector**: `id`, `name`, `description`, `status` (`connected` / `needs_auth` / `error`), `enabled`, `tools` (`ConnectorTool[]`: `id`, `description`, `effect`, `permission` `allow|ask|block`, `untrusted`, `destructive`), optional `serverUrl`, `authorization`, `defaultPermission`, `glyph`, `color`, `transport`.
- **Skill**: `id`, `name`, `description`, `instructions` (added for the model when the skill is used), optional `tools`, `sample`.
- **McpServer**: `id`, `name`, `url`, `description`, `authorization`, `headers`, `glyph`, `color`.

## Usage

```vue
<template>
  <ejs-aiassistview
    ref="aiassist"
    prompt-placeholder="Type @ for connectors or / for skills"
    :connectors="connectors"
    :skills="skills"
    :allow-custom-connectors="true"
    :mention-select="onMentionSelect"
    :prompt-request="onPromptRequest"
  />
</template>

<script setup>
import { ref } from "vue";
import { AIAssistViewComponent as EjsAiassistview } from "@syncfusion/ej2-vue-interactive-chat";

const aiassist = ref(null);

const connectors = [
  {
    id: 'crm', name: 'CRM', description: 'Customer records', status: 'connected', enabled: true,
    tools: [{ id: 'find_customer', description: 'Finds a customer', effect: 'read' }]
  }
];

const skills = [
  { id: 'summarize', name: 'Summarize', description: 'Short summary', instructions: 'Summarize the text in three bullets.' }
];

const onMentionSelect = (args) => {
  console.log('Selected:', args.itemData);
};

const onPromptRequest = (args) => {
  // args.mentions holds the ids of the mentioned connectors and skills
  aiassist.value.addPromptResponse('Mentions: ' + (args.mentions || []).join(', '));
};
</script>
```

Remote MCP servers:

```javascript
const mcpServers = [
  { id: 'docs', name: 'Docs', url: 'https://example.com/mcp', description: 'Documentation search' }
];
```

## Default Behavior

- Skills selected with `/` add their `instructions` to the prompt sent to the model.
- Each connector tool has its own permission (`default`, `allow`, `ask`, `block`) set in the Skills & connectors view; it applies before the permission mode (see [permission-modes.md](./permission-modes.md)).

## Edge Cases and Restrictions

- There is no free-form `mentions` data source; the `@` and `/` menus list `connectors` and `skills` only.
- `customConnectorAdd` fires only when the provider has no `connect` method.
- A connector `authorization` token is kept in memory only and never saved with preferences.
- With several providers, a connector marked with a `capability` is hidden while the provider of the selected model does not support it.

## Best Practices

1. Keep skill `instructions` short and specific.
2. Mark write-like tools `effect: 'write'` and destructive ones `destructive: true` so permission modes work correctly.
3. Treat `untrusted` MCP tool output as untrusted content.
