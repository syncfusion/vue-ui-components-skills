# Integrate Chart in Grid

## Table of Contents
- [When to Use](#when-to-use)
- [Packages and Styles](#packages-and-styles)
- [Chart via Context Menu](#chart-via-context-menu)
- [Chart Types](#chart-types)
- [GridChart Options](#gridchart-options)
- [Export from GridChart](#export-from-gridchart)
- [Property Panel](#property-panel)
- [Customize the Chart Model](#customize-the-chart-model)
- [updateChartSettings](#updatechartsettings)
- [Complete Example](#complete-example)

## When to Use
Use this when users must turn selected Grid rows into a Chart (bar, line, pie and others) from the context menu. Useful for dashboards and reports.

## Packages and Styles

```bash
npm install @syncfusion/ej2-grid-chart --save
```

Minimum dependencies: `@syncfusion/ej2-grid-chart`, `@syncfusion/ej2-vue-grids`, `ej2-base`, `ej2-buttons`, `ej2-dropdowns`, `ej2-grids`, `ej2-inputs`, `ej2-navigations`, `ej2-popups`, `ej2-splitbuttons`, `ej2-notifications`, `ej2-calendars`, `ej2-charts`.

```css
@import "../node_modules/@syncfusion/ej2-material3-theme/styles/grid/index.css";
@import "../node_modules/@syncfusion/ej2-material3-theme/styles/grid-chart/index.css";
```

> Import CSS in the order of the dependency graph.

## Chart via Context Menu

Required module: `ContextMenu` (from `@syncfusion/ej2-vue-grids`). `GridChart` comes from `@syncfusion/ej2-grid-chart`.

Steps:
1. Inject `ContextMenu`.
2. Set `contextMenuItems` to chart type names.
3. Create a `GridChart` instance in the Grid `created` event.
4. In `contextMenuClick`, call `gridChart.render(chartArgs, model, categorySeries)`.

`contextMenuClick` args used: `args.chartType` (selected type), `args.gridInstance` (Grid), `args.records` (selected records).

`render` arguments:

| Argument | Meaning |
|----------|---------|
| `chartArgs` | `{ gridInstance, chartType, records }` |
| `chartModel` / `model` | `{ chart: ChartModel, accumulationChart: AccumulationChartModel }` for axes, labels, legends, tooltips and so on |
| `categorySeries` | `{ category: [...fields], series: [...fields] }`. Category fields define the grouping axis. Series fields define the plotted values. |

Select rows first (use `selectionSettings: { type: 'Multiple' }` and a checkbox column), then right-click.

## Chart Types

`contextMenuItems`: `'Bar'`, `'StackingBar'`, `'StackingBar100'`, `'Pie'`, `'Column'`, `'StackingColumn'`, `'StackingColumn100'`, `'Line'`, `'StackingLine'`, `'StackingLine100'`, `'Area'`, `'StackingArea'`, `'StackingArea100'`, `'Scatter'`.

## GridChart Options

| Option | Purpose |
|--------|---------|
| `enableRtl` | Copy from the Grid |
| `locale` | Copy from the Grid |
| `allowExport` | Adds an export option to the popup toolbar |
| `enablePropertyPanel` | Shows the property panel (default off) |
| `updateChartSettings` | Callback when the user changes settings in the property panel |

## Export from GridChart

Set `allowExport: true`. An export option appears in the chart popup toolbar. Formats: PDF, CSV, Print, JPEG, XLSX, SVG, PNG.

## Property Panel

Set `enablePropertyPanel: true`. The panel appears beside the chart popup with three sections:
- **Chart Types**: Column, Line, Pie and others.
- **Chart Data**: category axis and series fields.
- **Formatting Options**: Chart Style (margin, color), Title Style (legend visibility, font, size, color, position; series tooltips, color, data labels), Axes (category or value type, reverse order, title and label text, font, size, color, rotation).

## Customize the Chart Model

Put a `chartModel` in `model.chart` for Cartesian charts. Put an accumulation model in `model.accumulationChart` for Pie. Chart events (such as `load`) can be set inside these models.

```js
const chartModel = {
  primaryXAxis: { valueType: 'Category', labelRotation: 315 },
  margin: { top: 20, bottom: 20, right: 20, left: 20 },
  tooltip: { enable: true, textStyle: { size: '16px', fontFamily: 'Arial, Helvetica, sans-serif' } },
  title: 'Sales Data',
  titleStyle: { size: '24px', fontFamily: 'Arial, Helvetica, sans-serif', fontWeight: 'Bold' },
  subTitle: 'Sales data for various products over the months',
  load: (args) => { if (args.chart.titleStyle) args.chart.titleStyle.color = '#1976d2'; }
};
const model = { chart: chartModel, accumulationChart: { title: 'Sales Distribution' } };
```

## updateChartSettings

Fires when the user changes chart properties in the property panel. Read `args.changes.chart`. Example: keep margins at 20 or more.

```js
const updateChartSettings = (args) => {
  const chart = args.changes?.chart;
  if (!chart) return;
  const m = chart.margin;
  if (m && !isNullOrUndefined(m)) {   // isNullOrUndefined from '@syncfusion/ej2-base'
    if (m.top < 20) m.top = 20;
    if (m.bottom < 20) m.bottom = 20;
    if (m.left < 20) m.left = 20;
    if (m.right < 20) m.right = 20;
  }
};
```

## Complete Example

Composition API:

```vue
<template>
  <ejs-grid ref="gridInstance" id="GridChart" :dataSource="data" :height="417" :allowSelection="true"
    :selectionSettings="selectionSettings" :contextMenuItems="contextMenuItems"
    :contextMenuClick="contextMenuClick" :created="created">
    <e-columns>
      <e-column type="checkbox" width="50"></e-column>
      <e-column field="Product" headerText="Products" width="200"></e-column>
      <e-column field="Month" headerText="Month" width="140"></e-column>
      <e-column field="Online" headerText="Online" format="C2" textAlign="Right" width="160"></e-column>
      <e-column field="Retail" headerText="Retail" format="C2" textAlign="Right" width="160"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, ContextMenu } from '@syncfusion/ej2-vue-grids';
import { GridChart } from '@syncfusion/ej2-grid-chart';
import { provide, ref } from 'vue';
import { salesDatas } from './datasource.js';

const gridInstance = ref(null);
const gridChart = ref(null);
const data = salesDatas;
const selectionSettings = { type: 'Multiple' };
const contextMenuItems = ['Bar', 'Pie', 'Column', 'Line', 'Area', 'Scatter'];

const created = () => {
  gridChart.value = new GridChart({
    enablePropertyPanel: true,
    allowExport: true,
    enableRtl: gridInstance.value.enableRtl,
    locale: gridInstance.value.locale
  });
};

const contextMenuClick = (args) => {
  if (args.chartType && args.gridInstance) {
    const chartArgs = { gridInstance: args.gridInstance, chartType: args.chartType, records: args.records };
    const model = { chart: { primaryXAxis: { valueType: 'Category', labelRotation: 315 } }, accumulationChart: {} };
    const categorySeries = { category: ['Product', 'Month'], series: ['Online', 'Retail'] };
    gridChart.value.render(chartArgs, model, categorySeries);
  }
};

provide('grid', [ContextMenu]);
</script>
```

Options API differences:
- Register `components` and set `provide: { grid: [ContextMenu] }`.
- Read the Grid with `this.$refs.gridInstance.$el.ej2_instances[0]` in `created`.
- Keep `gridChart` in `data` and call `this.gridChart.render(...)`.
