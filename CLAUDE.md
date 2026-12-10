# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

"Nodespillet" – a Danish-language, mobile-first note-reading game. The whole game is a single static file, `index.html` (HTML + CSS + JS, no build step, no dependencies, no tests, no package manager). UI text and user-facing strings are Danish; keep new text in Danish.

`manifest.json`, `sw.js` and `icon.svg` make it an installable offline webapp (service worker only registers on http/https, not `file://`). `qr.html` / `qr.svg` are standalone QR codes pointing to the published URL.

## Running and testing

- No build/lint/test commands. Open `index.html` directly, or serve the folder statically.
- On this machine PowerShell scripts are blocked by the execution policy, and there is no `node` or `python`; the Browser tools cannot drive `file://` pages. Do not try to bypass the execution policy. To test, either publish (see below) or run snippets of logic in a normal https tab with `javascript_tool`.
- Published as a private artifact (slug `d91e4be3-43bb-4655-89c6-e5d29026105a`, URL `https://claude.ai/artifact/Tp2C67GRUXfRp5L9i6pctR`) with `publish_files` (files: `index.html`, `manifest.json`, `icon.svg`; `sw.js` is not published). Republish with the current `base_version`. Claude cannot change who can see the artifact; the user shares it from the artifact page.
- Artifact sandbox limits: no service worker, no plain download links. The `.ics` reminder therefore uses the declared `downloads` capability (`claude.use('downloads')` → `DL.save(...)`, the viewer confirms); outside Claude it falls back to a normal download link, and on any failure to an instruction text. Keep `downloads: true` declared on the artifact. No external scripts except cdnjs/jsdelivr/unpkg, `localStorage` may throw (all access is wrapped in try/catch). The QR code is inline data (`QR_ROWS`), not a library, for that reason.

## Architecture (all in `index.html`)

Sections in the script, in order: music data → state/storage → staff drawing → audio → game logic → intros → modal → menu/stats/reminder → startup.

- **Note model:** a note is `{clef, pos, acc}`. `pos` is a half-step offset along the staff from the bottom line (`0` = bottom line, `2` = second line, `-2` = first ledger line below, `10` = first ledger above); `acc` is 0/+1 (♯)/-1 (♭). `BASE[clef]` is the diatonic number of the bottom line (E4 for treble = `2 + 7*4`, G2 for bass = `4 + 7*2`); `letterIdx`, `pcOf`, `midiOf`, `noteName` all derive from it. Letters use Danish naming (H, not B; Cis/Des/Es/As/B for accidentals). Notes E♯, H♯, C♭, F♭ are excluded in `mkItems`.
- **Stages** (`stageDef(s)`): 0–3 treble (no ledger → 1 → 2 ledger lines → accidentals), 4–7 bass (same), 8–11 key signatures, `FREE` = 12 free play. Never hard-code the stage count: use `FREE`. Each stage has `need` (new notes that must reach `GOAL = 3` correct answers) and `extra` (review notes). Progress is `S.stage` plus per-note counts `S.stats[key] = {ok, bad}`; a stage clears when every `need` note has ≥3 correct. Wrong answers re-queue the note (`retry`) and get higher weight in `pick()`.
- **Key signatures** (stages 8–11: G-dur, F-dur, D-dur, B-dur, `KS_STAGES`/`KEYSIG`): a note there has `it.ks`, and `it.acc` is the accidental the key signature gives it (`ksAcc`). Its key gets a 4th part (`treble:1:1:G`), so its stats and repetition are separate from the same note with a written accidental. `drawStaff` draws the signature after the clef (`o.ks`, positions in `KS_POS`, 2 lower in the bass clef) and never draws the note's own accidental when `o.ks` is set. `need` = notes the signature changes, `extra` = the rest of the key. Free play mixes in the changed notes plus every 4th unchanged one. Saved data from before had free play at stage 8, so such a player now lands on G-dur.
- **Rhythm track** ("Find slagene", `R_STAGES`, section "Rytme" in the script): a separate track beside the notes, `S.track = 'tone' | 'rytme'`, with its own `S.rstage`/`S.rmax`; picked under "Vælg trin" (group "Rytme", always open). A rhythm is one 4/4 bar as durations in eighths (`[4, 2, 2]` = half, quarter, quarter); one grid cell per beat (`cells`), and the player taps the cells where a note starts, then "Tjek". Notes are drawn at cell centres (`rcx`), so the grid has equal columns with no gap (spacing is button margin). Keys are `r:4-2-2`; they share `S.stats`/`S.rev` with notes but are kept apart with `isRKey` (`dueKeys()` = notes, `dueKeys('r')` = rhythms). `next()` dispatches to `rnext()` in the rhythm track, so every existing call to `next()` works in both. With sound on, the rhythm is played only after "Tjek" (and by "afspil igen", which is shown only after answering); see `lyd/CLAUDE.md`. Only stage 1 exists (whole/half/quarter, 4 cells); the design for later stages is on the "Rytme" page of the design canvas.
- **Keyboard on a computer**: letters C D E F G A H answer the white keys; B means B (H flat, pc 10) and only works when the black keys are active.
- **Choosing a stage** (menu → "Vælg trin", `openStages()`): `S.maxStage` is the furthest stage reached (set in `stageClear()` and at startup from `S.stage`). Any stage up to it can be picked. Only the newest stage advances by itself (`S.stage >= S.maxStage` in `evaluate()`); an older stage stays put while practising, and the label shows "· øvning".
- **Spaced repetition** (`S.rev[key] = {box, due}`, `REP_DAYS = [1, 2, 4, 8, 16, 30]`): a note enters when it reaches `GOAL` correct (`learnRep`, due tomorrow). `updateRep` moves it up one box on a correct answer only when it is due, and back to box 0 (due tomorrow) on any wrong answer. `pick()` mixes due notes from all stages in (about 40 %, after `retry`); they show a "Repetition" label, and `accAllowed()` turns the black keys on when a due note has an accidental. `migrateRep()` at startup gives older learned notes a due date spread over 1–3 days.
- **Answering:** piano keyboard (SVG, answers by pitch class so ♯/♭ spellings share a black key) or letter buttons with ♯/♭ toggles (exact spelling required). Black keys are only active when `stageDef(S.stage).acc`. No lives, no timer: correct answers auto-advance, wrong answers wait for "Næste".
- **Daily streak:** `S.last`, `S.streak`, `S.countDay/countToday` with `S.goal` (default 20, chosen in the menu: 10/20/30/50). Today's progress is drawn as "Dagens stjernebillede" (`drawConstellation`, one star per goal step, pattern seeded by the date); dates use local time (`dayStr`). Reminders are a downloadable `.ics` (daily recurrence) because a web page cannot send reliable push messages.
- **Drawing:** `drawStaff(svg, opts)` draws staff, clef (SVG paths, not font glyphs, so it looks the same on every phone), ledger lines, accidental and note. It is reused for the intro screens.
- **Persistence:** everything in `localStorage` under `nodespil.v1` (`S` object, merged over defaults on load, so new fields can be added safely; keep existing keys when changing).

## Sound and design

- Everything about sound (the synthesized piano, when tones play, user-gesture rule) is in @lyd/CLAUDE.md. The audio code itself is still in `index.html` (`ensureAudio`, `playMidi`).
- Visual style rules (dark night-sky look from the Rumstaven design: palette, typography, components) are in `.claude/rules/design.md`.

## Related older files

`../mit spil/nodelaeser.html` (a simpler, standalone note reader) and `../mit spil/index.html` (a Ballz game) are separate earlier projects in a sibling folder; `nodelaesningsspil` does not depend on them.
