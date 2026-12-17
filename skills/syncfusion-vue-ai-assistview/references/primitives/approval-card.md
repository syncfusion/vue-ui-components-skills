# Approval Card Primitive

`ApprovalCardPrimitive` asks the user to approve, reject or always-allow an action, with preview, affected items, editable fields and diffs. The application owns `state` and `resolution`.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `title` / `subtitle` / `reason` | `string` | `''` | Header and reason text. |
| `risk` | `RiskLevel` | `null` | `Low`, `Medium`, `High`, `Critical`. |
| `maxVisibleItems` | `number` | `5` | Affected items shown. |
| `args` | `object` | `null` | Action arguments. |
| `editMode` | `ApprovalEditMode` | `Json` | Editing style. |
| `state` | `ApprovalCardState` | `Pending` | `Pending`, `Approved`, `Rejected`, `Expired`, `Cancelled`. |
| `busy` | `boolean` | `false` | Disables actions. |
| `allowAlwaysAllow` | `boolean` | `false` | Shows Always allow. |
| `requireRejectReason` | `boolean` | `false` | Reason needed to reject. |
| `expiresAt` | `number` | `null` | Expiry time. |
| `approveText`, `rejectText`, `alwaysAllowText` | `string` | `''` | Labels. |
| `resolvedText` | `{ [state: string]: string }` | `null` | Text once resolved. |
| `redactionSettings` | `RedactionSettings` | `null` | Redaction. |
| `showReason`, `showAffectedItems`, `showPreview`, `showResolution` | `boolean` | `true` | Sections. |
| `iconCss`, `editIconCss`, `itemIconCss`, `stateIconCss` | `string` / map | — | Icons. |

Collections: `preview` (`type` `None|Json|Command|Text|Fields|Diff`, default `Json`; `command`, `text`, `bodyKey`), `affectedItems` (`id`, `label`, `description`, `iconCss`, `url`), `fields` (`label`, `key`, `value`), `files` (`itemId`, `path`, `before`, `after`), `editableFields` (`key`, `label`, `type` default `Text`, `required`, `pattern`, `placeholder`), `resolution` (`decision`, `by`, `at`, `reason`, `edited`).

Templates: `headerTemplate`, `affectedItemTemplate`, `previewTemplate`, `editTemplate`, `resolvedTemplate`, `footerTemplate`.

## Events

`created`, `decision` (`args.decision`: `Approve`, `Reject`, `AlwaysAllow`; `reason`, `edited`), `edit`, `expire`.

## Methods

`approve()`, `reject(reason?)`, `alwaysAllow()`, `startEdit()`, `cancelEdit()`, `destroy()`.

## Usage

```vue
<template>
  <div ref="host"></div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { ApprovalCardPrimitive } from '@syncfusion/ej2-vue-interactive-chat';

const host = ref(null);
let card = null;

onMounted(() => {
  card = new ApprovalCardPrimitive({
    title: 'Send email',
    risk: 'Medium',
    affectedItems: [{ id: 'ana', label: 'ana@contoso.com', description: 'Recipient' }],
    args: { to: 'ana@contoso.com', subject: 'Your refund' },
    preview: { type: 'Fields', fields: [{ label: 'To', key: 'to' }, { label: 'Subject', key: 'subject' }] },
    editableFields: [{ key: 'subject', label: 'Subject', required: true }],
    decision: (args) => {
      card.setProperties({
        state: args.decision === 'Reject' ? 'Rejected' : 'Approved',
        resolution: { decision: args.decision, by: 'Ana', at: Date.now() }
      });
    }
  }, host.value);
});

onBeforeUnmount(() => card.destroy());
</script>

<style>
@import '@syncfusion/ej2-tailwind3-theme/styles/primitives/index.css';
</style>
```

## Default Behavior, Edge Cases, Best Practices

- Starts `Pending` with Approve and Reject. The control does not set `state`; update it in `decision`.
- Validate edited values on your server. Use a `Diff` preview for file changes; set `busy` while saving.

Back to [SKILL.md](../../SKILL.md).
