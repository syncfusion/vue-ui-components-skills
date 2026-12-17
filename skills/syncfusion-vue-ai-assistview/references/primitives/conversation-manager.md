# Conversation Manager Primitive

`ConversationManagerPrimitive` is a standalone conversation sidebar: search, grouping, pin, rename, archive, delete with undo, branches, import/export, navigation and footer items.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `activeId` | `string` | `''` | Open conversation. |
| `searchResults` / `searchText` | `ConversationSearchResult[]` / `string` | `null` / `''` | Search results you supply and text. |
| `searchDelay` | `number` | `200` | Debounce (ms). |
| `expandedBranches` | `string[]` | `[]` | Expanded branch parents. |
| `groupBy` | `ConversationGroupBy` | `Date` | Grouping. |
| `sectionState` | `ConversationSectionState` | `{ pinned: true, recents: true, ... }` | Section open state. |
| `branchDisplay` | `BranchDisplay` | `Flat` | Branch layout. |
| `confirmDelete` | `boolean` | `true` | Confirm delete. |
| `undoTimeout` | `number` | `5000` | Undo window (ms). |
| `actions` | `ConversationManagerAction[]` | `['Pin', 'Rename', 'Branch', ...]` | Item actions. |
| `importFormats` / `exportFormats` | `string[]` | `['.json']` / `['Markdown', 'Json']` | Formats. |
| `maxImportSize` | `number` | `5242880` | Bytes. |
| `titleMaxLength` | `number` | `120` | Title limit. |
| `loading` | `boolean` | `false` | Loading. |
| `popupMode` | `FloatingMode` | `Auto` | Popup mode. |
| `isOpen` | `boolean` | `true` | Sidebar open. |
| `sidebarType` | `ConversationSidebarType` | `Auto` | Behavior. |
| `sidebarWidth` / `dockSize` | `string` | `280px` / `48px` | Sizes. |
| `position` | `ConversationSidebarPosition` | `Left` | Side. |
| `target` | `string \| HTMLElement` | `null` | Container. |
| `showSearch`, `showNewButton`, `showArchived`, `enableDock` | `boolean` | `true` | Parts. |
| `showPreview`, `showTime` | `boolean` | `false` | Item details. |
| `headerTitle` / `selectedNavItem` | `string` | `''` | Header, nav selection. |

Collections: `conversations` (`id`, `title`, `updatedAt`, `createdAt`, `preview`, `pinned`, `archived`, `temporary`, `running`, `parentId`, `branchLabel`, `messageCount`, `data`), `navItems` (`id`, `text`, `disabled`, `badge`), `footerItems` (`id`, `text`, `description`, `avatarText`, `disabled`), `menuItems` (`id`, `text`, `disabled`).

Templates: `headerTemplate`, `itemTemplate`, `groupHeaderTemplate`, `emptyTemplate`, `noResultsTemplate`, `undoTemplate`, `footerTemplate`.

## Events

`created`, `select`, `create`, `rename`, `pin`, `archive`, `restore`, `delete`, `deleteCommit`, `branch`, `search`, `sectionToggle`, `import`, `export`, `openChange`, `navItemClick`, `footerItemClick`.

## Methods

`focusSearch()`, `clearSearch()`, `scrollToItem(id)`, `startRename(id)`, `openImport()`, `show()`, `hide()`, `toggle(isInteracted?)`, `destroy()`.

## Usage

```vue
<template>
  <div ref="sidebar"></div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { ConversationManagerPrimitive } from '@syncfusion/ej2-vue-interactive-chat';

const sidebar = ref(null);
let manager = null;
let store = [
  { id: 'c1', title: 'Plan the product launch', updatedAt: Date.now(), pinned: true },
  { id: 'c2', title: 'Weekly report draft', updatedAt: Date.now() - 86400000 }
];

onMounted(() => {
  manager = new ConversationManagerPrimitive({
    conversations: store.slice(),
    activeId: 'c1',
    headerTitle: 'Contoso Copilot',
    rename: (args) => {
      store = store.map((e) => e.id === args.id ? Object.assign({}, e, { title: args.title }) : e);
      manager.conversations = store.slice();
    },
    delete: (args) => {
      store = store.filter((e) => args.ids.indexOf(e.id) === -1);
      manager.conversations = store.slice();
    }
  });
  manager.appendTo(sidebar.value);
});

onBeforeUnmount(() => manager.destroy());
</script>

<style>
@import '@syncfusion/ej2-tailwind3-theme/styles/primitives/index.css';
</style>
```

## Default Behavior, Edge Cases, Best Practices

- Left sidebar grouped by date with search and New button. The control only raises events; reassign `conversations` after each change.
- `delete` is reversible until `deleteCommit`; persist on `deleteCommit`. Supply `searchResults` for server-side search.

Back to [SKILL.md](../../SKILL.md). Related: [../conversation-history.md](../conversation-history.md).
