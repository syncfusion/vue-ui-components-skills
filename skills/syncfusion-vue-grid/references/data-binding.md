# Data Binding

## Table of Contents
- [Overview](#overview)
- [When to Use](#when-to-use)
- [Local Data Binding](#local-data-binding)
- [Remote Data Binding](#remote-data-binding)
- [Custom Binding (SSRM)](#custom-binding-ssrm)
- [Custom Binding with Caching](#custom-binding-with-caching)
- [Sending Additional Parameters](#sending-additional-parameters)
- [Fetch Results with executeQuery](#fetch-results-with-executequery)
- [DataManager Adaptors](#datamanager-adaptors)
- [CRUD Operations](#crud-operations)
- [Loading Indicators](#loading-indicators)
- [Real-Time Updates](#real-time-updates)
- [Refreshing and Updating Data](#refreshing-and-updating-data)
- [Offline Mode](#offline-mode)
- [Immutable Mode](#immutable-mode)
- [Timezone Handling](#timezone-handling)
- [Export Operations](#export-operations)

## Overview

Data binding connects the Grid to data sources through the `dataSource` property. Vue Grid supports:

**Local Data**: JavaScript arrays or DataManager with offline mode
**Remote Data**: REST APIs via DataManager with various adaptors
**Real-Time**: SignalR, WebSockets, or custom event-based updates

The DataManager handles paging, sorting, filtering, grouping server-side, reducing client memory usage for large datasets.

## When to Use

Use this reference when you need to:
- Bind local arrays directly to Grid
- Connect to REST APIs (OData, Web API, custom endpoints)
- Handle real-time data with SignalR
- Import and bind Excel file data
- Perform CRUD operations (add, edit, delete)
- Implement server-side paging/filtering for performance
- Display loading indicators during data fetch
- Work with custom data adaptors
- Manage timezone conversions for dates

## Local Data Binding

### Basic Array Binding & Local DataManager

Bind data directly or use DataManager:

```vue
<!-- Direct binding -->
<ejs-grid :dataSource="gridData"></ejs-grid>

<!-- With DataManager -->
const gridData = new DataManager(data);
```

### Importing Excel Files

```javascript
import * as XLSX from 'xlsx';

const parseExcel = (file) => {
  const reader = new FileReader();
  reader.onload = (e) => {
    const workbook = XLSX.read(e.target.result, { type: 'array' });
    const jsonData = XLSX.utils.sheet_to_json(workbook.Sheets[workbook.SheetNames[0]]);
    grid.value.ej2Instances.dataSource = jsonData;
  };
  reader.readAsArrayBuffer(file.rawFile);
};
```

Steps from the docs: import the file with the Uploader component (use its `change` event), parse it with the XLSX library, then bind the JSON to the grid.

### Loading Indicator with Local Data, Fetch and AJAX

The docs bind data from a Fetch or AJAX request (`Ajax` from `@syncfusion/ej2-base`) by assigning the response to `dataSource`, and run CRUD through the server. To show the spinner while local or AJAX data loads, use the `load` and `created` events with the `showSpinner` and `hideSpinner` methods:

```javascript
const isDataLoading = true;
const load = () => { if (isDataLoading) grid.value.ej2Instances.showSpinner(); };
const created = () => { grid.value.ej2Instances.dataSource = data; };  // assign data after render
```

## Remote Data Binding

### Using DataManager with OData/REST

```javascript
// OData v2 or v4
const data = new DataManager({
  url: 'url',
  adaptor: new ODataAdaptor(), // or ODataV4Adaptor
  offline: false
});

// Or with Fetch
const gridData = ref([]);
onMounted(async () => {
  const response = await fetch('url');
  gridData.value = await response.json();
});
```

## Custom Binding (SSRM)

Custom binding lets your own API process the data. It follows the Server-Side Row Model (SSRM): the full dataset stays on the server and the grid requests only the rows for the current view.

The grid binds an object with two properties:
- `result`: the array of records to show.
- `count`: the total number of records in the whole dataset.

| Event | Fires for |
|-------|-----------|
| `dataStateChange` | Paging, sorting, filtering, searching, grouping. Not on the initial render. |
| `dataSourceChanged` | CRUD (add, edit, delete). Call `endEdit()` when done. |

| Aspect | Client-side processing | Server-side (custom binding) |
|--------|------------------------|------------------------------|
| Data in browser | Complete dataset | Current page or block only |
| Operations run in | Browser | Server |
| Data size | Small to medium | Large (hundreds of thousands to millions) |
| Memory | Grows with data | Low and predictable |
| Requests | One on initial load | One per grid action |

Use custom binding when your app must control every request (Redux, an external API). If the server follows a standard protocol, use a built-in adaptor (`UrlAdaptor`, `WebApiAdaptor`, `ODataV4Adaptor`, `GraphQLAdaptor`). Those need no `dataStateChange` or `dataSourceChanged` handlers. For adaptor setup see [adaptors.md](adaptors.md).

**Workflow:** (1) subscribe to `dataStateChange`; (2) read `state.action` and the state (`skip`, `take`, `sorted`, `where`, `search`, `group`); (3) assign `{ result, count }` to `dataSource`.

```javascript
const dataStateChange = (state) => {
  getOrders(state).then((gridData) => { data.value = gridData; }); // { result, count }
};

const dataSourceChanged = (state) => {
  if (state.action === 'add') { addRecord(state.data); state.endEdit(); }
  else if (state.action === 'edit') { updateRecord(state.data); state.endEdit(); }
  else if (state.requestType === 'delete') { deleteRecord(state.data[0].OrderID); state.endEdit(); }
};
```

Apply each operation to a `Query` (from `@syncfusion/ej2-data`) in the service:

| Operation | State | Query call |
|-----------|-------|------------|
| Filtering | `state.where` / `filter.columns` (multiple values come as predicates) | `query.where(...)` per column |
| Searching | `state.search` (`fields`, `key`) | `query.search(key, fields)` |
| Sorting | `state.sorted` (`name` or `field`, `direction`) | `query.sortBy(field, direction)` |
| Paging | `state.skip`, `state.take` | `query.page(skip / take + 1, take)`; first page: `query.page(1, take)` |
| Grouping | `state.group` | `query.group(column)` per column |

Set `query.isCountRequired = true` so the count comes back. For CRUD the service sends `fetch` calls (POST to insert, PUT to `${baseUrl}/${id}` to update, DELETE to remove).

Notes from the docs:
- Set `isPrimaryKey` on one column. Without it, edit and delete act on the first row.
- Use the same grid instance for all grid actions.
- On initial load, call your data function yourself (for example in `onMounted`), because `dataStateChange` does not fire at first render.

### Export All Records with Custom Binding

By default export covers the current page. In `toolbarClick`, fetch all records, then set `excelExportProperties.dataSource` or `pdfExportProperties.dataSource`:

```javascript
getOrders(state).then((event) => {
  grid.value.excelExport({ dataSource: event.result.result });
});
```

## Custom Binding with Caching

Set `infiniteScrollSettings.enableCache` to `true` with infinite scrolling. The grid stores data returned from the server and reuses it for later operations. `dataStateChange` fires only when the requested data is not in the cache. This cuts server requests and keeps navigation smooth.

```vue
<ejs-grid ref="grid" :dataSource="data" :enableInfiniteScrolling="true"
  :infiniteScrollSettings="infiniteScrollSettings" :allowFiltering="true" :allowSorting="true"
  :editSettings="editSettings" :toolbar="toolbar"
  :dataStateChange="dataStateChange" :dataSourceChanged="dataSourceChanged">
  <e-columns>
    <e-column field="OrderID" headerText="Order ID" width="90" :isPrimaryKey="true" :validationRules="{ required: true }"></e-column>
    <e-column field="CustomerName" headerText="Customer Name" width="100"></e-column>
  </e-columns>
</ejs-grid>

<script setup>
const infiniteScrollSettings = { enableCache: true };
const editSettings = { allowEditing: true, allowAdding: true, allowDeleting: true, newRowPosition: 'Top' };
const toolbar = ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Search'];
provide('grid', [InfiniteScroll, Filter, Sort, Toolbar, Edit, Search]);
</script>
```

In the doc sample, `onMounted` calls `dataStateChange` with `{ skip: 0, take: 36, sort, filter }` for the first load.

## Sending Additional Parameters

Bind a `Query` with `addParams` to the grid `query` property. The parameters are sent with every grid action.

```javascript
const query = new Query().addParams('Syncfusion_Vue_Grid', 'true');
// <ejs-grid :query="query" ...>  and in dataStateChange, run the service with the state plus these params
```

## Fetch Results with executeQuery

To load data on demand (for example from an external button), call `executeQuery` on a `DataManager` with a `Query`:

```javascript
const dataManager = new DataManager({ url: 'your-service-url', adaptor: new WebApiAdaptor() });
dataManager.executeQuery(new Query())
  .then((response) => { result.value = response.result; })
  .catch(() => { statusMessage.value = 'Error fetching data!'; });
```



## DataManager Adaptors

**ODataAdaptor** - OData v2 | **ODataV4Adaptor** - OData v4 | **WebApiAdaptor** - ASP.NET Web API | **UrlAdaptor** - Custom REST | **GraphQLAdaptor** - GraphQL

```javascript
// ODataV4
const data = new DataManager({
  url: 'url',
  adaptor: new ODataV4Adaptor()
});

// WebApiAdaptor with CRUD URLs
const data = new DataManager({
  url: 'url',
  insertUrl: 'url',
  updateUrl: 'url',
  removeUrl: 'url',
  adaptor: new WebApiAdaptor()
});

// Custom adaptor with headers
class CustomAdaptor extends WebApiAdaptor {
  beforeSend(dm, request) {
    request.headers.set('Authorization', 'send_token');
    super.beforeSend(dm, request);
  }
}
```

## CRUD Operations

```vue
<!-- Enable editing with toolbar -->
:editSettings="{ allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Normal' }"
:toolbar="['Add', 'Edit', 'Delete', 'Update', 'Cancel']"
```

DataManager with CRUD URLs handles insert/update/delete automatically when primary key is set.

For manual CRUD, use `actionBegin` event:

```javascript
const actionBegin = (args) => {
  if (args.requestType === 'save') addRecord(args.data);
  else if (args.requestType === 'delete') deleteRecord(args.data[0]?.OrderID);
};
```

## Loading Indicators

```javascript
// Show/hide spinner
grid.value.showSpinner();  // Shows during data load
grid.value.hideSpinner();  // Hide after load completes

// Types: Spinner (default) or Shimmer
loadingIndicator = { indicatorType: 'Shimmer' };

// Change the type at run time, then apply it
grid.value.ej2Instances.loadingIndicator.indicatorType = 'Shimmer';
grid.value.ej2Instances.refreshColumns();
```

## Real-Time Updates (SignalR)

Automatic grid refresh when server data updates. The doc steps: create a Vue + ASP.NET Core project, install `@microsoft/signalr`, add a hub (`ChatHub` with `SendMessage` that sends `ReceiveMessage` to all clients), register it with `AddSignalR`/CORS in `Program.cs`, then connect from the grid:

```javascript
const connection = new signalR.HubConnectionBuilder()
  .withUrl("url").build();

const created = () => {
  connection.on("ReceiveMessage", () => grid.value?.refresh());
  connection.start();
};

const actionComplete = (args) => {
  if (args.requestType === 'save' || args.requestType === 'delete')
    connection.invoke('SendMessage', "refreshPages");
};
```

## Refreshing and Updating Data

```javascript
// Add new record and refresh
grid.value.dataSource.unshift(newRecord);
grid.value.setProperties({ dataSource: grid.value.dataSource });

// Change datasource and columns
grid.value.changeDataSource(newData, newColumns);

// Change only datasource (keep columns)
grid.value.changeDataSource(newData);

// Change only columns (keep datasource)
grid.value.changeDataSource(null, newColumns);

// Execute query with DataManager
const query = new Query();
dataManager.executeQuery(query).then(response => {
  grid.value.dataSource = response.result;
});
```

`changeDataSource(dataSource?, columns?)` notes:
- Both arguments are optional. Pass `null` as the first argument to change only columns.
- Existing sorting, filtering, grouping, aggregation and searching are reset.
- With columns omitted, the grid auto-generates them from the new data.
- A column whose field is not in the data source shows empty values.
- Grid state persistence does not support `changeDataSource`.
- The doc sample shows local data only. For remote data, see the FlexibleData resource.
- Refresh after changing the array in place: `grid.ej2Instances.setProperties({ dataSource: grid.ej2Instances.dataSource })` (shown above).

### Custom Headers with a Custom Adaptor

Extend `WebApiAdaptor` and override `beforeSend` to add request headers. Read secrets at run time from a secure source. Never hard-code them.

```javascript
class CustomAdaptor extends WebApiAdaptor {
  beforeSend(dm, request, settings) {
    request.headers.set('Syncfusion', true);   // placeholder header from the docs
    super.beforeSend(dm, request, settings);
  }
}
const data = new DataManager({ url: 'your-service-url', adaptor: new CustomAdaptor() });
```

The Options API sample in the docs also sets `xhr.withCredentials = true` in `beforeSend`.

## Offline Mode

With remote data, every grid action (paging, sorting, editing, grouping, filtering) runs on the server. Set `offline: true` on the `DataManager` to load all data at start and run the actions on the client (no server calls for paging/filter/sort):

```javascript
const data = new DataManager({
  url: "url",
  adaptor: new ODataAdaptor(),
  offline: true  // Enable offline mode
});
```

**Use for:** <1000 records, all visible at once, no real-time updates needed

## Immutable Mode

Optimize re-rendering by only updating changed rows:

```vue
:enableImmutableMode="true"
```

**When to use:** Large datasets with frequent updates, performance-critical apps

Behavior: with immutable mode on, when the data source changes only new rows are regenerated or reused. `queryCellInfo` and `rowDataBound` fire only for new rows. With it off, they fire for new and existing rows.

It compares rows by primary key, so set `isPrimaryKey` on a column.

**Limitations (not supported with immutable mode):** frozen rows and columns, grouping, row template, detail template, hierarchy grid, scrolling, virtual scroll, infinite scroll, column reorder, row/column spanning, PDF export, Excel export, print, column resize, drag and drop, column template, column chooser, clipboard, AutoFit, filtering.

## Timezone Handling

Prevent timezone conversion for dates:

```javascript
import { DataUtil } from "@syncfusion/ej2-data";

// Set offset to 0 to prevent conversion
DataUtil.serverTimezoneOffset = 0;
```

By default the grid converts dates to the client's local time zone. `DataUtil.serverTimezoneOffset = 0` keeps dates as the server sent them. Or use a custom timezone offset (e.g., 5 for UTC+5).

## Export Operations

Export entire dataset (not just current page):

```javascript
const toolbarClick = (args) => {
  grid.value.showSpinner();
  
  // Get all records
  const state = { skip: 0, take: grid.value.ej2Instances.pageSettings.totalRecordsCount };
  
  if (args.item.text === 'Excel Export') {
    grid.value.excelExport({ dataSource: allRecords });
  } else if (args.item.text === 'PDF Export') {
    grid.value.pdfExport({ dataSource: allRecords });
  }
  
  grid.value.hideSpinner();
};
```

Enable with `:toolbar="['ExcelExport', 'PdfExport']"` and `:allowExcelExport="true"` `:allowPdfExport="true"`
