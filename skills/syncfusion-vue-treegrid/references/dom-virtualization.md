# DOM Virtualization

## Table of Contents
- [When to Use](#when-to-use)
- [Enable DOM Virtualization](#enable-dom-virtualization)
- [domVirtualizationSettings](#domvirtualizationsettings)
- [Dynamic Row Height](#dynamic-row-height)
- [Max Rendered Rows](#max-rendered-rows)
- [Virtual Scroll Mode](#virtual-scroll-mode)
- [Massive Datasets](#massive-datasets)
- [Performance Best Practices](#performance-best-practices)
- [Troubleshooting](#troubleshooting)

## When to Use
- Datasets from thousands to millions of rows
- Keeping memory constant regardless of dataset size
- Browsers limit DOM element height (roughly 17.5–33.5 million px, depending on browser), so only viewport and buffer rows should render

## Enable DOM Virtualization
- Inject the `DomVirtualization` module in `provide('treegrid', [...])`
- Set `:enableDomVirtualization="true"`

```vue
<ejs-treegrid :dataSource="data" :treeColumnIndex="1" childMapping="subtasks"
  :enableDomVirtualization="true" :domVirtualizationSettings="domSettings" height="400">
</ejs-treegrid>
// provide('treegrid', [DomVirtualization])
```

## domVirtualizationSettings

| Property | Type | Default | Description |
|---|---|---|---|
| virtualDomType | string | 'Row' | Dimension to virtualize. Only 'Row' is supported |
| rowBuffer | number | 5 | Extra rows rendered above and below the viewport |
| scrollThrottle | number | 0 | Scroll event debounce, in milliseconds |
| maxPoolSize | number | 500 | Maximum DOM rows rendered at once |
| autoRowHeight | boolean | false | Measure each visible row's height (for templates and text wrap) |

## Dynamic Row Height
- `autoRowHeight: true` measures rows as they enter the viewport. The scroll range can shift and scroll speed can vary when heights differ a lot.
- The `setRowHeight` callback sets each row's height from its data, without DOM measurement.

## Max Rendered Rows
- `maxPoolSize` caps DOM rows. Buffer rows are capped at this value too.
- Keep the default 500. The doc advises against values above 1000 because memory use grows.

## Virtual Scroll Mode
- Setting `enableVirtualization` to true calculates all row positions and loads only visible rows from the server.
- `pageSettings.pageSize` sets how many rows each request fetches. Use 100 or more on fast networks, 25–50 on slow ones.

## Massive Datasets
- The doc's example is 100,000+ rows, with a `rowBuffer` around 2 to cut DOM nodes.
- Scroll speed looks faster with very large datasets, and the scroll thumb shows logical position.
- For datasets beyond browser limits, combine virtualization with pagination or server-side loading.

## Performance Best Practices
- Enable DOM virtualization for 1,000+ rows.
- Buffer: 8–10 for smoother fast scrolling on local data; 2–3 on memory-limited devices.
- Use a fixed `rowHeight` for very large datasets to avoid measurement overhead.
- Avoid `autoRowHeight` with 100,000+ rows. Keep column templates lightweight.

## Troubleshooting
- Blank rows or gaps while scrolling
- Grid freezes or becomes unresponsive
- Scrollbar position looks wrong
- Memory grows during long scrolling
- Data misaligned after sort or filter
