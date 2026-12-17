# Getting Started with Vue Emoji Picker

## Table of Contents

- [Prerequisites](#prerequisites)
- [Set up a Vue 3 project](#set-up-a-vue-3-project)
- [Install the package](#install-the-package)
- [Add the theme](#add-the-theme)
- [Add the component](#add-the-component)
- [Run the application](#run-the-application)
- [Vue 2 setup](#vue-2-setup)

---

## Prerequisites

Check the [system requirements for Syncfusion Vue UI components](https://ej2.syncfusion.com/vue/documentation/system-requirements) before you start.

---

## Set up a Vue 3 project

Create a Vue 3 project with Vite. Use the `vue-ts` template for TypeScript:

```bash
npm create vite@latest my-app -- --template vue-ts
```

When the CLI asks for the linter, select **Default ([Vue 3] babel, eslint)**. Select **No** for **Install with npm and start now?**. The Syncfusion packages are installed in the next steps.

Go to the project folder:

```bash
cd my-app
```

For the JavaScript template, use `--template vue` instead.

---

## Install the package

Install the Emoji Picker package:

```bash
npm install @syncfusion/ej2-vue-emoji-picker --save
```

Or with Yarn:

```bash
yarn add @syncfusion/ej2-vue-emoji-picker
```

---

## Add the theme

The Syncfusion themes come from npm theme packages. This guide uses the Tailwind 3 theme. For other themes, see the [themes documentation](https://ej2.syncfusion.com/vue/documentation/appearance/theme).

Install the theme package:

```bash
npm install @syncfusion/ej2-tailwind3-theme --save
```

Import the Emoji Picker theme in the component style block, as shown in the next section. Import it once in the application.

---

## Add the component

Add the Emoji Picker to `src/App.vue`. The component renders a button. Selecting the button opens the emoji palette.

Import `EmojiPickerComponent` in the `<script setup>` block. Use `ejs-emojipicker` as the tag name in the template.

```vue
<template>
  <div id="container">
    <ejs-emojipicker></ejs-emojipicker>
  </div>
</template>

<script setup lang="ts">
import { EmojiPickerComponent as EjsEmojipicker } from "@syncfusion/ej2-vue-emoji-picker";
</script>

<style>
@import "../node_modules/@syncfusion/ej2-tailwind3-theme/styles/emoji-picker/index.css";

#container {
  margin: 50px auto;
}
</style>
```

The Emoji Picker uses the built-in emoji set when `items` is not set. To use your own items, see [Emoji items and categories](emoji-items.md).

---

## Run the application

Start the development server:

```bash
npm run dev
```

Or with Yarn:

```bash
yarn run dev
```

Open the URL that Vite prints in the terminal.

---

## Vue 2 setup

The Emoji Picker also works in Vue 2. Vue 2 projects use Vue CLI and the Options API. Register the component in the `components` option.

Create the project:

```bash
npm install -g @vue/cli
vue create quickstart
cd quickstart
```

Install the package:

```bash
npm install @syncfusion/ej2-vue-emoji-picker --save
```

Use this `src/App.vue`. Add the Tailwind 3 theme import from the Vue 3 sample to the `<style>` block. Install the theme package first with `npm install @syncfusion/ej2-tailwind3-theme --save`.

```vue
<template>
  <div id="container">
    <ejs-emojipicker></ejs-emojipicker>
  </div>
</template>

<script>
import { EmojiPickerComponent } from "@syncfusion/ej2-vue-emoji-picker";

export default {
  name: "App",
  components: {
    "ejs-emojipicker": EmojiPickerComponent
  }
}
</script>

<style>
#container {
  margin: 50px auto;
}
</style>
```

Run the application with `npm run serve`.

---

## See also

- [Appearance](appearance.md)
- [Emoji items and categories](emoji-items.md)
- [API reference](api-reference.md)
