# Formula

## Table of Contents
- [When to Use](#when-to-use)
- [Enable Formula](#enable-formula)
- [Formula Settings](#formula-settings)
- [Formula Syntax](#formula-syntax)
- [Cell References and Ranges](#cell-references-and-ranges)
- [Built-in Functions](#built-in-functions)
- [Operators](#operators)
- [Function Reference](#function-reference)
- [Error Codes](#error-codes)
- [Custom Functions](#custom-functions)
- [Add and Remove Functions at Runtime](#add-and-remove-functions-at-runtime)
- [Formula Editor](#formula-editor)
- [Prevent Editing of Formula Cells](#prevent-editing-of-formula-cells)

## When to Use

Use this reference when you need to:
- Compute cell values from other cells, like a spreadsheet
- Use cell references, ranges and built-in functions in grid cells
- Register custom formula functions
- Control how users edit formula cells
- Look up operators, functions and error codes

## Enable Formula

Set `allowFormula` on each column that holds formulas. The data source must contain the formula text for that column. The grid evaluates it and updates the result when dependent data changes.

Inject the `Formula` module. Add `Edit` to let users edit formula cells.

```js
const productData = [
  {
    Id: 1, Product: 'Chai', Price: 45.25, Quantity: 4,
    GrossAmount: '=REF(COLUMN("Price"),ROW(1))*REF(COLUMN("Quantity"),ROW(1))',
    TaxAmount: '=REF(COLUMN("GrossAmount"),ROW(1))*0.7',
    TotalAmount: '=REF(COLUMN("GrossAmount"),ROW(1))+REF(COLUMN("TaxAmount"),ROW(1))'
  }
];
```

```vue
<template>
  <ejs-grid :dataSource="data" :editSettings="editSettings" :enableAutoFill="true"
            :selectionSettings="selectionSettings" height="272px">
    <e-columns>
      <e-column field="Id" headerText="ID" textAlign="Right" :isPrimaryKey="true" :validationRules="requiredRule" width="100"></e-column>
      <e-column field="Product" headerText="Product Name" width="180"></e-column>
      <e-column field="Quantity" headerText="Quantity" textAlign="Right" width="120"></e-column>
      <e-column field="Price" headerText="Price Per Unit" textAlign="Right" editType="numericedit" format="C2" width="140"></e-column>
      <e-column field="GrossAmount" headerText="Gross Amount" :allowFormula="true" format="C2" width="150"></e-column>
      <e-column field="TaxAmount" headerText="Tax Amount" :allowFormula="true" format="C2" width="130"></e-column>
      <e-column field="TotalAmount" headerText="Total Amount" :allowFormula="true" format="C2" width="150"></e-column>
    </e-columns>
  </ejs-grid>
</template>

<script setup>
import { provide } from 'vue';
import { GridComponent as EjsGrid, ColumnDirective as EColumn, ColumnsDirective as EColumns, Edit, Formula } from '@syncfusion/ej2-vue-grids';
import { data } from './datasource.js';

const requiredRule = { required: true };
const editSettings = { allowEditing: true, mode: 'Cell' };
const selectionSettings = { mode: 'Cell', cellSelectionMode: 'Box', type: 'Multiple' };
provide('grid', [Edit, Formula]);
</script>
```

Options API: use `components: { 'ejs-grid': GridComponent, 'e-columns': ColumnsDirective, 'e-column': ColumnDirective }`, put the settings in `data()`, and use `provide: { grid: [Edit, Formula] }`.

## Formula Settings

`formulaSettings` options:

| Option | Description |
| --- | --- |
| `allowBuiltInFunctions` | `true` enables built-in functions such as `SUM`, `AVERAGE`, `MIN`, `MAX`, `IF`, `CONCAT`, `LEN`. `false` disables the built-in library. Only operators, references and registered custom functions remain. |
| `calculationMode` | `Automatic` or `Manual`. |
| `customFunctions` | Registers custom formula functions. |

- `Automatic`: dependent formula cells recalculate as soon as a referenced value changes.
- `Manual`: call `refreshFormulas()` after you update the data.

## Formula Syntax

- A formula is text that starts with `=`.
- It can contain references, functions, operators and constants.
- Constants: numbers (`3.14`, `-7`), text (`"High"`), logical values (`TRUE`, `FALSE`).
- Use parentheses to control the order of calculation.

## Cell References and Ranges

A reference is a column label plus a row number, such as `A1`, `C3`, `AA10`, `AB20`.

| Form | Meaning |
| --- | --- |
| `=$A$1` | Locks column and row |
| `=A$1` | Locks the row only |
| `=$A1` | Locks the column only |

```js
=B2+C2
=C2*D2
=IF(C2>100, "High", "Low")
=$B$2+$C$2
=$A$1*10
```

A range is a block of cells written as `topLeft:bottomRight`, both ends included. `A1:B2` covers A1 to B2.

```js
=SUM(B2:B10)
=AVERAGE(C2:C10)
=MAX(D2:D25)
```

## Built-in Functions

Common functions: `SUM`, `PRODUCT`, `AVERAGE`, `MIN`, `MAX`, `COUNT`, `CONCAT`. Arguments can be cell references, ranges or constants. Results update when a referenced value changes.

Example: a column whose formula uses `PRODUCT` to multiply price and quantity. Use the same grid setup as in [Enable Formula](#enable-formula) with `allowFormula` on that column.

## Operators

| Symbol | Description |
| --- | --- |
| `+` | Addition |
| `-` | Subtraction and unary negation |
| `*` | Multiplication |
| `/` | Division. Dividing by zero raises `#DIV/0!` |
| `^` | Power |
| `=` | Equal to |
| `<>` | Not equal to |
| `<` `>` `<=` `>=` | Comparisons |
| `%` | Percentage. Divides by 100 (`50%` is `0.5`) |

Exponentiation and text joining are also available as the `POWER` and `CONCAT` functions. There are no dedicated operators for text concatenation.

## Function Reference

| Category | Function | Description |
| --- | --- | --- |
| Aggregate and statistical | `SUM` | Adds values or ranges |
| | `AVERAGE` | Mean of numeric values |
| | `COUNT` | Counts numeric values |
| | `COUNTA` | Counts non-empty values |
| | `COUNTBLANK` | Counts empty values |
| | `COUNTIF` | Counts values in a range matching a criteria, such as `">10"` or an exact value |
| | `SUMIF` | Adds values in a range (or an optional separate sum range) where the criteria range matches |
| | `MEDIAN` | Median of numeric values |
| | `MIN` / `MAX` | Smallest / largest value |
| | `PRODUCT` | Multiplies values |
| Math | `ABS` | Absolute value |
| | `ROUND` | Rounds to optional digits (default zero) |
| | `MOD` | Remainder of a division |
| | `POWER` | Raises a number to an exponent |
| | `SQRT` | Square root |
| | `RAND`, `RANDOM`, `RAN` | Random number between 0 and 1 (same function) |
| Logical | `IF` | Returns one value when the condition is true and an optional other value when false |
| Text | `CONCAT`, `CONCATENATE` | Joins values into one text (same function) |
| Date | `TODAY`, `NOW` | Current date and time (same function) |

Custom functions registered in `formulaSettings` also work in formulas. They receive the resolved argument values, with ranges expanded, and return a result.

## Error Codes

| Error | Cause |
| --- | --- |
| `#REF!` | Invalid or broken cell reference |
| `#VALUE!` | Value with an incompatible data type |
| `#DIV/0!` | Division by zero |
| `#CIRCREF!` | Formula refers back to its own cell, directly or through other formula cells |
| `#PARSE!` | Expression cannot be tokenized or parsed |
| `#NAME?` | Function name is not a built-in or registered custom function |
| `#ERROR!` | Unspecified evaluation error |

## Custom Functions

Use `formulaSettings.customFunctions`. Each key is a unique function name. Its `func` runs when the formula is calculated. It receives the evaluated arguments and returns the result.

| Property | Type | Description |
| --- | --- | --- |
| `formulaSettings.customFunctions` | `Object` | Custom formulas available in the grid |
| `formulaSettings.customFunctions.<FunctionName>` | `Object` | A custom formula registered under a unique name |
| `formulaSettings.customFunctions.<FunctionName>.func` | `Function` | Callback that receives the evaluated arguments and returns the result |

The name used in the formula must match the key. After registration it works like a built-in function.

```vue
<ejs-grid :dataSource="data" :editSettings="editSettings" :formulaSettings="formulaSettings" ...>
```

```js
const formulaSettings = {
  customFunctions: {
    CUSTOMSUM: function (params) {
      let total = 0;
      for (let i = 0; i < params.values.length; i++) {
        total += params.values[i];
      }
      return total;
    }
  }
};
// Use in data: '=CUSTOMSUM(B2:B10)'
provide('grid', [Edit, Formula]);
```

## Add and Remove Functions at Runtime

| Method | Description |
| --- | --- |
| `addFormula(name, handler)` | Adds a custom formula. `name` must match the name used in formulas. |
| `removeFormula(name)` | Removes a registered formula. Use it to drop unused ones or avoid name conflicts. |

```js
const discountedTotal = ({ values }) => {
  const [price, quantity, discount] = values;
  return Number(price || 0) * Number(quantity || 0) * (1 - Number(discount || 0));
};

grid.addFormula('DISCOUNTEDTOTAL', discountedTotal);
grid.removeFormula('DISCOUNTEDTOTAL');
```

## Formula Editor

The default editor is used for formula-enabled columns when the grid is editable. Requirements:
- Inject `Edit` and `Formula`.
- Set `editSettings.allowEditing` to `true`.
- Set `allowFormula` to `true` on the columns.

Behavior:
- Editing a formula cell shows the expression in column-letter and row-number notation, such as `=D1*E1`.
- After editing ends, the calculated value is shown.
- Cells and ranges used by the formula are highlighted while editing.
- Selecting another cell inserts or updates a reference in the expression.
- The highlights are removed when editing ends.

## Prevent Editing of Formula Cells

Set `allowEditing` to `false` on the column. It still evaluates formulas and shows results. Users cannot edit the formula from the UI.

```vue
<e-column field="GrossAmount" headerText="Gross Amount" :allowFormula="true" :allowEditing="false" format="C2" width="150"></e-column>
```
