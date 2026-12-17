# File Upload Events in Vue Modern Rich Text Editor

## Table of Contents

- [Overview](#overview)
- [Supported File Types](#supported-file-types)
- [Configuration](#configuration)
- [Event Handling](#event-handling)
- [Examples](#examples)
- [API References](#api-references)

---

## Overview

The Modern Rich Text Editor raises a typed event lifecycle for image uploads. Only the `Image` feature uses it, so every event argument carries `source` (`'Image'`) and one handler can branch on it. Image upload needs `imageExtension`, which is part of `standardExtension` (not `basicExtension`).

- **Drop or paste** — `beforeFileDrop` is declared, but the current source never raises it
- **Selection** — `fileSelected` (file dialog)
- **Before upload** — `beforeFileUpload`, then `fileUploading` for each request
- **Outcome** — `fileUploadSuccess` or `fileUploadFailed`
- **Removal** — `fileRemoving` when an uploaded image is removed

The upload form field name is `UploadFiles`. The server returns the file name, which is combined with `imageSettings.imageUrl`. Without `uploadUrl`, no request is made and `imageSettings.saveFormat` (`'Blob'` or `'Base64'`) creates a local image source.

Use `beforeCommandExecute` / `commandExecuted` for command hooks. See [Images](image.md) for the full image configuration.

---

## Supported File Types

### Image Types

Default allowed image types (`imageSettings.allowedTypes`):
- `.jpg`, `.jpeg` — JPEG images
- `.png` — PNG images
- `.gif` — GIF images
- `.bmp` — Bitmap images
- `.webp` — WebP images

Other types (for example `.svg`) are rejected unless you add them to `allowedTypes`.

### Configuration

```js
const imageSettings = {
  allowedTypes: ['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.webp'],
  maxFileSize: 30000000  // 30MB in bytes (default)
};
```

---

## Configuration

### Image Settings

```js
const imageSettings = {
  // File type restrictions
  allowedTypes: ['.jpg', '.png', '.gif'],

  // Maximum file size (in bytes)
  maxFileSize: 5000000,  // 5MB

  // Server endpoint that receives the upload
  uploadUrl: 'https://your-api.com/upload',

  // Server endpoint called when an uploaded image is removed
  removeUrl: 'https://your-api.com/remove',

  // Public base URL combined with the file name the server returns
  imageUrl: '/uploads/',

  // Local representation when uploadUrl is not set: 'Blob' or 'Base64'
  saveFormat: 'Blob'
};
```

Pass it as a plain object: `:imageSettings="imageSettings"`. Use `uploadUrl`, `removeUrl` and `imageUrl`.

---

## Event Handling

### Complete Event Lifecycle Example

Events are bound as props (`:fileSelected="..."`), the same way as the other editor events.

```vue
<template>
  <ejs-richtexteditor-ui
    :extensions="extensions"
    :imageSettings="imageSettings"
    :fileSelected="onFileSelected"
    :beforeFileUpload="onBeforeFileUpload"
    :fileUploading="onFileUploading"
    :fileUploadSuccess="onFileUploadSuccess"
    :fileUploadFailed="onFileUploadFailed"
    :fileRemoving="onFileRemoving">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];

const imageSettings = {
  allowedTypes: ['.jpg', '.png', '.gif'],
  maxFileSize: 5000000,
  uploadUrl: 'https://your-api.com/upload',
  removeUrl: 'https://your-api.com/remove',
  imageUrl: '/uploads/'
};

// Stage 1: file selection - validate before upload
const onFileSelected = (args) => {
  const tooBig = args.filesData.some((file) => file.size > imageSettings.maxFileSize);
  if (args.filesData.length > 5 || tooBig) {
    args.cancel = true;
  }
};

// Stage 2: before upload - add form data or headers once per upload
const onBeforeFileUpload = (args) => {
  args.customFormData = [{ userId: 'user123' }];
};

// Stage 3: uploading - per request customization
const onFileUploading = (args) => {
  args.currentRequest?.setRequestHeader('Authorization', 'Bearer <token>');
  console.log('Uploading:', args.fileData?.name);
};

// Stage 4: success
const onFileUploadSuccess = (args) => {
  console.log(args.source, 'uploaded:', args.file?.name, args.statusText);
};

// Stage 5: failure
const onFileUploadFailed = (args) => {
  console.error('Upload failed:', args.file?.name, args.statusText);
};

// Stage 6: removal - confirm before deletion
const onFileRemoving = (args) => {
  if (!confirm(`Delete ${args.src}?`)) {
    args.cancel = true;
  }
};
</script>
```

---

## Examples

### Example 1: Simple Image Upload

```vue
<template>
  <ejs-richtexteditor-ui
    :extensions="extensions"
    :toolbarSettings="toolbarSettings"
    :imageSettings="imageSettings"
    placeholder="Insert images using the Image button...">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
const toolbarSettings = { items: ['Image'] };
const imageSettings = {
  allowedTypes: ['.jpg', '.png', '.gif'],
  maxFileSize: 30000000
};
</script>
```

### Example 2: Upload with Validation

```vue
<template>
  <ejs-richtexteditor-ui
    :extensions="extensions"
    :imageSettings="imageSettings"
    :fileSelected="validateFiles"
    :fileUploadSuccess="handleSuccess"
    :fileUploadFailed="handleError">
  </ejs-richtexteditor-ui>
</template>

<script setup>
import { RichTextEditorUIComponent as EjsRichtexteditorUi, standardExtension } from '@syncfusion/ej2-vue-richtexteditor-ui';

const extensions = [standardExtension];
const imageSettings = {
  allowedTypes: ['.jpg', '.png'],
  maxFileSize: 5000000,  // 5MB
  uploadUrl: 'https://your-api.com/upload',
  imageUrl: '/uploads/'
};

const validateFiles = (args) => {
  args.filesData.forEach((file) => {
    const ext = '.' + file.name.split('.').pop().toLowerCase();
    if (!imageSettings.allowedTypes.includes(ext) || file.size > imageSettings.maxFileSize) {
      args.cancel = true;
    }
  });
};

const handleSuccess = (args) => {
  console.log(`${args.file.name} uploaded successfully`);
};

const handleError = (args) => {
  console.error(`Failed to upload ${args.file.name}`);
};
</script>
```

---

## API References

All event argument types are exported from `@syncfusion/ej2-vue-richtexteditor-ui`.

### FileSelectedEventArgs

Event args for `fileSelected`. Extends the ej2 `SelectedEventArgs` with the `source` field.

**Properties:**

#### `cancel` (boolean)
Defines whether the current action can be prevented.

#### `currentRequest` ({ [key: string]: string }[])
Set the current request header to the XMLHttpRequest instance.

#### `customFormData` ({ [key: string]: Object }[])
Additional data in key and value pair format that will be submitted to the upload action.

#### `event` (MouseEvent|TouchEvent|DragEvent|ClipboardEvent)
Returns the original event arguments.

#### `filesData` (FileInfo[])
Returns the list of selected files.

#### `isCanceled` (boolean)
Specifies whether the file selection has been canceled.

#### `isModified` (boolean)
Determines whether the file list generates based on the modified data.

#### `modifiedFilesData` (FileInfo[])
Specifies the modified files data to generate the file items. Depends on `isModified`.

#### `progressInterval` (string)
Specifies the step value to the progress bar.

#### `source` (string)
The editor feature the sub-component belongs to (for example `'Image'`). Undefined for generic sub-components that are not tied to a specific feature.

---

### BeforeFileUploadEventArgs

Event args for `beforeFileUpload`. Extends the ej2 `BeforeUploadEventArgs` with the `source` field.

**Properties:**

#### `cancel` (boolean)
Defines whether the current action can be prevented.

#### `currentRequest` ({ [key: string]: string }[])
Returns the XMLHttpRequest instance headers.

#### `customFormData` ({ [key: string]: Object }[])
Additional data in key/value pairs to submit to the upload action.

#### `source` (string)
The editor feature the sub-component belongs to (for example `'Image'`). Undefined for generic sub-components that are not tied to a specific feature.

---

### FileUploadingEventArgs

Event args for `fileUploading`. Extends the ej2 `UploadingEventArgs` with the `source` field.

**Properties:**

#### `cancel` (boolean)
Defines whether the current action can be prevented.

#### `chunkSize` (number)
Returns the chunk size in bytes if the chunk upload is enabled.

#### `currentChunkIndex` (number)
Returns the index of the current chunk if the chunk upload is enabled.

#### `currentRequest` (XMLHttpRequest)
Returns the XMLHttpRequest instance associated with the upload action.

#### `customFormData` ({ [key: string]: Object }[])
Additional data in key and value pair format that will be submitted to the upload action.

#### `fileData` (FileInfo)
Returns the file that will be uploaded.

#### `source` (string)
The editor feature the sub-component belongs to (for example `'Image'`). Undefined for generic sub-components that are not tied to a specific feature.

---

### FileUploadSuccessEventArgs

Event args for `fileUploadSuccess`. Extends the ej2 `SuccessEventArgs` with the `source` field.

**Properties:**

#### `chunkIndex` (number)
Returns the upload chunk index.

#### `chunkSize` (number)
Returns the upload chunk size.

#### `e` (object)
Returns the original event arguments.

#### `event` (object)
Returns the original event arguments.

#### `file` (FileInfo)
Returns the details about the upload file.

#### `operation` (string)
Returns the upload event operation.

#### `response` (ResponseEventArgs)
Returns the server response details.

#### `source` (string)
The editor feature the sub-component belongs to (for example `'Image'`). Undefined for generic sub-components that are not tied to a specific feature.

#### `statusText` (string)
Returns the upload status.

#### `totalChunk` (number)
Returns the total chunk size.

---

### FileUploadFailedEventArgs

Event args for `fileUploadFailed`. Extends the ej2 `FailureEventArgs` with the `source` field.

**Properties:**

#### `chunkIndex` (number)
Returns the upload chunk index.

#### `chunkSize` (number)
Returns the upload chunk size.

#### `e` (object)
Returns the original event arguments.

#### `event` (object)
Returns the original event arguments.

#### `file` (FileInfo)
Returns the details about the upload file.

#### `operation` (string)
Returns the upload event operation.

#### `response` (ResponseEventArgs)
Returns the server response details.

#### `source` (string)
The editor feature the sub-component belongs to (for example `'Image'`). Undefined for generic sub-components that are not tied to a specific feature.

#### `statusText` (string)
Returns the upload status.

#### `totalChunk` (number)
Returns the total chunk size.

---

### FileRemovingEventArgs

Event args for `fileRemoving`. Raised before a previously uploaded image is removed (client-side `URL.revokeObjectURL` for `saveFormat: 'Blob'`, or before the `removeUrl` POST for server-side removal). Set `args.cancel = true` to keep the image; both the Blob revocation and the `removeUrl` POST are skipped.

**Properties:**

#### `cancel` (boolean)
Cancels the removal.

#### `source` (string)
The editor feature the sub-component belongs to (for example `'Image'`). Undefined for generic sub-components that are not tied to a specific feature.

#### `src` (string)
Source URL of the image being removed.

---

### BeforeFileDropEventArgs

Event args for `beforeFileDrop`, meant to be raised when files are dropped or pasted onto the editable area. The type is declared, but the current source never raises the event, so do not rely on it.

**Properties:**

#### `cancel` (boolean)
Cancels the drop pipeline.

#### `files` (FileList)
Files dropped onto or pasted into the editor.

#### `source` (string)
The editor feature the sub-component belongs to (for example `'Image'`). Undefined for generic sub-components that are not tied to a specific feature.

---

## Related Documentation

- [Images](image.md)
- [Editor Events](editor-events.md)
- [Getting Started](getting-started.md)
