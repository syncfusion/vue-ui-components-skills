# Fixed Rows

## Table of Contents
- [Feature Overview](#feature-overview)
- [When to Use Fixed Rows](#when-to-use-fixed-rows)
- [When Not to Use Fixed Rows](#when-not-to-use-fixed-rows)
- [Enabling Fixed Rows](#enabling-fixed-rows)
- [Marking Resources as Fixed in Data](#marking-resources-as-fixed-in-data)
- [Separator Options](#separator-options)
- [Pin and Unpin from a Resource Header Template](#pin-and-unpin-from-a-resource-header-template)
- [Reading the Fixed Region](#reading-the-fixed-region)
- [Action Events for Pin and Unpin](#action-events-for-pin-and-unpin)
- [Minimal Working Example](#minimal-working-example)
- [Constraints and Limitations](#constraints-and-limitations)
- [Validation Guidance](#validation-guidance)
- [AI Generation Guidance](#ai-generation-guidance)

## Feature Overview

Fixed rows keep chosen resource rows visible at the top of a timeline view. The fixed rows stay in place while the rest of the resource rows scroll vertically. A thin separator divides the fixed region from the scrolling region.

A fixed row can be:

- Fixed by default, when the resource data has a `Fixed` flag (or the field named by `fixedField`).
- Pinned or unpinned by the user, through a button that the application adds to the resource header template.

A parent row carries its whole subtree with it. When a parent row is fixed, its child rows are fixed too, as one block.

Fixed rows apply only to timeline views.

## When to Use Fixed Rows

Use fixed rows when:

- A summary or important team row must stay visible while the user scrolls through many resources.
- Users compare a small set of resources against the rest of a long list.
- A timeline lists many rooms or people, and the key rows, such as the current user's row, must not scroll away.

## When Not to Use Fixed Rows

Do not use fixed rows when:

- The view is Day, Week, Month, Agenda or Year. Fixed rows have no effect there.
- The resource list is short and fits on screen. The feature adds no value.
- The application needs to store the pin state on the server. The Scheduler reads the fixed flag from the data and never writes it back.

## Enabling Fixed Rows

Turn the feature on with `group.fixedRows.enable`. The setting belongs to the group, so it is written under `group`, or under a view's own `group` when only that view uses fixed rows.

```vue
<ejs-schedule
  currentView="TimelineWeek"
  :group="{ resources: ['Teams'], fixedRows: { enable: true } }">
</ejs-schedule>
```

The `FixedRows` module is created automatically when `fixedRows.enable` is `true` for at least one view. Do not inject it yourself. When no view enables fixed rows, the module is not loaded at all.

## Marking Resources as Fixed in Data

The `fixedField` of a resource maps a field in the resource data. Its default name is `Fixed`. A row is fixed when that field is `true`.

```vue
<e-resources>
  <e-resource
    field="TeamId"
    title="Team"
    name="Teams"
    :dataSource="teams"
    textField="Text"
    idField="Id"
    fixedField="Pinned">
  </e-resource>
</e-resources>
```

```javascript
const teams = [
  { Id: 1, Text: 'Design', Pinned: true },
  { Id: 2, Text: 'Engineering', Pinned: false },
  { Id: 3, Text: 'Sales', Pinned: false }
];
```

The Scheduler reads this field and never writes it back. A pin or unpin made by the user stays in effect until the `fixedField` value of that row changes in the data. A data change then replaces the user choice.

## Separator Options

`group.fixedRows` also controls the separator between the fixed region and the scrolling region.

| Property | Default | Purpose |
|----------|---------|---------|
| `enable` | `false` | Turns fixed rows on for the view. |
| `showSeparator` | `true` | Shows the separator. It appears only while at least one fixed row is visible. |
| `separatorTemplate` | `null` | Replaces the whole separator strip with a template. |
| `separatorPanelTemplate` | `null` | Template for the part under the resource column. It does not scroll horizontally. |
| `separatorTimeTemplate` | `null` | Template for the part under the time slots. It scrolls with the time axis. |

```vue
<ejs-schedule
  currentView="TimelineWeek"
  :group="{
    resources: ['Teams'],
    fixedRows: { enable: true, showSeparator: true }
  }">
</ejs-schedule>
```

## Pin and Unpin from a Resource Header Template

The resource header template receives the fixed state of its row. Use it to add a pin button.

| Context property | Meaning |
|------------------|---------|
| `isFixed` | `true` when the row is in the fixed region. |
| `fixedIndex` | Zero-based position of the row in the fixed region. |
| `canPin` | `true` when the user can pin the row now. |
| `canUnpin` | `true` when the row is the root of a fixed block and can be unpinned. |
| `path` | Names of the ancestor resources, outermost first. |
| `pin()` | Pins the row with its subtree. |
| `unpin()` | Returns the fixed block to the scrolling region. |

```vue
<ejs-schedule
  currentView="TimelineWeek"
  :group="{ resources: ['Teams'], fixedRows: { enable: true } }"
  :resourceHeaderTemplate="'resourceHeaderTemplate'">
  <template v-slot:resourceHeaderTemplate="{ data }">
    <div class="team-cell">
      <span>{{ data.resourceData.Text }}</span>
      <button v-if="data.canPin" @click="data.pin()">Pin</button>
      <button v-if="data.canUnpin" @click="data.unpin()">Unpin</button>
    </div>
  </template>
</ejs-schedule>
```

Use `canPin` and `canUnpin` to show only the button that applies. Do not show both buttons at once.

## Reading the Fixed Region

`getFixedResources()` returns the fixed resources in region order. It returns an empty array when:

- The active view is not a timeline view.
- `fixedRows.enable` is `false` for the active view.
- The `FixedRows` module is not loaded.

```javascript
const scheduleRef = ref(null);

function listFixed() {
  const fixed = scheduleRef.value.ej2Instances.getFixedResources();
  console.log(fixed.map((row) => row.resourceData.Text));
}
```

## Action Events for Pin and Unpin

The `actionBegin` and `actionComplete` events report pin and unpin. The `requestType` tells them apart.

| requestType | Raised when |
|-------------|-------------|
| `resourceFix` | Before a row is pinned. Cancellable in `actionBegin`. |
| `resourceFixed` | After a row is pinned. |
| `resourceUnfix` | Before a row is unpinned. Cancellable in `actionBegin`. |
| `resourceUnfixed` | After a row is unpinned. |

The event args carry:

- `fixedResources`: the rows affected by the change.
- `fixedIndex`: the position in the fixed region after the change.
- `previousFixedResources` and `currentFixedResources`: the full fixed list before and after the change.
- `cause`: `'user'` for a pin or unpin made in the UI, or `'dataRefresh'` when the data changed.

```vue
<ejs-schedule :actionComplete="onActionComplete">
</ejs-schedule>
```

```javascript
function onActionComplete(args) {
  if (args.requestType === 'resourceFixed' || args.requestType === 'resourceUnfixed') {
    console.log('Fixed rows now:', args.currentFixedResources.length);
  }
}
```

## Minimal Working Example

```vue
<template>
  <ejs-schedule
    width="100%"
    height="550px"
    currentView="TimelineWeek"
    :selectedDate="selectedDate"
    :group="group"
    :eventSettings="eventSettings"
    :resourceHeaderTemplate="'resourceHeaderTemplate'">
    <e-resources>
      <e-resource
        field="TeamId"
        title="Team"
        name="Teams"
        :dataSource="teams"
        textField="Text"
        idField="Id"
        fixedField="Pinned">
      </e-resource>
    </e-resources>
    <template v-slot:resourceHeaderTemplate="{ data }">
      <span>{{ data.resourceData.Text }}</span>
      <button v-if="data.canPin" @click="data.pin()">Pin</button>
      <button v-if="data.canUnpin" @click="data.unpin()">Unpin</button>
    </template>
  </ejs-schedule>
</template>

<script setup>
import { ScheduleComponent as EjsSchedule, ResourcesDirective as EResources, ResourceDirective as EResource, TimelineViews } from '@syncfusion/ej2-vue-schedule';
import { provide } from 'vue';

const selectedDate = new Date(2024, 0, 15);
const group = { resources: ['Teams'], fixedRows: { enable: true, showSeparator: true } };

const teams = [
  { Id: 1, Text: 'Design', Pinned: true },
  { Id: 2, Text: 'Engineering', Pinned: false },
  { Id: 3, Text: 'Sales', Pinned: false }
];

const eventSettings = { dataSource: [] };

provide('schedule', [TimelineViews]);
</script>
```

Design is fixed on load, because its `Pinned` value is `true`. The Engineering and Sales rows scroll below the separator. The pin and unpin buttons appear according to `canPin` and `canUnpin`.

## Constraints and Limitations

- Fixed rows apply only to timeline views.
- The Scheduler never writes the fixed state back to the data.
- A fixed parent carries its children. A child row cannot be unpinned alone while its parent is fixed.
- A user pin or unpin is replaced when the `fixedField` value of that row changes in the data.

## Validation Guidance

- Confirm the active view is a timeline view.
- Confirm `group.fixedRows.enable` is `true` on the group that the view uses.
- Confirm `fixedField` names a field that exists in the resource data, and that the values are boolean.
- If `getFixedResources()` returns an empty array, check the view and the `enable` flag first.

## AI Generation Guidance

- Enable fixed rows with `group.fixedRows.enable`. Do not inject the `FixedRows` module manually.
- Map the fixed flag with `fixedField` on the resource. Do not invent a new property for the fixed state.
- Add pin and unpin buttons through the resource header template, and use `canPin` and `canUnpin` to choose which to show.

## Best Practices

1. Keep fixed rows to a small number. A large fixed region leaves little room for the scrolling rows.
2. Set `fixedField` in the data for rows that must be fixed on load, and use the header buttons for user choice.
3. Use `actionComplete` with `cause` to save a user pin in your own store, then write the flag back to the data on the next load.
4. Keep the separator on (`showSeparator: true`) so users see where the fixed region ends.
