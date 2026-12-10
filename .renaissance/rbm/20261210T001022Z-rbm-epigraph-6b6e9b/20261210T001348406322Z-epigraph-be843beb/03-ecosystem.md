# Ecosystem

## 1. Identity

jedisherpa/epigraph, default branch `main`, commit `bce078057c4e9cdee1499531249c3a94d969eb87`, public, license field null, no `LICENSE` file in the tree. Local checkout path was `/workspace` and matched that commit when inspected. Two commits, both dated 2026-10-14.

source: connector `get_repository`; `01-source.md`; `git log`
confidence: observed

## 2. Declared purpose

No root file named README, VISION, PHILOSOPHY, PURPOSE, SPEC, SPECIFICATION, ROADMAP, INTENT, CHARTER, COVENANT, DESIGN, PLAN, ARCHITECTURE, PRODUCT, or CONTRIBUTING. No `docs/`, `doc/`, `.github/`, `rfc/`, `adrs/`, `adr/`, `architecture/`, `design/`, `planning/`, `product/`, or `research/` directory.

In-tree quotes:

- `src/components/studio.tsx`: "Relational geometry" and "One live drawing for each construction in the draft: the Hopf record, its charts and holonomy, the S¹³ inverse, and the calculations that stay linked after a projection."
- `src/routes/__root.tsx`: "Live mathematical constructions: epicycles, spiral fields, prime rays, and golden gears."
- `src/lib/og/site.json`: `"title": "Epigraph"`, `"type": "x:game"`
- `package.json`: `"name": "app-builder-workspace"` and no description field
- `AGENTS.md` opens "App Builder Workspace" and describes a sandbox build contract. It does not describe the geometry pieces.

Connector quote, not an in-tree file: "Interactive relational geometry: theorem drawings and a single-frame piece timed to music."

Commit messages: "Publish Epigraph, the relational-geometry studio and the leverage record." and "Add a second piece, Echoes of the Fifth, on the same geometry."

source: vision walk of the pinned tree; connector description; `git log`
confidence: observed

## 3. Domain and problem space

The pages that render are a browser studio of named mathematical drawings and a full-screen canvas timed to one of two pieces. Theorem modules state Hopf-fibration, chart, holonomy, Wilson, kernel, covariance, strain, payload, and relative-field claims and draw them on a canvas. A separate record compositor fades rings, dots, a star-shaped Fourier trace, a particle field, prime dots, and golden-ratio circles while captions advance.

source: `src/viz/theorems/`, `src/viz/record.ts`, `src/components/studio.tsx`, `src/components/record.tsx`
confidence: observed

## 4. Who it is for

A person in a browser. The home route takes no account. `AuthProvider` is mounted and its own comment says it returns children unchanged. No product route calls the database or the peer-room module.

source: `src/routes/index.tsx`, `src/routes/__root.tsx`, `src/lib/auth/provider.tsx`
confidence: observed

## 5. Runtime and platform

TypeScript and JavaScript on TanStack Start, React 19, Vite, and Vercel (`vercel.json` sets an npm install command). Drawing is Canvas 2D. Audio is an `HTMLAudioElement` plus `AnalyserNode`. `package.json` scripts bind the dev server for a hosted preview. The deterministic language table is in `02-inventory.md` and is not restated as a new census here.

source: `package.json`, `vercel.json`, `src/components/stage.tsx`, `src/components/record.tsx`, `02-inventory.md`
confidence: observed

## 6. Adjacent ecosystem

Direct dependency names in `package.json` include React, TanStack Router/Start/Query/Table, Vite, Tailwind, Radix, Better Auth, Kysely, `pg`, PGLite, Zod, and Zustand. The drawing code does not import those auth or database packages. Comparable tools named in the studio footer: "Manim, or a close cousin that samples an equation and renders frames."

source: `package.json`, `src/components/studio.tsx`
confidence: observed

## 7. Paper trail

| Path | Gist |
| --- | --- |
| `AGENTS.md` | App Builder sandbox contract. Not an Epigraph design note. |
| `src/components/studio.tsx` | Calls the work relational geometry and a draft of constructions. |
| `src/routes/__root.tsx` | Document description names four studio scenes. |
| `src/lib/og/site.json` | Share-card title Epigraph, type `x:game`. |
| `package.json` | Package name is the scaffold name; no description. |
| `.gitignore` | Ignores `public/song.mp3` and `public/fifth.mp3`. |
| connector description and two commit messages | Name theorem drawings, a timed piece, a leverage record, and a second piece. |

source: files above
confidence: observed

## 8. What we did not read

Inventory included 119 regular files. This walk read the routes, the three view components, theorem metadata, `src/viz/record.ts` in full, `src/viz/quat.ts` exports, lyric files far enough to see they are timed caption tables, the auth provider, the migration header, manifests, and the root contract. Unread in full: `src/lib/auth/*` bodies beyond the provider, `src/lib/app-data/*` bodies, `src/lib/multiplayer/p2p.ts`, platform test bodies, and the bytes of the PNG/JPG assets. No file cap of 200 was hit. Vendor `node_modules` is not installed. `.gitignore` exclusions were not applied by the inventory helper; the audio files are absent from disk, so there was nothing to skip.
