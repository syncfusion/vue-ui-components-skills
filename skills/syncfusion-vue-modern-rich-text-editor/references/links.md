# Links Reference

This reference covers link insertion, configuration, editing, removal, and link-specific quick toolbar actions in the Modern Rich Text Editor.

## Table of Contents

- [Overview](#overview)
- [Required Extension and Items](#required-extension-and-items)
- [Link Settings](#link-settings)
- [Link Insertion](#link-insertion)
- [Link Quick Toolbar](#link-quick-toolbar)
- [Protocol Configuration](#protocol-configuration)
- [Link Target Configuration](#link-target-configuration)
- [Programmatic Link Control](#programmatic-link-control)
- [Security: allowedProtocols](#security-allowedprotocols)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Events](#events)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)

---

## Overview

The Modern Rich Text Editor provides comprehensive link support including automatic link creation from pasted URLs, protocol validation, target configuration, and a contextual quick toolbar for link operations.

---

## Required Extension and Items

| What | Value |
| --- | --- |
| Extension | `linkExtension` (included in `basicExtension` and `standardExtension`) |
| Toolbar item | `'Link'` (already in the default toolbar) |
| Quick toolbar | `quickToolbarSettings.link`: `'Open'`, `'Copy'`, `'Edit'`, `'Remove'`, `'\|'` |
| Slash command item | `'Link'` (in the default `slashCommandSettings.items`; needs `slashCommandExtension`) |
| Command builder | `editor.value.ej2Instances.commands().link()` |
| Shortcut action | `link` (default `ctrl+k`, Cmd+K on macOS) |

Because `basicExtension` is loaded when `extensions` is empty, links work with no `extensions` prop at all. If you pass a custom `extensions` array without `basicExtension`, add `linkExtension` explicitly (it is exported from `@syncfusion/ej2-vue-richtexteditor-ui`).

---

## Link Settings

Configure link behavior through the `linkSettings` property:

```vue
<template>
  <ejs-richtexteditor-ui
    :linkSettings="linkSettings"
    placeholder="Type something ...">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const linkSettings = {
  linkOnPaste: true,
  defaultTarget: '_blank',
  autoPrependProtocol: true,
  defaultProtocol: 'https',
  allowedProtocols: ['http', 'https', 'mailto', 'tel']
};
</script>
```

### Configuration Properties

| Property | Type | Default | Purpose |
| --- | --- | --- | --- |
| `linkOnPaste` | `boolean` | `true` | Auto-convert pasted URLs over selected text into links |
| `defaultTarget` | `string` | `'_blank'` | Default `target` attribute for new links |
| `autoPrependProtocol` | `boolean` | `true` | Prepend `defaultProtocol` to URLs missing a protocol |
| `defaultProtocol` | `string` | `'https'` | Protocol to prepend when `autoPrependProtocol` is true |
| `allowedProtocols` | `string[]` | `['http', 'https', 'mailto', 'tel']` | Whitelist of accepted URL protocols |

---

## Link Insertion

### Insert Link Dialog

Click the `Link` toolbar item to open the Insert Link dialog.

```vue
<template>
  <ejs-richtexteditor-ui :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const toolbarSettings = {
  items: ['Link']
};
</script>
```

Other ways to open it: press <kbd>Ctrl</kbd>+<kbd>K</kbd>, or type `/` and choose **Link**. When the caret is already inside a link, the same button or shortcut opens the dialog pre-filled to edit that link.

**Dialog Fields:**
- **Web address** — The link destination (http/https URL, mailto email, tel phone number, or relative path). When `autoPrependProtocol` is `true`, a protocol dropdown lists `allowedProtocols`
- **Display Text** — Text shown as the link anchor (defaults to the selected text; when empty the URL is used)
- **Tooltip Title** — Title attribute displayed on hover (optional)
- **Open Link in New Window** — Checkbox to set `target="_blank"`; when unchecked, `linkSettings.defaultTarget` is used

The Insert button is blocked and the URL field gets the `e-error` class when the address is empty or uses a protocol that is not in `allowedProtocols`.

### Paste to Link

When `linkSettings.linkOnPaste` is `true`, pasting a URL over selected text converts it into a hyperlink.

The editor intercepts a paste whose clipboard text is a single URL-like token (no spaces). With a selection, the selected text becomes the link text; with an empty selection, the URL itself is inserted as linked text. Text that merely contains a URL among other words is pasted normally.

**Recognized URL patterns:**
- Full URL with protocol: `https://example.com`
- Email: `mailto:user@example.com`
- Phone: `tel:+1-234-567-8900`
- Host without protocol: `www.example.com`
- Relative path: `/page`, `?query=1`, `#section`

```vue
<script setup>
const linkSettings = {
  linkOnPaste: true,
  defaultTarget: '_blank',
  autoPrependProtocol: true,
  defaultProtocol: 'https',
  allowedProtocols: ['http', 'https', 'mailto', 'tel']
};
</script>
```

---

## Link Quick Toolbar

The Link Quick Toolbar appears when the caret is positioned inside a link (`<a>` element), providing instant access to link operations.

### Available Quick Toolbar Items

| Item | Behavior |
| --- | --- |
| `Open` | Opens the link in a new tab using the link's `target` attribute (or `'_blank'` as fallback) |
| `Copy` | Copies the link `href` to the clipboard |
| `Edit` | Opens the Insert Link dialog pre-filled with the link's current properties |
| `Remove` | Unlinks the selection — removes the `<a>` wrapper but keeps the link text |
| `\|` | Visual separator between action groups |

Only the keys you set in `quickToolbarSettings` are replaced; `image`, `table`, etc. keep their defaults. Set `quickToolbarSettings.enable: false` to turn off all quick toolbars. Use the short names `'Open'`, `'Copy'`, `'Edit'`, `'Remove'` (not `'OpenLink'`, `'CopyLink'`, and so on, which appear in one source comment but are not the real values).

### Default Configuration

```vue
<template>
  <ejs-richtexteditor-ui :quickToolbarSettings="quickToolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const quickToolbarSettings = {
  enable: true,
  link: ['Open', 'Copy', 'Edit', 'Remove']
};
</script>
```

### Customizing Link Quick Toolbar

Reorder items or add custom actions by modifying the `link` array:

```vue
<script setup>
const quickToolbarSettings = {
  enable: true,
  link: ['Open', 'Copy', '|', 'Edit', 'Remove']
};
</script>
```

### Adding Custom Link Actions

Mix built-in and custom items in the `link` array. Custom items route through `toolbarSettings.itemClicked`:

```vue
<template>
  <ejs-richtexteditor-ui
    :toolbarSettings="toolbarSettings"
    :quickToolbarSettings="quickToolbarSettings">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const toolbarSettings = {
  itemClicked: (args) => {
    if (args.item && args.item.actionId === 'bookmark') {
      // Dispatch your bookmark logic
    }
  }
};

const quickToolbarSettings = {
  enable: true,
  link: [
    'Open', 'Copy',
    '|',
    {
      actionId: 'bookmark',
      id: 'bookmark',
      text: 'Bookmark',
      tooltipText: 'Bookmark this link'
    },
    '|',
    'Edit', 'Remove'
  ]
};
</script>
```

---

## Protocol Configuration

### Link on Paste Behavior

The `linkOnPaste` property controls whether pasting a URL over selected text converts it to a link or pastes as plain text.

| Value | Behavior |
| --- | --- |
| `true` (default) | Pasted URL is converted into a hyperlink with `defaultTarget`, `defaultProtocol`, and `autoPrependProtocol` settings applied |
| `false` | Pasted URL is inserted as plain text; no `<a>` element is created |

**Triggers only for URL-like payloads:**
- Full URLs with protocol: `https://example.com`
- Hosts: `www.example.com`, `example.com/path`
- Relative URLs: `/path`, `?query`, `#anchor`
- Emails: `user@example.com` (with or without `mailto:`)
- Phone numbers: `+1-234-5678` (with or without `tel:`)

```vue
<script setup>
const linkSettings = {
  linkOnPaste: true
};
</script>
```

### Auto Prepend Protocol

When `autoPrependProtocol` is `true`, the editor prepends `defaultProtocol` to URLs that lack one.

| `autoPrependProtocol` | `defaultProtocol` | URL Typed | URL Stored |
| --- | --- | --- | --- |
| `true` | `'https'` | `example.com` | `https://example.com` |
| `true` | `'http'` | `example.com` | `http://example.com` |
| `false` | `any` | `example.com` | `example.com` (untouched) |
| `true` | `any` | `https://example.com` | `https://example.com` (detected) |

**Note:** Relative URLs (`/path`, `?query`, `#anchor`) are never prepended.

```vue
<script setup>
const linkSettings = {
  autoPrependProtocol: true,
  defaultProtocol: 'https'
};
</script>
```

### Allowed Protocols

The `allowedProtocols` property is a whitelist applied to URL validation in:

1. The Insert Link dialog — invalid URLs are marked with an error style and the Insert button is disabled
2. The `linkOnPaste` flow — URLs with disallowed protocols fall through to plain-text paste

Relative URLs (`/foo`, `?bar=1`, `#section`) skip protocol validation.

**Built-in entries (default):**
```
['http', 'https', 'mailto', 'tel']
```

These cover the four link shapes the editor creates:
- Web URLs: `http://example.com`, `https://example.com`
- Email: `mailto:user@example.com`
- Phone: `tel:+1-234-567-8900`

```vue
<script setup>
const linkSettings = {
  allowedProtocols: ['http', 'https', 'mailto', 'tel', 'ftp']
};
</script>
```

---

## Link Target Configuration

### Default Target

The `defaultTarget` property sets the `target` attribute applied to links created through the Insert Link dialog or `linkOnPaste`.

| Value | Behavior |
| --- | --- |
| `''` (empty) | No `target` attribute — link opens in current browsing context |
| `'_self'` | Opens in the same browsing context (default browser behavior) |
| `'_blank'` (default) | Opens in a new tab or window |
| `'_parent'` | Opens in the parent browsing context (for frames) |
| `'_top'` | Opens in the topmost browsing context (breaks out of frames) |

The Insert Link dialog exposes an **"Open link in new window"** checkbox. When checked, the link gets `target="_blank"`. When unchecked, it uses `linkSettings.defaultTarget`.

```vue
<script setup>
const linkSettings = {
  defaultTarget: '_blank'
};
</script>
```

### Link Quick Toolbar Open Behavior

The Link Quick Toolbar's `Open` item always uses `window.open(href, target || '_blank')`. A link with no `target` attribute still opens in a new tab from the quick toolbar.

---

## Programmatic Link Control

### Using the commands() Builder

Programmatically insert and modify links using the fluent `commands()` builder:

```vue
<template>
  <ejs-richtexteditor-ui ref="editor"></ejs-richtexteditor-ui>
  <button @click="insertLink">Insert Link</button>
  <button @click="editLink">Edit Link</button>
  <button @click="removeLink">Remove Link</button>
</template>

<script setup>
import { ref } from 'vue';
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const editor = ref(null);

const insertLink = async () => {
  const result = await editor.value.ej2Instances.commands()
    .link()
    .url('https://example.com')
    .text('Example Link')
    .title('Visit Example')
    .target('_blank')
    .apply();
  console.log(result.status); // 'success' | 'noop' | 'cancelled' | 'aborted' | 'failed'
};

const editLink = () => {
  // Edit the link that contains the caret
  editor.value.ej2Instances.commands()
    .link()
    .operation('edit')
    .url('https://newurl.com')
    .apply();
};

const removeLink = () => {
  // Remove the current link
  editor.value.ej2Instances.commands().link().operation('remove').apply();
};
</script>
```

### Link Command Builder Methods

`commands()` returns the command executor; `link()` returns a `LinkCommandBuilder`. Every chain ends with `apply()`, which returns `Promise<CommandExecutedEventArgs>`.

| Builder method | Parameter | Effect |
| --- | --- | --- |
| `url(value)` | `string` | Sets the address (`href` and `url`) |
| `href(value)` | `string` | Sets the address |
| `text(value)` | `string` | Visible text of the link |
| `displayText(value)` | `string` | Alias of `text()`; wins over `text()` when both are set |
| `title(value)` | `string \| null` | `title` attribute |
| `target(value)` | `'_blank' \| '_self' \| string \| null` | `target` attribute |
| `operation(op)` | `'insert' \| 'edit' \| 'remove' \| 'open' \| 'copy'` | Default `'insert'` |
| `apply()` | - | Runs the `link` command |

Notes:
- `insert` / `edit` do nothing when the address is empty.
- `open` and `copy` need the address: `commands().link().operation('open').url(href).target('_blank').apply()`.
- There is no `rel()` builder method and no `unlink()` command. The `link` command value (`LinkCommand`) has a `rel` field; set it by changing `args.value.rel` in `beforeCommandExecute` (see [Common Use Cases](#common-use-cases)).

--- | --- | --- |
| `href` | `string` | The link destination URL |
| `text` | `string` | The anchor text displayed to the user |
| `title` | `string` | The `title` attribute (tooltip text) |
| `target` | `string` | The `target` attribute (`'_blank'`, `'_self'`, etc.) |

---

## Security: allowedProtocols

`allowedProtocols` is the main guard against `javascript:`, `data:` and `vbscript:` links entered by users.

Where it is enforced:
- The Insert Link dialog (Insert/Update is blocked for a disallowed protocol).
- Link on paste (a pasted URL with a disallowed protocol is inserted as plain text, never as a link).

Where it is **not** enforced:
- `commands().link()...apply()` calls from your code. The builder passes the address straight to the link plugin. Validate addresses yourself, or enforce a policy for every source in `beforeCommandExecute` (see [Common Use Cases](#common-use-cases)).

`defaultProtocol` must be in `allowedProtocols`; otherwise a console warning is logged and the first allowed protocol is used. Protocols are compared case-insensitively.

Independent of `allowedProtocols`, the editor's schema and HTML sanitizer strip `javascript:` / `vbscript:` links, `<script>` and `on*` attributes from loaded or source-edited HTML. Always sanitize again on the server; client-side checks can be bypassed.

---

## Keyboard Shortcuts

### Insert Link

**Windows/Linux:** <kbd>Ctrl</kbd>+<kbd>K</kbd>
**macOS:** <kbd>⌘</kbd>+<kbd>K</kbd>

Opens the Insert Link dialog to create or edit a link (action key `link`).

Override it with the top-level `keyBindings` property (`ctrl` maps to Cmd on macOS automatically). It is not part of `toolbarSettings`:

```vue
<template>
  <ejs-richtexteditor-ui :keyBindings="keyBindings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const keyBindings = { link: 'ctrl+shift+k' };
</script>
```

---

## Complete Link Configuration Example

```vue
<template>
  <ejs-richtexteditor-ui
    :toolbarSettings="toolbarSettings"
    :linkSettings="linkSettings"
    :quickToolbarSettings="quickToolbarSettings"
    placeholder="Type something ...">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const toolbarSettings = {
  items: [
    'Bold', 'Italic', 'Underline', '|',
    'Link', 'Image', 'Table', '|',
    'Undo', 'Redo'
  ]
};

const linkSettings = {
  linkOnPaste: true,
  defaultTarget: '_blank',
  autoPrependProtocol: true,
  defaultProtocol: 'https',
  allowedProtocols: ['http', 'https', 'mailto', 'tel']
};

const quickToolbarSettings = {
  enable: true,
  link: ['Open', 'Copy', '|', 'Edit', 'Remove'],
  enableAppendToBody: false
};
</script>
```

---

## Events

| Event | Relevance to links |
| --- | --- |
| `beforeCommandExecute` | Raised for `args.command === 'link'` from the dialog and the quick toolbar actions (`source: 'dialog'`) and from the API (`source: 'api'`). Link on paste is also reported with `source: 'api'`, so do not use `source` alone to tell paste from code. `args.value` is the `LinkCommand` (`operation`, `href`/`url`, `displayText`/`text`, `title`, `target`, `rel`). Set `args.cancel = true` to stop it, or change `args.value`. |
| `commandExecuted` | After the `link` command: `status`, `documentChanged`, final `value`. |
| `beforeDialogOpen` / `beforeDialogClose` | `args.source === 'Link'` for the link dialog. Cancelable. |

---

## Common Use Cases

### Force every link to open in a new tab with rel="noopener noreferrer"

```vue
<template>
  <ejs-richtexteditor-ui
    :linkSettings="linkSettings"
    :beforeCommandExecute="onBeforeCommandExecute">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const linkSettings = { defaultTarget: '_blank' };

const onBeforeCommandExecute = (args) => {
  if (args.command === 'link' && (args.value.operation === 'insert' || args.value.operation === 'edit')) {
    args.value = { ...args.value, target: '_blank', rel: 'noopener noreferrer' };
  }
};
</script>
```

### Allow only HTTPS links from any source (dialog, paste and API)

```vue
<template>
  <ejs-richtexteditor-ui
    :linkSettings="linkSettings"
    :beforeCommandExecute="onBeforeCommandExecute">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi } from '@syncfusion/ej2-vue-richtexteditor-ui';

const linkSettings = { allowedProtocols: ['https'], defaultProtocol: 'https' };

const isSafe = (href) => /^https:\/\//i.test(href) || /^[/?#]/.test(href);

const onBeforeCommandExecute = (args) => {
  if (args.command === 'link' && (args.value.operation === 'insert' || args.value.operation === 'edit')) {
    const href = (args.value.href || args.value.url || '').trim();
    if (!isSafe(href)) {
      args.cancel = true; // also covers commands().link() calls, which skip allowedProtocols
    }
  }
};
</script>
```

### Other link policies

```js
// Same-tab internal links, no automatic https
const linkSettings = { defaultTarget: '_self', autoPrependProtocol: false };

// Allow phone and email links only
const linkSettings = { allowedProtocols: ['mailto', 'tel'], defaultProtocol: 'mailto' };

// Disable auto-linking on paste
const linkSettings = { linkOnPaste: false };
```

### Track links created by users

```js
const onCommandExecuted = (args) => {
  if (args.command === 'link' && args.status === 'success' && args.value.operation !== 'remove') {
    console.log('Link saved by', args.source, args.value);
  }
};
```

Bind it with `:commandExecuted="onCommandExecuted"`.

---

## Pitfalls and Troubleshooting

- **Link button missing**: `toolbarSettings.items` replaces the whole toolbar; include `'Link'`. With a custom `extensions` array that lacks `basicExtension`, add `linkExtension`.
- **`defaultProtocol` not in `allowedProtocols`**: a console warning is logged and the first allowed protocol is used.
- **Programmatic links bypass `allowedProtocols`**: validate in `beforeCommandExecute` or before calling `apply()`.
- **Wrong quick toolbar names**: use `'Open' | 'Copy' | 'Edit' | 'Remove'`, not `'OpenLink'` etc.
- **No `rel` builder**: set `rel` through `beforeCommandExecute` by replacing `args.value`.
- **"Open in new window" unchecked still opens in a new tab**: unchecked means `defaultTarget`, which is `'_blank'` by default. Set `defaultTarget: '_self'` (or `''`) to change that.
- **Use the current API**: `'Link'`, `linkExtension`, `beforeCommandExecute`/`commandExecuted` and `commands().link()`.
