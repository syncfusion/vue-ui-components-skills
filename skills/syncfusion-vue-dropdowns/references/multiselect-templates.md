# Templates – Syncfusion Vue 3 MultiSelect

Templates customize how items, groups, headers, footers, and the "no records" state are rendered inside the popup. They are supplied via Vue **scoped slots** that mirror the Syncfusion property names (`<template #itemTemplate>` for `itemTemplate`, etc.). The `summaryTagTemplate` and `summaryTagCount` inputs are passed as plain props because they're static strings, not scoped slots.

## Table of Contents
- [Item Template](#item-template)
- [Value Template](#value-template)
- [Group Template](#group-template)
- [Header and Footer Templates](#header-and-footer-templates)
- [No Records Template](#no-records-template)
- [Summary Tag Template](#summary-tag-template)

---

## Item Template

Render a custom selection of fields plus optional icons/images for each list item:

```vue
<template>
  <ejs-multiselect
    :dataSource="employees"
    :fields="fields"
    placeholder="Select employees">
    <template #itemTemplate="{ data }">
      <div class="employee-row">
        <img :src="data.avatar" class="avatar" alt="" />
        <div class="employee-info">
          <span class="name">{{ data.name }}</span>
          <span class="role">{{ data.role }}</span>
        </div>
      </div>
    </template>
  </ejs-multiselect>
</template>

<script setup>
import { ref } from 'vue';
import { MultiSelectComponent } from '@syncfusion/ej2-vue-dropdowns';

const fields = { text: 'name', value: 'id' };

const employees = ref([
  { id: 1, name: 'Alice Johnson', role: 'Lead Engineer',   avatar: '/avatars/alice.png' },
  { id: 2, name: 'Bob Smith',     role: 'Product Manager', avatar: '/avatars/bob.png'   },
  { id: 3, name: 'Carol White',   role: 'UX Designer',     avatar: '/avatars/carol.png' }
]);
</script>

<style scoped>
.employee-row    { display: flex; align-items: center; gap: 8px; padding: 4px 0; }
.avatar          { width: 32px; height: 32px; border-radius: 50%; object-fit: cover; }
.employee-info   { display: flex; flex-direction: column; }
.name            { font-weight: 600; font-size: 14px; }
.role            { font-size: 12px; color: #666; }
</style>
```

---

## Value Template

Customize how each selected item is rendered as a chip inside the input. Useful for adding icons, badges, or rich content to chips:

```vue
<template>
  <ejs-multiselect
    :dataSource="skills"
    :fields="fields"
    :mode="'Box'"
    placeholder="Select skills">
    <template #valueTemplate="{ data }">
      <span class="skill-chip">
        <i :class="data.icon"></i>
        {{ data.name }}
      </span>
    </template>
  </ejs-multiselect>
</template>

<script setup>
import { ref } from 'vue';
import { MultiSelectComponent } from '@syncfusion/ej2-vue-dropdowns';

const fields = { text: 'name', value: 'id' };

const skills = ref([
  { id: 1, name: 'Vue 3',     icon: 'fab fa-vuejs'     },
  { id: 2, name: 'TypeScript', icon: 'fab fa-js-square' },
  { id: 3, name: 'CSS',        icon: 'fab fa-css3-alt'  }
]);
</script>

<style scoped>
.skill-chip { display: inline-flex; align-items: center; gap: 4px; }
</style>
```

---

## Group Template

When items are grouped via `fields.groupBy`, customize group headers with `#groupTemplate`:

```vue
<template>
  <ejs-multiselect
    :dataSource="foods"
    :fields="fields"
    placeholder="Select food items">
    <template #groupTemplate="{ data }">
      <div class="group-header">
        <span class="category-badge">{{ data.category }}</span>
      </div>
    </template>
  </ejs-multiselect>
</template>

<script setup>
import { ref } from 'vue';
import { MultiSelectComponent } from '@syncfusion/ej2-vue-dropdowns';

const fields = { text: 'name', value: 'id', groupBy: 'category' };

const foods = ref([
  { id: 1, name: 'Pizza',  category: 'Italian'  },
  { id: 2, name: 'Pasta',  category: 'Italian'  },
  { id: 3, name: 'Sushi',  category: 'Japanese' },
  { id: 4, name: 'Ramen',  category: 'Japanese' }
]);
</script>

<style scoped>
.group-header    { padding: 4px 8px; background: #f0f4ff; }
.category-badge  { font-weight: 700; color: #3f51b5; font-size: 12px; text-transform: uppercase; }
</style>
```

---

## Header and Footer Templates

Add static content at the top or bottom of the popup — useful for action buttons, search hints, or item counts:

```vue
<template>
  <ejs-multiselect
    :dataSource="countries"
    placeholder="Select countries">
    <template #headerTemplate>
      <div class="popup-header">
        <strong>Available Countries</strong>
        <span class="hint">Type to search</span>
      </div>
    </template>

    <template #footerTemplate>
      <div class="popup-footer">
        <button class="btn-clear" @click="clearAll">Clear All</button>
      </div>
    </template>
  </ejs-multiselect>
</template>

<script setup>
import { ref } from 'vue';
import { MultiSelectComponent } from '@syncfusion/ej2-vue-dropdowns';

const countries = ref(['United States', 'Canada', 'Germany', 'Japan', 'Brazil']);
const multiselectRef = ref(null);

function clearAll() {
  multiselectRef.value?.$el.ej2_instances[0].value = [];
}
</script>

<style scoped>
.popup-header   { display: flex; justify-content: space-between; padding: 8px 12px; border-bottom: 1px solid #ddd; }
.popup-footer   { padding: 8px 12px; border-top: 1px solid #ddd; text-align: right; }
.hint           { font-size: 11px; color: #999; }
</style>
```

---

## No Records Template

Customize the message shown when filtering returns no matches or the data source is empty:

```vue
<template>
  <ejs-multiselect
    :dataSource="items"
    :allowFiltering="true"
    placeholder="Search items">
    <template #noRecordsTemplate>
      <div class="empty-state">
        <span>🔍 No matches found</span>
        <small>Try a different search term</small>
      </div>
    </template>
  </ejs-multiselect>
</template>

<script setup>
import { ref } from 'vue';
import { MultiSelectComponent } from '@syncfusion/ej2-vue-dropdowns';

const items = ref([]);
</script>

<style scoped>
.empty-state   { padding: 12px; text-align: center; color: #999; }
.empty-state small { display: block; margin-top: 4px; color: #bbb; font-size: 11px; }
</style>
```

---

## Summary Tag Template

The Summary Tag Template displays selected items as a formatted summary text in the input field instead of listing all selections individually. This is especially useful in `CheckBox` mode (with the SelectAll option) when working with large datasets, as it significantly improves performance.

`summaryTagCount` and `summaryTagTemplate` are passed as **plain props** on the `<ejs-multiselect>` tag — they are not scoped slots. The `summaryTagTemplate` string supports `${ ... }` placeholder tokens that the template engine replaces at runtime.

### Property Defaults

| Prop | Type | Default | Purpose |
|---|---|---|---|
| `:summaryTagCount` | `number` | `0` | Threshold that triggers summary template display |
| `summaryTagTemplate` | `string` | `'${selectedCount} items selected'` | Customizable string template for displaying selected items in the input field |

### Placeholder Tokens

The following `${ ... }` tokens can be used inside the `summaryTagTemplate` string:

| Token | Description |
|---|---|
| `${selectedCount}` | Total count of currently selected items |
| `${totalCount}` | Total number of items in the data source |

### Basic Summary Tag Template

Pass `:summaryTagCount` and `summaryTagTemplate` as plain props on `<ejs-multiselect>` — the template engine replaces the tokens automatically:

```vue
<template>
  <ejs-multiselect
    :dataSource="employees"
    :fields="fields"
    :mode="'CheckBox'"
    :showSelectAll="true"
    :summaryTagCount="2"
    summaryTagTemplate="${selectedCount} of ${totalCount} items selected"
    placeholder="Select employees">
  </ejs-multiselect>
</template>

<script setup>
import { ref } from 'vue';
import { MultiSelectComponent } from '@syncfusion/ej2-vue-dropdowns';

const fields = { text: 'name', value: 'id' };

const employees = ref([
  { id: 1, name: 'Alice Johnson' },
  { id: 2, name: 'Bob Smith'     },
  { id: 3, name: 'Charlie Brown' },
  { id: 4, name: 'Diana Prince'  }
]);
</script>
```

### Custom Formatted Summary with Inline Template

Render a richer summary chip by combining the `${selectedCount}` / `${totalCount}` tokens inside an inline Vue template expression. Because Vue's interpolation syntax (`{{ }}`) collides with the Syncfusion template tokens (`${ }`), bind a string that contains both the tokens and the surrounding markup using `v-html`:

```vue
<template>
  <ejs-multiselect
    :dataSource="employees"
    :fields="fields"
    :mode="'CheckBox'"
    :showSelectAll="true"
    :summaryTagCount="3"
    :summaryTagTemplate="summaryTemplate"
    placeholder="Select employees">
  </ejs-multiselect>
</template>

<script setup>
import { ref, computed } from 'vue';
import { MultiSelectComponent } from '@syncfusion/ej2-vue-dropdowns';

const fields = { text: 'name', value: 'id' };

const employees = ref([
  { id: 1, name: 'Alice Johnson' },
  { id: 2, name: 'Bob Smith'     },
  { id: 3, name: 'Charlie Brown' }
]);

// String template — tokens are replaced by the Syncfusion engine at render time
const summaryTemplate = '${selectedCount} / ${totalCount} employees selected';
</script>
```

```css
/* styles scoped to the component */
.e-multiselect .e-summary-wrapper {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 4px 10px;
  background: #e3f2fd;
  border-radius: 14px;
  font-size: 0.9rem;
}
.e-multiselect .e-summary-count   { font-weight: 600; color: #1565c0; }
.e-multiselect .e-summary-divider { color: #90a4ae; }
.e-multiselect .e-summary-total   { color: #546e7a; }
.e-multiselect .e-summary-label   { color: #455a64; margin-left: 4px; }
```

### Default Behavior (No Template Provided)

When `summaryTagTemplate` is not provided, the component falls back to the built-in placeholder `'${selectedCount} items selected'`. Combined with the default `:summaryTagCount="0"`, the summary text is rendered as soon as at least one item is selected. Provide both properties when you want to suppress the default format, change the threshold, or render the `${totalCount}` token.

### Limitations

> **Note:** Summary Tag Template only works in `CheckBox` mode because it has a built-in SelectAll option for bulk selection, which is what triggers the need for performance optimization. Other modes (`Default`, `Box`, `Delimiter`) don't support SelectAll and use different display formats, making template-based formatting unnecessary.

---

## See Also

- [Grouping and Group Templates](multiselect-grouping.md) — `fields.groupBy` and `$groupTemplate`
- [Selection & Features](multiselect-selection-and-features.md) — chips vs. delimiter display
- [API Reference](multiselect-api.md) — full prop, event, and method list