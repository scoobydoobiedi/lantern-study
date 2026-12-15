# Arena brief: "Lantern study", a 3D second brain studio

## The artifact
ONE self-contained HTML file (`index.html` in your candidate folder) that will be published as a claude.ai artifact.
It is a working "second brain" notes app set inside a 3D Three.js studio that feels like a cosy fantasy adventure game:
stylised, low-poly, cel-shaded (toon), warm. ORIGINAL art direction: do NOT recreate Zelda or any existing game's
characters, art, logos, music, UI or look. It is portfolio work for a Google DeepMind creative technologist role, so
polish, atmosphere and interaction quality matter most. The 3D scene IS the picture: full-viewport canvas, HUD on top.

## Must-have features (same contract for every candidate)
1. 3D studio scene: lit, toon-shaded (MeshToonMaterial + a 3-step gradientMap built as an RGBA DataTexture with NearestFilter),
   ink outlines (inverted-hull back-face copies), fog, sky, ambient motion (fireflies/dust/clouds), gentle idle camera drift.
2. Notes live IN the world as objects (your choice what: crystals, books, lanterns, map pins...). Each note has
   {id, title, realm, body, t}. Realms (colour-coded): idea, project, learning, craft, journal.
3. Links: `[[Exact Title]]` inside a note body creates a link. Links are drawn as glowing threads/paths in 3D. Backlinks shown.
4. Click a note object -> camera glides (eased, ~1 s) to it and an editor panel opens: title, realm, body textarea,
   linked + backlinked notes as clickable chips (clicking flies there), delete (two-click confirm, no confirm()).
   Renaming a note rewrites `[[Old]]` to `[[New]]` in other notes.
5. Hover feedback (glow/lift, its threads light up, cursor pointer). HTML labels over each note, projected each frame,
   readable but not cluttered.
6. New note (button + `N` key), search (`/` focuses; non-matches dim; Enter flies to first), realm filter chips,
   Esc closes the panel and returns the camera home. Stats line: "22 notes · 31 threads".
