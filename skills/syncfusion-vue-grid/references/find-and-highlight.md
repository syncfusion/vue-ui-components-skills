# Find and Highlight in the Vue Grid

## Table of Contents
- [When to Use](#when-to-use)
- [Enable Find](#enable-find)
- [Find Settings](#find-settings)
- [Programmatic Find](#programmatic-find)
- [Search on Each Keystroke](#search-on-each-keystroke)

## When to Use

Find highlights matching cells, shows match counts and moves between matches. It does not filter records, unlike Search, which hides non-matching rows. The two work independently.

## Enable Find

Add `'Find'` to the toolbar and provide the `Find` and `Toolbar` modules. The toolbar item highlights matches and has Previous and Next buttons.

```html
<ejs-grid ref="grid" :dataSource='data' height='272px' :toolbar='toolbarOptions'>
  <e-columns>
    <e-column field='TicketID' headerText='Ticket ID' textAlign='Right' width=90></e-column>
    <e-column field='Subject' headerText='Subject' width=200></e-column>
    <e-column field='Status' headerText='Status' width=100></e-column>
  </e-columns>
</ejs-grid>
```

```js
import { Find, Toolbar } from "@syncfusion/ej2-vue-grids";
const toolbarOptions = ['Find'];
provide('grid', [Find, Toolbar]);
```

**Options API:** use `provide: { grid: [Find, Toolbar] }`.

## Find Settings

| Property | Description |
| --- | --- |
| `findSettings.key` | The current Find text. An empty string clears the Find state. |
| `findSettings.currentPageOnly` | Limits Find to records on the current page. |
| `findSettings.caseSensitive` | Whether casing matters. |

```js
const findSettings = { caseSensitive: true, currentPageOnly: true };
// Add Page to provide when using paging.
```

## Programmatic Find

| Method | Description |
| --- | --- |
| `find(query)` | Finds and highlights every match. An empty string clears the Find state. |
| `findNext()` | Next match, wrapping from last to first. |
| `findPrevious()` | Previous match, wrapping from first to last. |
| `goToMatch(matchNumber)` | Activates the match at a 1-based position. Invalid values change nothing. |
| `clearActiveMatch()` | Clears only the active match marker. |
| `clearFind()` | Clears the query, highlights, count and active match. Search, filter, sort and selection are unchanged. |
| `getTotalMatches()` | Number of matches in the client-enumerable result set. |
| `getActiveMatch()` | The active match, or `null`. |

```js
// Composition API
const grid = ref(null);
const find = () => grid.value.find(findText.value);
const findNext = () => grid.value.findNext();
const clearFind = () => { grid.value.clearFind(); findText.value = ''; };
provide('grid', [Find]);
```

In the Options API use `this.$refs.grid.find(this.findText)` and the other methods the same way.

## Search on Each Keystroke

This is the immediate (real-time) search pattern. Show the built-in search bar with the `Search` and `Toolbar` modules. In the `created` event, bind `keyup` on the search input, whose id is `<gridId>_searchbar`, and call `search`. Results then update as the user types.

```js
const grid = ref(null);
const toolbarOptions = ['Search'];
const created = () => {
  document.getElementById(grid.value.$el.id + "_searchbar").addEventListener('keyup', (event) => {
    grid.value.search(event.target.value);
  });
};
provide('grid', [Search, Toolbar]);
```

```html
<ejs-grid ref='grid' id='grid' :dataSource='data' :toolbar='toolbarOptions' height='262px' :created='created'>
```

See the [find and highlight](https://help.syncfusion.com/grid-sdk/vue/data-grid/find-and-highlight) and [searching](https://help.syncfusion.com/grid-sdk/vue/data-grid/searching) documentation for full samples.
