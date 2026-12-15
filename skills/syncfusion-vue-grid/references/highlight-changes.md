# Highlight Changes (Flash Cell) in Vue Grid

Highlight changes is the **flash cell** feature. A cell flashes briefly when its value changes, then fades out. It suits real-time dashboards, financial apps and monitoring systems that refresh data often.

## Table of Contents
- [When to Use](#when-to-use)
- [Enable Flashing Cells](#enable-flashing-cells)
- [Customize Flash Settings](#customize-flash-settings)
- [Programmatically Flash Cells](#programmatically-flash-cells)
- [Customize Highlight Appearance with CSS](#customize-highlight-appearance-with-css)
- [Options API Difference](#options-api-difference)
- [Related APIs](#related-apis)

## When to Use

- Show users which cells changed after a live update.
- Draw attention to values updated with `setCellValue`, `setRowData` or an edit save.
- Flash rows, columns or cells on demand with `flashCells`, with no data change.

**Required module:** `Highlight` (inject with `provide('grid', [Highlight])`).

## Enable Flashing Cells

Set `enableHighlightOnDataChange` to `true`. The default is `false`. The grid flashes a cell after `setCellValue`, `setRowData` and edit saves.

The grid needs a primary key to find the row. Set `isPrimaryKey` to `true` on one column.

```vue
<template>
  <button class="e-btn" @click="updatePrices">Update prices</button>
  <ejs-grid ref="grid_" :dataSource="data" height="300" :enableHighlightOnDataChange="true">
    <e-columns>
      <e-column field="Symbol" headerText="Symbol" width="110" :isPrimaryKey="true"></e-column>
      <e-column field="Company" headerText="Company" width="180"></e-column>
      <e-column field="Price" headerText="Price" width="120" format="C2" textAlign="Right"></e-column>
      <e-column field="Volume" headerText="Volume" width="140" format="N0" textAlign="Right"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide, ref } from "vue";
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Highlight } from "@syncfusion/ej2-vue-grids";
import { data } from "./datasource.js";

provide("grid", [Highlight]);
const grid_ = ref(null);

const updatePrices = () => {
  const grid = grid_.value;
  ["AAPL", "NVDA", "TSLA"].forEach((symbol) => {
    grid.setCellValue(symbol, "Price", +(100 + Math.random() * 150).toFixed(2));
  });
};
</script>
```

> To skip flashing for one column, set `enableHighlightOnDataChange` to `false` on that column.

## Customize Flash Settings

Use `highlightSettings` to control how the flash looks.

| Property | Description | Default |
| --- | --- | --- |
| `color` | Color of the highlight. An empty value uses the theme color. | theme color |
| `flashDuration` | Time in milliseconds the highlight stays visible before the fade starts. | `500` |
| `fadeDuration` | Time in milliseconds for the highlight to fade back to normal. | `1000` |

```vue
<ejs-grid ref="grid_" :dataSource="data" height="300"
  :enableHighlightOnDataChange="true" :highlightSettings="highlightSettings">
  <!-- columns, one with isPrimaryKey -->
</ejs-grid>

<script setup>
const highlightSettings = { color: "#ffb347", flashDuration: 500, fadeDuration: 1000 };

// Change settings at run time
const applySettings = () => {
  const grid = grid_.value;
  grid.highlightSettings.color = "#00a653";
  grid.highlightSettings.flashDuration = 800;
  grid.highlightSettings.fadeDuration = 1500;
};
</script>
```

## Programmatically Flash Cells

Call `flashCells` to flash cells without a data change. It works even when `enableHighlightOnDataChange` is `false`.

| Option | Description |
| --- | --- |
| `rowNodes` | Row indexes, row elements, row objects or row data. Omit it to flash all rows. |
| `columns` | Field names of the columns to flash. Omit it to flash all columns. |
| `highlightSettings` | Flash settings for this call only. They override the grid settings. |

```javascript
const grid = grid_.value;

// Flash the selected rows
const rows = grid.getSelectedRowIndexes();
if (rows.length) grid.flashCells({ rowNodes: rows });

// Flash a whole column
grid.flashCells({ columns: ["Exposure"] });

// Flash specific cells (rows 0 and 2, two columns)
grid.flashCells({ rowNodes: [0, 2], columns: ["Rating", "Exposure"] });
```

## Customize Highlight Appearance with CSS

The grid adds the `e-grid-cell-changed` class to a flashed cell and `e-grid-row-changed` to a flashed row. It also sets CSS variables on the cell. Override them to match your branding.

| CSS variable | Description |
| --- | --- |
| `--e-grid-change-highlight-color` | Color of the highlight on the changed cell. |
| `--e-grid-highlight-flash-duration` | Time the highlight stays visible before the fade starts. |
| `--e-grid-highlight-fade-duration` | Time for the highlight to fade back to normal. |

```css
#Grid {
  --e-grid-change-highlight-color: #0b6e4f;
  --e-grid-highlight-flash-duration: 800ms;
  --e-grid-highlight-fade-duration: 1500ms;
}

#Grid td.e-grid-cell-changed {
  font-weight: 600;
}
```

## Options API Difference

- Use `provide: { grid: [Highlight] }` instead of `provide('grid', ...)`.
- Get the instance with `this.$refs.grid.ej2Instances` and call `setCellValue`, `flashCells` or change `highlightSettings` on it.

## Related APIs

| API | Type | Description |
| --- | --- | --- |
| `enableHighlightOnDataChange` | Property (grid and column) | Flashes a cell when its value changes. Grid default is `false`. |
| `highlightSettings` | Property | Color, flash duration and fade duration of the highlight. |
| `isPrimaryKey` | Column property | Marks the column the grid uses to find the changed row. |
| `flashCells` | Method | Flashes rows, columns or cells without a data change. With no options it flashes all rows and columns. |
| `setCellValue` | Method | Updates one cell by primary key value and field name. The cell flashes when highlighting is on. |
| `setRowData` | Method | Updates a row by primary key value. Changed cells flash when highlighting is on. |

See also: [updating-data.md](updating-data.md) for `setCellValue`, `setRowData` and their async variants.
