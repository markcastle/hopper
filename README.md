# HOPPER 3D

A modern, low-poly 3D take on Frogger. The whole game is one self-contained HTML file: no build step, no bundler, no assets to host. Drop `hopper3d.html` on any static host and it runs.

Built with Three.js (loaded from the cdnjs CDN at runtime), the WebAudio API for sound, and nothing else.

## How to play

Get your frog from the bottom of the screen to one of the five lily pads at the top. Fill all five pads to clear the level. Then it all gets faster.

The journey is the classic two acts:

1. **The road.** Five lanes of cars and trucks. Touch one and you are pizza.
2. **The river.** Water kills frogs (this frog, anyway). Cross by hopping along logs and turtle packs. They carry you sideways while you stand on them, so keep an eye on the edges of the play area. Drift off the side and you are swept away. Some turtles dive: if the pack you are standing on goes under, so do you.

The lighter strip of ground is the playable area. The darker ground either side is out of bounds.

### Rules

- You have 3 lives and 40 seconds per attempt (the bar under the HUD is the clock).
- Landing in open water, getting hit, running out of time, landing on the hedge between lily pads, or landing on an already-occupied pad all cost a life.
- Each pad can only be used once per level. Fill all five to level up.
- Every level increases the speed of everything by about 13%.

### Scoring

- 10 points for each new row of forward progress.
- 50 points per lily pad, plus 5 points for every second left on the clock.
- 1,000 points for clearing a level.
- Best score is kept for the session.

### Controls

- **Keyboard:** arrow keys or WASD to hop. Space also hops forward. P pauses.
- **Mouse:** click anywhere to hop forward, or click-drag in a direction to hop that way.
- **Touch:** swipe anywhere on the screen, tap to hop forward, or use the on-screen pad in the corner (it only appears on touch devices).

The game auto-pauses if you switch tabs, and there is a mute button in the top right.

## Deploying to Cloudflare Pages (web console, no Wrangler)

The game is a single static file, so this is about as simple as deployments get. Two routes, both entirely in the dashboard.

### Option A: direct upload (fastest)

Good for "I just want this live in two minutes".

