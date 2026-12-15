# Interactive Design Features

Use this reference when a Form Builder request involves AI-assisted authoring, editing text directly on the canvas, page-based forms, design toolbar placement, or importing a complete schema.

## AI Assistant

The AI Assistant is an optional injectable feature for natural-language form creation and refinement. Inject `AIAssistance` and enable it with `aiAssistantSettings.enable`. The Vue application must connect the prompt event to its own AI service; the component does not supply that service.

```vue
<template>
  <ejs-formbuilder
    ref="formObj"
    :aiAssistantSettings="aiAssistantSettings"
    @aiAssistantPromptRequest="onPromptRequest">
  </ejs-formbuilder>
</template>

<script setup lang="ts">
import { provide, ref } from 'vue';
import {
  AIAssistance,
  AIAssistantPromptRequestArgs,
  FormBuilder
} from '@syncfusion/ej2-form-builder';
import type { FieldDataType } from '@syncfusion/ej2-form-renderer';
import {
  FormBuilderComponent as EjsFormbuilder,
  FormBuilderPlugin,
  type FormBuilderComponent
} from '@syncfusion/ej2-vue-form-builder';

FormBuilder.Inject(AIAssistance);
provide('FormBuilderPlugin', [FormBuilderPlugin]);

const formObj = ref<FormBuilderComponent | null>(null);
const aiAssistantSettings = {
  enable: true,
  placeholder: 'Describe the form to create',
  promptSuggestions: [
    'Create an employee registration form',
    'Add contact details and consent fields'
  ]
};

declare function generateFormSchema(prompt: string): Promise<Record<string, unknown>>;
declare function generatePreviewData(prompt: string): Promise<Record<string, FieldDataType>>;

async function onPromptRequest(args: AIAssistantPromptRequestArgs): Promise<void> {
  const builder = formObj.value;

  if (!builder) {
    throw new Error('The Form Builder component is not available.');
  }

  if (args.source === 'build') {
    const schema = await generateFormSchema(args.prompt);
    builder.setSchema(schema);
    builder.addAIPromptResponse('The form is updated.', true, true);
  } else {
    const data = await generatePreviewData(args.prompt);
    builder.setPreviewFormData(data);
    builder.addAIPromptResponse('The form is filled.', true, true);
  }
}
</script>
```

`generateFormSchema` and `generatePreviewData` are application-owned functions; implement them to call your AI service and return the result expected by the selected source. The event arguments include `prompt`, the underlying `request`, and `source` (`build` or `preview`). Build requests should return a form schema; preview requests should return preview form data. Use `addAIPromptResponse` to send a response into the assistant, with optional flags to mark the final update and close the dialog.

`aiAssistantSettings` also supports `prompts` (predefined prompt/response pairs), `bannerTemplate`, `headerToolbarSettings`, `promptToolbarSettings`, `responseToolbarSettings`, and `stopRespondingClick`. Configure these only when the requested assistant experience needs them.

## Inline editing

Inline editing lets authors change supported canvas text without opening the property panel. It can edit field labels and descriptions as well as other supported text such as titles and options. The feature is disabled by default; inject `InlineEditing` and set `enableInlineEditing` to `true`.

```vue
<template>
  <ejs-formbuilder :enableInlineEditing="true"></ejs-formbuilder>
</template>

<script setup>
import { provide } from 'vue';
import { FormBuilder, InlineEditing } from '@syncfusion/ej2-form-builder';
import {
  FormBuilderComponent as EjsFormbuilder,
  FormBuilderPlugin
} from '@syncfusion/ej2-vue-form-builder';

FormBuilder.Inject(InlineEditing);
provide('FormBuilderPlugin', [FormBuilderPlugin]);
</script>
```

Use the property panel when the requested change is not an inline-editable text value or requires configuring a field property beyond its displayed text.

## Paging and wizard forms

Paging divides a long form into ordered steps. Use the design toolbar's **Add page** action to convert a single-page form to page layout or add another page. Each page can contain field nodes and supported layout nodes; drag fields between pages to reorganize them. Authors can navigate directly to a page and collapse or expand page contents from the toolbar.

In the schema, each page is a `page` node in `layout`, with its children referencing field keys from `properties`. A wizard form has `settings.formType: "wizard"`. Page title and subtitle are stored on the page node.

