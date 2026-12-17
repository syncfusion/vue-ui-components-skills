# Overview Reference

## Table of Contents
- [Overview](#overview)
- [Key features](#key-features)
- [Layout](#layout)
- [Step categories](#step-categories)
- [Sample browser](#sample-browser)
- [See also](#see-also)

## Overview

The Syncfusion Vue Workflow Designer (`WorkflowDesignerComponent`, `@syncfusion/ej2-vue-workflow-designer`) is a visual editor for building, validating, and running workflows in the browser. Users add steps from the step palette, connect them on the canvas, and configure each in the property panel. When a workflow runs, the execution log reports progress and result of every step, while the host application handles work only it can do, such as delivering notifications.

## Key features

- **Visual canvas:** Add, connect, select, and arrange steps; supports panning, zooming, undo/redo, and automatic layout.
- **Built-in steps:** 18 step types for triggers, data operations, branching, loops, approvals, notifications, AI, and output formatting.
- **Custom steps:** Define application-specific steps with their own fields, icon, and appearance, and run them through your application code.
- **Property panel:** Type-specific editor per step. Settings accept expressions that read data produced by earlier steps.
- **In-browser execution:** Run the whole workflow from a trigger, or execute a single step to test its settings. Execution events report every stage.
- **Host integration:** Deliver notifications, run custom steps, and inspect, change, or block outgoing API and AI requests.
- **Validation:** Detect structural and configuration problems before a run, with the affected step or connection identified.
- **Appearance customization:** Replace the content of every step with a template; assign default sizes, colors, and connector styles.
- **Programmatic editing:** Add, update, and remove steps, connections, and sticky notes from code.
- **Import and export:** Save/load workflows as JSON. Sensitive values (AI API keys, authorization headers) are removed on export.
- **AI Assist:** Generate or change a workflow from a natural-language prompt.
- **Sticky notes:** Document a workflow on the canvas with Markdown notes.
- **Localization and accessibility:** Translate all designer text, display right to left, and use keyboard shortcuts.

## Layout

Each region except the canvas can be shown, hidden, or configured. See [user-interface.md](user-interface.md).

| Region | Description |
|---|---|
| Top toolbar | Workflow commands: **Execute**, **Layout**, **Lock**, **Undo**, **Redo**, **Import**, **Export**. While a workflow runs, **Execute** is replaced by **Stop**. |
| Step palette | Lists steps users can add, grouped by category. Opens when the user adds a step; collapsed otherwise. |
| Canvas | Displays the workflow diagram. A floating canvas toolbar at the bottom provides add, sticky note, selection, pan, and zoom commands. |
| Property panel | Editor of the selected step or connection. |
| Execution log | Docked below the canvas. Lists status, input, and output of each step during a run. |
| AI Assist | Optional chat panel that generates or changes workflows from prompts. |

## Step categories

Custom step definitions appear in an additional **Custom** category.

| Category | Step types | Purpose |
|---|---|---|
| Triggers | `ManualTrigger`, `ScheduledTrigger`, `WebhookTrigger`, `FormInputTrigger` | Start a workflow run. |
| Actions | `SetVariable`, `Filter`, `Sort`, `ApiRequest` | Create, transform, and fetch data. |
| Flow | `Delay`, `Condition`, `Switch`, `Loop` | Pause a run, choose a path, or repeat steps. |
| Human | `Approve`, `Notify` | Wait for a reviewer's decision or notify people. |
| AI | `AI` | Send a prompt to an AI provider and use the answer in later steps. |
| Output | `Formatter`, `End` | Format results and end a path. |
| Custom | `Custom` | Run application-specific work through your application code. |

See [workflow-steps.md](workflow-steps.md) for the settings of each step type.

> **Note:** Workflows run in the user's browser, and API Request and AI steps make real network calls during a run. Before building a production integration, review [security.md](security.md).

## Sample browser

[Default Functionalities demo](https://ej2.syncfusion.com/javascript/demos/#/tailwind3/workflow-designer/default-functionalities.html) (JavaScript sample browser).

## See also

- [getting-started.md](getting-started.md)
- [workflow-steps.md](workflow-steps.md)
- [execution.md](execution.md)
