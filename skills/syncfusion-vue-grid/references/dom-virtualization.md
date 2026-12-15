# DOM Virtualization in Vue Grid

## Table of Contents
- [Rules](#rules)
- [What is DOM Virtualization](#what-is-dom-virtualization)
- [When to Use](#when-to-use)
- [Quick Start](#quick-start)
- [Basic Setup](#basic-setup)
- [Configuration](#configuration)
- [Common Settings](#common-settings)
- [Row Height](#row-height)
- [Pool Size and Scroll Throttle](#pool-size-and-scroll-throttle)
- [Detail Template](#detail-template)
- [Virtual Scroll Mode (Server Data)](#virtual-scroll-mode-server-data)
- [Viewport Row Model (Remote Data)](#viewport-row-model-remote-data)
- [Browser Limits and Very Large Datasets](#browser-limits-and-very-large-datasets)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## Rules

> ⚠️ **Fixed Height Required** — You must set a fixed `height` on the Grid. Virtualization cannot work without knowing the viewport size.

> ℹ️ **Module required** — Inject `DomVirtualization` with `provide('grid', [DomVirtualization])`.

> ℹ️ **Paging** — The docs' viewport row model sample uses `allowPaging` together with `enableDomVirtualization`. The old "do not mix with paging" rule is not in the docs for DOM virtualization. (Row virtualization with `enableVirtualization` is not compatible with paging. See [scrolling.md](scrolling.md).)

## What is DOM Virtualization

Only show rows the user can see right now. Hide all other rows.

Instead of creating 100,000 HTML elements for 100,000 rows, virtualization only creates elements for rows visible on screen (~30-50 rows). When the user scrolls, the Grid removes old rows and adds new ones.

**Without virtualization:**
- 100,000 rows = 100,000 DOM elements
- Browser must render all of them
- Slow and uses lots of memory

**With virtualization:**
- 100,000 rows = only ~50 DOM elements at a time
- Browser renders only visible rows
- Fast scrolling and less memory used

## When to Use

**Use virtualization when:**
- ✅ You have 1,000+ rows of data (the docs suggest 10,000+ rows with fewer than 30 columns for row virtualization)
- ✅ User needs to scroll through data quickly
- ✅ Data comes from a server too (see [Viewport Row Model](#viewport-row-model-remote-data))

Browsers limit the height of a div (about 17.5–33.5 million px, depending on the browser). The grid renders only viewport cells plus buffer rows, so memory stays constant for any dataset size.

## Quick Start

The simplest way to enable virtualization:

```vue
<template>
  <div id="app">
    <ejs-grid :dataSource='data' height='500' :enableDomVirtualization='true'>
      <e-columns>
        <e-column field='EmployeeID' headerText='ID' width=80></e-column>
        <e-column field='Name' headerText='Name' width=150></e-column>
      </e-columns>
    </ejs-grid>
  </div>
</template>
<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, DomVirtualization } from "@syncfusion/ej2-vue-grids";

// Your data (1000+ rows)
const data = [
    { EmployeeID: 1, Name: 'John', Department: 'HR' },
    { EmployeeID: 2, Name: 'Sarah', Department: 'IT' },
];

provide('grid', [DomVirtualization]);
</script>
```

**Three required steps:**
1. Set `height='500'` - Grid needs a fixed height to know how many rows to show
2. Add `:enableDomVirtualization='true'` - Turns on virtualization
3. Add `provide('grid', [DomVirtualization]);` - Loads the virtualization module

## Basic Setup

### Simple Example with 100,000 Rows

```vue
<template>
  <div id="app">
    <ejs-grid :dataSource='largeData' height='500' :enableDomVirtualization='true'>
      <e-columns>
        <e-column field='id' headerText='ID' width=80></e-column>
        <e-column field='name' headerText='Name' width=200></e-column>
      </e-columns>
    </ejs-grid>
  </div>
</template>
<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, DomVirtualization } from "@syncfusion/ej2-vue-grids";

// Your data (1000+ rows)
// Generate 100,000 rows of sample data
const largeData = Array.from({ length: 100000 }, (_, i) => ({
    id: i + 1,
    name: `Employee ${i + 1}`,
    salary: Math.floor(Math.random() * 100000)
}));

provide('grid', [DomVirtualization]);
</script>
```

## Configuration

### Basic Setup (Works for Most Cases)

```vue
<template>
  <div id="app">
    <ejs-grid :dataSource='data' height='500' :enableDomVirtualization='true'>
      <e-columns>
        <e-column field='EmployeeID' headerText='ID' width=80></e-column>
        <e-column field='Name' headerText='Name' width=150></e-column>
      </e-columns>
    </ejs-grid>
  </div>
</template>
```

### Faster: Add Fixed Row Height

For best performance with large datasets, set all rows to the same height:

```vue
<template>
  <div id="app">
    <ejs-grid :dataSource='data' height='500' :enableDomVirtualization='true' :rowHeight='40'>
      <e-columns>
        <e-column field='EmployeeID' headerText='ID' width=80></e-column>
        <e-column field='Name' headerText='Name' width=150></e-column>
      </e-columns>
    </ejs-grid>
  </div>
</template>
```

**Why fixed height is faster:** Grid doesn't need to calculate row heights while scrolling.

### Custom: Adjust Buffer Size

Buffer = extra rows rendered above/below visible area (default is 5)

```vue
<template>
  <div id="app">
    <ejs-grid :dataSource='data' height='500' :enableDomVirtualization='true' :domVirtualizationSettings='domVirtualizationSettings'>
      <e-columns>
        <e-column field='EmployeeID' headerText='ID' width=80></e-column>
        <e-column field='Name' headerText='Name' width=150></e-column>
      </e-columns>
    </ejs-grid>
  </div>
</template>
<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, DomVirtualization } from "@syncfusion/ej2-vue-grids";

// Your data (1000+ rows)
const data = [
    { EmployeeID: 1, Name: 'John', Department: 'HR' },
    { EmployeeID: 2, Name: 'Sarah', Department: 'IT' },
];

const domVirtualizationSettings = { rowBuffer: 10 };

provide('grid', [DomVirtualization]);
</script>
```

**When to adjust buffer:**
- **Increase (10-15):** Smoother scrolling on slow devices (uses more memory)
- **Decrease (2-3):** Save memory on devices with limited RAM

## Common Settings

| Setting | What It Does | Example | Notes |
|---------|-------------|---------|-------|
| `height` | Viewport height | `height='600'` | **Required** - must be in pixels |
| `enableDomVirtualization` | Turn on virtualization | `true` | **Required** |
| `rowHeight` | Row height in pixels | `:rowHeight='40'` | Use fixed height for best performance |
| `domVirtualizationSettings = { rowBuffer: 5 }` | Extra rows above/below | `rowBuffer: 5` | Higher = smoother but uses more memory |

### domVirtualizationSettings properties

All are optional.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `virtualDomType` | string | `'Row'` | Virtualization dimension. Only `'Row'` is supported. |
| `rowBuffer` | number | `5` | Extra rows rendered above and below the viewport. |
| `scrollThrottle` | number | `0` | Scroll event debounce in milliseconds. |
| `maxPoolSize` | number | `500` | Maximum number of DOM rows rendered at once. |
| `autoRowHeight` | boolean | `false` | Measures row height automatically for variable-height rows (column templates, text wrap). |

DOM row virtualization renders only the visible rows plus buffer rows. All columns stay in the DOM, so horizontal scrolling is simple and all columns stay reachable.

```javascript
const domVirtualizationSettings = { virtualDomType: 'Row', rowBuffer: 5 };
```

**Buffer tuning:** larger buffers (5–10) reduce gaps during fast scrolling but add DOM nodes and memory. Smaller buffers (2–3) save DOM nodes but may show gaps. Start with the default.

## Row Height

- **Static row height:** set `rowHeight`. The grid skips measurement. This is the best choice for very large datasets.
- **Automatic measurement:** set `domVirtualizationSettings.autoRowHeight` to `true`. The grid measures each visible row after rendering. Use it with column templates or text wrap.
- **Callback:** use the `setRowHeight` callback to return a height from the row data, with no DOM measurement. (The docs name the callback but show no code. Check the API reference for its signature.)

Heights are measured lazily, only for visible and buffer rows. This has side effects:
- The scroll range changes as rows are measured. The thumb may lag or jump.
- Rows below can shift when you scroll up to rows not measured before.
- Scroll speed looks uneven when row heights differ a lot.

Avoid `autoRowHeight` with 100,000+ rows when possible.

## Pool Size and Scroll Throttle

- `maxPoolSize` (default `500`) is a hard cap on rendered DOM rows. Calculated buffer rows are capped at it. Raise it only for tall viewports on fast devices. Avoid values above `1000` (more memory).
- `scrollThrottle` (default `0`) is a synchronous scroll handler. It suits local data on modern devices. Virtual scroll mode (`enableVirtualization`) uses an automatic throttle (200 ms in Chrome, 100 ms in other browsers). For virtual scroll mode on slow networks, the doc suggests `300`.

## Detail Template

DOM virtualization supports detail templates. Set `detailTemplateHeight` (pixels). The grid needs it to calculate scroll positions and which rows to render.

## Virtual Scroll Mode (Server Data)

For server-side loading, set `enableVirtualization` to `true` and inject `VirtualScroll`. The grid calculates row positions by math, then requests only the visible range. Only `pageSize` rows are held in memory.

```vue
<script setup>
import { provide } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, VirtualScroll } from "@syncfusion/ej2-vue-grids";
import { DataManager, WebApiAdaptor } from "@syncfusion/ej2-data";

const data = new DataManager({ url: 'your-service-url', adaptor: new WebApiAdaptor() });
const pageSettings = { pageSize: 50 };   // rows per request
provide('grid', [VirtualScroll]);
</script>
```

- Faster networks: raise `pageSize` to 100+ and the buffer to 8–10.
- Slower networks: lower `pageSize` to 25–50 and the buffer to 2–3.

## Viewport Row Model (Remote Data)

The grid renders only the rows in the active viewport. With remote data, the server returns the requested rows, then DOM virtualization renders only the visible ones. Paging, infinite scrolling and virtual scrolling are built on this mechanism.

**With paging (`DomVirtualization`, `Sort`, `Filter`, `Toolbar`, `Page`):**

```vue
<ejs-grid ref="grid" :dataSource="dataManager" :query="query" height="440"
  :enableDomVirtualization="true" :domVirtualizationSettings="domVirtualizationSettings"
  :pageSettings="pageSettings" :enableVirtualMaskRow="true"
  :allowPaging="true" :allowSorting="true" :allowFiltering="true" :filterSettings="filterSettings">
  <!-- columns, one with isPrimaryKey -->
</ejs-grid>

<script setup>
import { DataManager, UrlAdaptor, Query } from "@syncfusion/ej2-data";
const dataManager = new DataManager({ url: 'your-service-url', adaptor: new UrlAdaptor() });
const query = new Query().addParams('dataCount', '100000');
const domVirtualizationSettings = { rowBuffer: 5 };
provide('grid', [DomVirtualization, Sort, Filter, Toolbar, Page]);
</script>
```

**With virtual scrolling:** also set `:enableVirtualization="true"` and inject `VirtualScroll` instead of `Page`.

`enableVirtualMaskRow` shows placeholder (mask) rows while data loads.

**Server-side data operations (custom binding).** The grid sends the filter, sort and paging state through `dataStateChange`. Your code applies it and returns `{ result, count }`. The doc simulates a server with a local `DataManager` and `Query`, and injects `DomVirtualization`, `Sort`, `Filter`, `Page`, `InfiniteScroll`:

```javascript
const processRequest = (request) => {
  const query = new Query();
  if (request.where && request.where.length) query.where(buildPredicate(request.where[0]));
  if (request.sorted && request.sorted.length) {
    request.sorted.forEach((s) => query.sortBy(s.name, s.direction));
  }
  const skip = request.skip || 0;
  const take = request.take || pageSize;
  query.page(Math.floor(skip / take) + 1, take).requiresCount();
  new DataManager(localData).executeQuery(query).then((e) => {
    gridData.value = { result: e.result, count: e.count };
  });
};
```

Grid markup for this sample: `:dataSource="gridData" :dataStateChange="processRequest" :enableInfiniteScrolling="true" :domVirtualizationSettings="domVirtualizationSettings"`. See [data-binding.md](data-binding.md#custom-binding-ssrm) for the full custom binding flow.

## Browser Limits and Very Large Datasets

| Browser | Max div height | Max rows at 100 px |
|---------|----------------|--------------------|
| Chrome 120+ | ~32,000,000 px | ~320,000 |
| Firefox 121+ | ~32,000,000 px | ~320,000 |
| Safari 17+ | ~16,000,000 px | ~160,000 |
| Edge 120+ | ~32,000,000 px | ~320,000 |

Past these limits the grid maps logical row positions to physical positions with row offsets. It can show 500,000+ rows. Use a small buffer (`rowBuffer: 2`) for 100,000+ rows.

Effects with very large datasets:
- Scroll speed looks faster because the rows are compressed into the available height.
- The scroll thumb shows the logical row position.
- Memory stays constant: only viewport and buffer rows are in the DOM.
- For datasets far beyond the limits, combine virtualization with paging or load data progressively from the server.

## Best Practices

- Use DOM row virtualization for large datasets (1,000+ rows).
- Pick the buffer by data: 8–10 for local data with fast scrolling, 2–3 for low-memory devices.
- Use a fixed `rowHeight` for very large datasets.
- Keep column templates simple (text or light inline elements).

## Troubleshooting

### Problem: Blank rows or gaps while scrolling

**Cause:** buffer too small. **Solution:** raise `rowBuffer` to 8–10.

### Problem: Grid freezes or is unresponsive

**Cause:** buffer too large, so too many DOM nodes. **Solution:** for datasets over 100,000 rows, lower the buffer to 2–3.

### Problem: Scrollbar position looks wrong or jumps

**Cause:** inconsistent or dynamic row heights. **Solution:** use a fixed `rowHeight`, or a `setRowHeight` callback that returns consistent values.

### Problem: Memory grows during long scrolling

**Cause:** buffer too large or pooling not efficient. **Solution:** lower the buffer and check `maxPoolSize`.

### Problem: Rows blank or misaligned after sorting or filtering

**Cause:** virtualization state not in sync with the data change. **Solution:** call `refresh()` on the grid.


### Problem: Scrolling feels choppy/laggy

**Causes & Solutions:**
1. **Complex column templates** → Simplify them (remove heavy components)
2. **Row height not fixed** → Use `:rowHeight='40'`
3. **Buffer too small** → Increase `rowBuffer: 8`

```vue
<ejs-grid :dataSource='data' height='500' :enableDomVirtualization='true' :domVirtualizationSettings='{ rowBuffer: 10 }' :rowHeight='40'>
```

### Problem: Seeing white gaps when scrolling fast

**Cause:** Buffer size too small

**Solution:**
```vue
<ejs-grid height='500' :enableDomVirtualization='true' :domVirtualizationSettings='{ rowBuffer: 8 }'>
```

### Problem: Virtualization not working

**Cause:** Missing fixed height

**Solution:**
```vue
<template>
  <div id="app">
    <ejs-grid :dataSource='data' height='500' :enableDomVirtualization='true'>
      <e-columns>
        <e-column field='EmployeeID' headerText='ID' width=80></e-column>
      </e-columns>
    </ejs-grid>
  </div>
</template>
```

### Problem: Grid is too slow with 100,000+ rows

**Solutions (in order):**
1. Use fixed `:rowHeight` (biggest impact)
2. Simplify column templates
3. Reduce buffer size if memory is low

```vue
<template>
  <div id="app">
    <ejs-grid :dataSource='data' height='500' :enableDomVirtualization='true' :domVirtualizationSettings='{ rowBuffer: 5 }' :rowHeight='40'>
      <e-columns>
        <e-column field='EmployeeID' headerText='ID' width=80></e-column>
        <e-column field='Name' headerText='Name' width=150></e-column>
      </e-columns>
    </ejs-grid>
  </div>
</template>
```