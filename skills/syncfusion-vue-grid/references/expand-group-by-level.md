# Expand Group by Level in the Vue Grid

## Table of Contents
- [When to Use](#when-to-use)
- [Expand by Group Level](#expand-by-group-level)
- [Expand with a Callback](#expand-with-a-callback)
- [Sticky Group Caption Row](#sticky-group-caption-row)

## When to Use

When data is grouped by several columns, every group is expanded by default. Use `groupSettings` to open only some groups at first, or to keep the caption row of the current group visible while scrolling. Provide the `Group` module and set `allowGrouping` to `true`.

## Expand by Group Level

Set `groupSettings.defaultExpanded` to the deepest level to expand. Levels start at `1` for the first grouped column.

| Value | Result |
| --- | --- |
| `1`, `2`, ... | Expands groups down to that level. Deeper groups stay collapsed. |
| `-1` | Expands all groups. |
| `0` | Collapses all groups. |

```html
<ejs-grid :dataSource='data' :allowGrouping='true' :groupSettings='groupSettings' height='400px'>
  <e-columns>
    <e-column field='OrderID' headerText='Order ID' textAlign='Right' width=120></e-column>
    <e-column field='ShipCity' headerText='Ship City' width=140></e-column>
    <e-column field='ShipCountry' headerText='Ship Country' width=140></e-column>
  </e-columns>
</ejs-grid>
```

```js
// Expands the ShipCountry groups; the ShipCity groups stay collapsed.
const groupSettings = { columns: ['ShipCountry', 'ShipCity'], defaultExpanded: 1 };
provide('grid', [Group]);
```

**Options API:** keep `groupSettings` in `data()` and use `provide: { grid: [Group] }`.

## Expand with a Callback

Use `groupSettings.isGroupOpenByDefault` to decide group by group. It runs for each caption row and returns `true` to expand. The argument has `field`, `key` and `level`.

```js
const groupSettings = {
  columns: ['Category', 'Region'],
  isGroupOpenByDefault: (args) => args.level === 1 && args.key === 'Beverages'
};
```

> Group keys are unique only inside their parent group, so check `level` along with `key`. When `isGroupOpenByDefault` is defined, it takes precedence over `defaultExpanded` for the groups it runs on.

## Sticky Group Caption Row

Set `groupSettings.enableSticky` to `true` to keep the caption row of the current group at the top of the content area while scrolling.

```js
const groupSettings = { columns: ['state', 'portfolioType'], defaultExpanded: 1, enableSticky: true };
```

> The Grid needs a fixed `height` so the content area scrolls.

See the [expand group by level documentation](https://help.syncfusion.com/grid-sdk/vue/data-grid/grouping/expand-group-by-level) for full samples.
