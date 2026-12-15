# Paging

## Table of Contents
- [When to Use](#when-to-use)
- [Paging Configuration](#paging-configuration)
- [Page Size Options](#page-size-options)
- [Pager Customization](#pager-customization)
- [Pager Position](#pager-position)
- [Page Navigation](#page-navigation)
- [Custom Pager Template](#custom-pager-template)

## When to Use

Use this reference when you need to:
- Enable pagination to display large datasets in pages
- Configure page size and page size options
- Customize pager appearance and position
- Implement programmatic page navigation
- Create custom pager templates
- Handle pager events

## Paging Configuration

### Enable Paging
```vue
<template>
  <ejs-grid 
    :dataSource="data" 
    :allowPaging="true"
    :pageSettings="pageSettings">
    <e-columns>
      <e-column field="OrderID" headerText="Order ID" width="100"></e-column>
      <e-column field="CustomerID" headerText="Customer ID" width="120"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Page } from "@syncfusion/ej2-vue-grids";
import { provide } from 'vue';

const pageSettings = {
  pageSize: 10,        // Records per page
  pageCount: 5,        // Pager button count
  currentPage: 1,      // Initial page
  totalRecordsCount: 0 // Set by server for remote data
};

provide('grid', [Page]);
</script>
```

## Page Size Options

### Fixed Page Size Selection
```vue
<script setup>
const pageSettings = {
  pageSize: 10,
  pageSizes: [5, 10, 20, 50],  // Dropdown for user selection
  pageCount: 5
};
</script>
```

### Dynamic Page Size
```javascript
// Change page size programmatically
gridInstance.pageSettings.pageSize = 20;
```

## Page Settings Configuration

### PageSettings Properties
```javascript
const pageSettings = {
  pageSize: 10,              // Number of records per page
  pageCount: 5,              // Number of pager buttons to display
  currentPage: 1,            // Current page number (1-based)
  totalRecordsCount: 0,      // Total record count (for remote data)
  enableQueryString: false   // Add current page to URL query string
};
```

The pager is at the bottom by default. There is no `pagePosition` property. See "Render Pager at Top" below.

### PageSettings Defaults

| Property | Default | Notes |
|---|---|---|
| `pageSize` | 12 | Records per page |
| `pageCount` | 8 | Pager numeric buttons |
| `currentPage` | 1 | Current page |
| `pageSizes` | false | `true` shows dropdown with `['All','5','10','15','20']`. An array of strings sets custom values |
| `enableQueryString` | false | Adds current page to the URL; shared URL opens that page |
| `template` | - | Pager template (used as `pagerTemplate`) |

Inject `Page` with `provide('grid', [Page])`. In Options API use `provide: { grid: [Page] }`. Access the grid with `grid.value.ej2Instances` (script setup) or `this.$refs.grid.$el.ej2_instances[0]` (Options API).

### PageSize Configuration
```javascript
// Integer value for fixed page size
pageSettings.pageSize = 20;

// Array of options for dropdown selection
pageSettings.pageSizes = [10, 20, 50, 100];  // User can choose page size
```

### Enable Query String
When `enableQueryString` is enabled, page information is added to the URL query string, allowing users to share/bookmark specific pages:

```javascript
const pageSettings = {
  pageSize: 10,
  enableQueryString: true  // URL will have ?grid_pageSize=10&grid_currentPage=2
};
```

This is useful for:
- Sharing specific pages via URL
- Bookmarking or saving pagination state
- Server-side pagination tracking

### Page Count (Pager Button Display)
```javascript
// Display 5 pager buttons
pageSettings.pageCount = 5;

// URL: Page 1, 2, 3, 4, 5 buttons shown
// Going to page 10 shows buttons: 8, 9, 10, 11, 12
```

### Total Records (Server-side Paging)
```javascript
// Set when data comes from server
pageSettings.totalRecordsCount = 500;  // Server provides total count
```

## Page Navigation

### Navigate Programmatically
```javascript
// Go to specific page
gridInstance.goToPage(3);

// Get current page
const currentPage = gridInstance.pageSettings.currentPage;

// Get page size
const pageSize = gridInstance.pageSettings.pageSize;

// Get total records
const totalRecords = gridInstance.pageSettings.totalRecordsCount;
```

### First/Last Page
```javascript
// Go to first page
gridInstance.goToPage(1);

// Go to last page
const totalPages = Math.ceil(gridInstance.pageSettings.totalRecordsCount / gridInstance.pageSettings.pageSize);
gridInstance.goToPage(totalPages);
```

## Custom Pager Template

### Custom Pager UI
```vue
<template>
  <ejs-grid :dataSource="data" :pageSettings="pageSettings">
    <e-columns>
      <e-column field="OrderID"></e-column>
    </e-columns>
    
    <template v-slot:pagerTemplate>
      <div class="custom-pager">
        <button @click="previousPage" :disabled="currentPage === 1">← Previous</button>
        <span>Page {{ currentPage }} of {{ totalPages }}</span>
        <button @click="nextPage" :disabled="currentPage === totalPages">Next →</button>
      </div>
    </template>
  </ejs-grid>
</template>

<script setup>
import { ref, computed } from 'vue';

const currentPage = ref(1);
const pageSize = ref(10);
const data = ref([...]);  // Your data

const totalPages = computed(() => {
  return Math.ceil(data.value.length / pageSize.value);
});

const previousPage = () => {
  if (currentPage.value > 1) {
    gridInstance.goToPage(currentPage.value - 1);
  }
};

const nextPage = () => {
  if (currentPage.value < totalPages.value) {
    gridInstance.goToPage(currentPage.value + 1);
  }
};
</script>
```

### Page Info Template
```vue
<script setup>
const pageSettings = {
  pageSize: 10,
  template: 'Total: {TotalPages} pages'
};
</script>
```

## Paging Events

### Action Begin Event
Triggered before paging action starts:

```vue
<template>
  <ejs-grid 
    :dataSource="data"
    :allowPaging="true"
    :actionBegin="handleActionBegin">
    <e-columns>
      <e-column field="OrderID" width="100"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
const handleActionBegin = (args) => {
  if (args.requestType === 'paging') {
    console.log('Current page:', args.currentPage);
    console.log('Paging action started');
    
    // Can prevent action if needed
    // args.cancel = true;
  }
};
</script>
```

### Action Complete Event
Triggered after paging action completes:

```vue
<template>
  <ejs-grid 
    :dataSource="data"
    :allowPaging="true"
    :actionComplete="handleActionComplete">
    <!-- columns -->
  </ejs-grid>
</template>

<script setup>
const handleActionComplete = (args) => {
  if (args.requestType === 'paging') {
    console.log('Paging completed');
    console.log('Current page:', gridInstance.pageSettings.currentPage);
    console.log('Total records:', gridInstance.pageSettings.totalRecordsCount);
    
    // Update UI, load data from server, etc.
  }
};
</script>
```

### Practical Event Handling

```javascript
const handleActionBegin = (args) => {
  if (args.requestType === 'paging') {
    // Show loading indicator
    showLoadingSpinner(true);
  }
};

const handleActionComplete = (args) => {
  if (args.requestType === 'paging') {
    // Hide loading indicator
    showLoadingSpinner(false);
    
    // Scroll to top
    window.scrollTo(0, 0);
    
    // Log pagination analytics
    console.log('User navigated to page:', args.currentPage);
  }
};
```

### Server-side Paging
```vue
<template>
  <ejs-grid :dataSource="dataManager" :pageSettings="pageSettings">
    <!-- columns -->
  </ejs-grid>
</template>

<script setup>
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

const dataManager = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor(),
  pageSize: 10
});

const pageSettings = {
  pageSize: 10,
  pageCount: 5
};
</script>
```

### Page Size Dropdown Values
`pageSizes: true` shows `['All', '5', '10', '15', '20']`. Use an array of strings for custom values:

```javascript
const pageSettings = { pageSizes: ['5', '10', '15', '20', 'All'] };
```

### goToPage (docs pattern)
The docs call `goToPage` on the pager module:

```javascript
grid.value.ej2Instances.pagerModule.goToPage(3);   // script setup
this.$refs.grid.$el.ej2_instances[0].pagerModule.goToPage(3); // Options API
```

### Get Pager Element
`getPager()` returns the pager HTML element.

```javascript
this.$refs.grid.getPager();
```

### Calculate Page Size by Parent Height
`calculatePageSizeByParentHeight(height)` returns a page size that fits the parent height. Call it again when the parent height changes.

```javascript
grid.value.ej2Instances.pageSettings.pageSize =
  grid.value.ej2Instances.calculatePageSizeByParentHeight(args.value.toString());
```

### Pager Template Values
`pagerTemplate` is a slot name. The slot data has `currentPage`, `pageSize`, `pageCount`, `totalPages` and `totalRecordsCount`.

```vue
<ejs-grid :dataSource="data" :allowPaging="true" :pageSettings="initialPage" :pagerTemplate="'pagerTemplate'">
  <template v-slot:pagerTemplate="{ data }">
    <span>{{ data.currentPage }} of {{ data.totalPages }} pages ({{ data.totalRecordsCount }} items)</span>
  </template>
</ejs-grid>
```

### Render Pager at Top
Move the pager element in the `dataBound` event (run once):

```javascript
const dataBound = () => {
  if (initialGridLoad) {
    const pager = document.getElementsByClassName('e-gridpager');
    const top = document.getElementsByClassName('e-gridheader'); // or e-groupdroparea / e-toolbar if used
    grid.value.$el.insertBefore(pager[0], top[0]);
    initialGridLoad = false;
  }
};
```

If grouping is on, insert before `e-groupdroparea`. If a toolbar is on, insert before `e-toolbar`.

### Action Event Args
In `actionBegin` for paging, `args.currentPage` and `args.previousPage` are available. `actionComplete` gives `args.currentPage`.

The pager component also raises `created`, `click` (numeric item clicked) and `dropDownChanged` (page size picked).

### Pager CSS Customization

| Target | Selector |
|---|---|
| Pager root | `.e-grid .e-gridpager` |
| Pager container | `.e-grid .e-pagercontainer` |
| Navigation buttons | `.e-gridpager .e-prevpage`, `.e-nextpage`, `.e-firstpage`, `.e-lastpage` and the `...disabled` variants |
| Numeric links | `.e-gridpager .e-numericitem` |
| Current page | `.e-gridpager .e-currentitem` |

### Virtual Scrolling vs Paging
- **Paging:** Better for traditional list navigation
- **Virtual Scrolling:** Better for large datasets (100K+ rows)
