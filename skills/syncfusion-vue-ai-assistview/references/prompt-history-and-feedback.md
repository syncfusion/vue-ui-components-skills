# Prompt History Recall, Message Queue, Answer Feedback and Smart Auto-Scroll

No dedicated UG pages exist for these; they are documented from `assist-view.md` and the source.

## Table of Contents
- [Properties](#properties)
- [Events](#events)
- [Methods](#methods)
- [Prompt History Recall](#prompt-history-recall)
- [Message Queue and Steering](#message-queue-and-steering)
- [Answer Feedback](#answer-feedback)
- [Smart Auto-Scroll](#smart-auto-scroll)
- [Usage](#usage)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `allowMessageQueue` | `boolean` | `true` | Messages sent while a response runs wait in a queue and are sent when it completes. When `false` the message stays in the input. |
| `steering` | `boolean` | `null` | Messages sent while a response runs join it at the next model turn. `null` uses the provider option (on by default). |
| `promptMaxLength` | `number` | `0` | Longest prompt in characters. `0` uses the server limit, or 32000. Longer text shows a message and Send stays disabled. |
| `enableFeedback` | `boolean` | `true` | Lets users rate responses (good / bad, with reasons). |
| `enableScrollToBottom` | `boolean` | `true` | Shows a scroll-to-bottom indicator when the user scrolls away from the latest message. |
| `autoHideMessageToolbar` | `boolean` | `true` | Toolbars of earlier messages stay hidden until hovered or focused. |

## Events

| Event | Arguments | Fires when |
|-------|-----------|------------|
| `responseFeedback` | `AssistEventArgs` (`eventName`, `payload`: `messageId`, `threadId`, `value`, `reasons`, `reasonLabels`, `comment`) | The user rates a response. |
| `messageQueued` | `AssistEventArgs` (payload `queueId`, `text`, `position`) | A message is queued. |
| `steerRequest` | `SteerRequestEventArgs` | The user sends a message to a running response (for your own back end). Without a handler such messages are queued. |
| `stopRespondingClick` | `StopRespondingEventArgs` (`event`, `prompt`, `dataIndex`) | The user stops a response. |

## Methods

`clearQueue()`, `scrollToBottom()`, `stopResponse()`, `regenerateResponse(messageId?)`, `setPromptText(text)`.

## Prompt History Recall

Users recall earlier prompts with the keyboard, like a terminal. Built in; no property.
- ↑ in an empty input shows the previous prompt; while one is shown, ↑ moves earlier when the cursor is at the start.
- ↓ with the cursor at the end moves to the next prompt; ↓ after the newest restores the draft being typed.
- Typing ends recall.

## Message Queue and Steering

Users can keep typing while the assistant responds. `allowMessageQueue` queues messages; `steering` joins them to the running response. `clearQueue()` empties the queue of the open conversation.

## Answer Feedback

With `enableFeedback`, each response has good/bad actions; a bad rating asks for reasons (not factually correct, didn't follow instructions, wrong tool used, too long, formatting issue) and an optional comment. `responseFeedback` reports the result.

## Smart Auto-Scroll

A new prompt is anchored at the top of the viewport, and the view follows the streaming answer only while the user stays at the end. Scrolling up stops following; a jump button (and Ctrl+↓) returns to the bottom. Programmatic scrolls never change follow mode. `enableScrollToBottom` shows or hides the jump button; call `scrollToBottom()` from code.

## Usage

```vue
<ejs-aiassistview
  :enable-feedback="true"
  :enable-scroll-to-bottom="true"
  :allow-message-queue="true"
  :prompt-max-length="2000"
  :response-feedback="onFeedback"
  :message-queued="onQueued"
/>
```

```javascript
const onFeedback = (args) => console.log(args.payload.value, args.payload.reasons, args.payload.comment);
```

## Edge Cases and Restrictions

- Recall and the follow behavior have no property (built in).
- With `allowMessageQueue = false` a message sent during a response is not queued.
- `steerRequest` is meant for your own back end.

## Best Practices

1. Store `responseFeedback` payloads to improve prompts.
2. Set `promptMaxLength` to match your back-end limit.

See also [advanced-features.md](./advanced-features.md), [streaming-responses.md](./streaming-responses.md).
