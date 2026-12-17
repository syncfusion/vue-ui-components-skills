# Workflow Steps Reference (Vue)

## Table of Contents
- [Step properties](#step-properties)
- [Identifier rules](#identifier-rules)
- [Triggers](#triggers)
- [Actions](#actions)
- [Flow](#flow)
- [Human](#human)
- [AI](#ai)
- [Output](#output)
- [Custom](#custom)
- [Condition rules](#condition-rules)
- [See also](#see-also)

A step is a unit of work in a workflow, such as starting a run, calling an API, or waiting for an approval. Every step is a `WorkflowStep` object in the `workflowSteps` array of the workflow (set on `WorkflowDesignerComponent` / `ejs-workflowdesigner` from `@syncfusion/ej2-vue-workflow-designer`). Its `stepType` determines what the step does, and its `props` object holds the settings of that step type.

## Step properties

| Property | Type | Description |
|---|---|---|
| `id` | `string` | Unique identifier of the step. Connections and expressions refer to the step by this value. See [Identifier rules](#identifier-rules). |
| `stepType` | `WorkflowStepType` | What the step does, such as `'ApiRequest'` or `'Condition'`. Defaults to `'ManualTrigger'`. |
| `label` | `string` | Display label shown on the canvas, in the execution log, and in the variable picker. |
| `props` | `object` | Settings of the step. Available settings depend on `stepType`. Values must be JSON-safe. |
| `customStepId` | `string` | Custom step definition the step was created from. Set only on steps created from [custom step definitions](custom-steps.md). |
| `customProps` | `object` | Optional JSON-safe metadata the designer preserves with the step, such as an owner or an internal reference. The designer also uses this bag for simulation-only Formatter output, which is removed when the workflow is persisted. |
| `position` | `WorkflowPosition` | `x` and `y` position of the step on the canvas. |
| `stateAppearance` | `WorkflowStepStateAppearance` | Appearance of the step while a run is in progress. Its `running`, `completed`, and `failed` properties each take a `WorkflowStepAppearance`. A [step template](step-templates.md) can read it from `args.step.stateAppearance`. |

String settings in `props` accept [expressions](expressions.md), such as `{{$.previousStep.response.body.id}}`, which read data produced by earlier steps.

> **Note:** To change the size and colors of steps, see [Customize step appearance](appearance.md). To replace their content, see [Step templates](step-templates.md).

## Identifier rules

The `id` of a step, connection, or sticky note must follow these rules:

* Unique across all steps, connections, and sticky notes in the workflow.
* Starts with a letter or an underscore (`_`).
* Contains only letters, digits, underscores, and hyphens (`-`).
* Can't be a reserved name: built-in JavaScript object properties such as `constructor`, `toString`, `hasOwnProperty`, `valueOf`, and `__proto__`.

| Valid | Invalid |
|---|---|
| `getOrder`, `_start`, `step-2`, `approval_1` | `2ndStep` (starts with a digit), `-step` (starts with a hyphen), `send email` (contains a space), `constructor` (reserved) |

A missing, invalid, reserved, or duplicated identifier is handled as follows:

* `loadWorkflow` rejects the workflow with the `IMPORT_IDS` or `IMPORT_INVALID_STRUCTURE` code. See [Import](import-export.md#import).
* `validateWorkflow` reports `ID_REQUIRED`, `ID_INVALID`, or `ID_DUPLICATE`. See [Validation](validation.md).
* `addWorkflowItem` ignores the item and returns `false`. See [Add workflow items](update-workflow.md#add-workflow-items).

## Triggers

A trigger starts a run, so every workflow needs at least one. Trigger steps have no input port. When a workflow has more than one trigger, the user chooses the trigger to start from, and `runWorkflow` takes the trigger identifier as its second argument.

### Manual trigger

`ManualTrigger` starts a run when the user clicks **Execute** or your code calls `runWorkflow`. It has no settings. Pass input data through the `context` argument of `runWorkflow`. See [Provide input data](expressions.md#provide-input-data).

### Scheduled trigger

`ScheduledTrigger` runs the workflow at a set time or on a repeating schedule while the page is open.

| Setting | Description |
|---|---|
| `scheduleType` | `'Once'` runs at one time, `'Recurring'` repeats at an interval, `'Cron'` follows a cron expression. |
| `startDateTime` | When the schedule starts. A `'Once'` schedule runs at this time. |
| `interval`, `intervalUnit` | For `'Recurring'`: repeat interval and unit (`'Minutes'`, `'Hours'`, `'Days'`, `'Weeks'`). |
| `cronExpression` | For `'Cron'`: five-field cron expression, such as `'0 9 * * 1-5'` for 09:00 on weekdays. |
| `endDateTime`, `maxOccurrences` | Optional limits: time after which the schedule stops, and maximum number of runs. |
| `timeZone` | IANA time zone, such as `'Europe/London'`. Defaults to UTC. |

A schedule is activated in two stages:

1. The user clicks **Execute**, or your code calls `runWorkflow`. The trigger is armed, and the execution log shows when the workflow is scheduled to run.
2. The trigger starts the workflow when the configured time is reached. A `'Once'` schedule runs once at `startDateTime`, or immediately if that time has passed. `'Recurring'` and `'Cron'` schedules run at each occurrence until the end time or the maximum number of runs is reached, or until the user clicks **Stop**.

> **Note:** Schedules run only while the page is open. Closing or reloading the page cancels the schedule. For unattended schedules, run the exported workflow on your server.

### Webhook trigger

`WebhookTrigger` starts a run when your application passes a webhook message to `triggerWebhook`. See [Webhook trigger](webhook-trigger.md).

### Form input trigger

`FormInputTrigger` shows a form when the run starts and passes the submitted values to the workflow.

| Setting | Description |
|---|---|
| `formTitle` | Title of the form dialog. |
| `fields` | Form fields. Each has `name`, `type`, `label`, and optionally `placeholder`, `defaultValue`, `required`, and `options` for choice fields. |

Supported field types: `'TextBox'`, `'TextArea'`, `'Number'`, `'Date'`, `'Password'`, `'Email'`, `'DropDown'`, `'CheckBoxes'`, `'RadioButton'`. The submitted values become the response of the trigger, so later steps read them with expressions such as `$.nodes["expenseForm"].response.amount`. Canceling the form ends the run.

Choice fields (`'DropDown'`, `'CheckBoxes'`, `'RadioButton'`) require `options` as an array of `{ label, value }` where `label` is a string and `value` is a string, number, or boolean. Plain strings or `{ text, value }` objects give an `undefined` caption and an undefined submitted value. (Custom step field options are different: they use `{ text, value }`; see [custom-steps.md](custom-steps.md).)

```ts
{
    id: 'expenseForm', stepType: 'FormInputTrigger', label: 'Expense form', position: { x: 80, y: 200 },
    props: {
        formTitle: 'Expense request',
        fields: [
            { name: 'employee', type: 'TextBox', label: 'Employee', required: true },
            { name: 'amount', type: 'Number', label: 'Amount', required: true },
            { name: 'days', type: 'DropDown', label: 'Days', options: [{ label: '1 day', value: '1' }, { label: '3 days', value: '3' }] },
            { name: 'tags', type: 'CheckBoxes', label: 'Tags', options: [{ label: 'Travel', value: 'travel' }, { label: 'Meals', value: 'meals' }] },
            { name: 'priority', type: 'RadioButton', label: 'Priority', options: [{ label: 'Low', value: 'low' }, { label: 'High', value: 'high' }] }
        ]
    }
}
```

Read each value with `$.nodes["expenseForm"].response.<name>`, where `<name>` is the field `name`.

#### Submitted value types

| Field type | Submitted value |
|---|---|
| `TextBox`, `TextArea`, `Email`, `Password`, `Date` | String |
| `Number` | Number |
| `DropDown` | String (`String(value)`, even if the option value is numeric) |
| `CheckBoxes` | Array of strings |
| `RadioButton` | The selected option value |

#### Common mistakes

- Writing `options: ['A', 'B']`: use `{ label, value }` objects.
- Writing `{ text, value }` in form options: form fields use `label`, not `text`.
- Comparing a `DropDown` value numerically (`GreaterThan`): it is a string. Use a `Number` field, or convert it with a Set variable step whose `valueType` is `'Number'`.

## Actions

### Set variable

`SetVariable` creates named values that later steps can use. It can store a value as entered or calculate one from two values.

| Setting | Description |
|---|---|
| `variables` | List of variables. Each has `variableName`, `value`, and `valueType` of `'Auto'`, `'String'`, `'Number'`, `'Boolean'`, or `'Json'`. To calculate the value, set `isMathOperation` to `true` and provide `firstValue`, `operator`, and `secondValue`. |

The variables become the response of the step. For example, a variable `status` on step `setStatus` is read with `{{$.nodes["setStatus"].response.status}}`, which the variable picker inserts.

### Filter

`Filter` keeps the items of a list that match a set of conditions. Its response is the filtered list.

| Setting | Description |
|---|---|
| `itemsPath` | Expression for the list to filter, such as `$.nodes["getOrders"].response.body.items`. |
| `conditions` | [Condition rules](#condition-rules) each item is tested against. Refer to the current item with `$.loop.currentItem` (inserted by the **Array item fields** card of the variable picker). |
| `conditionLogic` | `'AND'` keeps items matching every rule; `'OR'` keeps items matching any rule. |

### Sort

`Sort` orders the items of a list by one field. Its response is the sorted list.

| Setting | Description |
|---|---|
| `itemsPath` | Expression for the list to sort. |
| `sortBy` | Name of the item field to sort by. |
| `sortDirection` | `'Ascending'` or `'Descending'`. |

### API request

`ApiRequest` sends an HTTP request from the browser.

| Setting | Description |
|---|---|
| `method` | `'GET'`, `'POST'`, `'PUT'`, `'PATCH'`, or `'DELETE'`. |
| `url` | Request URL. Must use `http` or `https`. |
| `queryParams` | Query parameters as a list of `{ key, value }` pairs. Displayed as **Query Parameters**. |
| `headers` | Request headers as a list of `{ key, value }` pairs. Credential headers can also be added at run time in the [`beforeRequestSend`](host-integration.md#intercept-requests) event. |
| `bodyType`, `body` | Request body and its kind: `'Json'`, `'Text'`, or `'Expression'`. `GET` and `DELETE` don't send a body. |
| `authRef` | Name of a credential, displayed as **Auth Reference**. Only the name is saved with the workflow, never a secret. |

The response contains `status`, `statusText`, `headers`, and `body`. A response status outside 2xx fails the step.

> **Note:** Requests are sent with the Fetch API option `credentials: 'omit'`, so the browser never adds the page's cookies or HTTP authentication. Headers you configure explicitly, such as `Authorization`, are still sent. The target server must allow cross-origin requests (CORS) from your page.

## Flow

### Delay

`Delay` pauses the run.

| Setting | Description |
|---|---|
| `delayType` | `'Fixed'` waits for a duration, `'Until'` waits until a date and time, `'Dynamic'` waits only when conditions match. |
| `duration`, `timeUnit` | For `'Fixed'`: duration and unit (`'Seconds'`, `'Minutes'`, `'Hours'`, `'Days'`). |
| `untilDateTime`, `timeZone` | For `'Until'`: date/time to wait for and its IANA time zone. |
| `dynamicCondition`, `dynamicConditionLogic`, `dynamicDuration`, `dynamicTimeUnit` | For `'Dynamic'`: condition rules and the duration that applies when they match. |

> **Note:** When `executionSettings.stepDelay` is `0`, Delay steps complete without waiting. See [Execution speed](execution.md#execution-speed).

### Condition

`Condition` evaluates [condition rules](#condition-rules) and continues from its `true` or `false` output port.

| Setting | Description |
|---|---|
| `conditions` | Condition rules to evaluate. |
| `conditionLogic` | `'AND'` (default) requires every rule; `'OR'` requires at least one. |

### Switch

`Switch` continues from the first branch whose condition matches. Use it instead of nested Condition steps when there are more than two outcomes.

| Setting | Description |
|---|---|
| `branches` | List of `{ branchName, condition }` items. Each branch name becomes an output port. |
| `defaultBranch` | Output port used when no branch matches. Defaults to `'default'`. |

### Loop

`Loop` runs the steps connected to its `loop` output port once per item of a list, then continues from its `done` output port.

| Setting | Description |
|---|---|
| `itemsPath` | Expression for the list. A single value is treated as a one-item list; a missing value runs the loop zero times. |
| `maxIterations` | Maximum number of iterations, protecting a run from unexpectedly long lists. |

Steps inside the loop read the current item with these expressions (inserted by the **Loop** card of the variable picker):

| Expression | Description |
|---|---|
| `$.loop.currentItem` | Item of the current iteration. |
| `$.loop.index` | Zero-based position of the current item. |
| `$.loop.count` | Number of items in the list. |
| `$.loop.all` | The whole list. |

> **Note:** The steps of the loop body don't connect back to the Loop step. The body ends at its last step, and the Loop step then starts the next iteration.

## Human

### Approve

`Approve` pauses the run until a reviewer approves or declines, then continues from its `approved` or `declined` output port.

| Setting | Description |
|---|---|
| `reviewers` | List of `{ type, value }` items. `type` is `'User'`, `'Role'`, `'Group'`, or `'Email'`. |
| `requestMessage` | Message shown to the reviewer. |
| `requestFields` | Details shown with the request (**Request Details**), as `{ label, value }` items. Values accept expressions. |

When an Approve step runs, the designer shows a built-in approval dialog with the request details. The run continues from the port matching the decision.

### Notify

`Notify` sends a notification through your application. The `channel` setting determines which fields apply.

| Channel | Fields |
|---|---|
| `'Email'` | `to`, `cc`, `subject`, `message` |
| `'Sms'` | `phoneNumber`, `message` |
| `'Push'` | `deviceToken` or `userId`, `subject`, `message` |
| `'Teams'`, `'Slack'` | `channelId`, `mentionUsers`, `subject`, `message` |
| `'Webhook'` | `webhookUrl`, `method` (`'POST'` or `'PUT'`), `headers`, `body`, `message` |
| `'Custom'` | `target`, `subject`, `message` |

The designer doesn't send notifications itself. Handle the `notificationRequested` event to deliver them; when no handler is bound, Notify steps fail. See [Notifications](host-integration.md#notifications).

## AI

The `AI` step sends a prompt to an AI provider and passes the answer to the next step. The settings shown depend on `executionSettings.aiConnectionMode`. See [AI connection mode](security.md#ai-connection-mode).

| Setting | Displayed as | Description |
|---|---|---|
| `serverUrl` | **Server URL** | Your backend endpoint, which calls the AI provider. Shown when `aiConnectionMode` is `'Server'` (default). |
| `provider` | **Provider** | `'Gemini'`, `'OpenAI'`, or `'Claude'`. Shown when `aiConnectionMode` is `'Direct'`. |
| `model` | **Model** | Model name, such as `gemini-2.5-flash`. Shown when `'Direct'`. |
| `apiKey` | **API Key** | Provider key used directly by the browser. Shown when `'Direct'`. Never exported; development only. |
| `systemPrompt`, `prompt` | **System Prompt**, **Prompt** | Instructions and prompt. Both accept expressions. |
| `outputFormat` | **Output Format** | `'Text'`, `'Json'`, or `'Markdown'`. |
| `responseFields` | **Desired Response Fields** | For `'Json'` output: fields the answer should contain, each with `name`, `type`, `description`. Later steps can branch on these. |
| `memoryEnabled` | **Conversation Memory** | Whether the step remembers recent prompts and answers from earlier runs and sends them with each request. Kept in browser session storage; cleared when the tab closes. |
| `memoryHistorySize` | **Memory History Size** | Number of prompt-and-answer pairs to remember, 1 to 50. Defaults to `10`. |
| `timeoutSeconds` | **Timeout (seconds)** | Time before the step fails. Defaults to `30`. |

## Output

### Formatter

`Formatter` converts data into readable output.

| Setting | Description |
|---|---|
| `inputSource` | `'PreviousStep'` uses the previous step's response; `'ContextPath'` uses the value of `sourcePath`. |
| `sourcePath` | Expression for the data when `inputSource` is `'ContextPath'`. |
| `format` | `'Text'`, `'JSON'`, `'Markdown'`, or `'Table'`. |

### End

`End` ends the current path and has no output ports. The execution log shows its `endMessage`, which accepts expressions.

## Custom

The `Custom` step hands its work to your application through the `customStepRequested` event. The configured values are in `args.step.props`, with expressions already resolved. To offer custom steps with their own fields in the palette, see [Custom steps](custom-steps.md).

## Condition rules

Condition, Filter, Switch, and Delay steps use condition rules.

| Property | Description |
|---|---|
| `field` | Value to test, usually an expression such as `{{$.previousStep.response.body.total}}`. |
| `valueType` | `'String'`, `'Number'`, `'Date'`, `'Boolean'`, or `'Array'`. |
| `operator` | The comparison (table below). |
| `value` | Value to compare with. Not needed for `IsEmpty`, `IsNotEmpty`, `IsTrue`, `IsFalse`. |

| Operator | Matches when |
|---|---|
| `Equal`, `NotEqual` | The field is equal, or isn't equal, to the value. |
| `Contains`, `NotContains` | The text contains, or doesn't contain, the value. |
| `StartsWith`, `NotStartsWith` | The text starts, or doesn't start, with the value. |
| `EndsWith`, `NotEndsWith` | The text ends, or doesn't end, with the value. |
| `MatchesRegex`, `NotMatchesRegex` | The text matches, or doesn't match, the regular expression in the value. |
| `IsEmpty`, `IsNotEmpty` | The field is empty, or has a value. |
| `ArrayContains`, `ArrayNotContains` | The list contains, or doesn't contain, the value. |
| `LengthEqual`, `LengthNotEqual`, `LengthGreaterThan`, `LengthLessThan` | The length of the text or list compares with the value as named. |
| `GreaterThan`, `GreaterThanOrEqual`, `LessThan`, `LessThanOrEqual` | The number compares with the value as named. |
| `Before`, `BeforeOrEqual`, `After`, `AfterOrEqual` | The date is earlier or later than the value, as named. |
| `IsTrue`, `IsFalse` | The Boolean field is `true`, or `false`. |

### Value types

Conditions are strictly typed; no value is converted. Each operator checks the real runtime type of the field and the value.

- Numeric operators (`GreaterThan`, `GreaterThanOrEqual`, `LessThan`, `LessThanOrEqual`) and `Length*` operators need real numbers on the right-hand side. In JSON write `value: 5` with `valueType: 'Number'`, not `'5'`.
- Boolean rules use `true` or `false` (the strings `'true'` and `'false'` are also accepted).
- String operators (`Contains`, `StartsWith`, `EndsWith`, `MatchesRegex`, and their negations) need strings on both sides.
- `Equal` and `NotEqual` with `valueType` `'String'`, `'Number'`, or `'Array'` need both sides to be that type; `'3'` does not equal `3`.
- An expression that is the whole `field` or `value` (for example `{{$.nodes["form"].response.days}}`) keeps the source type. A `DropDown` choice is therefore a string: use `valueType: 'String'` and a string value, or collect the value with a `Number` field, or convert it with a Set variable step (`valueType: 'Number'`).
- A `CheckBoxes` value is an array: use `valueType: 'Array'` with `ArrayContains` or `ArrayNotContains`. Member matching is type-strict, so compare with strings.
- Date operators accept ISO date strings or `Date` values.
- Literal values (no `{{ }}` and no leading `$.`) stay as written.

| `valueType` | Operators | Field and value must be |
|---|---|---|
| `String` | `Equal`, `NotEqual`, `Contains`, `StartsWith`, `EndsWith`, `MatchesRegex`, `IsEmpty` and negations | Strings |
| `Number` | `Equal`, `NotEqual`, `GreaterThan`, `GreaterThanOrEqual`, `LessThan`, `LessThanOrEqual` | Numbers |
| `Array` | `ArrayContains`, `ArrayNotContains`, `Equal`, `NotEqual`, `Length*` (value is a number) | Field is an array |
| `Boolean` | `IsTrue`, `IsFalse` | Booleans |
| `Date` | `Before`, `BeforeOrEqual`, `After`, `AfterOrEqual` | ISO strings or `Date` |

A mismatch fails the step at run time with `Condition type mismatch for <Operator>: expected <Type>, received <Type>.` (error code `CONDITION_TYPE_MISMATCH`, details `{ operator, expected, actual }`). An invalid value fails with `Condition validation failed for <Operator>: invalid <Type> value` (error code `CONDITION_INVALID_VALUE`).

```ts
conditions: [{ field: '{{$.nodes["expenseForm"].response.amount}}', valueType: 'Number', operator: 'GreaterThan', value: 1000 }]
```

## See also

* [Connections and ports](connections.md)
* [Expressions and the variable picker](expressions.md)
* [Custom steps](custom-steps.md)
* [Validation](validation.md)
