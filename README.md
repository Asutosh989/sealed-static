# sealed-static

A static page whose content ships as AES-256-GCM encrypted blobs. `index.html` is a small
loader that fetches `assets/*.bin`, decrypts them in the browser with the Web Crypto API and
renders the result. Blob names are opaque and carry no information about their contents.

Works on any static host that serves over HTTPS (Web Crypto requires a secure context),
including GitHub Pages.