1. Rename the file to `index.html` so it serves at the root of your Pages URL.
2. Put it in a folder on its own, for example `hopper/index.html`. Pages uploads a folder, not a single file.
3. Log in to the [Cloudflare dashboard](https://dash.cloudflare.com), and in the left sidebar go to **Workers & Pages**.
4. Click **Create**, switch to the **Pages** tab, and choose **Upload assets** (direct upload).
5. Name the project (this becomes your `*.pages.dev` subdomain, e.g. `hopper-3d.pages.dev`).
6. Drag the folder in, click **Deploy site**, and you are done. The URL is live within seconds.

To ship an update later, open the project, go to the **Deployments** tab, and click **Create deployment** to upload the folder again. Each upload becomes a new immutable deployment, and you can roll back to any previous one from the same tab.

### Option B: Git integration (better for ongoing changes)

If the game lives in a repo, connect it once and every push deploys automatically.

1. Push the file to a GitHub or GitLab repo as `index.html` (root of the repo is fine).
2. In the dashboard go to **Workers & Pages**, click **Create**, choose the **Pages** tab, then **Connect to Git**.
3. Authorise Cloudflare against your Git provider and pick the repo and production branch.
4. In the build settings, leave **Framework preset** as *None*, leave the **Build command** empty, and set the **Build output directory** to `/` (or whatever folder holds `index.html`).
5. Click **Save and Deploy**.

From then on, pushes to the production branch deploy to your `pages.dev` URL, and pushes to any other branch create preview deployments with their own URLs. Custom domains can be attached from the project's **Custom domains** tab.

### One thing to know

The Three.js library loads from `cdnjs.cloudflare.com` at runtime, so the page needs internet access on first load. If you ever want the game to work fully offline, download `three.min.js` (r128), put it next to `index.html`, and change the script tag's `src` to the local file.

## Tech deep dive

This section is for anyone who wants to understand, modify, or steal ideas from the code. Everything lives in one `<script>` block, organised top to bottom roughly in the order things are needed: audio, renderer, world, entities, game state, input, and the update loop.

### Why Three.js and why one file

WebGL via Three.js was chosen over raw WebGL (or WebGPU) because the game needs to run on mid-range phones in a mobile browser, and Three.js r128 from cdnjs is battle-tested, small enough, and needs no build tooling. The single-file constraint then drives a lot of pleasant decisions: every model is built procedurally from primitive geometry, every sound is synthesised at runtime, and there are no textures, fonts, or fetches beyond the one CDN script. The whole game is about 36 KB of HTML.

### Coordinate system and the board

The board is a grid. Columns run along the x axis from -7 to +7, and rows run along negative z, with row 0 (the start) at z = 0 and row 12 (the lily pads) at z = -12. The mapping is simply `z = -row`, which makes everything from collision checks to camera targets read naturally.

Rows 1 to 5 are road, row 6 is the safe median, rows 7 to 11 are river, and row 12 holds the five pads with hedge segments between them. The ground is just a handful of long, flat boxes per zone, with the water box sitting slightly lower than the grass so the frog visibly sinks when it drowns.

### Lanes, wrapping, and difficulty

Every moving thing belongs to a lane: a row number, a signed velocity, and a list of meshes. One data table at the top of the file (`LANE_DEFS`) defines the entire traffic layout: which row, which direction, how fast, what kind of object, and how many of them. Want a sixth car lane or slower logs? Edit the table.

Objects never despawn. Each one moves by `velocity * dt` per frame and wraps when it passes a limit of `WRAP_SPAN + half`, where `half` is the object's own half-length. Including the half-length in the limit matters: a 5-unit log and a 1.7-unit car both fully exit one side of the visible area before reappearing on the other, and the spacing between objects in a lane stays constant forever because every object in the lane wraps across exactly the same distance.

Difficulty is a single multiplier: `1 + (level - 1) * 0.13`, capped at 2.2. It scales lane velocities and, because the frog inherits platform velocity while riding, it scales the river difficulty automatically too.

### The frog state machine

The game lives in one small state object with a `state` field: `menu`, `play`, `dead`, `gameover`, or `paused`. The frog itself has two sub-states while playing: hopping or grounded.

A hop is a 130 ms parametric animation: position lerps from A to B while `sin(t * PI)` adds a vertical arc and a small squash-and-stretch on the scale. Inputs that arrive mid-hop are buffered (one deep), so hammering the up key chains hops without dropped inputs, which is what makes the game feel responsive rather than laggy.

Landing is the interesting moment, handled in one function:

- Landed on a road or grass row: nothing special, score any new forward progress.
- Landed on a river row: scan that lane's platforms for one whose half-length (plus a small grace margin) covers the frog's x. Found one: store it as the ride. Found nothing: drown.
- Landed on row 12: find the nearest unoccupied pad within tolerance. Hit one: bank it, spawn a sitting frog on the pad, and reset. Miss: that is the hedge, and the hedge does not forgive.

While riding, the frog's x simply accumulates the platform lane's velocity each frame. There is no parenting or scene-graph attachment, just shared velocity, which keeps the maths trivial and means stepping between two logs mid-river works with no special cases. Drift past x = ±7.6 and the swept-away death fires.

### Collision detection

Vehicle collisions are continuous rather than event-based. Every frame, if the frog is low enough to be hittable (below the peak of a hop arc), the road lanes near the frog's z are scanned and a simple axis-aligned overlap test runs against each vehicle: `|dx| < vehicleHalf + frogRadius` and `|dz| < 0.5`. Because the frog's z interpolates during a hop, this naturally handles being clipped while jumping across a lane, with the arc height giving you a believable moment of safety at the top of the jump. No physics engine, no broadphase: with around 14 vehicles total, brute force is the right tool.

### Diving turtles

Marked turtle packs run a 7-second cycle stored as a phase accumulator: 4.4 s surfaced, 0.6 s sinking, 1.4 s submerged, 0.6 s rising. The depth value drives both the mesh's y position and a `submerged` predicate. A submerged pack is excluded from landing checks, and if the pack you are already riding goes under, you go with it. The phase offsets are randomised per pack so the river never settles into one global rhythm.

### Camera: exact fitting instead of guesswork

This is the part that took real care, because "looks fine on a laptop" and "fills a portrait phone" are conflicting goals for a fixed-board game.

The camera must always frame the entire board, whatever the viewport. Rather than approximating with field-of-view trigonometry (which falls apart once the camera is tilted), the fit is computed exactly:

1. A set of fit points defines the volume that must be visible: the eight corners of the board including some headroom for trucks and hop arcs.
2. Screen margins are converted into normalised device coordinate bounds. The top margin is the HUD's actual measured pixel height, and touch devices reserve extra space at the bottom for the d-pad, so the 3D board can never sit underneath the UI.
3. A binary search over camera distance (26 iterations) finds the closest position where every fit point projects inside those bounds.

The result is mathematically snug on any aspect ratio: in headless testing the board fills 100% of the allowed area on everything from an iPhone SE in portrait to a 21:9 ultrawide. On narrow screens the camera also blends towards a steeper, more top-down angle, because a tilted perspective view wastes horizontal pixels on foreshortening that portrait phones cannot spare.

The fit re-runs on `resize`, `orientationchange`, and crucially on `visualViewport` events, which is what catches iOS Safari's collapsing toolbar and Android keyboard resizes that a plain resize listener misses.

### Input: one pointer model for everything

Mouse and touch share a single pointer-event handler. On pointer down, the position is recorded; on pointer up, the delta decides the action. Under a 24 px threshold it is a tap or click, which hops forward. Over the threshold, the dominant axis picks the hop direction. The same code path therefore gives you click-to-hop and drag-to-steer on desktop, and tap and swipe on mobile, with no user-agent sniffing anywhere.

The on-screen d-pad only renders under a `pointer: coarse` media query, fires on pointer down for zero perceived latency, and stops propagation so a d-pad press never doubles as a swipe. Page scrolling, pinch zoom, long-press menus, and pull-to-refresh are all suppressed so the browser never steals a gesture mid-game.

### Audio: synthesised, not sampled

There are no audio files. A tiny WebAudio module synthesises everything on demand: hops are a rising square-wave blip, crashes layer filtered noise over a falling sawtooth, splashes are low-passed noise with a sinking sine, and the goal and level-up jingles are short arpeggios scheduled a few milliseconds apart. The noise source is a half-second buffer of random samples generated once at startup.

The AudioContext is created lazily and resumed on the first user gesture, which is required by mobile browser autoplay policies. Without that, iOS would silently eat every sound.

### Rendering choices for mobile

A few deliberate trade-offs keep the frame rate healthy on phones:

- Device pixel ratio is capped at 2, since rendering at 3x on modern phones burns battery for no visible gain at this art style.
- One shadow-casting light with a 1024 px map, with its shadow camera tightly bounded to the board.
- Geometry is low-poly by design (icosahedron trees, low-segment spheres and cylinders) and materials are shared from a single dictionary, so there are few unique shader programs.
- Particles come from a pre-allocated pool of 70 meshes that are recycled, never created at runtime, so there is no garbage-collection hitching during play.
- The delta time from the clock is clamped to 50 ms, so returning to a backgrounded tab cannot produce one giant physics step that teleports a truck through the frog.

### Things that are deliberately absent

No `localStorage` (the best score is session-only), no external fonts, no analytics, no framework. The out-of-bounds area is communicated purely by darkening the ground beyond the playable strip, which turned out to read better than any fence or rail.

### How it was tested

The game logic was verified headlessly in Node against the real Three.js maths classes, with only the WebGL renderer and DOM stubbed out. A scripted playthrough drives the actual game functions and asserts 34 behaviours: hopping and input buffering, boundary clamping, car collisions, riding and being carried, drowning, being swept off the edge, goal slots, hedge deaths, occupied-pad deaths, diving turtles, timeouts, level-up resets, and a 45-second soak test confirming nothing ever escapes the wrap bounds or goes NaN. The camera fitter has its own suite that checks exact framing across 11 real device aspect ratios.

That covers logic, not pixels, so visual changes still deserve a quick look in a real browser. But it means the rules of the game are pinned down by executable tests rather than hope.

## File map

There is only one file, but within it:

| Section | What it does |
|---|---|
| `<style>` | HUD, overlays, d-pad, responsive tweaks |
| `SFX` | WebAudio synthesis module |
| Renderer / camera | WebGL setup and the exact-fit camera |
| Materials / world | Shared materials, ground strips, hedges, pads, scenery |
| Entity factories | Procedural cars, trucks, logs, turtles, frogs |
| `LANE_DEFS` | The one table that defines all traffic |
| Game state | The frog state machine, scoring, lives, levels |
| Input | Keyboard, unified pointer, d-pad |
| `update()` | The per-frame heartbeat: lanes, timer, riding, collisions, deaths, camera |