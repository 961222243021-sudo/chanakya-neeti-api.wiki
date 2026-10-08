# Architecture

## Design

A read-only Node.js 24 app with one shared handler, bundled JSON records and local static assets. There is no database, runtime package dependency, user account system or external AI request per API call.

```mermaid
flowchart TD
  B[Browser or API client] --> E{Entrypoint}
  E --> V[Vercel function]
  E --> L[Local HTTP adapter]
  V --> H[Shared request handler]
  L --> H
  H --> D[Bundled records and English meanings]
  H --> R[HTML reader and local assets]
  H --> A[JSON or text response]
```

## Modules and responsibilities

| File | Responsibility |
| --- | --- |
| api/index.js | Vercel fetch entrypoint |
| scripts/serve.mjs | Local Node HTTP adapter |
| src/app.mjs | Routing, formatting, filtering, search, auth, CORS and caching |
| src/reader.mjs | Escaped HTML reader, numbered links, progress, previous/next |
| public/index.html | Homepage, first-verse fallback, playground and guide |
| public/client.js | Playground, safe response rendering and generated examples |
| public/browse.js | Chapter/verse selector navigation |
| public/404.html | Illustrated recovery page |
| public/not-found.js | Back button behavior |
| data/english-meanings.json | ID-to-English-explanation mapping |
| scripts/validate-data.mjs | Structural integrity checks |

## Initialization and requests

Data and assets load when the module initializes. A verse lookup map and normalized search index are prepared in memory. API calls read the shared immutable collection and do not write user state.

Daily selection hashes content version, date and candidate IDs. Random selection uses cryptographic random integer selection to sample without replacement. Related results count shared topic tags. Reader neighbors come from the actual ordered collection, preserving gaps and chapter transitions.

## Public response boundary

Normal public verse responses expose identity, text and topics. Optional raw_text requires include_raw=true. Internal record fields stay out of normal verse objects. Website rendering escapes values before placing them in HTML; playground rendering uses textContent.

## Operational limits

Search scans the in-memory collection and suits this small bundled dataset. The app does not implement a distributed rate limiter, persistent cache, writes, paid accounts or editorial admin interface. Host controls can be configured separately when needed.

Next: [Testing and Contributing](https://github.com/961222243021-sudo/chanakya-neeti-api/wiki/Testing-and-Contributing).

---

[Wiki Home](https://github.com/961222243021-sudo/chanakya-neeti-api/wiki/Home) · Developed by **Shyam** · © 2026 Shyam. All rights reserved.
