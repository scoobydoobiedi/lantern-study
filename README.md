# Lantern study

A 3D second brain on a floating sky island at golden hour. Each note is a gem crystal drifting around a small pavilion study, and each `[[link]]` you write becomes a glowing thread between two crystals. An oracle orb in the pavilion answers questions about your notes and can fly you to a note, link notes or plant new ones.

![Lantern study](thumb.png)

**Live:** https://claude.ai/artifact/VRwUAfgJTtgD2W2wkLhvgm

## What it does
- Write, link, search and filter notes across five realms: ideas, projects, learning, craft and journal.
- Click a crystal: the camera glides to it and the note editor opens, with links and backlinks as chips.
- Renaming a note rewrites `[[Old title]]` to `[[New title]]` everywhere.
- The oracle is Claude via the claude.ai artifact `sample` capability, with three tools: `fly_to`, `link_notes`, `create_note`.
- Notes save privately per person through the artifact `db` capability, and fall back to localStorage when opened outside claude.ai.
- Keyboard: `N` new note, `/` search, `Esc` close. Reduced motion supported. Works on phones (the editor becomes a bottom sheet).

## How it's built
One HTML file plus a copy of Three.js r147 in `vendor/` (MIT, unchanged from the npm package), no build step. It has toon materials on a three-step gradient ramp, inverted-hull ink outlines, a shader sky dome, fog and shadows. Notes are placed by a seeded force-directed layout clustered by realm.

The art direction is original: stylised, low-poly and cel-shaded, with no assets from any existing game.

## Run locally
Open `index.html` in a browser, or serve the folder (`python3 -m http.server`). The oracle only works on claude.ai; everything else works locally.

## Process
Three art directions were built in parallel and the strongest became the base (an arena run). Two adversarial reviewers then tried to break it, and the 7 bugs they proved were fixed. See [docs/BUILD-NOTES.md](docs/BUILD-NOTES.md). Built with Claude.
