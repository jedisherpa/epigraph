# Canon — jedisherpa/epigraph @ bce078057c4e9cdee1499531249c3a94d969eb87

## Purpose

Epigraph, as mounted, is a browser page with two jobs. The home view is a full-screen canvas clocked to an audio element, with timed captions for pieces named Fifth and Leverage. The other view draws one selected construction: ten theorem modules (Hopf fiber through relative field) or one of four studio scenes (epicycles, spiral field, prime rays, golden gears), and prints that construction's formula and paragraph. The GitHub description and the first commit message agree that the studio and a timed piece belong together. The document description in `src/routes/__root.tsx` names only the four studio scenes. `AGENTS.md` is a sandbox build contract and does not state this purpose. The package name is `app-builder-workspace`.

Purpose test: a stranger can open the home page and check a canvas that moves with a soundtrack and timed captions for Leverage and Fifth, then open Constructions and check that a named theorem or studio scene is drawn from the formula beside it.

## Finished state

The same page, on the stack already declared in `package.json` (TanStack Start, React, Vite). Play starts the selected piece, captions change with `currentTime`, and the canvas reacts to that clock and to the audio level when a soundtrack is actually present. Constructions keeps a live canvas per selected module, with the controls already written in `src/components/studio.tsx`. Accounts, the auth migration, and `P2PRoom` stay off this picture unless a later human asks for them: the current provider returns its children unchanged, and the views do not query them.

## Gap

Missing from the commit: `public/fifth.mp3` and `public/song.mp3`. The player requests both. `.gitignore` lists both. They are not in the GitHub tree and they are not on disk. Playback is NOT_TESTED.

The record compositor names theorem ids in `ORDER` and does not call `drawTheorem`. The second commit says the second piece is on the same geometry. Shared helpers for epicycles, the field, primes, and φ are used. The theorem `draw` functions are not. The studio lede still calls the constructions a draft.

The home view and the document description do not describe the same screen. There is no README and no license file. The declared `npm test` list does not include `src/viz`. Those are polish and evidence gaps, not a second product to invent.

## Child sequence

### First

- See: a dark page, a moving ring, and Play, with the names Leverage and Fifth.
- Hear: "This page draws a picture that is meant to follow a song."

### Second

- See: a list of math names and a picture that changes with the name, plus a short formula.
- Hear: "Each name is one math idea, drawn so you can watch it move."

### Third

- See: the play control pointed at a song file that is not in the folder, and a song picture built separately from the workshop drawings.
- Hear: "The song and the careful drawings are both here as ideas. The song file is missing, and the song picture does not yet use those careful drawings."

## Evidence

- `src/routes/index.tsx` — home state starts on the record.
- `src/components/record.tsx` — `/fifth.mp3`, `/song.mp3`, piece buttons.
- `src/components/studio.tsx` — rail, formulas, "draft" lede.
- `src/viz/theorems/index.ts` — ten modules.
- `src/viz/record.ts` — layer order and drawing without theorem imports.
- `.gitignore` — both audio paths ignored.
- `src/routes/__root.tsx` — description names four scenes.
- `src/lib/auth/provider.tsx` — passthrough.
- `02-inventory.md` — helper census, fingerprint `ff75de39abf0210e7f08486db7ca5c2c38dd7a8aabc18dd6a1f65bdc3139961e`.

## Inferences

- Soundtrack playback is the behavior the audio element is written to perform. Confirm with a real file and a play action. Grade NOT_TESTED.
- Author intent behind "same geometry" is not settled by the commit sentence alone. The import list shows shared helpers and separate draw paths.
- Auth, database, and multiplayer files are scaffold around this page. Confirm by a human who knows whether a later milestone needs them.

## What we did not read

Full bodies of `src/lib/auth` (except the provider), `src/lib/app-data`, `src/lib/multiplayer/p2p.ts`, platform tests, and image bytes. Theorem `draw` bodies other than `hopf.ts`. No numerical check of the quaternion identities.

## Next ring

- Full mode was not requested. Separate seats were not run.
- Language experts were not commissioned.
- Publication requested by the dispatch is a draft pull request of this research directory only. Do not merge and do not write to the default branch.
