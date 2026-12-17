# Sources and Citations

Citations link statements in an AI response to their sources. A reference such as `[1]` in the response text renders as a citation chip showing the title, domain and snippet of the source.

## Table of Contents
- [Properties](#properties)
- [Source Fields](#source-fields)
- [Usage](#usage)
- [Default Behavior](#default-behavior)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `showCitations` | `boolean` | `true` | Renders `[n]` references in responses as citation chips. |
| `confirmExternalLinks` | `boolean` | `true` | Asks for confirmation before opening a link to another site. |
| `trustedLinkDomains` | `string[]` | `[]` | Domains that open without that confirmation. |
| `webSearch` | `boolean` | `null` | When on, answers cite their sources. |
| `sources` (on a prompt / `ResponseDetails`) | `Source[]` | `[]` | Sources cited by a response. |

There are no citation events on the component. Use the [primitives/citation-viewer.md](./primitives/citation-viewer.md) primitive for events such as `sourceOpen`.

## Source Fields

| Field | Type | Description |
|---|---|---|
| `title` | `string` | Title of the source. |
| `url` | `string` | Address of the source. |
| `domain` | `string` | Domain shown with the source. |
| `snippet` | `string` | Optional excerpt. |
| `index` | `number` | Optional citation number used as `[n]`; defaults to the 1-based position in `sources`. |

## Usage

Pass `sources` in the `details` argument of `addPromptResponse`:

```vue
<script setup>
import { ref } from "vue";
import { AIAssistViewComponent as EjsAiassistview } from "@syncfusion/ej2-vue-interactive-chat";

const aiassist = ref(null);
const onPromptRequest = () => {
  aiassist.value.addPromptResponse('Returns are accepted within 30 days [1]. Opened items get store credit [2].', true, {
    sources: [
      { title: 'Returns policy', url: 'https://example.com/returns', domain: 'example.com', snippet: '30 day returns' },
      { title: 'FAQ', url: 'https://example.com/faq', domain: 'example.com' }
    ]
  });
};
</script>
```

## Default Behavior

Citation chips are on. Links to other sites ask for confirmation unless the domain is in `trustedLinkDomains`.

## Edge Cases and Restrictions

- A `[n]` with no matching source stays plain text.
- If `index` is omitted the position is used; mixing both can mismatch numbers.

## Best Practices

1. Always provide `domain` and a short `snippet`.
2. List only domains you control in `trustedLinkDomains`.

See also [markdown-and-responses.md](./markdown-and-responses.md), [primitives/citation-viewer.md](./primitives/citation-viewer.md).