7. "Oracle" LLM hook (Claude via the platform's `sample` capability; Gemini cannot be called because the page CSP
   blocks fetch to other hosts). Some in-world object (orb, crystal ball, familiar...) is the oracle; clicking it or the
   HUD box lets you ask questions about your notes. Stream the answer; render `[[Title]]` in the answer as clickable
   chips. Give the model tools: fly_to{title}, link_notes{from,to} (appends `[[to]]` to from's body),
   create_note{title, realm, body}. Also a "Ask about this note" button in the editor that pre-fills a question.
8. Persistence through the platform `db` + `user` capabilities, falling back to localStorage when unavailable (see API).
   The page ships a SAMPLE grove of notes in source (below) shown until the person has their own; mark it once with a
   small line "Sample grove: your first edit saves your own private copy." Never write the sample to db on load; on the
   person's first edit (after db has answered with fromCache false and no docs), write all notes then.
9. Small synthesized WebAudio chime on open/close (pentatonic, quiet), with a sound toggle. Audio only from click handlers.
10. Works at 400px wide (editor becomes a bottom sheet), at ~720px, and desktop. `prefers-reduced-motion`: no auto-drift,
    instant camera moves. No console errors. Works when `window.claude` is undefined (local fallback).

## Platform constraints (hard)
- Load three from: `https://cdn.jsdelivr.net/npm/three@0.147.0/build/three.min.js` and
  `https://cdn.jsdelivr.net/npm/three@0.147.0/examples/js/controls/OrbitControls.js` (UMD globals THREE, THREE.OrbitControls).
  No other scripts except inline. Fonts: Google Fonts stylesheet allowed. Images only as data:/blob:/canvas textures.
- No fetch to other hosts. alert/confirm/prompt are blocked. Downloads blocked. Put script last in body, wrapped in `{ }`.
- Put visible first words (title + "Lighting the lanterns…" loader) in HTML before the library scripts. If THREE fails
  to load, show a friendly message.
- `<title>Lantern study</title>` then right after it
  `<meta name="claude:search" content="...two to four plain sentences about what the page is...">`, viewport meta.
- Values from notes/db/Claude are text: set with textContent or escape before HTML.
- html, body height:100%; no sideways scroll; 44px touch targets; visible focus; 16px inputs.
- Design rules: avoid purple gradients, navy/black with amber or neon, emoji icons, tracked uppercase eyebrows,
  slogans, cream+serif+rust. Title 32-52px. Pick fonts that suit a fantasy game HUD (Google Fonts) with fallbacks.
- Put `<claude-share></claude-share>` somewhere in the HUD (it renders the platform Share button; hides itself if not offered).

## Platform capability API (runs only on claude.ai; `window.claude` is undefined locally)
```
const db = await window.claude?.use?.("db");      // null if unavailable. Can take >10s; use a 10 s timeout -> localStorage mode
const user = await window.claude?.use?.("user");  // null if unavailable
const uid = await user.id();
// private per-person collection: db.collection("data/users/"+uid)  (docs = notes, one doc per note)
db.collection(path).onSnapshot(snap => { snap.docs /* each: snapshot */, snap.metadata?.fromCache }, err => {})  // returns unsubscribe
// doc snapshot: snap.exists (boolean), snap.data() (frozen object; copy it), snap.id maybe -> also store id inside the data
db.doc("data/users/"+uid+"/"+noteId).set(plainObject)   // one write at a time per doc; debounce ~600ms
db.doc(path).delete()
const sample = await window.claude?.use?.("sample");   // null: hide the oracle form, show a one-line explanation
const {text} = await sample(promptString, { onText({text}){ /* text = WHOLE answer so far, assign it */ },
   tools:[{name, description, inputSchema /* JSON schema */, execute(input){ return smallData /* or throw */ }}],
   modelTier:"default", cache:false, signal });
// rejects {code, message}: hide oracle on code "not_granted"; on "rate_limited" show a gentle wait message; never loop.
```
Sample prompts are memoryless: include instructions + all notes (title, realm, body up to ~600 chars) + the question.
Ask for <=120 words, plain text, note titles in [[double brackets]], no invented facts about the person.

## Sample grove (use exactly these 22 notes; realm in parentheses)
1. Second brain studio (project): A 3D home for my notes. Each note is a crystal, each link a glowing thread. Built on [[Toon shading recipe]] and [[Camera that feels like a hand]].
2. Toon shading recipe (craft): Three-step gradient map on a toon material, nearest filtering. Inverted-hull outlines: a back-face copy scaled up a touch, in ink. Fog does the depth work. See [[Warm dusk palette]].
3. Warm dusk palette (craft): Peach horizon, teal zenith, one sharp coral accent. Warm light, cool shadows. Never pure black.
4. Camera that feels like a hand (craft): Ease in and out over about a second, never linear. The target leads, the position follows. Damping on orbit. Respect reduced motion. Related: [[Interaction has weight]].
5. Interaction has weight (idea): Hover should answer before the click does: a glow, a lift, a thread lighting up. Every action gets a sound or a motion, never both loud.
6. Evals are product specs (idea): An eval suite is the clearest spec a model team can write. Pairs with [[Judge the judge]] and [[Frontier eval harness]].
7. Judge the judge (project): Measure LLM-as-judge agreement against human labels before trusting any score. Cohen's kappa per task type. Feeds [[Frontier eval harness]].
8. Frontier eval harness (project): One runner, many providers, 25 tasks. Exact-match checks where possible, a judge where not. Report as a single page. Next: [[Safety refusal eval]].
9. Safety refusal eval (project): Over-refusal and under-refusal are both failures. Build paired prompts: a benign twin and a harmful twin.
10. Models as creative collaborators (idea): Models work best as a second pair of hands inside a tool, not a chat box beside it. The oracle in [[Second brain studio]] is a test of that.
11. Prompt as interface (learning): A prompt is UI for a model. Name the format, give the data, say what not to do. Links: [[Models as creative collaborators]].
12. Force-directed layouts (learning): Repulsion between all nodes, springs on links, a gentle pull to a shell. A few hundred iterations is enough for thirty nodes. Used in [[Second brain studio]].
13. Signed distance fields (learning): Shapes as distance functions. Union is min, smooth union blends. Great for [[Shader sketchbook]].
14. Shader sketchbook (project): One shader a day for 30 days. Day 1 gradients, day 7 noise, day 14 [[Signed distance fields]], day 30 a full scene.
15. Museums as interfaces (idea): A gallery is a slow, spatial search engine. What would a collection look like as a world you walk through? Ties to [[Second brain studio]].
16. Spatial memory (learning): The method of loci: we remember places better than lists. Why a 3D note space might beat a sidebar. See [[Museums as interfaces]].
17. Morning pages (journal): Three pages before screens. Most ideas in this grove started here, like [[Interaction has weight]].
18. Ship small, ship weekly (journal): A Friday demo, even if rough. A demo forces the [[Camera that feels like a hand]] kind of detail.
19. Low-poly modelling (craft): Fewer faces, stronger silhouettes. Jitter vertices a little so nothing looks machined. Pairs with [[Toon shading recipe]].
20. Reading list (learning): The Book of Shaders. Real-Time Rendering. Designing Interactions. Start with [[Signed distance fields]].
21. Sound as feedback (idea): A soft chime on open, a lower note on close. Pentatonic so nothing clashes. Part of [[Interaction has weight]].
22. Weekly review (journal): Sunday: walk the grove, prune dead notes, link three orphans. [[Spatial memory]] makes this feel like gardening.
(Adjust note 1's wording to match the objects you choose. Lay notes out in 3D with a deterministic seeded force-directed layout, clustered by realm.)

## How to test locally (you MUST do this before finishing)
The sandbox cannot reach cdn.jsdelivr.net. three@0.147.0 is installed at /tmp/t/node_modules/three. Use Playwright
(`require('playwright')` works from any dir; chromium.launch({args:['--use-gl=swiftshader','--enable-unsafe-swiftshader','--ignore-gpu-blocklist']})),
and `page.route('https://cdn.jsdelivr.net/npm/three@0.147.0/**', r => r.fulfill({path: '/tmp/t/node_modules/three/' + url-after-version}))`.
Abort Google Fonts requests. Load file://<your index.html>. Collect console errors and pageerrors (must be zero).
Take screenshots at 1280x800 (home view, after ~4 s), with a note opened (click a label or call your own select fn),
and at 400x800. Look at the screenshots yourself (Read tool on the PNG) and fix what looks wrong. Max 3 fix rounds.
Save the screenshots in your candidate folder as home.png, open.png, mobile.png.

## Deliver
- `index.html` (complete), screenshots, and `rationale.md` (<= 200 words: your art direction, alternatives you
  considered and rejected, known weaknesses).
