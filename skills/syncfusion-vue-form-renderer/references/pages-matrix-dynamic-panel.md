# Pages, Matrix, and Dynamic Panel

The Vue Form Renderer reads pages, matrix fields, and dynamic panels from the same JSON schema passed to `:schema`. Keep field definitions in `properties` and layout order in `layout`.

## Wizard pages

Pages are `page` nodes in `layout`. Each page can set `pageTitle` and `pageSubtitle`; its `children` contain field layout nodes that reference keys in root `properties`. Set `settings.formType` to `"wizard"` for wizard-style rendering.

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
    "validationMode": "description",
    "formType": "wizard"
  }
}
```

Keep all field definitions in root `properties`; use each page's `children` to determine which fields appear on that page. Ensure every child `propertyId` resolves to a property key.

## Matrix

A matrix field uses `type: "matrix"` and `widget: "matrix"`. Its `inputType` determines the response control, `matrixRows` contains objects with stable row `name` values and visible `label`s, and `matrixOptions` contains the choice column labels.

```json
{
  "version": "0.1.0",
  "properties": {
    "matrix": {
      "id": "matrix_1797061495342_887",
      "name": "matrix_192",
      "type": "matrix",
      "label": "Matrix",
      "widget": "matrix",
      "inputType": "radio",
      "matrixRows": [
        { "name": "row1", "label": "Row 1" },
        { "name": "row_2", "label": "Row 2" },
        { "name": "row_3", "label": "Row 3" }
      ],
      "matrixOptions": ["Column 1", "Column 2", "Column 3"]
    }
  },
  "layout": [
    { "type": "field", "propertyId": "matrix" }
  ],
  "settings": {
    "name": "Untitled Form",
    "validationMode": "description"
  }
}
```

The matrix is an ordinary field in `layout`, not a container. Keep its `propertyId` equal to the key in `properties`.

## Dynamic panel

A dynamic panel models a repeatable group of fields. Define the panel property in `properties` with `type: "array"` and `widget: "dynamicPanel"`. In `layout`, add a node with `type: "dynamicPanel"`, its property key, and `children` containing the repeated field nodes. Child field definitions remain at the root of `properties`.

```json
{
  "version": "0.1.0",
  "properties": {
    "dynamicPanel": {
      "id": "dynamicPanel_1797061528622_276",
      "name": "dynamicPanel_109",
      "type": "array",
      "label": "Dynamic Panel",
      "widget": "dynamicPanel",
      "viewType": "list"
    },
    "emailAddress": {
      "id": "textbox_1797061544335_328",
      "name": "emailAddress",
      "type": "string",
      "label": "Email Address",
      "textboxType": "email",
      "required": true,
      "widget": "textbox"
    },
    "password": {
      "id": "textbox_1797061544335_66",
      "name": "password",
      "type": "string",
      "label": "Password",
      "textboxType": "password",
      "required": true,
      "minLength": 6,
      "widget": "textbox"
    },
    "rememberMe": {
      "id": "checkbox_1797061544335_714",
      "name": "remember",
      "type": "boolean",
      "label": "Remember Me",
      "widget": "checkbox"
    }
  },
  "layout": [
    {
      "type": "dynamicPanel",
      "propertyId": "dynamicPanel",
      "children": [
        { "type": "field", "propertyId": "emailAddress" },
        { "type": "field", "propertyId": "password" },
        { "type": "field", "propertyId": "rememberMe" }
      ]
    }
  ],
  "settings": {
    "name": "Untitled Form",
    "validationMode": "description"
  }
}
```

The supplied example uses `viewType: "list"`. Keep the repeated field nodes inside the panel's `children`; do not place them as siblings in the top-level layout.

## Vue usage

Register the Vue plugin and pass the schema to the renderer. The same binding works for a single-page schema, a wizard, or a schema with matrix and dynamic panel fields.

```vue
<template>
  <ejs-formrenderer :schema="schema" :submit="onSubmit"></ejs-formrenderer>
</template>

<script>
import {
  FormRendererPlugin,
  FormRendererComponent
} from '@syncfusion/ej2-vue-form-renderer';

export default {
  name: 'App',
  provide: {
    FormRendererPlugin: [FormRendererPlugin]
  },
  components: {
    'ejs-formrenderer': FormRendererComponent
  },
  data() {
    return {
      schema: {
        version: '0.1.0',
        properties: {
          matrix: {
            id: 'matrix_satisfaction',
            name: 'satisfaction',
            type: 'matrix',
            label: 'Satisfaction',
            widget: 'matrix',
            inputType: 'radio',
            matrixRows: [{ name: 'service', label: 'Service' }],
            matrixOptions: ['Poor', 'Good', 'Excellent']
          }
        },
        layout: [{ type: 'field', propertyId: 'matrix' }],
        settings: { name: 'Feedback Form' }
      }
    };
  },
  methods: {
    onSubmit(args) {
      if (args && args.data) {
        console.log(args.data, args.isValid);
      }
    }
  }
};
</script>
```

For the full inventory of widgets and other container types, see [Form Schema](form-schema.md).
