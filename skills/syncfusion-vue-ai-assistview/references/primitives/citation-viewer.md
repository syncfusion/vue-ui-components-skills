# Citation Viewer Primitive

`CitationViewerPrimitive` turns `[n]` markers in text into citation pills that open a source preview or list. Use the static `attach` method to bind it to rendered answer text.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `pillLabel` | `CitationPillLabel` | `Title` | Pill label content. |
| `openOnHover` | `boolean` | `true` | Open on hover. |
| `hoverDelay` | `number` | `300` | Hover delay (ms). |
| `showMetadata`, `showContext`, `showRegion` | `boolean` | `true` | Preview parts. |
| `pageLinkFormat` | `string` | `#page={page}` | Page link pattern. |
| `popupMode` / `popupContainer` / `popupWidth` | — | `Auto` / `null` / `''` | Popup. |

Collections: `sources` (`CitationSource`: `id`, `index`, `title`, `url`, `siteName`, `iconUrl`, `documentName`, `page`, `section`, `quote`, `contextBefore`, `contextAfter`, `previewUrl`, `region`, `regions`, `publishedAt`, `score`, `retrievedAt`, `chunkId`, `indexName`), `metadata` (`label`, `value`), `region` / `regions` (`page`, `x`, `y`, `width`, `height`).

Templates: `pillTemplate`, `previewTemplate`, `listItemTemplate`, `detailTemplate`, `metadataTemplate`.

## Events

`created`, `beforeOpen`, `opened`, `closed`, `sourceChange`, `sourceOpen`.

## Methods

`open(index?)`, `close()`, `next()`, `previous()`, `showList()`, `destroy()`; static `CitationViewerPrimitive.attach(container, sources?, options?)` returns an attachment with `destroy()`.

## Usage

```vue
<template>
  <p ref="answer"></p>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { CitationViewerPrimitive } from '@syncfusion/ej2-vue-interactive-chat';

const answer = ref(null);
let attachment = null;

onMounted(() => {
  const sources = [
    { id: 'handbook', index: 1, title: 'Employee handbook', url: 'https://docs.contoso.com/hr/handbook.pdf', page: 14, quote: 'Store credit is issued for opened items.' },
    { id: 'faq', index: 2, title: 'Returns policy FAQ', url: 'https://support.contoso.com/returns-faq' }
  ];
  answer.value.innerHTML = 'Returns are accepted within 30 days [1][2].';
  attachment = CitationViewerPrimitive.attach(answer.value, sources, { showMetadata: false });
});

onBeforeUnmount(() => {
  attachment.destroy();
  answer.value.textContent = '';
});
</script>

<style>
@import '@syncfusion/ej2-tailwind3-theme/styles/primitives/index.css';
</style>
```

## Default Behavior, Edge Cases, Best Practices

- Pills open on hover after 300 ms. Markers without a source stay plain text.
- Always destroy the attachment on unmount. The AI AssistView renders its own chips ([../sources-and-citations.md](../sources-and-citations.md)).

Back to [SKILL.md](../../SKILL.md).
