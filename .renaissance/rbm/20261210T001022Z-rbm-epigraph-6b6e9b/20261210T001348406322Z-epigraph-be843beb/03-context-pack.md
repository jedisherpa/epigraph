# Context pack

Bounded excerpts for the sanctum seat. Quotes are short. Line numbers refer to commit `bce078057c4e9cdee1499531249c3a94d969eb87`.

## Home route

`src/routes/index.tsx` lines 8–11. State starts as `"record"`. Record is shown until `onBrowse` switches to Studio. Studio's `onPlay` switches back.

## Document description

`src/routes/__root.tsx` line 14: "Live mathematical constructions: epicycles, spiral fields, prime rays, and golden gears." Title constant is "Epigraph" (line 6). `AuthProvider` wraps the outlet (lines 36–38).

## Studio copy

`src/components/studio.tsx` lines 86–97. Kicker "Relational geometry", title "Epigraph", button "Play the record", lede: "One live drawing for each construction in the draft: the Hopf record, its charts and holonomy, the S¹³ inverse, and the calculations that stay linked after a projection."

Ten theorems come from `THEOREMS` in `src/viz/theorems/index.ts` lines 13–23: hopf, charts, turn, holonomy, payload, covariance, kernel, wilson, strain, relative. Four more scenes are local to the studio (lines 8–13): Epicycles, Spiral field, Prime rays, Golden gears. Each theorem module has `meta.title`, `meta.formula`, and `meta.body`. Example, `src/viz/theorems/hopf.ts` lines 12–17: title "Hopf fiber", formula `|X|² + z² = 1`, body describing a quaternionic pair on S⁷ projected to S⁴.

Footer method line 260–264: for a theorem, "The frame is the identity, evaluated." For a studio scene, the text says public clips in this style match a programmatic pipeline and "Nothing here is keyframed."

## Record player

`src/components/record.tsx` lines 21 and 144–168. Initial piece is `"fifth"`. The audio element `src` is `/fifth.mp3`. Choosing Leverage sets `/song.mp3`; choosing Fifth sets `/fifth.mp3`. Buttons are labeled Leverage and Fifth. Captions come from `captionAt` or `fifthCaption`. Canvas aria-label: "Continuous mathematical record".

`src/viz/record.ts` lines 6 and 71–76. `SONG_SECONDS = 205.94`. Piece lengths: leverage 205.94 seconds, fifth 223.15 seconds. `ORDER` lines 27–42 names the ten theorem ids plus epicycles, field, primes, gears. Imports lines 1–4 are epicycles, field, palette, and primes. There is no import of `drawTheorem` or `src/viz/theorems`. `drawRecord` (from line 163) paints rings, dots, rectangles, a Fourier star trace, particles, prime halo dots, and φ-scaled circles, and draws a progress bar from `songT`.

## Captions

`src/viz/lyrics.ts` and `src/viz/fifth-lyrics.ts` are tables of `{start, end, text}` plus a lookup function. The ledger does not copy the verses. The file header in `lyrics.ts` line 1 says "Timed lines for the uploaded track. Times are seconds."

## Audio on disk

`.gitignore` lines 8–9 list `public/song.mp3` and `public/fifth.mp3`. A directory listing of `public/` showed `favicon.svg`, `og.jpg`, `x-banner.jpg`, and `__grok/`. Both mp3 paths were absent. The GitHub tree for this commit, not truncated, also has no mp3 blobs.

## Scaffold that the views do not call

`src/lib/auth/provider.tsx` lines 7–14: the provider "is a passthrough today." `migrations/auth/0001_auth.sql` lines 1–4 describe a Better Auth schema. `src/lib/multiplayer/index.ts` re-exports `P2PRoom`. No file under `src/components` or `src/routes` imports `@/lib/db` or the multiplayer module. `package.json` line 2 name is `app-builder-workspace`. The `test` script (line 19) lists script tests and five `src/lib` tests. It does not list `src/viz`.

## Share card

`src/lib/og/site.json` is `{"title":"Epigraph","card":"custom","type":"x:game"}`.

## Inventory card

See `02-inventory.md`. Coverage `complete_with_declared_exclusions`. Fingerprint `ff75de39abf0210e7f08486db7ca5c2c38dd7a8aabc18dd6a1f65bdc3139961e` (not a Git SHA). 119 files, 4 omissions (`.git`, `.node_modules.lock`, `package-lock.json`, `src/routeTree.gen.ts`), 0 errors. Helper `git_ref_verified` is false. Languages are the table in that file; do not rewrite them.

## Seat limit

Answer only from this pack, the ecosystem brief, and the inventory card. A single verification read is allowed if a citation is missing. Do not invent files.
