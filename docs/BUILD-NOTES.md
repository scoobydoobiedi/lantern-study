# Lantern study: arena synthesis (2026-12-13)

Live artifact: https://claude.ai/artifact/VRwUAfgJTtgD2W2wkLhvgm (slug e63b4ce0-584a-4188-949e-927163631cc6)
Source: index.html + thumb.png in this folder. Brief used for all candidates: arena-brief.md.

## Arena
- Candidates: 1 sky island (Fable), 2 tower library (Opus), 3 map table (Opus). Gemini seat dropped (not available here).
- Cross-judge skipped: no non-Claude model available in this environment.
- Rubric: first-second impression and originality; usable second brain; interaction quality; LLM hook; robustness and extendability.
- Base: candidate 1. Clearest silhouette, the link graph reads at a glance, lightest HUD, smallest code (86 KB vs 104-107 KB).
- Grafts from candidate 3: hint bar; labels hide behind HUD panels instead of overlapping them. Focus framing widened.
- Rejected: candidate 2's interior (books cluttered the column, far notes hidden); candidate 3's diorama (charming but busy at 400px).

## Interrogate (2 adversaries, all findings proven by runs, all fixed and repros re-run)
1. First db edit after localStorage use wrote 1 note and lost 22 on reload -> writes all.
2. Typing a title renamed unrelated [[links]] per keystroke -> rename applied once on commit.
3. Links over 80 chars made duplicate titles -> chip disabled, unique titles capped at 80.
4. Drag during a camera flight was ignored -> drag cancels the flight.
5. Resize during flight home kept the old framing -> home target recomputed.
6. Phone sheet at 360x640 hid link chips -> sheet scrolls, buttons pinned.
7. Hiding the open note's realm left a ghost editor -> closes and flies home; its threads hide.

## Not verified
db, user and sample were tested only against mocks; first real run is on claude.ai.
