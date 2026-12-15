# Virtual Scrolling

## Table of Contents
- [When to Use](#when-to-use)
- [Mandatory Rules](#mandatory-rules)
- [Enable Virtual Scrolling](#enable-virtual-scrolling)
- [Row Height Configuration](#row-height-configuration)
- [Column Virtualization](#column-virtualization)
- [Limitations](#limitations)

## When to Use

| Scenario | When to Use | Example |
|----------|------------|----------|
| **Massive datasets** | 10,000+ rows efficiently | Financial reports, logs |
| **Smooth performance** | Only visible rows rendered | Large data tables |
| **Memory optimization** | Minimize browser memory | Desktop applications |
| **Fast navigation** | Instant scrolling speed | Large data grids |
| **Avoid pagination** | Continuous scroll UX | Infinite-like experience |
| **Real-time data** | Grid updates smoothly | Live data feeds |

---

## Mandatory Rules

Before implementing virtual scrolling:
- ✓ **VirtualScroll Module**: Inject from '@syncfusion/ej2-vue-treegrid'
- ✓ **enableVirtualization**: Set `:enableVirtualization="true"`
- ✓ **Height Property**: Grid MUST have fixed height (px or %)
- ✓ **Row height**: Keep row height fixed. Use the CSS fix `.e-treegrid .e-row { height: 2em; }` if rows need more space
- ✓ **childMapping**: Required for hierarchical data

---

## Enable Virtual Scrolling

Row virtualization renders only visible rows, dramatically improving performance:

```vue
<template>
  <ejs-treegrid 
    :dataSource="virtualData" 
    :enableVirtualization="true"
    :treeColumnIndex="1"
    childMapping="Crew"
    height="317px">
  </ejs-treegrid>
</template>

<script setup>
import { provide } from 'vue';
import { TreeGridComponent as EjsTreegrid, VirtualScroll, ColumnDirective as EColumn, ColumnsDirective as EColumns } from '@syncfusion/ej2-vue-treegrid';
import { dataSource, virtualData } from './datasource';

provide('treegrid', [VirtualScroll]);
</script>
```

**Behavior:**
- Only visible rows in viewport are in DOM
- Expand/collapse state of child records persists
- Buffer records maintained in addition to visible rows
- Number of rendered rows determined by height and row height

---

## Row Height Configuration

Specify exact pixel height for virtual calculations:

```vue
<template>
  <ejs-treegrid 
    :dataSource="largeData" 
    :enableVirtualization="true"
    :treeColumnIndex="1"
    childMapping="subtasks"
    height="600px">
  </ejs-treegrid>
</template>
```

The doc does not describe a `rowHeight` property for virtual scrolling. Set the row height with CSS:

```css
.e-treegrid .e-row {
    height: 2em;
}
```

**Calculation:** The content height is calculated from the row height and the total number of records. Features that change row height, such as text wrapping, are not supported.

---

## Column Virtualization

Virtualize columns for very wide grids with many columns:

```vue
<template>
  <ejs-treegrid 
    :dataSource="virtualData" 
    :enableVirtualization="true"
    :enableColumnVirtualization="true"
    :treeColumnIndex="1"
    childMapping="Crew"
    height="317px">
    <e-columns>
      <!-- More columns... -->
    </e-columns>
  </ejs-treegrid>
</template>

<script setup>
import { provide } from 'vue';
import { TreeGridComponent as EjsTreegrid, VirtualScroll, ColumnDirective as EColumn, ColumnsDirective as EColumns } from '@syncfusion/ej2-vue-treegrid';
import { dataSource, virtualData } from './datasource';

provide('treegrid', [VirtualScroll]);
</script>
```

**Column Virtualization Behavior:**
- Only visible columns in viewport are in DOM
- Other columns rendered on demand during horizontal scroll
- Reduces initial load time for wide grids
- Requires both `enableVirtualization` and `enableColumnVirtualization`

**Column Width Requirements:**
- Column widths MUST be in pixels (not percentages)
- If width undefined, grid defaults to 200px per column
- All widths required for accurate calculations

---

## limitations

### Row Virtualization Limitations

Row virtualization has the following incompatibilities:

| Feature | Compatible | Reason |
|---------|-----------|--------|
| **Batch Editing** | ❌ No | Edit mode conflicts with virtual rendering |
| **Detail Template** | ❌ No | Expanded rows break height calculations |
| **Row Template** | ❌ No | Custom HTML breaks row height uniformity |
| **Rowspan** | ❌ No | Merged cells incompatible with virtual layout |
| **Autofill** | ❌ No | AutofillModule not supported |
| **Checkbox Selection** | ❌ No | Not supported with row virtualization |
| **Text Wrapping** | ❌ No | Changes row height dynamically |
| **Mixed Row Heights** | ❌ No | All rows must be same height |
| **Copy-Paste** | ⚠️ Limited | Only visible viewport rows can be copied |
| **Cell Selection** | ❌ No | Only row selection supported |

**Additional Constraints:**
- Must set static height on grid or parent container
- 100% height only works if parent has static height
- Browser element limitation affects max records. The doc gives no fixed number.
- Text wrapping not supported (row height must be consistent)
- Using different row heights with template column not supported

---

### Column Virtualization Limitations

Column virtualization has these incompatibilities:

| Feature | Compatible | Reason |
|---------|-----------|--------|
| **Colspan** | ❌ No | Column merging breaks virtual layout |
| **Batch Editing** | ❌ No | Edit mode incompatible |
| **Stacked Header** | ❌ No | Grouped columns break virtualization |
| **Row Template** | ❌ No | Custom row HTML not supported |
| **Detail Template** | ❌ No | Expandable rows not supported |
| **Autofill** | ❌ No | Not compatible |
| **Cell Selection** | ❌ No | Not supported |
| **Ctrl+Home/End** | ❌ No | Keyboard shortcuts not supported |
| **Checkbox Selection** | ❌ No | Not supported with column virtualization |
| **Column Chooser** | ❌ No | Not supported with column virtualization |
| **Column with infinite scrolling** | ❌ No | Not supported with column virtualization |

---
