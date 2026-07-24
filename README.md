# HORBIN ROOD — $HORD

**One archer. Four territories. One bow.** $HORD on Robinhood Chain, launching
through the [Pons Family launchpad](https://ponsfamily.com/launchpad/).

A walkable archery adventure for desktop and mobile browsers. Clear an area of
monsters and its boss comes for you; beat the boss and the next area opens —
village, graveyard, volcano, and the Tyrant's Hold.

`PRD.md` is the product spec as built. `04_HORBIN_ROOD.md` is the original brief.

> The side-view archery game this project began as is **archived, not deleted**:
> `_archive/side-view-game/` still holds it and its 195 passing checks. Delete
> that folder when you are sure it is not coming back.

---

## Run it

```bash
npm install
npm run dev        # landing at http://localhost:5180, game at /play.html
npm run build      # type-check + bundle into dist/
npm run preview    # serves dist/ on http://127.0.0.1:4190
```

> The preview port is **4190**, not Vite's default 4173 — a neighbouring project
> holds 4173, and a shared port silently serves the wrong game.

For long verification sessions run `python3 -m http.server 4190` inside `dist/`
instead: `vite preview` dies whenever `dist/` is rebuilt underneath it.

## Verify it

```bash
npm run preview                 # in one terminal
node tools/verify-landing.mjs   # landing: 39 checks
node tools/verify-adventure.mjs # the game, on desktop and on a phone
```

`verify-adventure.mjs` plays the game rather than poking at it: it walks, aims
and kills, **empties the quiver on purpose and checks the player can rearm**,
waits for monsters to come back, zooms, then repeats the movement test on a
phone viewport using real touch events.

Two habits this project learned the hard way and now depends on:

- **Wait on state, never on the clock.** Headless software rendering runs the
  game clock 2–3× slower than wall time, so a `sleep()`-based check reports
  false failures. Monster respawn "not working" was exactly this.
- **Look at the screenshot, not just the assertion.** Three separate bugs passed
  every assertion and were visible only in a picture: a model silently falling
  back to the wrong mesh, a character scaled wrong while `Box3` insisted it was
  right, and a bow attached but invisible.

## Controls

| Action | Desktop | Touch |
|---|---|---|
| Walk | WASD / arrow keys | left thumbstick |
| Aim | mouse | drag on the right half |
| Shoot | click | lift the finger |
| Zoom | scroll wheel | — |

Touch is a real build, not a fallback: the stick appears where the thumb lands,
and the on-screen hint switches to match the device.

## The loop

Clear every monster in an area → its boss arrives → kill it → the next area
opens. Chests sit off the paths and pay points. Running out of arrows is never
fatal: pull spent arrows out of the ground, take +2 from every monster killed,
or stand near the Fletcher.

Four areas, defined as data in `src/adventure/areas.ts` — a fifth is a table
entry, not a code change.

## Layout

```
src/
  adventure/   the game: main loop, world, areas, enemies, chests, minimap
  game/        shared engine: assets, audio, physics, constants
  landing/     the marketing page (Framer Motion), config-driven
  ui/          design tokens and shared components
public/
  js/config.js       CA, ticker, buy link, socials — the single source of truth
  assets/characters  the archer: idle-aim, walk-with-bow, archery-shot
  assets/monsters    eight monsters from the Cute Animated Monsters pack
  assets/props       bow, chest, barrel
  audio/             11 effects plus the music loop
tools/
  gltf2glb.mjs         glTF -> GLB with animation pruning
  verify-*.mjs         the verification suites
```

## Assets and where they came from

| Asset | Source |
|---|---|
| The archer | mascot art → Meshy image-to-3D → Meshy rig |
| His animations | Meshy library — `Archery_Aim`, `Walk_Forward_with_Bow_Aimed`, `Archery_Shot` |
| The bow | generated reference art → Meshy image-to-3D |
| Monsters | Cute Animated Monsters pack in `~/Desktop/ASSET GAME` |
| Village props | Quaternius / Kenney kits, same folder |
| Item icons | generated, cut with `tools/cut-icons.py` |
| Sound and music | ElevenLabs |

Prompts are recorded verbatim in `assets/PROMPTS.md`, including the two traps
that cost the most time: a requested 2×5 icon grid arriving as 3×3 with two
icons merged into one cell, and a background remover that took the average of
the four corners as its reference colour and so failed on any cell with a
painted shadow.

⚠️ **Meshy cannot rig a chibi figure, or one holding a weapon.** The first
character came back `Pose estimation failed`. Generate the T-pose with normal
human proportions and empty hands, then attach the weapon to a bone at runtime.

⚠️ **Do not convert these packs with `tools/gltf2glb.mjs`.** It corrupts the
embedded texture references — every monster loaded as flat white and the console
said `GLTFLoader: Couldn't load texture blob:`. Use
`gltf-transform resize <in>.gltf <out>.glb --width 256 --height 256`, which
converts and shrinks the atlas in one pass and keeps the images intact.

⚠️ **Never block the page for input.** A `window.prompt` for the archer's name
hung every headless run for two minutes and would have met real players with a
system dialog before they saw the game. It is an HUD field now.

⚠️ **`gltf-transform optimize` applies meshopt compression by default** and this
loader has no meshopt decoder, so the model fails to parse and the game silently
falls back to another mesh. Pass `--compress false`.

⚠️ **Orient attached props by measuring them**, not by guessing Euler angles.
The bow took four rounds of hand-tuned rotations and still lay across the
archer's chest; reading the mesh's longest axis fixed it in one.

## Sound

Eleven generated effects over a composed medieval-folk loop. Every sample keeps
the original synthesiser behind it as a fallback — verified by blocking
`/audio/` outright and confirming all twelve cues still fire rather than the
game going silent.

## Deploy

`DEPLOY.md` has the steps. Short version: `npm run build`, zip the **contents**
of `dist/`, extract into `public_html`. `.htaccess` ships with the build and
carries the `model/gltf-binary` MIME type the models need, plus `no-store` on
`js/config.js` so a contract swap goes live without a cache purge.

## Changing the CA, ticker or socials

Edit **one** file: `public/js/config.js`. It is loaded with a timestamp query,
so a change is live on the next page load. Nothing else in the codebase
hardcodes a CA, a ticker or a social link.

## Known gaps

- Area bosses are scaled, re-coloured kit monsters — not yet Meshy-generated and
  rigged with attack animations.
- Never played on a physical phone.