Wizard-specific settings control the progress indicator and post-submission experience:

- `showProgressbar: true` displays a progress bar for a multi-page wizard. Set `progressbarPosition` to `Top` or `Bottom`.
- `showThankYouPage: true` displays a completion page after successful submission. Use `thankYouPageContent` to customize its HTML content.
- `showRestartButton: true` enables a restart button on the completion page. `restartButton` is an array of button options; each option can set `label`, `type`, `style`, `iconCss`, `iconPosition`, and `disabled`.

These settings belong under the root `settings` object, not on individual page nodes. The schema below includes page-specific options and a customized restart button; validation feedback settings are documented separately above.

```json
{
  "version": "0.1.0",
  "properties": {
    "textBox": {
      "id": "textbox_1797061463235_282",
      "name": "textbox_207",
      "type": "string",
      "label": "Text Box",
      "widget": "textbox"
    },
    "textBox_535": {
      "id": "textbox_1797061465371_535",
      "name": "textbox_103",
      "type": "string",
      "label": "Text Box",
      "widget": "textbox"
    }
  },
  "layout": [
    {
      "type": "page",
      "id": "page_1797061460743_317",
      "name": "page_409",
      "pageTitle": "Page 1",
      "pageSubtitle": "",
      "children": [
        { "type": "field", "propertyId": "textBox" }
      ]
    },
    {
      "type": "page",
      "id": "page_1797061460743_468",
      "name": "page_874",
      "pageTitle": "Page 2",
      "pageSubtitle": "",
      "children": [
        { "type": "field", "propertyId": "textBox_535" }
      ]
    }
  ],
  "settings": {
    "name": "Untitled Form",
    "formType": "wizard",
    "showProgressbar": true,
    "progressbarPosition": "Bottom",
    "showThankYouPage": true,
    "showRestartButton": true,
    "restartButton": [
      {
        "label": "Restart form",
        "style": "success",
        "iconCss": "",
        "iconPosition": "Left",
        "disabled": false
      }
    ]
  }
}
```

Keep the field definitions in `properties`; do not move them into the page node. Every page child field's `propertyId` must match a key in `properties`. For matrix and dynamic panel schema patterns, see [Matrix and Dynamic Panel](matrix-and-dynamic-panel.md).

## Design toolbar positioning

Use `designToolbarSettings` to position the design toolbar within the canvas. `position` accepts `TopCenter`, `BottomCenter`, `TopLeft`, `TopRight`, `BottomLeft`, or `BottomRight`; `orientation` accepts `Horizontal` or `Vertical`.

```vue
<template>
  <ejs-formbuilder :designToolbarSettings="designToolbarSettings"></ejs-formbuilder>
</template>

<script setup>
import { provide } from 'vue';
import {
  FormBuilderComponent as EjsFormbuilder,
  FormBuilderPlugin
} from '@syncfusion/ej2-vue-form-builder';

provide('FormBuilderPlugin', [FormBuilderPlugin]);

const designToolbarSettings = {
  orientation: 'Vertical',
  position: 'TopRight'
};
</script>
```

The default placement is horizontal at `BottomCenter`. Use the position and orientation that fit the requested canvas layout; do not treat toolbar placement as a change to the form schema.
For a vertical toolbar, choose a corner position (`TopLeft`, `TopRight`, `BottomLeft`, or `BottomRight`); `TopCenter` and `BottomCenter` are horizontal positions.

## Import a complete schema

Import loads an existing complete form definition into the designer so it can be continued or modified. A schema includes its `properties`, `layout`, and optional `settings`; preserve nested layout nodes and their references when importing or generating one. The import action validates JSON/schema before applying it, so invalid input is rejected without replacing the current form.

Authors can import through the builder's schema import action. File upload is disabled by default; bind `:enableFileUploadImport="true"` to enable it. Applications can also initialize or replace the builder schema through the `:schema` prop:

```vue
<template>
  <ejs-formbuilder
    :enableFileUploadImport="true"
    :schema="existingFormSchema">
  </ejs-formbuilder>
</template>
```

`existingFormSchema` should be the full schema object, not just a field or partial layout. For field and container schema structure, see [Form Schema](form-schema.md); for matrix and dynamic panel examples, see [Matrix and Dynamic Panel](matrix-and-dynamic-panel.md).
