# Conversation History, Storage and Split View (Multiple Chats)

The history panel lists earlier conversations so users can start a new chat, return to one or search. Split view opens several conversations side by side.

## Table of Contents
- [Properties](#properties)
- [conversationStorage](#conversationstorage)
- [Events](#events)
- [Methods](#methods)
- [Usage](#usage)
- [Split View](#split-view)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `showConversationHistory` | `boolean` | `false` | Shows the conversation history panel. |
| `conversationHistory` | `ConversationModel[]` | `[]` | Earlier conversations shown in the panel (`id`, `title`, `time`, `isPinned`, `isArchived`). |
| `activeConversationId` | `string` | `''` | `id` of the open conversation; updated when the user opens another. |
| `persistenceAdapter` | `PersistenceAdapter` | `null` | Your own storage (IndexedDB, server): `loadThreads`, `saveThread`, `deleteThread`, `deleteAll`, `loadPreferences`, `savePreferences`, `loadDraft`, `saveDraft`. When set, `conversationStorage` is ignored. Temporary chats are never passed to it. |
| `allowConversationExport` | `boolean` | `true` | Allows exporting a conversation as Markdown or JSON from the header. |
| `allowTemporaryChat` | `boolean` | `true` | Lets users start a temporary conversation that is not saved. |
| `allowConversationBranching` | `boolean` | `true` | Lets users branch a conversation ("Branch in new chat") and list its branches. |
| `activeView` | `number` | `0` | Index of the shown view. |

## conversationStorage

`conversationStorage` (`ConversationStorage | string`, default `Auto`) sets where conversations are kept.

| Value | Description |
|---|---|
| `Memory` | Cleared when the page reloads. |
| `LocalStorage` | Kept in this browser. |
| `Auto` | Uses `LocalStorage` (default). |

## Events

| Event | Arguments | Fires when |
|-------|-----------|------------|
| `conversationChanged` | `action`, `conversationId`, `title`, `isPinned`, `isArchived` | A conversation is created, selected, deleted, renamed, pinned or archived. |
| `conversationSave` | `ConversationEventArgs` | A conversation is stored (after each prompt/answer, rename, pin, archive, undo of a delete). |
| `conversationsCleared` | `Object` | All conversations are cleared. |
| `conversationForked` | `ConversationEventArgs` | A conversation is branched. |
| `viewChange` | `activeView`, `previousActiveView`, `view` | Another view is shown (history selection, new chat, `activeView` change). |

## Methods

`createConversation()` (returns id), `selectConversation(id)`, `deleteConversation(id)` (returns boolean), `deleteAllConversations()`, `exportConversation(format)` (returns string), `forkConversation(messageId?)` (returns id), `getBranches()`, `openBranchList()`, `getMessages()`.

## Usage

```vue
<template>
  <ejs-aiassistview
    ref="aiassist"
    :show-conversation-history="true"
    conversation-storage="LocalStorage"
    :conversation-changed="onConversationChanged"
    :prompt-request="onPromptRequest"
  />
</template>

<script setup>
import { ref } from "vue";
import { AIAssistViewComponent as EjsAiassistview } from "@syncfusion/ej2-vue-interactive-chat";

const aiassist = ref(null);
const onConversationChanged = (args) => console.log(args.action, args.conversationId);
const onPromptRequest = (args) => aiassist.value.addPromptResponse('Echo: ' + args.prompt);
</script>
```

## Split View

Split view arranges several open conversations in panes so they can be compared. A single conversation uses the normal layout; the split grid appears when a second pane is opened. Users drag a conversation from the history panel onto the chat area; each pane has its own prompt input and responses. Up to six panes are supported, built in and not configurable by a property. Track changes through `viewChange` and `conversationChanged`.

## Default Behavior

History panel hidden; conversations stored with `Auto` (LocalStorage).

## Edge Cases and Restrictions

- The six-pane limit and drag-to-open gesture have no API; the UG states this.
- `Memory` storage loses conversations on reload.
- With `persistenceAdapter`, `conversationStorage` is ignored.

## Best Practices

1. Use `persistenceAdapter` for server-side history and privacy requirements.
2. Use temporary chats for sensitive prompts.

See also [budgets-and-usage.md](./budgets-and-usage.md), [primitives/conversation-manager.md](./primitives/conversation-manager.md), [views-and-navigation.md](./views-and-navigation.md).
