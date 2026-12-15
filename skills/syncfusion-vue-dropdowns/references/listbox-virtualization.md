# ListBox Virtualization (Vue 3)

Virtualization lets the ListBox handle large datasets by rendering only the items that fall inside the visible area. As the user scrolls, items are swapped in and out of the DOM. This reduces DOM node count, improves scrolling performance, and lowers memory use.

## Table of Contents

- [How It Works](#how-it-works)
- [Enable Virtualization](#enable-virtualization)
- [Virtualization with Selection and Checkboxes](#virtualization-with-selection-and-checkboxes)
- [Virtualization with Filtering](#virtualization-with-filtering)
- [Programmatic Updates](#programmatic-updates)
- [Troubleshooting](#troubleshooting)

---

## How It Works

- You must inject the `VirtualScroll` module before the ListBox renders. Without it, virtualization does not run. In Vue 3, register the module with `provide('listbox', [VirtualScroll])` in the component that renders the ListBox.
- `:enableVirtualization="true"` **and** a fixed `height` must both be set. Without `height`, the ListBox renders every item and virtualization is not applied.
- Scrolling is handled by the engine, so do not add your own scroll container around the ListBox.

## Enable Virtualization

```vue
<template>
  <ejs-listbox
    :dataSource="largeData"
    :fields="fields"
    height="300px"
    :enableVirtualization="true"
  ></ejs-listbox>
</template>

<script setup>
import { provide } from 'vue';
import { ListBoxComponent, VirtualScroll } from '@syncfusion/ej2-vue-dropdowns';

provide('listbox', [VirtualScroll]);

const largeData = Array.from(
  { length: 100000 },
  (_, i) => ({ id: i + 1, name: `Item ${i + 1}` })
);

const fields = { text: 'name', value: 'id' };
</script>
```

## Virtualization with Selection and Checkboxes

Selection works the same way with virtualization on.

```vue
<template>
  <ejs-listbox
    :dataSource="largeData"
    :fields="fields"
    height="300px"
    :enableVirtualization="true"
    :value="[1, 2, 3]"
    :selectionSettings="selectionSettings"
  ></ejs-listbox>
</template>

<script setup>
import { provide } from 'vue';
import { ListBoxComponent, VirtualScroll, CheckBoxSelection } from '@syncfusion/ej2-vue-dropdowns';

provide('listbox', [VirtualScroll, CheckBoxSelection]);

const largeData = Array.from(
  { length: 100000 },
  (_, i) => ({ id: i + 1, name: `Item ${i + 1}` })
);

const fields = { text: 'name', value: 'id' };
const selectionSettings = { showCheckbox: true, showSelectAll: true };
</script>
```

`CheckBoxSelection` is needed only for checkboxes. Virtualization needs `VirtualScroll`.

## Virtualization with Filtering

Enable the filter bar as usual. Filtering works with virtualization:

```vue
<template>
  <ejs-listbox
    :dataSource="largeData"
    :fields="fields"
    height="300px"
    :enableVirtualization="true"
    :allowFiltering="true"
  ></ejs-listbox>
</template>

<script setup>
import { provide } from 'vue';
import { ListBoxComponent, VirtualScroll } from '@syncfusion/ej2-vue-dropdowns';

provide('listbox', [VirtualScroll]);

const largeData = Array.from(
  { length: 100000 },
  (_, i) => ({ id: i + 1, name: `Item ${i + 1}` })
);

const fields = { text: 'name', value: 'id' };
</script>
```

## Programmatic Updates

Use the normal ListBox methods through a template ref. Virtualization updates the view for you.

```vue
<template>
  <ejs-listbox
    ref="listBoxRef"
    :dataSource="largeData"
    :fields="fields"
    height="300px"
    :enableVirtualization="true"
  ></ejs-listbox>
  <button @click="updateItems">Update</button>
</template>

<script setup>
import { ref, provide } from 'vue';
import { ListBoxComponent, VirtualScroll } from '@syncfusion/ej2-vue-dropdowns';

provide('listbox', [VirtualScroll]);

const listBoxRef = ref(null);
const largeData = ref(
  Array.from({ length: 100000 }, (_, i) => ({ id: i + 1, name: `Item ${i + 1}` }))
);
const fields = { text: 'name', value: 'id' };

const updateItems = () => {
  const listBox = listBoxRef.value.ej2Instances;
  listBox.addItems([{ id: 100001, name: 'New item' }]);
  listBox.removeItems([{ id: 1, name: 'Item 1' }]);
  listBox.selectAll(true);
};
</script>
```

Read the full current data with `getDataList()` when you need every item, not only the rendered ones.

## Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| All items render, no virtualization | `VirtualScroll` not provided | Call `provide('listbox', [VirtualScroll])` before the ListBox renders |
| All items render, no virtualization | `height` not set | Set a fixed `height`, for example `"300px"` |
| Virtualization has no effect on a short list | List fits the viewport | Expected. Virtualization matters for large lists |
| Checkboxes missing | `CheckBoxSelection` not provided | Add `CheckBoxSelection` to the `provide('listbox', [...])` array |
| Custom scrolling wrapper breaks scrolling | Extra scroll container around the ListBox | Remove the wrapper and use the ListBox `height` |
