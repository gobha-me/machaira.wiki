# Architecture and Data

How Sword is put together, and where its data lives. For running it, see [Self-Hosting](Self-Hosting).

![Sword architecture, top to bottom. The Sword web app in your browser (Vue 3, Vite, TypeScript, Pinia) calls the Sword server (Fastify) over /api. The server holds accounts and sessions, the SWORD engine (node-sword-interface over libsword, one request at a time), and provider calls with keys decrypted only on the server. Data lives under /app/server/data: a SQLite database, SWORD modules and a cross-references database. Outside the app, drawn dashed: SWORD repositories for module downloads and your own optional model providers.](https://raw.githubusercontent.com/gobha-me/machaira/main/docs/images/architecture.svg)

## Workspaces

Three npm workspaces run together in development:

```
machaira/
  client/   Vue 3 + Vite + TypeScript + Pinia   (UI, dev server on :5273)
  server/   Fastify + node-sword-interface       (SWORD engine wrapper, :5274)
  shared/   Framework-neutral Scripture reference contracts
```

## How the pieces work

- **`server/`** wraps [`node-sword-interface`](https://www.npmjs.com/package/node-sword-interface) (a native binding to CrossWire's `libsword`) and exposes a small JSON API: list/install/remove modules, read chapters, compare verses, look up Strong's entries, and search. The native engine is not reentrant, so all access is serialized through a mutex.
- The server also owns authentication: users and revocable sessions live in SQLite, passwords are hashed with Argon2id, and provider credentials have an AES-256-GCM encrypted per-user store whose key remains outside the database. API keys are decrypted only for server-side provider calls.
- Per-user semantic indexes store Scripture or Generic Book locator metadata and provider-generated vectors in SQLite. A staged rebuild preserves the previous usable index if an embedding request fails.
- Journal connection graphs are derived on demand from OpenBible.info and module-authored cross-references and the existing stored verse vectors. Opening a graph never makes a new embedding-provider request.
- **`client/`** is a single-page app that talks to the server over `/api` (proxied in dev). Reading/study data plus per-user notes and highlights come from the server. IndexedDB retains reading-plan progress and any legacy notes/highlights until the user explicitly imports them.
- In production, Fastify serves the compiled client and API from one image and one origin. The image runs as a non-root user and keeps all durable server state under `/app/server/data`.

CrossWire modules can't be fetched directly from a browser (no CORS, and they ship in a binary `zText`/OSIS format), which is why the local server exists to decode them into JSON.

## Cross-reference credits

Cross-reference data by [OpenBible.info](https://www.openbible.info/labs/cross-references/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The bundled 2026-10-19 snapshot contains 344,799 links with votes: 1,965,813 bytes (1.87 MiB) of recompressed TSV, with no reference or vote changes. At first start it is imported atomically into `cross-references.sqlite` beside the account database; subsequent starts reuse the checksum-versioned cache. Builds and runtime make no dataset network calls.

References are ranked by votes and mapped to the reader's installed translation. Read, Study, and Journal show attribution. See [resource provenance and update instructions](https://github.com/gobha-me/machaira/blob/main/server/resources/README.md) for supported versifications and numbering details.

`GET /api/cross-references/:module/:book/:chapter?verseStart=1&verseEnd=3&limit=100` requires authentication and returns `{ references, attribution }`. Ranges are inclusive; results are deduplicated by resolved target and ranked by the highest link vote count (ties use canonical target order). Cross-chapter/book target ranges are split into navigable chapter ranges.

Invalid, absent, locked, or unsupported sources return an empty list. Limits are 200 source verses and 200 returned targets (default 100); chapter payloads include the top 20 external references per verse for Read and Study.

## Related pages

- [Self-Hosting](Self-Hosting): storage, configuration and security headers.
- [Voice and Providers](Voice-and-Providers): provider setup.

---

[Back to Home](Home) · [Sword on GitHub](https://github.com/gobha-me/machaira)

<!-- Agent: Arete -->

<!-- Verified live after PR #451 merge (Agent: Mira) -->
