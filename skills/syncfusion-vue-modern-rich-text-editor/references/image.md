# Image Reference

This reference covers image insertion, configuration options, upload handling, and quick toolbar actions for images in the Modern Rich Text Editor.

## Table of Contents

- [Overview](#overview)
- [Image Configuration](#image-configuration)
- [Allowed Image Formats](#allowed-image-formats)
- [Size Restrictions](#size-restrictions)
- [Save Formats](#save-formats)
- [Image Dimensions](#image-dimensions)
- [Image Display Options](#image-display-options)
- [Insertion Methods](#insertion-methods)
- [Image Quick Toolbar](#image-quick-toolbar)
- [Remote Upload](#remote-upload)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)

---

## Overview

The Modern Rich Text Editor provides comprehensive image support including local uploads, web URLs, server-side management, and rich image editing options through the quick toolbar.

Image upload needs `imageExtension`, which is included in `standardExtension` but not in `basicExtension`. Bind extensions with `:extensions="extensions"`; the `Image` item is not in the default toolbar, so add it to `toolbarSettings.items`. For `commands()` builders and upload paths see also [file-upload.md](file-upload.md) and [methods-and-commands.md](methods-and-commands.md).

---

## Image Configuration

Configure image handling through the `imageSettings` property:

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions"
    :imageSettings="imageSettings"
    :toolbarSettings="toolbarSettings">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const toolbarSettings = {
  items: ['Image']
};

const imageSettings = {
  allowedTypes: ['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.webp'],
  maxFileSize: 30000000,
  uploadUrl: 'https://api.example.com/upload',
  imageUrl: '/uploads/',
  removeUrl: 'https://api.example.com/remove'
};
</script>
```

### Configuration Properties

| Property | Type | Required | Purpose |
| --- | --- | --- | --- |
| `allowedTypes` | `string[]` | No | Array of allowed image file extensions (e.g., `['.jpg', '.png']`) |
| `maxFileSize` | `number` | No | Maximum file size in bytes (e.g., `5242880` for 5MB) |
| `uploadUrl` | `string` | Yes* | Server endpoint for image uploads |
| `imageUrl` | `string` | Yes* | Base URL for resolving uploaded image paths |
| `removeUrl` | `string` | No | Server endpoint for deleting images |
| `dimension` | `object` | No | Width/height constraints and defaults |
| `display` | `'inline' \| 'break'` | No | Default position of inserted images. Default `'inline'` |
| `resize` | `boolean` | No | Lets users resize images. Default `true` |
| `saveFormat` | `'Blob' \| 'Base64'` | No | Format for local images when no `uploadUrl` is set. Default `'Blob'` |

Defaults: `maxFileSize` is `30000000`, `uploadUrl`, `imageUrl` and `removeUrl` are `null`, and `dimension` is `{ width: 'auto', height: 'auto', minWidth: 0, maxWidth: null, minHeight: 0, maxHeight: null }`.

*Required if using server-side uploads.

---

## Allowed Image Formats

The `allowedTypes` property specifies which file extensions can be selected, dropped, pasted, or uploaded.

### Default Supported Formats

- JPEG (`.jpg`, `.jpeg`)
- PNG (`.png`)
- GIF (`.gif`)
- BMP (`.bmp`)
- WebP (`.webp`)

### Configuring Allowed Formats

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :imageSettings="imageSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const imageSettings = {
  allowedTypes: ['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.svg', '.webp']
};
</script>
```

---

## Size Restrictions

The `maxFileSize` property specifies the maximum permitted image file size in bytes.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :imageSettings="imageSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const imageSettings = {
  // 5MB file size limit
  maxFileSize: 5242880
};
</script>
```

Common file size limits:
- 1MB = `1048576` bytes
- 5MB = `5242880` bytes
- 10MB = `10485760` bytes
- 50MB = `52428800` bytes

---

## Save Formats

The RichTextEditor supports two primary formats for saving images: Blob (server-based) and Base64 (embedded).

### Blob Format (Recommended - Default)

Images are uploaded to a server and stored by filename. The editor stores only the filename/URL reference.

**Advantages:**
- Smaller document size
- Better performance with many images
- Centralized image management
- Server-side optimization and caching

**Disadvantages:**
- Requires server storage infrastructure
- Cross-domain (CORS) considerations
- Temporary file cleanup needed

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :imageSettings="imageSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const imageSettings = {
  saveFormat: 'Blob',
  uploadUrl: 'https://api.example.com/upload',
  imageUrl: '/uploads/'
};
</script>
```

### Base64 Format

Images are embedded directly in the document as Base64-encoded data.

**Advantages:**
- Self-contained document (no external dependencies)
- Easy to share and archive
- No server infrastructure needed

**Disadvantages:**
- 33% larger file size than original
- Slower parsing with many images
- Poor email client compatibility
- High mobile network usage

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :imageSettings="imageSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const imageSettings = {
  saveFormat: 'Base64'
};
</script>
```

When `uploadUrl` is `null`, picked, dropped and pasted images stay on the client:

| `saveFormat` | Resulting `src` | Survives save/reload? |
| --- | --- | --- |
| `'Blob'` (default) | `blob:` object URL | No. Valid only in the current page; use for previews. |
| `'Base64'` | `data:image/...;base64,...` | Yes, but about 1.33x file size. |

If `imageUrl` is set but `uploadUrl` is not, a file picked in the dialog is inserted as `imageUrl + fileName`.

### Limitations of Base64 and Blob

**Base64**

| Issue | Impact | Solution |
| --- | --- | --- |
| File size increase | 33% larger than original | Compress images first |
| Email compatibility | Large Base64 breaks email clients | Use URLs for emails |
| Performance | Slower parsing with many images | Limit to < 5 images per document |
| Mobile concerns | Large payload on mobile devices | Use Blob format for mobile apps |
| Debugging | Hard to inspect in dev tools | Use Blob for development |

**Blob**

| Issue | Impact | Solution |
| --- | --- | --- |
| Server storage required | Additional infrastructure | Plan storage capacity |
| Cross-domain issues | CORS restrictions | Configure CORS headers |
| Temporary files | Need cleanup mechanism | Implement file lifecycle management |
| Session dependency | Files tied to session | Persist files properly |

---

## Image Dimensions

Configure custom dimensions or preset sizes for images with min/max constraints.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions"
    :imageSettings="imageSettings"
    :quickToolbarSettings="quickToolbarSettings">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const imageSettings = {
  uploadUrl: 'https://api.example.com/upload',
  imageUrl: '/uploads/',
  dimension: {
    width: '300px',
    height: 'auto',
    minWidth: '50px',
    maxWidth: '1000px',
    minHeight: '50px',
    maxHeight: '800px'
  }
};

const quickToolbarSettings = {
  image: ['AltText', 'Caption', '|', 'Align', 'Display', 'WrapText', '|', 'Dimension', 'Replace', 'Remove']
};
</script>
```

### Dimension Properties

| Property | Type | Purpose |
| --- | --- | --- |
| `width` | `string \| number` | Default width (CSS string or pixels) |
| `height` | `string \| number` | Default height (CSS string or pixels) |
| `minWidth` | `string \| number` | Minimum allowed width |
| `maxWidth` | `string \| number` | Maximum allowed width |
| `minHeight` | `string \| number` | Minimum allowed height |
| `maxHeight` | `string \| number` | Maximum allowed height |

What the source uses from `dimension`:
- `width` / `height` apply to dialog-inserted images only when they resolve to pixels (a number or `'300px'`); `'auto'` and `%` values insert without a size.
- `minWidth` / `minHeight` are the lower bound for the resize handles.
- `maxWidth` / `maxHeight` are accepted but **not enforced**. Constrain with CSS if needed.
- `dimension` is a plain object: assign a new object to change it at runtime.

---

## Image Display Options

### Display Mode

Control how images are rendered in the document — flowing with text (`inline`) or on a separate line (`break`).

**Display Modes:**
- `inline` (default) — Image flows within the current text line
- `break` (block) — Image placed on a separate line

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :quickToolbarSettings="quickToolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const quickToolbarSettings = {
  image: ['Display']
};
</script>
```

### Text Wrapping

Control how text flows around the selected image.

**Wrap Text Options:**
- `left` — Text wraps to the right of the image
- `right` — Text wraps to the left of the image
- `none` — No text wrapping (default)

```vue
<script setup>
const quickToolbarSettings = {
  image: ['WrapText']
};
</script>
```

### Image Alignment

Set horizontal alignment of the selected image.

**Alignment Options:**
- `left` — Align image to the left
- `center` — Align image to the center
- `right` — Align image to the right
- `none` — Default (no alignment style)

```vue
<script setup>
const quickToolbarSettings = {
  image: ['Align']
};
</script>
```

### Image Resizing

The `resize` property controls whether users can resize images. It is `true` by default. Use `dimension` for the lower bound (`minWidth` / `minHeight`).

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :imageSettings="imageSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const imageSettings = {
  uploadUrl: 'https://api.example.com/upload',
  imageUrl: '/uploads/',
  resize: true,
  dimension: { minWidth: '50px', minHeight: '50px' }
};
</script>
```

---

## Insertion Methods

### Local Storage Upload

Upload images from your local machine using the Image toolbar button.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions"
    :imageSettings="imageSettings"
    :toolbarSettings="toolbarSettings">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const toolbarSettings = {
  items: ['Image']
};

const imageSettings = {
  uploadUrl: 'https://api.example.com/upload',
  imageUrl: '/uploads/'
};
</script>
```

When clicked, a file browse dialog opens allowing selection of local images.

### Web URLs

Insert an image from an online source by providing the image URL.

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :toolbarSettings="toolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const toolbarSettings = {
  items: ['Image']
};
</script>
```

The Image dialog includes a URL input field for pasting web image URLs.

### Drag and Drop

Drag images from your file explorer directly into the editor to upload them.

### Paste from Clipboard

Paste images copied to your clipboard directly into the editor.

---

## Image Quick Toolbar

The Image Quick Toolbar appears when an image is selected, providing instant access to image editing operations.

### Available Quick Toolbar Items

| Item | Purpose |
| --- | --- |
| `AltText` | Add or edit alternative text for accessibility |
| `Caption` | Add a caption below the image |
| `Align` | Set horizontal alignment (left, center, right) |
| `Display` | Toggle display mode (inline/block) |
| `WrapText` | Control text wrapping around the image |
| `Dimension` | Adjust image width and height |
| `Replace` | Replace with a different image |
| `Remove` | Delete the image |

### Default Configuration

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :quickToolbarSettings="quickToolbarSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const quickToolbarSettings = {
  image: ['AltText', 'Caption', '|', 'Align', 'Display', 'WrapText', '|', 'Dimension', 'Replace', 'Remove']
};
</script>
```

### Alt Text

Add descriptive alternative text for accessibility and SEO.

```vue
<script setup>
const quickToolbarSettings = {
  image: ['AltText']
};
</script>
```

### Caption

Captions are rendered as `<figcaption>` elements inside a `<figure>` container.

**HTML Output:**
```html
<figure>
    <img src="image.png" alt="Sample" class="e-img-inline" />
    <figcaption>Image Caption Text</figcaption>
</figure>
```

```vue
<script setup>
const quickToolbarSettings = {
  image: ['Caption']
};
</script>
```

### Replace and Remove

`Replace` swaps the selected image for a new source. `Remove` deletes the selected image.

```js
const quickToolbarSettings = {
  image: ['Replace', 'Remove']
};
```

### Resizing

Adjust image dimensions with a dimension editor dialog.

```vue
<script setup>
const quickToolbarSettings = {
  image: ['Dimension']
};
</script>
```

### Commands (`commands().image()`)

Use the editor instance (`editor.value.ej2Instances`) and finish every chain with `apply()`.

```js
const rte = editor.value.ej2Instances;
rte.commands().image()
  .insertImage({ src: 'https://example.com/logo.png', alt: 'Logo', width: 200, display: 'block' })
  .apply();
rte.commands().image().altText('Team photo').apply();
rte.commands().image().align('center').apply();
rte.commands().image().dimension(320, 240).apply();
```

| Method | Arguments |
| --- | --- |
| `insertImage(payload)` | `src` (required), `alt`, `title`, `width`, `height` (pixels), `display` (`'inline' \| 'block'`; the setting uses `'break'`), `attributes` |
| `updateImage(payload)` | Same fields plus `target?: { src?, id? }`; `null` width/height clears |
| `altText(alt)`, `caption()`, `remove()` | Act on the selected image |
| `align(value)` | `'left' \| 'center' \| 'right' \| 'none'` |
| `display(mode)` | `'block' \| 'inline'` |
| `wrapText(value)` | `'left' \| 'right' \| 'none'` |
| `dimension(width?, height?)` | `number \| null` |
| `replace(src)` | Replaces directly; does not raise `fileRemoving` (only the Replace dialog does) |

### Resize Events

Image and video resizing raise `resizeStart` (`ResizeStartEventArgs`, set `args.cancel = true` to stop), `resizing` (`ResizingEventArgs`) and `resizeStop` (`ResizeStopEventArgs`). Bind them as props, for example `:resizeStart="onResizeStart"`. Args carry `element`, `width`, `height` (plus `originalWidth` / `originalHeight` for `resizing` and `resizeStop`). The editor resize grip raises the same events, so check `args.element`. Table column resizing does not.

---

## Remote Upload

Remote image upload enables centralized image management on your server.

### Client Configuration

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions" :imageSettings="imageSettings"></ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const imageSettings = {
  uploadUrl: 'https://api.example.com/images/upload',
  imageUrl: '/uploads/',
  removeUrl: 'https://api.example.com/images/remove',
  allowedTypes: ['.jpg', '.jpeg', '.png', '.gif'],
  maxFileSize: 5 * 1024 * 1024  // 5MB limit
};
</script>
```

### Upload Endpoint Contract

Requests are `POST` `multipart/form-data` with the file in the field `UploadFiles`; any 2xx status is success. Add extra form fields through `args.customFormData` in `beforeFileUpload` / `fileUploading`. If `imageUrl` is not set, the final `src` comes from `args.file.fileSource` (set it in `fileUploadSuccess`, or return JSON with `url`, `fileSource`, `location` or `link` on the paste/drop path). If neither is available, `fileUploadFailed` is raised with `'imageUrl is not configured for the uploaded image.'`. `removeUrl` is called only when a user removes an uploaded file from the dialog's list, not when an image is deleted from the document.

The upload endpoint must return a JSON response with the filename:

```json
{
  "name": "uploaded-image.jpg"
}
```

The editor combines this filename with the `imageUrl` setting to create the final image source.

### Rename Images on Upload

Implement server-side renaming to ensure uploaded images follow your naming standards:

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions"
    :imageSettings="imageSettings"
    :fileUploadSuccess="onFileUploadSuccess">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const imageSettings = {
  uploadUrl: 'https://api.example.com/images/upload',
  imageUrl: '/uploads/'
};

const onFileUploadSuccess = (args) => {
  if (args.source === 'Image') {
    console.log('Image uploaded successfully');
    console.log('Renamed filename:', args.response);
  }
};
</script>
```

Server side (ASP.NET Core), return the renamed file so the editor resolves it through `imageSettings.imageUrl`:

```cs
[HttpPost("SaveFile")]
[Authorize]
public IActionResult SaveFile([FromForm] IList<IFormFile> UploadFiles)
{
    if (UploadFiles == null || UploadFiles.Count == 0)
    {
        return BadRequest(new { error = "No file provided" });
    }
    var file = UploadFiles[0];
    var timestamp = DateTime.UtcNow.ToString("yyyyMMddHHmmssfff");
    var newFilename = $"img-{timestamp}{Path.GetExtension(file.FileName)}";
    var uploadsPath = Path.Combine(_webHostEnvironment.WebRootPath, "uploads");
    Directory.CreateDirectory(uploadsPath);
    using (var fs = System.IO.File.Create(Path.Combine(uploadsPath, newFilename)))
    {
        file.CopyTo(fs);
    }
    return Ok(new { name = newFilename });
}
```

### Secure Upload with Authentication

Add authentication headers to image upload requests:

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions"
    :imageSettings="imageSettings"
    :fileUploading="onFileUploading">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const imageSettings = {
  uploadUrl: 'https://api.example.com/images/upload',
  imageUrl: '/uploads/'
};

const onFileUploading = (args) => {
  // Add authentication token to request headers
  args.currentRequest.setRequestHeader('Authorization', `Bearer ${getAuthToken()}`);
};

const getAuthToken = () => {
  // Retrieve your authentication token
  return localStorage.getItem('authToken');
};
</script>
```

`setRequestHeader` works in the dialog upload path. In the paste/drop path `fileUploading` is raised before the request is opened, so it throws `InvalidStateError`. Wrap the call in `try/catch` or use cookie-based auth.

Server side (ASP.NET Core), check the header and validate the file name:

```cs
[HttpPost("SaveFile")]
[EnableCors("AllowAllOrigins")]
public IActionResult SaveFile(IList<IFormFile> UploadFiles)
{
    string? authorizationHeader = Request.Headers["Authorization"].FirstOrDefault();
    if (string.IsNullOrEmpty(authorizationHeader))
    {
        return StatusCode(401, new { error = "Authorization header missing" });
    }
    if (UploadFiles == null || UploadFiles.Count != 1)
    {
        return BadRequest("Exactly one file is allowed per request.");
    }
    var uploadFile = UploadFiles[0];
    string fileName = Path.GetFileName(uploadFile.FileName);
    if (fileName.Length > 255 || fileName.Contains(".."))
    {
        return BadRequest("Invalid file name.");
    }
    string filePath = Path.Combine(_webHostEnvironment.WebRootPath, "RichTextEditor", fileName);
    using (FileStream fs = System.IO.File.Create(filePath))
    {
        uploadFile.CopyTo(fs);
    }
    return Ok("Files saved successfully.");
}
```

---

## Keyboard Shortcuts

### Insert Image

**Windows/Linux:** <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd>
**macOS:** <kbd>⌘</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd>

Opens the Insert Image dialog to upload or select an image.

To remap it, use the top-level `keyBindings` prop (not `toolbarSettings`), for example `:keyBindings="{ image: 'ctrl+alt+i' }"`. See [toolbar.md](toolbar.md).

---

## Complete Image Configuration Example

```vue
<template>
  <ejs-richtexteditor-ui :extensions="extensions"
    :toolbarSettings="toolbarSettings"
    :imageSettings="imageSettings"
    :quickToolbarSettings="quickToolbarSettings">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const toolbarSettings = {
  items: [
    'Bold', 'Italic', 'Underline', '|',
    'Image', 'Link', 'Table', '|',
    'Undo', 'Redo'
  ]
};

const imageSettings = {
  allowedTypes: ['.jpg', '.jpeg', '.png', '.gif', '.webp'],
  maxFileSize: 10 * 1024 * 1024,  // 10MB
  uploadUrl: 'https://api.example.com/images/upload',
  imageUrl: '/uploads/',
  removeUrl: 'https://api.example.com/images/remove',
  saveFormat: 'Blob',
  dimension: {
    width: '400px',
    height: 'auto',
    minWidth: '100px',
    maxWidth: '1200px'
  }
};

const quickToolbarSettings = {
  image: [
    'AltText', 'Caption', '|',
    'Align', 'Display', 'WrapText', '|',
    'Dimension', 'Replace', 'Remove'
  ]
};
</script>
```

---

## Pitfalls and Troubleshooting

- **Button missing**: add `'Image'` to `toolbarSettings.items` and load `imageExtension` (or `standardExtension`) through `:extensions`.
- **Images vanish after reload**: `saveFormat: 'Blob'` without `uploadUrl` stores `blob:` URLs. Use `'Base64'` or upload to a server.
- **Paste/drop**: images pasted or dragged into the content use the editor's own upload pipeline; SVG is never accepted from paste or drop.
- **`maxWidth` / `maxHeight` have no effect**: not enforced in this version; use CSS.
- **Percent widths ignored on insert**: only pixel values are applied.
- **Extensions and settings read once**: to re-create the editor after changing them, toggle with `v-if` or change the component's `:key`.
- **Use the current API**: `imageSettings.uploadUrl` / `imageUrl`, the `file*` events and `beforeCommandExecute` / `commandExecuted`.
