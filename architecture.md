# Architecture

acquire is designed around one principle: **the platform core stays neutral, and
acquisition is an addon that plugs into two seams.** Nothing in the core mentions
requests or downloads; the addon is the only thing that does. This keeps the core
honest (it's a catalog + player for a library you own) and makes the whole
acquisition capability something you can add or remove cleanly.

## The two seams

The core exposes exactly two extension points. The addon uses both; the core
depends on neither.

### Seam 1 — the UI extension registry (a native button, zero coupling)

The portal keeps a tiny `ui_extensions` registry table. Each row says “in **this
slot**, show a button with **this label** that goes to **this URL**.” Product
clients read their slots and render whatever they find as a **native** button —
so the core ships the *socket*, and the addon ships the *plug*.

- The registry lives in **portal-api** (`ui_extensions` table, migration `006`).
  CRUD is gated to an admin **or** an addon service account (the `zaentrum-addon`
  realm role, `PORTAL_ADDON_ROLE`); the per-slot read (`GET /api/portal/slots/{slot}`)
  is open to any signed-in user.
- **chino-web** renders the slot. Its search page mounts
  `<ExtensionSlot slot="search.empty">` — shown only when a search returns no
  titles and no people. In the core, that slot is empty, so **nothing renders**.
- **chino-api** forwards the browser's bearer to portal-api best-effort
  (`GET /api/v1/extensions?slot=`); an unreachable or unset portal simply yields
  an empty slot.

When acquire is installed, its deploy registers one row:

```json
{ "key": "acquire.search-request", "addon": "acquire", "slot": "search.empty",
  "kind": "link", "label": "Request this", "icon": "download",
  "url": "https://<host>/acquire/?q={q}", "ord": 10, "enabled": true }
```

Now “no results for _X_” grows a **Request this** button. Delete the row (or
uninstall the addon) and the button is gone — the core never knew its name.

### Seam 2 — the neutral ingest contract (a file becomes a catalog item)

katalog-manager exposes `POST /api/ingest`: hand it an absolute path to a file
that already lives on the platform's storage, plus a title/type, and it creates a
catalog item + primary playback asset and **emits `catalog.item.discovered`** —
exactly what the scanner does for files it finds on its own. It “knows nothing of
where the file came from.”

- The path must sit under the media root **or** the packages root (guarded).
- It's **idempotent on the path**: re-ingesting a known file returns the existing
  item and fires nothing (no duplicate, no re-pipeline).
- `discovered` is the pipeline's front door — enrich → analyze → transcode →
  package all follow from it.

This is the seam that lets an addon put content into the catalog **without**
reaching into the catalog's internals. acquire owns one invariant here: it ingests
the finished download's video file *in place* (no staging copy), and lets the
pipeline take it from `discovered` onward.

## Event-driven by design

acquire is **consume-only** on the event bus. It never emits a platform event;
it reacts to them and issues commands at the edges (request, grab, ingest) over
plain HTTP. The bus carries the truth; HTTP carries the intent.

![architecture diagram 1](architecture-diagram-1.svg)

**Topics** (all carry a tenant prefix, e.g. `zaentrum-beta.`):

| Topic | Producer | acquire |
|---|---|---|
| `download.client.started` / `.progress` | download-gateway | ignored |
| `download.client.completed` | download-gateway | **consumed** → ingest |
| `download.client.failed` | download-gateway | **consumed** → mark failed |
| `catalog.item.discovered` | katalog-manager (on ingest) | — (drives the pipeline) |
| `catalog.item.packaged` | katalog-manager (pipeline) | **consumed** → mark fulfilled |

acquire's consumer starts at the **latest** offset (only new events; history is
not replayed) and is poison-safe (undecodable messages are skipped).

## Component map

![architecture diagram 2](architecture-diagram-2.svg)

## The neutral-core property, restated

Every seam degrades to nothing:

- **Zero registry rows** → `ExtensionSlot` renders `null`; an unreachable portal →
  chino-api returns `[]`. No button, no trace.
- **Re-ingest of a known path** → no new item, no event. Idempotent.
- **No download clients / no indexer configured** → the gateway simply registers
  no adapters, and auto-grab reports “not configured.” The service stays up.

That's what makes acquisition an *addon* and not a fork: install it for the whole
capability, remove it for a clean, neutral platform.

## Next

- [The acquire service](acquire) — the request lifecycle, API, SPA and schema.
- [Download gateway & clients](download-gateway) — the download plane.
- [Indexer search & NZB-first](indexers-and-nzb) — how auto-grab picks a release.
- [Deploying the addon](deploying) — installing it on a platform.
