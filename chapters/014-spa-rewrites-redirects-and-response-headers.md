# Chapter 014: SPA Rewrites, Redirects, and Response Headers

## Goals

Understand the difference between an HTTP redirect and an internal rewrite, configure a client-side router fallback, and add response headers to a Render static site.

## 1. Why a single-page app needs a fallback

A single-page application (SPA) often has one physical `index.html`, while the browser router displays paths like `/settings` or `/users/42`. Clicking links may work because the JavaScript app handles navigation. Refreshing `/settings` asks the server for a file at that path; without a fallback, it may return 404.

A rewrite can serve `/index.html` for a route while leaving the browser's URL unchanged. Example: source `/*`, destination `/index.html`, action **Rewrite**. Make sure the build's actual assets and paths remain reachable and test deep links.

## 2. Redirect versus rewrite

- A **redirect** tells the browser to request a different URL, commonly with HTTP 301. Use it when a URL has permanently moved.
- A **rewrite** serves a different resource internally while preserving the URL shown in the browser. Use it for SPA routing or aliases.

Examples:

| Source | Destination | Action | Purpose |
|---|---|---|---|
| `/old-guide` | `/docs/guide` | Redirect | Move visitors to the new canonical URL |
| `/*` | `/index.html` | Rewrite | Let frontend router handle app paths |

Render static-site rules are configured in the Dashboard. Rules apply to paths, not full source URLs. A matching existing resource is served directly; rule ordering and wildcard behavior matter. Avoid redirect loops.

## 3. Response headers

Static sites cannot add headers in a server-side app at request time. Configure custom response headers in the Render Dashboard instead. A rule matches a path and attaches a header name/value.

Examples to understand, not universal prescriptions:

- `Referrer-Policy: strict-origin-when-cross-origin`
- `X-Content-Type-Options: nosniff`
- `Cache-Control: public, max-age=3600` for an appropriate static asset
- `Content-Security-Policy: ...` only after carefully testing the policy

A strict Content Security Policy can break scripts, fonts, images, analytics, or API requests. Test it in a preview first. Do not add contradictory cache rules that make frequently updated HTML stale.

## 4. Testing

Use browser refresh on a nested route, inspect network response status and headers, and test both the root and missing paths. Command-line checks can help:

```sh
curl -I https://example.onrender.com/settings
```

For a rewrite, the URL should remain `/settings` while the response provides app HTML. For a redirect, inspect the 3xx status and `Location` header.

## Exercises (answers included)

1. A React Router route breaks on refresh. What type of rule is usually needed? **Answer:** rewrite unmatched paths to the app's entry HTML.
2. A page has moved permanently from `/old` to `/new`. Redirect or rewrite? **Answer:** redirect, so clients and search engines receive the new URL.
3. Does a rewrite change the URL bar? **Answer:** no.
4. Why test a Content Security Policy in preview? **Answer:** an overly strict policy can block required resources and break the app.

## Challenge: design SPA fallback without hiding assets

Assume generated files live at `/assets/*`, and app routes are handled by a browser router. **Sample answer:** configure a catch-all rewrite to `/index.html`, verify real asset paths still resolve to their files, then test `/`, `/products/7`, a missing asset, and a refresh on a nested route. Existing static files are served directly; confirm rule precedence with the current Render behavior.

## Key takeaways

- Redirect changes the browser's destination; rewrite preserves its requested URL.
- SPA deep links commonly need an entry-page rewrite.
- Headers affect security, caching, and browser behavior; test each deliberately.
- Validate rules with refreshes, status codes, and response headers.

## Further reading

- [Render: Static Site Redirects and Rewrites](https://render.com/docs/redirects-rewrites)
- [Render: HTTP Headers for Static Sites](https://render.com/docs/static-site-headers)
- [Render: Static Sites](https://render.com/docs/static-sites)

**Next:** [Full-Stack Frameworks, SSR, and Static Rendering](015-full-stack-frameworks-ssr-and-static-rendering.md).

