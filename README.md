# zod-chrome-app

Chrome extension surface for zod. Wraps the web app / board / agents as a browser-side companion.

Part of the [zodagent](https://github.com/zodagent) ecosystem.

## Status

Scaffolding. A typical Chrome extension layout is expected here:

```
/
  manifest.json           -- MV3 manifest
  src/
    background/           -- service worker
    content/              -- content scripts injected into pages
    popup/                -- toolbar popup UI
    options/              -- extension options page
    vendors/              -- zod vendor libraries (zinc, zixi, ztore, zlog, …)
  icons/                  -- 16/32/48/128 px
```

## Vendors (planned)

- [`zinc`](../zinc) — reactive DOM
- [`zixi`](../zixi) — fetch & swap
- [`ztore`](../ztore) — state
- [`zlog`](../zlog) — logging

## Loading into the popup

```html
<script src="../ztore/ztore.js"></script>
<script src="../zinc/zinc.js"></script>
<script src="../zcomponents/zcomponents.js"></script>
<link rel="stylesheet" href="popup.css" />
```

## Conventions

- Manifest V3 only
- No remote code; bundle everything in the extension
- Use the same z-* / zx-* attribute conventions as the web app so UI fragments can be shared
