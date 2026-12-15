# Scrolling in Vue Grid

## Table of Contents
- [When to Use](#when-to-use)
- [Basic Scrolling](#basic-scrolling)
- [Responsive Size with Parent Container](#responsive-size-with-parent-container)
- [Sticky Headers](#sticky-headers)
- [Scroll to Selected Row](#scroll-to-selected-row)
- [Hide Empty Placeholder of Scrollbar](#hide-empty-placeholder-of-scrollbar)
- [Render Scrollbar in Both Top and Bottom](#render-scrollbar-in-both-top-and-bottom)
- [Virtual Scrolling](#virtual-scrolling)
- [Virtual Scrolling Limitations](#virtual-scrolling-limitations)
- [Column Virtualization](#column-virtualization)
- [Column Virtualization Requirements](#column-virtualization-requirements)
- [Column Virtualization Limitations](#column-virtualization-limitations)
- [Combining Row and Column Virtualization](#combining-row-and-column-virtualization)
- [Browser Height Limitation](#browser-height-limitation)
- [Infinite Scrolling](#infinite-scrolling)
- [Number of Blocks Loaded During Initial Load](#number-of-blocks-loaded-during-initial-load)
- [Use Cache Mode to Store Previously Loaded Data](#use-cache-mode-to-store-previously-loaded-data)
- [Infinite Scrolling with Unknown Record Count](#infinite-scrolling-with-unknown-record-count)
- [Infinite Scrolling Limitations](#infinite-scrolling-limitations)
- [Managing DOM Memory](#managing-dom-memory)
- [Optimize for Large Datasets](#optimize-for-large-datasets)
- [Related References](#related-references)
- [Options API Difference](#options-api-difference)

## When to Use

Use scrolling settings to fit the grid in a fixed area, keep headers visible, and handle large data. Virtual and infinite scrolling load rows on demand. For DOM pooling details see [dom-virtualization.md](dom-virtualization.md).

## Basic Scrolling

Scrollbars appear on their own:
- Vertical scrollbar: total row height is more than the grid `height`.
- Horizontal scrollbar: sum of column widths is more than the grid `width`.

`height` and `width` default to `auto`. Use pixel numbers or strings.

```vue
<template>
  <ejs-grid :dataSource="data" height="315" width="500">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="120"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="150"></e-column>
      <e-column field="ShipCity" headerText="Ship City" width="150"></e-column>
      <e-column field="ShipCountry" headerText="Ship Country" width="150"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";
</script>
```

## Responsive Size with Parent Container

Set `height="100%"` and `width="100%"`. The parent element must have an explicit height, or `100%` height does not work.

```vue
<div style="height:500px;width:600px">
  <ejs-grid :dataSource="data" height="100%" width="100%">
    <!-- columns -->
  </ejs-grid>
</div>
```

## Sticky Headers

Set `enableStickyHeader` to `true`. The column headers stay fixed while the grid's parent element scrolls. The parent needs a fixed height.

```vue
<template>
  <div style="height:350px;">
    <ejs-grid ref="grid" :dataSource="data" :enableStickyHeader="true">
      <!-- columns -->
    </ejs-grid>
  </div>
</template>

<script setup>
import { ref } from "vue";
import { GridComponent as EjsGrid } from "@syncfusion/ej2-vue-grids";

const grid = ref(null);
</script>
```

Turn it on or off at run time:

```javascript
grid.value.ej2Instances.enableStickyHeader = args.checked;
```

## Scroll to Selected Row

Use the `rowSelected` event to move the content scroller to the selected row.

```vue
<template>
  <ejs-grid ref="grid" :dataSource="data" height="315" width="100%" :rowSelected="rowSelected">
    <!-- columns -->
  </ejs-grid>
</template>

<script setup>
import { ref } from "vue";
import { GridComponent as EjsGrid } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

const grid = ref(null);

const rowSelected = () => {
  const g = grid.value.ej2Instances;
  const index = g.getSelectedRowIndexes()[0];
  const rowHeight = g.getRows()[index].scrollHeight;
  g.getContent().children[0].scrollTop = rowHeight * index;
};

// Select a row by index from outside the grid
const selectByIndex = (i) => grid.value.ej2Instances.selectionModule.selectRow(parseInt(i, 10));
</script>
```

## Hide Empty Placeholder of Scrollbar

Call `hideScroll` inside `dataBound`. The grid then hides the scrollbar when the content does not overflow.

```vue
<template>
  <ejs-grid ref="grid" :dataSource="data" height="312px" :dataBound="dataBound">
    <!-- columns -->
  </ejs-grid>
</template>

<script setup>
import { ref } from "vue";

const grid = ref(null);
const dataBound = () => grid.value.ej2Instances.hideScroll();
</script>
```

## Render Scrollbar in Both Top and Bottom

Steps from the docs:
1. Add `<div id="scroller">` above the grid. Style it `width: 100%; overflow-x: auto`.
2. In the `created` event, move the scroller `div` above the grid content.
3. Link the `onscroll` events of the scroller and the grid content.
4. Use `setScroller()` to match the scroller width to the grid. Run it again on window resize.

```vue
<template>
  <div id="scroller" style="width: 100%; overflow-x: auto"></div>
  <ejs-grid ref="grid" :dataSource="data" height="315" width="500" :created="created">
    <!-- many columns with pixel widths -->
  </ejs-grid>
</template>

<script setup>
import { ref } from "vue";

const grid = ref(null);

const created = () => {
  const scroller = document.getElementById("scroller");
  const content = grid.value.ej2Instances.getContent().firstElementChild;
  const contentTable = grid.value.ej2Instances.getContentTable();
  grid.value.ej2Instances.element.insertBefore(scroller, content.parentElement);

  scroller.onscroll = () => (content.scrollLeft = scroller.scrollLeft);
  content.onscroll = () => (scroller.scrollLeft = content.scrollLeft);

  const setScroller = () => {
    scroller.innerHTML = `<div style="width: ${contentTable.offsetWidth}px; height: 18px;"></div>`;
    scroller.style.height = content.scrollWidth <= content.clientWidth ? "0px" : "18px";
  };
  setScroller();
  window.onresize = setScroller;
};
</script>
```

## Virtual Scrolling

Row virtualization loads and renders only the rows in the viewport. It works like an alternative to paging: data loads while the user scrolls vertically. Loaded data is cached and reused.

**Required module:** `VirtualScroll`.

| Setting | Notes |
| --- | --- |
| `enableVirtualization` | Set to `true`. |
| `height` | Required. Use a static height on the grid or its parent. |
| `pageSettings.pageSize` | Optional. Sets the number of rows fetched per request. If not set, the content height decides the number of visible records. |

```vue
<template>
  <ejs-grid :dataSource="data" height="300" :enableVirtualization="true" :pageSettings="pageSettings"
    :editSettings="editSettings" :toolbar="toolbar">
    <e-columns>
      <e-column field="TaskID" headerText="Task ID" textAlign="Right" width="100" :isPrimaryKey="true" :validationRules="rules"></e-column>
      <e-column field="Engineer" width="100"></e-column>
      <e-column field="Status" width="140" editType="dropdownedit"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, VirtualScroll, Toolbar, Edit } from "@syncfusion/ej2-vue-grids";

const pageSettings = { pageSize: 50 };
const editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true };
const toolbar = ["Add", "Edit", "Delete", "Update", "Cancel"];
const rules = { required: true };

provide("grid", [VirtualScroll, Toolbar, Edit]);
</script>
```

## Virtual Scrolling Limitations

- Not compatible with batch editing, detail template, row template, row spanning, autofill, hierarchy grid, or paging.
- Copy-paste and drag-and-drop work only on rows in the viewport.
- Cell selection is not supported.
- Rows with different heights (for example, a template column whose height varies per row) are not supported.
- Group expand and collapse state is not kept for remote data.
- The record count is limited by the browser's element height limit (see [Browser Height Limitation](#browser-height-limitation)).
- Row height is `row height × total records`. Features that change row height, such as text wrap, are not supported. To use a taller row, give every row the same height:

```css
.e-grid .e-row {
  height: 2em;
}
```

- Aggregates and group totals use only the rows in the current view. For totals over all records, use group with paging.

## Column Virtualization

Column virtualization renders only the columns in the viewport. It lets the user scroll horizontally to reach other columns. Set `enableColumnVirtualization` to `true` and inject `VirtualScroll`.

```vue
<template>
  <ejs-grid :dataSource="data" height="300" :enableColumnVirtualization="true">
    <e-columns>
      <e-column field="SNo" headerText="S.No" width="140" :isPrimaryKey="true"></e-column>
      <e-column field="FIELD1" headerText="Player Name" width="140"></e-column>
      <!-- more columns, each with a pixel width -->
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, VirtualScroll } from "@syncfusion/ej2-vue-grids";

provide("grid", [VirtualScroll]);
</script>
```

## Column Virtualization Requirements

- Set a `width` on every column. If you omit it, the grid uses `200px`.
- Use pixel widths. Percentages are not accepted.

## Column Virtualization Limitations

- Selection of columns that scroll out of view is lost. Only the selection inside the viewport is kept.
- Cell selection is not supported.
- Works within the viewport: column resizing, column reordering, auto-fit, print, clipboard, and the column menu AutofitAll.
- Not compatible with grouping, column spanning, batch editing, stacked headers, row template, detail template, hierarchy grid, autofill, or paging.

## Combining Row and Column Virtualization

Enable both `enableVirtualization` and `enableColumnVirtualization`. The grid then loads only the rows and columns in the viewport. Both settings must follow the requirements and limitations above.

```vue
<template>
  <ejs-grid :dataSource="data" height="300" :enableVirtualization="true" :enableColumnVirtualization="true">
    <!-- columns with pixel widths -->
  </ejs-grid>
</template>
```

## Browser Height Limitation

With virtual scrolling, the scroller height is `total records × rowHeight`. Browsers cap the height of an element, so rows past that cap cannot be scrolled. The cap is set by the browser, not the grid. For example, with a row height of 30px and 1,000,000 records, the scroller is 30,000,000px tall. One browser's cap is about 22,369,600px, so the rows past the cap cannot be reached.

The docs offer three solutions.

**Solution 1: Load the data in sets with external buttons.** Load a set of records (for example, 0.5 million) at a time. Add **Load Next Set** and **Load Previous Set** buttons. Each button changes a `pageSet` value and re-renders the grid. The docs use these steps:
1. Extend `UrlAdaptor` and override `processQuery`. Shift the `pageIndex` of the paging query by the current set, so server operations use all records.
2. In `beforeDataBound`, store the total count and set `args.count` to the size of the current set:

```javascript
beforeDataBound(args) {
  totalRecords = args.count;
  const remaining = args.count - ((pageSet - 1) * maxRecordsPerPageSet);
  args.count = remaining > maxRecordsPerPageSet ? maxRecordsPerPageSet : remaining;
}
```

Sorting and filtering still run on all records, not only the current set.

**Solution 2: Lower the row height.** A smaller `rowHeight` fits more rows in the scroller. If the cap is still reached, use Solution 1 or paging.

```vue
<ejs-grid :dataSource="data" height="300" :enableVirtualization="true" :rowHeight="30"></ejs-grid>
```

**Solution 3: Use paging instead of virtual scrolling.** Paging also loads data on demand. It works with grouping, editing, and other features, and it has no browser height limit.

## Infinite Scrolling

Infinite scrolling loads one block of data each time the scrollbar reaches the end. A **block** is `pageSettings.pageSize`. If `pageSize` is not set, the grid calculates it from the viewport height and row height.

**Required module:** `InfiniteScroll` (the docs also inject `Page`).

| Setting | Notes |
| --- | --- |
| `enableInfiniteScrolling` | Set to `true`. |
| `height` | Required. |
| `pageSettings.pageSize` | Block size. |

The grid does not send a new request when the user revisits a page. A grid with a hierarchy grid or detail template and no `height` uses `300px`, but `height` is required for those features.

```vue
<template>
  <ejs-grid :dataSource="gridData" height="300" :enableInfiniteScrolling="true" :pageSettings="options">
    <e-columns>
      <e-column field="TaskID" headerText="Task ID" textAlign="Right" width="70"></e-column>
      <e-column field="Engineer" width="100"></e-column>
      <e-column field="Designation" width="100"></e-column>
      <e-column field="Estimation" textAlign="Right" width="100"></e-column>
      <e-column field="Status" width="100"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, InfiniteScroll, Page } from "@syncfusion/ej2-vue-grids";
import { data as gridData } from "./datasource.js";

const options = { pageSize: 50 };

provide("grid", [Page, InfiniteScroll]);
</script>
```

## Number of Blocks Loaded During Initial Load

`infiniteScrollSettings.initialBlocks` sets how many blocks load at the start. Each block is one page size. The default is `3`. More data loads later, based on the page size or the rows that fit the height.

```vue
<template>
  <ejs-grid ref="grid" :dataSource="gridData" height="300" :enableInfiniteScrolling="true" :pageSettings="options">
    <!-- columns -->
  </ejs-grid>
</template>

<script setup>
import { ref, provide } from "vue";
import { GridComponent as EjsGrid, InfiniteScroll, Page } from "@syncfusion/ej2-vue-grids";
import { data as gridData } from "./datasource.js";

const grid = ref(null);
const options = { pageSize: 50 };

// Call from a DropDownList or other control
const setInitialBlocks = (value) => {
  grid.value.ej2Instances.infiniteScrollSettings.initialBlocks = parseInt(value, 10);
  grid.value.ej2Instances.refresh();
};

provide("grid", [Page, InfiniteScroll]);
</script>
```

## Use Cache Mode to Store Previously Loaded Data

Cache mode keeps loaded blocks in memory. When the user returns to a block, the grid reuses it and makes no new request.

- `infiniteScrollSettings.enableCache`: set to `true` to turn cache mode on. Default `false`.
- `infiniteScrollSettings.maxBlocks`: the number of blocks kept in the DOM. Default `3`. Extra blocks are removed from the DOM when the limit is passed.

```vue
<template>
  <ejs-grid ref="grid" :dataSource="gridData" height="300" :enableInfiniteScrolling="true"
    :pageSettings="options" :infiniteScrollSettings="infiniteScrollSettings">
    <!-- columns -->
  </ejs-grid>
</template>

<script setup>
import { ref, provide } from "vue";
import { GridComponent as EjsGrid, InfiniteScroll, Page } from "@syncfusion/ej2-vue-grids";
import { data as gridData } from "./datasource.js";

const grid = ref(null);
const options = { pageSize: 50 };
const infiniteScrollSettings = { enableCache: true, maxBlocks: 3 };

// Turn cache mode on or off from a Switch change event
const toggleCacheMode = (args) => {
  grid.value.ej2Instances.infiniteScrollSettings.enableCache = args.checked;
  grid.value.ej2Instances.refresh();
};

provide("grid", [Page, InfiniteScroll]);
</script>
```

Cache mode has these limits:
- Cell selection is not kept.
- Group records cannot be collapsed.

## Infinite Scrolling with Unknown Record Count

Infinite scrolling needs a total record count to know how many blocks to request. If the server does not return a total count, set `infiniteScrollSettings.enableCountLessMode` to `true`. The grid then keeps requesting blocks until no records are left.

```vue
<template>
  <ejs-grid :dataSource="data" height="300" :enableInfiniteScrolling="true"
    :pageSettings="pageSettings" :infiniteScrollSettings="infiniteScrollSettings">
    <!-- columns -->
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, InfiniteScroll } from "@syncfusion/ej2-vue-grids";
import { DataManager, UrlAdaptor } from "@syncfusion/ej2-data";

const data = new DataManager({
  url: "your-service-url",
  adaptor: new UrlAdaptor()
});
const pageSettings = { pageSize: 50 };
const infiniteScrollSettings = { enableCountLessMode: true };

provide("grid", [InfiniteScroll]);
</script>
```

## Infinite Scrolling Limitations

- The record count is limited by the browser's element height limit.
- A static height is required on the grid or its parent.
- Batch editing, normal editing, row spanning, column spanning, row template, row virtual scrolling, autofill, and paging are not compatible.
- Programmatic selection with `selectRows` and `selectRow` is not supported.
- Copy-paste and drag-and-drop work only on rows in the viewport.
- Aggregates and group totals use only the rows in the current view. For totals over all records, use group with paging.

## Managing DOM Memory

With DOM virtualization, the grid renders only the rows in the viewport plus a buffer. Two settings in `domVirtualizationSettings` control memory use:

- `rowBuffer` (default `5`): extra rows rendered above and below the viewport. Larger values reduce gaps during fast scrolling but add DOM nodes.
- `maxPoolSize` (default `500`): the most DOM rows rendered at one time.

```vue
<template>
  <ejs-grid :dataSource="data" :enableDomVirtualization="true" :domVirtualizationSettings="domVirtualizationSettings" height="500px">
    <!-- columns -->
  </ejs-grid>
</template>

<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, DomVirtualization } from "@syncfusion/ej2-vue-grids";

const domVirtualizationSettings = { virtualDomType: "Row", rowBuffer: 5 };

provide("grid", [DomVirtualization]);
</script>
```

Use fewer buffer rows (2 or 3) for very large datasets or memory-limited devices.

## Optimize for Large Datasets

Use the setting that fits the data size:

- **Paging:** use it for large datasets that need grouping or editing. See [paging.md](paging.md).
- **Row virtualization or infinite scrolling:** use `enableVirtualization` or `enableInfiniteScrolling` to render only visible rows.
- **Column virtualization:** use `enableColumnVirtualization` when the grid has many columns.
- **Fixed row height:** set `rowHeight` for very large datasets. The grid then skips row measurement.

```vue
<ejs-grid :dataSource="data" height="500px" :enableVirtualization="true" :rowHeight="36"
  :pageSettings="{ pageSize: 50 }"></ejs-grid>
```

For performance details, see [performance.md](performance.md).

## Related References

- [dom-virtualization.md](dom-virtualization.md): DOM pooling and the viewport row model.
- [data-binding.md](data-binding.md): custom binding and `dataStateChange`.
- [performance.md](performance.md): performance tuning.
- [paging.md](paging.md): paging, the alternative to virtual scrolling.
- [frozen.md](frozen.md): frozen rows and columns.

## Options API Difference

- Inject modules with `provide: { grid: [VirtualScroll] }`.
- Get the instance with `this.$refs.grid.ej2Instances`.
- Declare handlers (`rowSelected`, `dataBound`, `created`) in `methods`.
