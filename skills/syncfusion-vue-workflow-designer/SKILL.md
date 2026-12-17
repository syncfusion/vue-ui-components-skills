---
name: syncfusion-vue-workflow-designer
description: "Build, run, and customize visual workflows in Vue using the Syncfusion Workflow Designer (WorkflowDesignerComponent, ejs-workflowdesigner). Trigger for requests involving Vue setup, loading workflow JSON, built-in and custom steps (triggers, API request, condition, loop, approve, AI), connections and ports, expressions, validation, in-browser execution and execution events, host integration (notify, custom execution, request interception), import and export, AI Assist, step templates, appearance, localization, and accessibility."
metadata:
  author: "Syncfusion Inc"
  version: "34.1.29"
  category: "Data Visualization"
---

# Implementing Syncfusion Vue Workflow Designer

The Syncfusion Vue Workflow Designer (`WorkflowDesignerComponent`, tag `ejs-workflowdesigner`) is a visual editor for building, validating, and running workflows in the browser. Users add steps from a step palette, connect them on a canvas, configure them in a property panel, and run them while an execution log reports each step.

## When to Use This Skill

Use this skill when you need to:
- Add a Workflow Designer to a Vue application and load a workflow from JSON
- Configure steps (triggers, API requests, conditions, loops, approvals, AI, formatters) and connect them
- Read data from earlier steps with expressions
- Run a workflow or a single step, and react to execution events
- Define custom steps and run them from application code
- Validate, import, export, and programmatically edit workflows
- Customize the toolbar, step palette, property panel, templates, and appearance
- Generate or change workflows with AI Assist
- Localize the designer, use right-to-left display, or support keyboard access

Use only the reference files; if a feature is not documented there, say it is not documented instead of guessing.

## Documentation and Navigation Guide

Always read `references/getting-started.md` first, then only the references that match the request.

| Topic | Reference |
|-------|-----------|
| Features, layout, step categories | [references/overview.md](references/overview.md) |
| Install, theme, first component, load and run | [references/getting-started.md](references/getting-started.md) |
| Toolbars, step palette, property panel, execution log, size, RTL | [references/user-interface.md](references/user-interface.md) |
| Step properties, ids, and settings of every built-in step | [references/workflow-steps.md](references/workflow-steps.md) |
| Connections, ports, branches | [references/connections.md](references/connections.md) |
| Default sizes, colors, connector styles, state appearance | [references/appearance.md](references/appearance.md) |
| Custom step definitions and their execution | [references/custom-steps.md](references/custom-steps.md) |
| Replace step content with templates | [references/step-templates.md](references/step-templates.md) |
| Running workflows, single-step runs, execution events | [references/execution.md](references/execution.md) |
| `{{ }}` expressions and the variable picker | [references/expressions.md](references/expressions.md) |
| `validateWorkflow` and validation codes | [references/validation.md](references/validation.md) |
| Add, update, remove steps, connections, sticky notes from code | [references/update-workflow.md](references/update-workflow.md) |
| Save, load, import, export JSON | [references/import-export.md](references/import-export.md) |
| Notify, custom execution, request interception | [references/host-integration.md](references/host-integration.md) |
| Webhook trigger and `triggerWebhook` | [references/webhook-trigger.md](references/webhook-trigger.md) |
| AI Assist panel | [references/ai-assist.md](references/ai-assist.md) |
| Security considerations | [references/security.md](references/security.md) |
| Localization and RTL | [references/localization.md](references/localization.md) |
| Keyboard shortcuts and accessibility | [references/accessibility.md](references/accessibility.md) |

## Quick Start

```bash
npm install @syncfusion/ej2-vue-workflow-designer @syncfusion/ej2-tailwind3-theme --save
```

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

Load a workflow with the `loadWorkflow` method (workflow JSON with `schemaVersion: '1.0'`, `workflowSteps`, `workflowConnections`); see [references/getting-started.md](references/getting-started.md). The page also shows the Options API variant.

## Common Patterns

- Get the instance through a template `ref` and its `ej2Instances` property, then call methods such as `loadWorkflow`, `runWorkflow`, `validateWorkflow`, `saveWorkflow`.
- Call `destroy()` (after `saveWorkflow()` if the workflow must be kept) when the designer is no longer needed.
- Treat API Request and AI steps as real network calls made from the user's browser; read [references/security.md](references/security.md) before production use.

## Generation checklist

- Form choice field `options` are `{ label, value }` (not strings, not `{ text, value }`; only custom step fields use `text`).
- Match `valueType` to the real field type; write numbers as numbers (`value: 5`, not `'5'`).
- `DropDown` returns a string and `CheckBoxes` an array of strings; use `valueType: 'String'` or `'Array'` (`ArrayContains`) for them, or a `Number` field for numeric comparison.
- Connect Condition ports `true` and `false` (Approve: `approved` and `declined`).
- Call `validateWorkflow()` before running; condition type errors (`CONDITION_TYPE_MISMATCH`, `CONDITION_INVALID_VALUE`) appear only at run time.
- Details: [references/workflow-steps.md](references/workflow-steps.md).

## Next Steps

1. Read the getting started guide
2. Learn the steps and connections
3. Add expressions, validation, and execution
4. Customize the UI, appearance, and templates as needed
