# Seat

One sanctum seat. One assistant. Not a council.

## Q1 Purpose

What is the core purpose this piece of software is built to achieve?

The rendered route is a two-view browser page titled Epigraph. It opens on a canvas that advances with audio time and shows timed captions for a piece named Fifth, with a switch to a piece named Leverage (`src/routes/index.tsx`, `src/components/record.tsx`). A second view, labeled Relational geometry, draws one construction at a time: ten theorem modules and four studio scenes, each with a formula and a paragraph (`src/components/studio.tsx`, `src/viz/theorems/index.ts`). The GitHub description says theorem drawings and a single-frame piece timed to music. The first commit message says a relational-geometry studio and a leverage record. The document description in `src/routes/__root.tsx` names only epicycles, a spiral field, prime rays, and golden gears. `AGENTS.md` and the package name describe an app-builder scaffold, which the home route does not present as the job. The tree and the shortest in-tree description disagree about whether the timed record is part of the purpose. The views that actually mount include it.

Purpose test: a stranger can open the home page and check a canvas that moves with a soundtrack and timed captions for Leverage and Fifth, then open Constructions and check that a named theorem or studio scene is drawn from the formula beside it.

## Q2 Finished state

What would this repository's software stack work like in its finished state?

A person opens one web page. The first screen plays one of two pieces: the canvas changes with the clock of the audio, a caption line appears and leaves, and a thin bar shows progress (`src/viz/record.ts` progress rect; `src/components/record.tsx` play control). Constructions opens a rail of named drawings. Choosing one runs that module's `draw` on a canvas, with pause, speed, guides, and a knob where the module defines one (`src/components/stage.tsx`, `src/components/studio.tsx`). The stack already named in `package.json` is the runtime: a TanStack/Vite React app. Sign-in, Postgres, and peer rooms are in the tree and are not part of this finished picture, because the views do not call them and `AuthProvider` returns its children unchanged. If the repo is already that page, the finished state is this same page with the soundtrack present and the words on the page matching the two views. That last clause is a proposal, recorded again under Inferences.

## Q3 Gap

What is the gap between where we are now and that finished state?

Missing product, supported by files: the player requests `/fifth.mp3` and `/song.mp3`, `.gitignore` lists both, and neither file is in the commit tree or on disk. A clean checkout has captions and a clock and no soundtrack.

Unfinished link, supported by imports: `ORDER` in `src/viz/record.ts` uses the theorem ids, and the second commit says the new piece is on the same geometry. `drawRecord` does not call `drawTheorem`. It draws its own rings and dots and reuses the epicycle, field, and prime helpers. The studio lede calls the constructions a draft.

Copy gap, two sources: the home view is the record, and the document description names four studio scenes and does not mention the record or the theorems. The share-card type is `x:game` (`src/lib/og/site.json`) while the visible kicker is "Relational geometry".

Polish and operations, not a new product: `package.json` tests do not include `src/viz`. No theorem check was executed in this run (NOT_TESTED). The auth schema, database helper, app-data client, and `P2PRoom` are present and unused by the two views. There is no README and no license file.

## Q4 Child sequence

What would a child with no context need to see and or hear first, then second, then third, in order to understand what this is for?

### First

- See: a dark page, a moving ring of color, and a button that says Play, with two names, Leverage and Fifth.
- Hear: "This page draws a picture that is meant to follow a song."

### Second

- See: a list of names such as Hopf fiber, Chart transition, Prime rays, and Golden gears, and a picture that changes when a name is pressed, with a short formula under it.
- Hear: "Each name is one math idea, drawn so you can watch it move."

### Third

- See: the play button looking for a song file that is not in the folder, while the workshop pictures are drawn by a different set of functions than the song picture.
- Hear: "The song and the careful drawings are both here as ideas. The song file is missing, and the song picture does not yet use those careful drawings."

## Evidence

- `src/routes/index.tsx` — initial view is the record.
- `src/components/record.tsx` — audio paths and piece names.
- `src/components/studio.tsx` — "Relational geometry" and the draft lede.
- `src/viz/theorems/index.ts` — ten theorem modules.
- `src/viz/theorems/hopf.ts` — one formula and body, as a sample of the pattern.
- `src/viz/record.ts` — `ORDER`, imports, and `drawRecord`.
- `.gitignore` — both mp3 names.
- `src/routes/__root.tsx` — document description.
- `src/lib/auth/provider.tsx` — passthrough.
- `02-inventory.md` — file census produced by the helper.
- Connector repository description and the two commit messages.

## Inferences

- The purpose test's soundtrack clause is what the player is built to do. Inference. Confirm by playing a checkout that actually has the audio, or by hearing that the author keeps the audio out of git on purpose.
- "Same geometry" in the second commit is only partly visible in code. Shared helpers exist. Shared theorem frames do not. Inference about author intent; the import list is observed.
- Unused auth, database, and peer-room code is scaffold around the page rather than a hidden second product. Inference from the absence of calls in the routes and view components. A server entry not found in this walk could contradict it.

## What I did not read

Platform test bodies, the full `p2p.ts` implementation, app-data client internals, and the pixel contents of the PNG and JPG assets. Theorem prose was read from each module's `meta`. Only `hopf.ts`'s `draw` body was read line by line. Mathematical claims were not re-derived.
