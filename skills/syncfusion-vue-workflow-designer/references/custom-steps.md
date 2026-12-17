# Custom Steps Reference

## Table of Contents
- [Overview](#overview)
- [Define a custom step](#define-a-custom-step)
- [Fields](#fields)
- [Run a custom step](#run-a-custom-step)
- [Limitations](#limitations)
- [See also](#see-also)

## Overview

Custom steps add application-specific work to the step palette (e.g. checking a credit score, creating a record in an internal system). Each definition has its own label, icon, and fields, so users configure it in the property panel like a built-in step. When a custom step runs, the designer triggers `customStepRequested`; your application performs the work and returns the result.

## Define a custom step

Add definitions to the `customSteps` property of `stepPaletteSettings`. Each appears in the **Custom** category of the step palette. The category is hidden when no definition is provided.

```vue
<template>
    <div id="app">
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            height="640px"
            :stepPaletteSettings="stepPaletteSettings"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const stepPaletteSettings = {
    customSteps: [{
            id: 'check-credit-score',
            label: 'Check Credit Score',
            description: 'Looks up the credit score of an applicant.',
            appearance: { iconCss: 'e-icons e-check' },
            fields: [
                { key: 'applicant', label: 'Applicant', type: 'TextBox', required: true },
                { key: 'bureau', label: 'Credit bureau', type: 'DropDownList', defaultValue: 'experian',
                    options: [{ text: 'Experian', value: 'experian' }, { text: 'Equifax', value: 'equifax' }] },
                { key: 'minimumScore', label: 'Minimum score', type: 'NumericTextBox', defaultValue: 650,
                    validation: { min: 300, max: 850 } }
            ]
        }]
};
</script>
```

Options API: return `stepPaletteSettings` from `data` and register `components: { 'ejs-workflowdesigner': WorkflowDesignerComponent }`.

`WorkflowCustomStepDefinition` properties:

| Property | Type | Default | Description |
|---|---|---|---|
| `id` | `string` | `''` | Stable identifier. Must be unique within `customSteps`; stored in the `customStepId` of every step created from it, so don't change it after workflows are saved. |
| `label` | `string` | `''` | Label shown in the step palette and used as the default label of new steps. |
| `description` | `string` | `''` | Short description, shown as the tooltip in the step palette. |
| `fields` | `WorkflowCustomFieldDefinition[]` | `[]` | Fields users fill in the property panel. |
| `size` | `WorkflowSize` | `{}` | `width` and `height` of new steps. Default step size when not set. |
| `appearance` | `WorkflowStepAppearance` | `{}` | Colors and icon of new steps. Set `appearance.iconCss` to the CSS class of the icon (e.g. a Syncfusion icon class); shown in the palette and on new steps. See [appearance.md](appearance.md#appearance-properties). |

## Fields

Each field (`WorkflowCustomFieldDefinition`) defines one setting. The user's value is stored in the step's `props` under the field's `key`.

| Property | Type | Default | Description |
|---|---|---|---|
| `key` | `string` | `''` | Name under which the value is stored in `props`. Unique within the definition. |
| `label` | `string` | `''` | Label shown above the field in the property panel. |
| `type` | `WorkflowCustomFieldType` | `'TextBox'` | Input displayed for the field. |
| `defaultValue` | `any` | `null` | Value when a step is created. |
| `required` | `boolean` | `false` | Whether the user must provide a value. |
| `disabled` | `boolean` | `false` | Whether the field is disabled (dimmed, can't be focused or changed). |
| `placeholder` | `string` | `''` | Hint text shown when empty. |
| `description` | `string` | `''` | Help text shown with the field, e.g. expected format. |
| `options` | `WorkflowCustomFieldOption[]` | `[]` | Choices of a `DropDownList` or `RadioButton` field, each with `text` and `value`. |
| `validation` | `WorkflowCustomFieldValidation` | `{}` | Rules: `minLength` and `maxLength` for text, `min` and `max` for numbers, and a regular expression `regex`. |

Field types:

| Type | Description |
|---|---|
| `'TextBox'` | Single-line text input. |
| `'TextArea'` | Multiline text input, suited to longer text such as a message. |
| `'NumericTextBox'` | Numeric input with optional `min` and `max` limits. |
| `'DropDownList'` | List from which the user selects one option. |
| `'DatePicker'` | Date input. |
| `'DateTimePicker'` | Date and time input. |
| `'CheckBox'` | Check box for a `true` or `false` value. |
| `'RadioButton'` | Radio button group; user selects one option. |

> **Note:** `validation` rules are checked in the property panel and by `validateWorkflow`. Invalid custom field values also prevent the step from running.

## Run a custom step

When a step created from a definition runs, `customStepRequested` is triggered. Identify the definition with `args.step.customStepId`, read field values from `args.step.props`, then call `args.complete` with the result or `args.fail` with an error. The value passed to `complete` becomes the step's response, so later steps can read it with expressions.

```vue
<template>
    <div id="app">
        <button type="button" @click="runWorkflow">Run workflow</button>
        <ejs-workflowdesigner ref="workflow"
            id="workflow"
            width="100%"
            height="600px"
            :stepPaletteSettings="stepPaletteSettings"
            :customStepRequested="onCustomStepRequested"
            :created="onCreated"></ejs-workflowdesigner>
    </div>
</template>

<script setup>
import { ref } from 'vue';
import { WorkflowDesignerComponent as EjsWorkflowdesigner } from '@syncfusion/ej2-vue-workflow-designer';

const workflowDefinition = {
    schemaVersion: '1.0', id: 'credit-workflow', name: 'Credit check',
    workflowSteps: [
        { id: 'start', stepType: 'ManualTrigger', label: 'Start', position: { x: 120, y: 200 } },
        { id: 'credit', stepType: 'Custom', customStepId: 'check-credit-score', label: 'Check Credit Score', position: { x: 380, y: 200 }, props: { applicant: 'Jane Doe', bureau: 'experian', minimumScore: 650 } },
        { id: 'end', stepType: 'End', label: 'End', position: { x: 640, y: 200 } }
    ],
    workflowConnections: [
        { id: 'c1', sourceStepId: 'start', targetStepId: 'credit' },
        { id: 'c2', sourceStepId: 'credit', targetStepId: 'end' }
    ]
};

const stepPaletteSettings = {
    customSteps: [{
            id: 'check-credit-score',
            label: 'Check Credit Score',
            description: 'Looks up the credit score of an applicant.',
            appearance: { iconCss: 'e-icons e-check' },
            fields: [
                { key: 'applicant', label: 'Applicant', type: 'TextBox', required: true },
                { key: 'bureau', label: 'Credit bureau', type: 'DropDownList', defaultValue: 'experian',
                    options: [{ text: 'Experian', value: 'experian' }, { text: 'Equifax', value: 'equifax' }] },
                { key: 'minimumScore', label: 'Minimum score', type: 'NumericTextBox', defaultValue: 650,
                    validation: { min: 300, max: 850 } }
            ]
        }]
};

const workflow = ref(null);

function onCreated() {
    const designer = workflow.value.ej2Instances;
    designer.loadWorkflow(workflowDefinition).catch((error) => {
        console.error(error.code, error.message);
    });
}

function onCustomStepRequested(args) {
    if (args.step.customStepId !== 'check-credit-score') {
        args.fail(new Error('Unknown custom step: ' + args.step.customStepId));
        return;
    }
    const props = args.step.props;
    // '/api/credit-score' stands for your application's endpoint.
    fetch('/api/credit-score?applicant=' + encodeURIComponent(String(props.applicant)), { signal: args.signal })
        .then((response) => response.json())
        .then((data) => args.complete({ score: data.score, passed: data.score >= Number(props.minimumScore) }))
        .catch((error) => args.fail(error));
}

function runWorkflow() {
    const designer = workflow.value.ej2Instances;
    designer.runWorkflow();
}
</script>
```

> **Note:** `args.step.props` contains the configured field values with expressions resolved before the event is raised.

## Limitations

- **Sensitive values:** Field values are saved and exported as entered. Don't use custom step fields for secrets such as tokens; resolve secrets in your handler instead.

## See also

- [host-integration.md](host-integration.md)
- [appearance.md](appearance.md)
- [workflow-steps.md](workflow-steps.md)
