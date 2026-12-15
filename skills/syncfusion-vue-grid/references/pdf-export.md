# PDF Export

## Table of Contents
- [When to Use](#when-to-use)
- [Basic PDF Export](#basic-pdf-export)
- [Export Options](#export-options)
- [Customize Export](#customize-export)
- [Header and Footer](#header-and-footer)
- [Advanced Features](#advanced-features)

## When to Use

Use this reference when you need to:
- Export grid data to PDF format
- Export current page, selected records, or all data
- Add headers, footers, and custom content
- Configure page orientation and size
- Apply styling and formatting to PDF exports
- Export grouped or filtered data

## Basic PDF Export

### Enable PDF Export
```vue
<template>
  <ejs-grid 
    ref="grid"
    :dataSource="data" 
    :toolbar="toolbarOptions" 
    :allowPdfExport="true"
    :toolbarClick="toolbarClick"
    height="272px">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" textAlign="Right" width="90"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="100"></e-column>
      <e-column field="ShipCity" headerText="Ship City" width="100"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Toolbar, PdfExport } from "@syncfusion/ej2-vue-grids";
import { provide, ref } from 'vue';

const grid = ref(null);
const toolbarOptions = ['PdfExport'];

const toolbarClick = (args) => {
  if (args.item.id === 'Grid_pdfexport') {
    grid.value.pdfExport();
  }
};

provide('grid', [Toolbar, PdfExport]);
</script>
```

## Export Options

### Export Current Page Only
```javascript
const toolbarClick = (args) => {
  if (args.item.id === 'Grid_pdfexport') {
    let pdfExportProperties = {
      exportType: 'CurrentPage'
    };
    grid.value.pdfExport(pdfExportProperties);
  }
};
```

### Export Selected Records
```javascript
const toolbarClick = (args) => {
  if (args.item.id === 'Grid_pdfexport') {
    let selectedRecords = grid.value.getSelectedRecords();
    let pdfExportProperties = {
      dataSource: selectedRecords
    };
    grid.value.pdfExport(pdfExportProperties);
  }
};
```

### Export Filtered Records
```javascript
const toolbarClick = (args) => {
  if (args.item.id === 'Grid_pdfexport') {
    let filteredRecords = grid.value.getFilteredRecords();
    let pdfExportProperties = {
      dataSource: filteredRecords
    };
    grid.value.pdfExport(pdfExportProperties);
  }
};
```

## Customize Export

### Change Page Orientation
```javascript
const pdfExportProperties = {
  pageOrientation: 'Landscape'  // or 'Portrait'
};
grid.value.pdfExport(pdfExportProperties);
```

Supported orientations: `Portrait` (default) and `Landscape`.

### Change Page Size
```javascript
const pdfExportProperties = {
  pageSize: 'A4'  // or other supported sizes
};
grid.value.pdfExport(pdfExportProperties);
```

Supported page sizes: Letter, Note, Legal, A0-A9, B0-B5, Archa, Archb, Archc, Archd, Arche, Flsa, HalfLetter, Letter11x17, Ledger.

### Define Custom File Name
```javascript
const pdfExportProperties = {
  fileName: 'OrdersReport.pdf'
};
grid.value.pdfExport(pdfExportProperties);
```

### Customize Columns on Export
```javascript
const toolbarClick = (args) => {
  if (args.item.id === 'Grid_pdfexport') {
    const pdfExportColumns = [
      { field: 'OrderID', textAlign: 'Right', width: '90' },
      { field: 'CustomerID', headerText: 'Customer Name', width: '100' },
      { field: 'Freight', textAlign: 'Center', width: '80' }
    ];
    let pdfExportProperties = {
      columns: pdfExportColumns
    };
    grid.value.pdfExport(pdfExportProperties);
  }
};
```

### Include Hidden Columns
```javascript
const pdfExportProperties = {
  includeHiddenColumn: true
};
grid.value.pdfExport(pdfExportProperties);
```

### Horizontal Overflow
Set `allowHorizontalOverflow` in `pdfExportProperties` to fit all columns when there are too many for one page width.

```javascript
grid.value.pdfExport({ allowHorizontalOverflow: true });
```

### Export as Blob
Pass `true` as the fourth argument: `pdfExport(null, null, null, true)`. The promise is returned in `pdfExportComplete`.

```vue
<template>
  <ejs-grid 
    ref="grid"
    :dataSource="data" 
    :toolbar="toolbarOptions" 
    :allowPdfExport="true"
    :toolbarClick="toolbarClick"
    :pdfExportComplete="pdfExportComplete">
    <e-columns>
      <e-column field="OrderID" width="90"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
const pdfExportComplete = (args) => {
  args.promise.then((e) => {
    exportBlob(e.blobData);
  });
};

const exportBlob = (blob) => {
  const a = document.createElement('a');
  document.body.appendChild(a);
  a.style.display = 'none';
  const url = window.URL.createObjectURL(blob);
  a.href = url;
  a.download = 'Export.pdf';
  a.click();
  window.URL.revokeObjectURL(url);
  document.body.removeChild(a);
};
</script>
```

## Header and Footer

### Add Header Text
```javascript
const pdfExportProperties = {
  header: {
    fromTop: 0,
    height: 130,
    contents: [
      {
        type: 'Text',
        value: 'Exported Document Of Customers',
        position: { x: 200, y: 50 },
        style: { textBrushColor: '#000000', fontSize: 20 }
      }
    ]
  }
};
grid.value.pdfExport(pdfExportProperties);
```

### Add Header with Image and Line
```javascript
const pdfExportProperties = {
  header: {
    fromTop: 0,
    height: 130,
    contents: [
      {
        type: 'Line',
        style: { penColor: '#000080', penSize: 2, dashStyle: 'Solid' },
        points: { x1: 0, y1: 4, x2: 685, y2: 4 }
      },
      {
        type: 'Image',
        src: imageBase64,
        position: { x: 40, y: 10 },
        size: { height: 100, width: 150 }
      }
    ]
  }
};
```

### Add Footer with Page Numbers
```javascript
const pdfExportProperties = {
  footer: {
    fromBottom: 10,
    height: 60,
    contents: [
      {
        type: 'PageNumber',
        pageNumberType: 'Arabic',
        format: 'Page {$current} of {$total}',
        position: { x: 0, y: 25 },
        style: { textBrushColor: '#4169e1', fontSize: 15, hAlign: 'Center' }
      }
    ]
  }
};
```

## Advanced Features

### Conditional Cell Formatting
```javascript
const pdfQueryCellInfo = (args) => {
  if (args.column.field === 'Freight') {
    if (args.value < 30) {
      args.style = { backgroundColor: '#99ffcc' };
    } else if (args.value < 60) {
      args.style = { backgroundColor: '#ffffb3' };
    } else {
      args.style = { backgroundColor: '#ff704d' };
    }
  }
};
```

### Show Spinner During Export
```javascript
const toolbarClick = (args) => {
  if (args.item.id === 'Grid_pdfexport') {
    grid.value.showSpinner();
    grid.value.pdfExport();
  }
};

const pdfExportComplete = () => {
  grid.value.hideSpinner();
};
```

### Export Hierarchical Grid
```javascript
const toolbarClick = (args) => {
  if (args.item.id === 'Grid_pdfexport') {
    const exportProperties = {
      hierarchyExportMode: 'All'  // 'Expanded', 'All', or 'None'
    };
    grid.value.pdfExport(exportProperties);
  }
};
```

### Font and Color Customization
```javascript
import { PdfStandardFont, PdfFontFamily, PdfFontStyle } from '@syncfusion/ej2-pdf-export';

const pdfExportProperties = {
  theme: {
    header: {
      font: new PdfStandardFont(PdfFontFamily.TimesRoman, 11, PdfFontStyle.Bold),
      fontColor: '#000080',
      bold: true
    },
    record: {
      font: new PdfStandardFont(PdfFontFamily.TimesRoman, 10),
      fontColor: '#B22222'
    }
  }
};
```

### Export Multiple Grids

**Same Page:**
```javascript
const appendPdfExportProperties = {
  multipleExport: { type: 'AppendToPage', blankSpace: 10 }
};
firstGrid.value.pdfExport(appendPdfExportProperties, true);
```

**New Page:**
```javascript
const appendPdfExportProperties = {
  multipleExport: { type: 'NewPage' }
};
firstGrid.value.pdfExport(appendPdfExportProperties, true);
```

### Repeat Header on Every Page
```javascript
const pdfHeaderQueryCellInfo = (args) => {
  args.cell.row.pdfGrid.repeatHeader = true;
};
```

### Export with Row and Column Spanning
```javascript
const queryCellInfo = (args) => {
  if (args.data.OrderID === 10248 && args.column.field === 'CustomerID') {
    args.rowSpan = 2;
  }
};

const pdfQueryCellInfo = (args) => {
  if (args.data.OrderID === 10248 && args.column.field === 'CustomerID') {
    args.cell.rowSpan = 2;
  }
};
```

### Remove Header Row While Exporting
```javascript
const pdfHeaderQueryCellInfo = (args) => {
  args.cell.value = '';
  if (args.cell.value === '') {
    args.cell.height = '';
  }
};
```


## Additional Options and Patterns

### Module and Setup
Set `allowPdfExport` to `true` and inject `PdfExport` (with `Toolbar` for the toolbar item). Options API: `provide: { grid: [Toolbar, PdfExport] }`, and use `this.$refs.grid.pdfExport()`. The toolbar item id is `<gridId>_pdfexport`. Other modules by feature: `Page` (current page), `Filter`, `Group`, `DetailRow` (hierarchy), `Aggregate`.

### pdfExportProperties Reference

| Property | Purpose |
|---|---|
| `exportType` | `CurrentPage` or `AllPages` |
| `dataSource` | Custom, selected or filtered data. Use the same `field` names as the grid columns. |
| `includeHiddenColumn` | Export hidden columns |
| `columns` | Custom export columns (`field`, `headerText`, `textAlign`, `width`). Can include fields not in the grid. |
| `pageOrientation` | `Portrait` or `Landscape` |
| `pageSize` | Page size such as `A4` |
| `fileName` | Output file name |
| `allowHorizontalOverflow` | Fit all columns across the page |
| `header` / `footer` | Header and footer content |
| `theme` | `header`, `caption`, `record` styles and fonts |
| `hierarchyExportMode` | `Expanded` (default), `All`, `None` |
| `multipleExport` | `type` (`AppendToPage` or `NewPage`) and `blankSpace` |

`pdfExport(properties, isMultipleExport, pdfDoc, isBlob)`.

### Header and Footer Content Types
Header and footer use `fromTop` / `fromBottom`, `height` and a `contents` array.

| `type` | Key properties |
|---|---|
| `Text` | `value`, `position`, `style` (`textBrushColor`, `fontSize`) |
| `Line` | `points` (`x1,y1,x2,y2`), `style` (`penColor`, `penSize`, `dashStyle`) |
| `PageNumber` | `pageNumberType`, `format`, `position`, `style` (`hAlign`) |
| `Image` | `src` (file or base64 JPEG), `position`, `size` |

- Line `dashStyle`: `Dash`, `Dot`, `DashDot`, `DashDotDot`, `Solid`.
- Page number types: `LowerLatin`, `UpperLatin`, `LowerRoman`, `UpperRoman`, `Number`, `Arabic`.
- `format` is optional, for example `Page {$current} of {$total}`.

### Theme and Fonts
Default font is Helvetica. Other standard fonts: TimesRoman, Courier, Symbol. Theme keys are `header`, `caption` (group caption) and `record`. Each takes `font`, `fontColor`, `bold` and (for header) `border`.

For a custom font, use `PdfTrueTypeFont(base64Font, size)` from `@syncfusion/ej2-pdf-export`. It takes a base64 string.

```javascript
import { PdfTrueTypeFont } from '@syncfusion/ej2-pdf-export';
const pdfExportProperties = {
  theme: {
    header: { font: new PdfTrueTypeFont(base64AlgeriaFont, 12), fontColor: '#000080', bold: true },
    caption: { font: new PdfTrueTypeFont(base64AlgeriaFont, 10) },
    record: { font: new PdfTrueTypeFont(base64AlgeriaFont, 9) }
  }
};
```

### Conditional Cell Style (grid and PDF)
`pdfQueryCellInfo` styles the PDF cell. `queryCellInfo` styles the grid cell. Both can be used together.

```javascript
const pdfQueryCellInfo = (args) => {
  if (args.column.field === 'Freight') args.style = { backgroundColor: '#99ffcc' };
};
const queryCellInfo = (args) => {
  if (args.column.field === 'Freight') args.cell.bgColor = '#99ffcc';
};
```

### Show or Hide Columns While Exporting
Set `visible` in `toolbarClick`, call `pdfExport()`, then restore in `pdfExportComplete`. For stacked headers, use nested paths such as `grid.value.ej2Instances.columns[1].columns[0].visible`.

### Custom Data Source
```javascript
grid.value.pdfExport({ dataSource: changedData });
```

### Custom Date Format
Set `format` on the column. It is used in the export too.

```vue
<e-column field="OrderDate" type="date" :format="{ type: 'date', format: &quot;EEE, MMM d, ''yy&quot; }" width="100"></e-column>
```

### Custom Aggregate Export
Inject `Aggregate`. Use `type="Custom"` with `customAggregate` on the aggregate column and a `footerTemplate`. The function receives data (`data.result` or an array) and returns text.

```javascript
const customAggregateFn = (data) => {
  const list = data.result ? data.result : data;
  return `Brazil count: ${list.filter(i => i.ShipCountry === 'Brazil').length}`;
};
```

### Row and Column Spanning
Use `queryCellInfo` (`args.rowSpan`, `args.colSpan`) for the grid. In `pdfQueryCellInfo` use `args.cell.rowSpan` and `args.colSpan`. The `updateCell` method does not support spanning.

### Merge Duplicate Cells
Merge in the grid with `dataBound`. For PDF, count equal values in `pdfQueryCellInfo` and set `currentCell.rowSpan`. Reset the counters in `pdfExportComplete`.

### Spinner
`showSpinner()` before export and `hideSpinner()` in `pdfExportComplete`. Inject `Page` if paging is used.

### Export Multiple Grids
Set `exportGrids` on the first grid with the grid ids, and `allowPdfExport` on each grid. Call `firstGrid.value.pdfExport(props, true)`.

```vue
<ejs-grid ref="firstGrid" id="FirstGrid" :allowPdfExport="true" :exportGrids="['FirstGrid', 'SecondGrid']" ...>
```

Use `multipleExport: { type: 'AppendToPage', blankSpace: 10 }` for the same page, or `{ type: 'NewPage' }`. The toolbar id is `FirstGrid_pdfexport`. Not supported with server export.

### Hierarchy Grid Export
Inject `DetailRow`. `hierarchyExportMode`: `Expanded` (default), `All`, `None`. Format child columns with the `exportDetailDataBound` event:

```javascript
const exportDetailDataBound = (args) => {
  args.childGrid.columns[2].format = { type: 'date', format: 'dd\\/MM\\/yyyy' };
};
```

### Export With Templates
- **Column template:** In `pdfQueryCellInfo` set `args.image = { base64, height, width }` or `args.hyperLink = { target, displayText }`. Images must be base64.
- **Detail template:** Handle `exportDetailTemplate`. Set `args.value = { columnCount, columnHeader, rows }`. Use `args.parentRow.data` for the parent record. Cells take `index`, `value`, `colSpan`, `rowSpan`, `image`, `hyperLink` and `style` (`backColor`, `fontColor`, `fontSize`, `bold`, `pdfTextAlignment`). If `columnCount` is missing, it comes from the first row's cells. With `rowSpan`, give the cell `index`.
- **Caption template:** Handle `exportGroupCaption` and set `args.captionText`. Inject `Group`.

```javascript
const exportGroupCaption = (args) => {
  args.captionText = args.data.field + ' - ' + args.data.key;
};
```

### Remove Header Row
Use `pdfHeaderQueryCellInfo`: set `args.cell.value = ''` and `args.cell.height = ''`.

### Pass Extra Parameters to the Server
```javascript
queryClone.value = grid.value.ej2Instances.query;
grid.value.ej2Instances.query = new Query().addParams('recordcount', '15');
grid.value.pdfExport();
// in pdfExportComplete: restore the query
grid.value.ej2Instances.query = queryClone.value;
```

### Server-Side PDF Export
Call `grid.value.serverPdfExport('Home/PdfExport')` from `toolbarClick` (inject `Toolbar`). The server needs NuGet packages `Syncfusion.EJ2` and `Syncfusion.EJ2.GridExport`.

```csharp
public ActionResult PdfExport([FromForm] string gridModel)
{
    GridPdfExport exp = new GridPdfExport();
    Grid gridProperty = ConvertGridObject(gridModel);
    return exp.PdfExport<OrdersDetails>(gridProperty, OrdersDetails.GetAllRecords());
}
```

- Pass `true` as the third argument to `PdfExport` to get a `MemoryStream`.
- Merge streams with `PdfDocumentBase.Merge(finalDoc, streams)` (Essential PDF). Works with memory streams, file streams and local files. Return a `FileStreamResult` to download.
- Rotate header text on the server with `PdfExportProperties.BeginCellLayout`. Client-side rotation is not supported.
- Limits: detail and caption template export, and multiple grids export, are not supported in server export.
