# MyFinance

This is a small PWA shell for embedding another website. Replace the iframe's
`src` in `Index.html` with the target URL. The embedded site must permit framing;
sites that send restrictive `X-Frame-Options` or `Content-Security-Policy`
headers cannot be displayed in an iframe.

Serve the files over HTTPS (or `localhost`) to enable service workers and PWA
installation. The service worker caches the app shell only; browsers do not let
this app cache the contents of a cross-origin iframe.
