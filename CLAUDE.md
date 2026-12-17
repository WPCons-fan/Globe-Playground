# Globe Playground: notes for Claude

Read this first in every session. It records how the owner wants work done, plus the decisions made so far.

## Project
- Main game: `Globe_Playground_v211_export_bake_switch (1).html`, a single-file three.js r128 game. `index.html` is the start page.
- Live site: GitHub Pages serves `main` (wpcons-fan.github.io/Globe-Playground). The game is also embedded on the owner's Blogger site (Los Star System, "Creator Lab" tabs) through an iframe with `allow-downloads`.
- `super-enhancer.html`: the standalone planet-texture enhancer (WPC-Labs tool). It is built from sources in a scratch folder (`build.py` joins `ui_head.html` + `ui_tail.html` + `core.js` + `engine2.js` + tiles). If the scratch folder is gone, edit the built HTML directly.
- `blogger/`: Blogger theme work. It is listed in `.git/info/exclude` and is never committed. Notes in `blogger/NOTES.md`. From theme 26 the theme has a blue "Update" button for visitors (`#lssUpd`, README comment at the top of its script): bump `UPD_VER` in every new theme you hand over.
- Version tags in commit titles count up (v272, v273, v274, v275…). Code comments mark changes with `/* vNNN: ... */`.

## Rules from the owner (always follow)
- **Never merge to `main` without the owner's explicit OK** ("merge" / "yes" means merge). Ask again for every new change.
- **Always test in a real browser (Playwright + three.js) before asking to merge.** Phone size 412×860 matches the owner's Android phone. Reproduce the bug on the old build first, then show the fix works.
- Physically accurate simulator: nothing may change just because the camera moves.
- Keep the owner's email private. No model names or IDs in commits, code or PRs.
- The owner is careful about usage: work efficiently, don't spawn agents unless asked.
- Develop on branch `claude/earth-volumetric-clouds-t4ug65`; commit and push when done.
- Merge procedure: create the PR with `gh api repos/anonymous1testing-max/Globe-Playground/pulls -f title=... -f head=<branch> -f base=main -F body=@file`, merge with `gh api -X PUT .../pulls/N/merge -f merge_method=merge`, then fast-forward the branch to `origin/main` and push it.
  - Since the GitHub rename to `wpcons-fan`, the PR API is refused from these sessions. Merge by fast-forward instead: `git fetch origin main`, check `git merge-base --is-ancestor origin/main HEAD`, then `git push origin HEAD:main`.
- Explain results in plain words; the owner tests on a phone through Blogger.

## Speculator Mapper Editor: two copies, keep them in sync
- **WPC-Labs tool (main copy):** the standalone `speculation_map_editor.html` (title "Planet Specular Mapper", "Speculation Mapper"). The owner maintains it and sends updates.
- **Globe Playground copy:** embedded in the game as base64 in `window.__SME_B64` (script `sme-src`), opened in an iframe by script `sme-js`.
- **Whenever the owner updates or adds features to the WPC-Labs file, port the same changes into the Globe Playground copy.** Do it by taking the new WPC file as the base and re-applying the Globe Playground extras below, then re-encoding it into `__SME_B64`.
- Globe Playground extras (only in the embedded copy):
  - title "Speculator Mapper Editor" and the "✕ Close editor" button (`#smeClose`);
  - "📥 Collect" button beside every 💾 PNG button (`smeCollect(type)`), which saves the map into the globe's Speculator maps (max 4096 px wide);
  - "📖 Read me" button (`#smeReadme`) and dialog (`#smeRm`, z-index above the editor's `#app`, which is 9,999,999) explaining the Globe Playground version;
  - bridge script `sme-bridge`: postMessage `ready` / `close` / `collect` to the globe, and it receives `{sme:'load', file}`;
  - on open, the globe sends the planet's texture automatically: the original upload from IndexedDB key `S.body` (full resolution, no compression), or a lossless PNG of `bt.img` for built-in worlds. It is re-sent only when the texture changes.
- When testing the editor offline, route three.js, OrbitControls and Tailwind to local copies; otherwise the editor's main script fails (it loads them from CDNs).

## Saving (v268–v273)
- The bottom-right 💾 (`#sv260`) opens the **Save & load** window (`#sl271`): 5 slots (Save game / Load game) plus "File on this device": Save to device (`globeExport()`), Import saved system, Delete. The old top 💾 (`#spBtn`) is retired. The orange dot on the bottom-right 💾 means unsaved changes.
- `globeExport` uses `gxBusy` / `gxRun`: a user tap always takes over a stuck run, automatic runs wait or skip, and ✕ frees it. `nf()` and `blobOK` have timeouts so nothing hangs.
- v279: every storage call inside `globeExport` goes through `gxLim` (time limit): `idbKeysLong` 45 s, `vKeys/cKeys/oKeys` and `vGet/cGet/oGet` 8 s, `idbGetLong` 30 s. Before this, a busy storage froze the save at "Building your saved globe 3%" forever (owner's 139 MB save, phone, Blogger). Automatic runs (`auto`/`watch`/`boot`, and the first Drive backup after sign-in via `window.__gxBg`) show only the small `#gxbg279` pill, never the full-screen cover.

## Google account and Drive (v276)
- Sign-in uses only the `drive.appdata` scope. Account name, picture and Drive storage come from Drive `about` and are cached in `ls3d_gd_prof`. All `ls3d_gd_*` keys are device-only (`GP_PRIV`), never written into save files.
- Signing in switches Drive backup on once (`ls3d_gd_cloudset`). A signed-in account with the switch off was a cause of planets being lost.
- Drive backups are versioned: every upload is a new file. `gdPrune` keeps the newest 3 plus always the biggest, so a near-empty save after a browser wipe can't replace the real backup. Restore lets you pick among the kept backups.
- The account card (`ACCT276`) sits at the top of the Save & load window and in Settings & data. It shows the avatar, name, chips, a device storage bar and a Drive bar. The avatar badge sits on the bottom-right 💾.
- The sign-in invitation (`#gsp276`) appears at the bottom right when signed out; "Not now" hides it for 3 days. After sign-in, if the browser looks empty and Drive has a backup, it offers to restore.

## Merged specular layers (v276)
- `SPM` state; `ls3d_specmerge_<body>` = {on, n, ids}; merged textures in IndexedDB as `sm:<body>:s` (normal) and `sm:<body>:f` (fade with zoom), built with the same `drawSpecGroup` as the live view (pixel-identical, tested). Darken layers stay live.
- While merged: the original layer files stay in IndexedDB and in saves, but their images are not decoded into memory, and the layer list is locked. Ungroup reloads them.
- Clouds were NOT merged on purpose: the 5 cloud layers sit at different heights and drift at different speeds (`CL_FR`, `CL_SP`), so one merged shell would visibly change them.

## Collected specular maps (v274)
- Index in localStorage `ls3d_speclib`, files in IndexedDB as `lib:spec:<id>` (+ `:t` thumbnail). If the index is lost, the picker rebuilds label, size and preview from the files (`fixPrev`).

## Thrown models: time and air (v277)
- `tossStep` runs on the game clock `tossClk()`: paused = frozen, below 1x = slow motion, 1x up to the default speed = real time, faster = sped up like the clouds (`cloudK`, max 30x). The path is the same at any speed.
- Drag is against the moving air: `tossWind` is the low cloud layer's westward drift (`S.cdr`), a quarter strength at the ground, times `spinK()` (shorter day = stronger wind, sqrt(24/dayH), 0.2–6). Cloud drift uses the same `spinK`, so clouds and models move together.
- Air density also follows the Atmosphere panel pressure (`tossPk`, p/p0). Spin adds Coriolis and lowers gravity at the equator (`gSpin`, never below 10%).
- `windPush`: a parked model starts sliding when the wind's push beats static friction (0.7). A 4 m car needs about 130 m/s of wind in Earth air, so normal settings never move parked models.

## Restore models (v278)
- `#mrest` sits right under "Your models" (wrapper `.rst278`), turns orange and shows the damaged count. A floating `#rst278` button appears on screen only while a model is cracked, burned, destroyed or sunk (hidden with the menu open, UI off, driving, cinematic). It sits above the time bar or the sign-in popup.

## Browser storage wipes, eclipses, picking, pinch, lag guard (v282)
- Chrome can evict IndexedDB/Cache/OPFS (pictures, slots) while localStorage (planets, orbits, slot list) survives. Google Drive is the only safe copy.
- Slot saves while signed in always try Drive (`slUp282`, file tagged `appProperties.slot`); an expired key shows `gdNeed282` (one tap) instead of skipping silently; failures show `ask282` with Try again. `gdPrune` also keeps each slot's newest Drive copy.
- `SLLOST` marks slots whose `__slotN` blob is gone: the list says so and offers "☁ Restore" (`slRestore282`). Boot shows a restore-from-Drive dialog when pictures or slots vanished and the user is signed in. `afterSignIn` counts that as empty.
- Moon shader: planet shadow uses the real sun size (`sr`), umbra/penumbra via `eCv282`; red light only in the umbra, scaled by `eDim` (how much of that moon is in the umbra), so a partial eclipse looks dark and totality red.
- Post shader: `hOcc282` hides the planet's red halo / glow wherever something is drawn in front of the air (a moon).
- `mnPick` ranks by distance along the tap ray; the planet surface blocks bodies behind it.
- Thrown models draw their path line the whole flight (`t.orbL`), not only above the air.
- Pinch: near a planet and not looking straight down, pinch moves along the view direction (forward/back), not just altitude.
- Lag popup: steady <12 fps for 20 s also triggers it; "⚡ Lower graphics" button; after a crash sign (GPU lost, page killed, low memory) or a second popup it switches to Low + Performance mode itself (Undo; kept in `gp_safe282`, device only).

## Lag hunt: terrain tiles (v283)
- Pinch is back to the old camera (plain zoom). The v282 forward-pinch was removed at the owner's request.
- Measured (Playwright, 412×860 phone, Ultra 8k, 2 km up, daytime): the ground tiles are ~70% of the frame (559 ms → 154 ms with tiles hidden). Inside them, the terrain-shadow march (up to 48 steps of `hF` per pixel at Ultra) is ~2/3 of the tile cost; pixel normals ~10%; the globe sphere `P` drawn under the tiles ~10–17%.
- Fixes that keep every pixel the same (old vs new compared at the same frozen moment):
  - `P` sphere skips its shader (`discard`) under the fully opaque tile area (`pCv`, 145 km; tiles are opaque to 150 km). Only for the main camera (`P.onBeforeRender`), only when ring 7 is visible, fade 1, not polar.
  - `hF` split into `hPre` (map look-ups) + `hNz` (noise octaves); `hUp` = the highest the noise could reach. Shadow steps skip the noise when even `hUp` stays below the sun ray (same result).
  - Noise octaves skipped over open water (`wm>=1`, relief is multiplied by 0 there); shadow march stops once fully shadowed.
  - `U.ivOn` (x craters, y volcanoes): `impH`/`volH` loops run only when some slot is in use (set each frame from `impB`/`volP`).
  - Result (SwiftShader, 164×344, Ultra): land 580 → 484 ms per frame, ocean 590 → 413 ms. Look: same as the old build (differences equal old-vs-old run noise).
  - Tried and dropped: stopping the octave loop inside a shadow step once the remaining octaves can't flip lit/unlit. It was correct but slower (533 ms on land).

## Phone memory: Earth from a big saved system (v284)
- Owner's 327 MB system (Galaxy S23+): opening Earth crashed. Earth has an 8192 RGBA texture + 8192 bump + 8192 seabed + 3 cloud layers (the same picture) + night + many specular layers.
- Measured (Playwright phone page, owner's save, all browser processes): Earth boot 3,046 → 2,718 MB peak, 2,968 → 2,529 settled; at the ground 3,439 → 2,993 peak. The Moon view (which works on the phone) peaks ~2,460.
- `rel284(t)` (only `LOWMEM284` = coarse pointer): after the GPU upload (`onUpdate`) the 8192 canvas behind `bt.t[l]` and `bt.bt` is emptied; `t.image` becomes `{width,height,rel284:1}`. Nothing reads them again (`setMap` rebuilds from `bt.img`; context loss reloads the page). Never call `needsUpdate` on those textures.
- Seabed is decoded at 4096 (`sbSet` shows ≤4096) and the bitmap is closed. `loadClouds`: layers whose file is byte-identical share one texture; `freeCloud` disposes only when no other layer uses it.
- `setBT` reuses its first `getImageData` when the map is fully opaque (`op284`). Bump, seabed and cloud pixels hashed equal old vs new.
- Test profile with the save imported: scratchpad `prof284_earth` (Earth) / `prof284_saved` (Moon); `t284e.js` (memory per process + census), `t284h.js` (pixel hashes).

## Grainy haze clouds (v285)
- Titan (owner's save, 1920×960 haze cloud maps, density 0.65 ± 0.09) turned into grey speckles from Medium graphics up. Cause: the cloud-layer detail pass (v228 cumulus cells `pf`, fine fractal `fd`, procedural bump `gn`) treats any mid-density cloud as "edge/thin", so a smooth haze is edge everywhere. 3D clouds and cloud shadows were not the cause (ablation).
- `cst` uniform per cloud layer = `cloudStruct(canvas)`: median 2-texel contrast at 1024 px where the detail acts, smoothstep(.04,.10). Earth's satellite clouds ~0.17 → 1 (exactly as before, screenshots equal); Titan 0.008, Saturn 0.011, Venus 0.012, Jupiter 0.026 → 0 (smooth). Video and weather-simulator layers use 1. Shared (identical) layers copy it.

## Other decisions
- The Atmosphere row in the planet settings list uses the old ring SVG icon. The globe-picture logo stays only on the Atmosphere on/off switch inside that row (v272).
- Super Enhancer v7 (merged): "Send to Lab" 3D room, seam agent (offset ramps + patch rebuild), pole cap rebuild, Tissot / equirectangular checks, normal maps, 2K–16K output, upload gate for non-flat maps, never-repeating generated text.
- Open older ideas (not requested recently): "Create planet: full features + solar system"; GLB preview live sliders / night-side rotation / Christmas glow toggle.

## Far-view cloud cost (v286)
- Measured (owner's save, Earth, Ultra, test browser): the big textures cost little except the 5 cloud layers seen from space. The cloud shader reads ~13 texels per pixel (center, 8 neighbours for sharpen/gradient, 4 self-shadow steps).
- When a screen pixel covers more than 2 cloud-map texels (`fpC`/`fpG` > 2, far out), the 4 diagonal neighbours are extrapolated (`dN+dE-dens0`) and self-shadow uses 2 steps (k=1,3, weights 1.49/.81) instead of 4. Closer in, nothing changes.
- Result at 9000 km: 638 → 528 ms per frame (clouds removed: 380). At 2500 km: same as before. Look: same by eye (cloud drift between shots is bigger than the change).

## Mobile / PC version switch (v287)
- Settings → Graphics → "Version" (`#gpv287`, `S.mob`, `window.__setMob287`). PC (default) = everything as before. Mobile: screen pixel ratio capped at 1.2 (wraps `__pxCap`), Performance mode forced on (old `S.perf` kept in `S.mobPf` and restored when switching back; the perf checkbox is disabled while Mobile), cloud shader cheap path at every distance (`window.__GCLT` → uniform `clt`, same branches as v286), 3D cloud quality capped at Fast (`cvqE`), terrain shadow steps capped at 16 (`GU.shS`).
- Measured (owner's save, Earth, Ultra, test browser, pixel ratio scaled like an S23+: PC 2.06 → Mobile 1.2): space 845 → 437 ms, 2500 km 715 → 314 ms, 2 km ground 373 → 197 ms (about 2x everywhere). No errors.

## Performance mode / Mobile kept after refresh (v288)
- Owner: Performance mode switched itself off on every refresh and in saved files. `sv()` does nothing while `window.__imp` is set (restore lock; also set at boot when `gp_txn` is stuck at 'commit'), so the change never reached `ls3d`. Reproduced in the old build by setting `__imp` before ticking the box: off after reload.
- `gp_gfx288` (device only, not an `ls3d` key) = {perf, mob, mobPf}, written by the perf checkbox and the Version switch (`__gfxPref288`) and applied over `S` right after `ls3d` is read at boot. While `__imp` is set, `__gfxPref288` also writes perf/mob straight into `ls3d`, so save files carry them. Tested: old build loses it, new keeps it (stuck lock and normal).

## Tides on surface models, flare over other bodies, tap through the planet (v289)
- Tides: `SOL2.tideList()` (cached ~8 ms) = every other alive body as {d: position in the focused planet's fixed frame via `toPf`, mu=G·mass, r3}. `tideAt(r)` = Σ mu[(d−r)/|d−r|³ − d/|d|³] (pull on the model minus pull on the planet = differential gravity). `tideENU` splits it into east/north/up at a model. Added each substep in `tossStep` (×`gm`, like gravity), in the `tossOrb` leapfrog, and `tideLift` (every 0.25 s, parked models) starts a toss when up-tide > `gSpin` or sideways tide > 0.7 × (g − up-tide). The rest check never settles a model the tide is lifting.
- Real numbers (tested): Jupiter at 100,000 km from Earth's centre gives 1.7 m/s² up at the sub-Jupiter point, 3.7 m/s² when touching (78,000 km), against 9.8: Earth objects never lift off from Jupiter (correct physics). Moon with Earth at 10,000 km: 1.85 > 1.62 m/s², the car lifts; at 20,000 km 0.2 m/s², it stays.
- Flare: rays used to paint over other planets/moons beside the Sun (only the focused planet was cut out, v160). `flarePlanetMask` takes a centre; every visible MN body nearer than the Sun and in front of it is cut out (owner's video: Jupiter beside the Sun). Measured flare alpha over Jupiter's disc: old 33.6 → new 0.
- `mnPick`: the ~2° "easy tap" around a small body ignored that the tap ray hit the focused planet first, so tapping Earth with Jupiter's centre just behind picked Jupiter. Now `tPl<dist-rad` → the planet wins. Reproduced old → Jupiter, new → planet; tapping the Jupiter dot itself still picks Jupiter.

## Batch of fixes from the owner's long bug list (v290)
- Mass display (`fmtMass` in SOL2): ≥ 0.3 Suns shows Suns, below shows Earths (≥1000 Earths with thousands separators, e.g. "77,627 Earths"); no scientific notation. Used in the Alter info, body chips and star cards.
- Built-in worlds had Earth's tilt/day (23.44°/24 h) everywhere. `REAL290` gives each its real tilt/day on first visit; `S.tb290[body]` remembers edits; `writeAndReload` carries `tb290` and `mlab290` across the globe-switch reload (that reload rebuilt `ls3d` from the per-globe copy and dropped them).
- Photos (`tp` wrapper of `takePicture`): every Line/LineSegments goes to layer 31 during the picture, masks restored after. Owner's save: 11 lines drawn in pictures → 0.
- Model hold-pick: models under 3 px on screen can't be grabbed; small ones get only 14 px of extra margin (was a 40 px minimum). The built-in car is drawn ~67× enlarged far out (~6 px at 20,000 km), so the old rule grabbed the car when holding the planet next to it.
- Far view map level: `setMap(far?(S.res>0?1:0):S.res)` (was level 3 = 1024 px, blurry planets from afar).
- `HI290`: the MN proxy that covers the biggest angle (>0.13 rad) gets its original picture (≤4096 via `mnTex`) as `m.texHi`; back to `m.tex` below 0.07 rad. One body at a time. Moon up close: 2048 → 4096.
- `S.mlab290` + checkbox `#mlab290` under "Your models": name labels (`'md:'+id`) on every visible model.
- `autoBump290`: uploading a planet map also writes a grey bump map to `'b:'+body` (≤4096, JPEG .92), flag `ls3d_autobump_<body>`; a bump the user uploaded (flag not '1') is never replaced; uploading a bump clears the flag.
- Orbit helper in the Add/Alter panel opens as an overlay (`.ov290`, header ✕ + OK) instead of growing the panel downward.
- Not done yet (need videos / details from the owner): explosion hidden by a planet behind it, dragging near a very massive body, and the general items (phone buttons, terrain, performance-mode water, orbit lines, layout, "3D models and time physics").

## Car: holes, riding a throw, real driving physics; black horizon line (v291)
- Every undamaged model was drawn full of holes: `dU` made `dA` with `new T.Vector4()` = (0,0,0,**1**) and `dA.w` is the damage shader's "blown-out holes" amount (`discard`). Now (0,0,0,0) (`dC` too). Found by rendering the car alone in a clean three.js scene: plain materials solid, game materials holed.
- Black dashed line along the horizon (near the ground, `cA<2` km): the inferior **mirage** (`mirage()` in POST, `mirK`) copies the mirrored sky from `tC`, but the scene picture has no sky yet (black; the sky is painted by POST). Now a sky texel (`tD>=.99999`) uses `shade(vec3(0.),rm,...)` for the mirrored ray. Darkness measure at the horizon 182 → 22 (texture noise). Found by per-pixel debug output of the post shader (hit/pl/depth all "ground", `mirage(col)` dark).
- Hold-drag: any model within max(28 px, real size + 14 px) and not behind the planet (`modHid291`). v290's "<3 px can't be grabbed" made a real-size (driven, 4.56 m) car ungrabbable from 20 km up. Car tap-to-drive radius 46 → 34 px, also not through the planet.
- Riding a flying car: `driveStart` keeps `m.tos` (no `m.alt=0`); `driveStep` with `m.tos` = ride mode (toss physics moves it, camera behind at its height, HUD "FLYING · N m up"); when it has landed and stopped, driving resumes. A drive jump over 20 m and a tide lift (net g ≤ 0) hand the car to the toss physics with its velocity. The real-size car falls with `gm=1` (models use `max(1,L/2.5 m)`).
- `driveStep` physics: gravity = `gSpin` − tide up, plus the tide's sideways pull (`tideENU`); grip, rolling resistance and jumps follow it (brake strength itself stays 9.81). Slope forces from `drvGroundKm` (±1.4 m ahead/behind, ±0.8 m sideways), parking hold by static friction (forward < 0.6 μ, side slopes fade in below 2 m/s). Air drag × `tossRho(0)/1.225` (0 without air). Tyre side force relaxation length 0.45 m (`D.fyf/fyr`). Kinematic blend below 5 m/s. Ackermann on the front wheels (inner 35.5°, outer 25.3° at 30° lock).
- Measured (direct `driveStep` sim): Earth flat unchanged (0–100 6.04 s, 100–0 40 m, same turn radii). 10% uphill 8 s: 102 vs 113 km/h flat; downhill coast keeps speed. Moon (g 1.62): old drove like Earth; new grips 1/6 (slow traction, spins in a 100 km/h lane change).

## Titan coast, blocky ground, fireball core, cloud sharpness, zoom (v292)
- Coast: the map's coast is a soft blend one texel wide (Titan 1408 px map: ~11 km texels; the blend band was ~7 km), so at 3 m you stood in half-land half-liquid mush. `WCO`/`wmCo(wm,en,fp)` (in GFS and GFS_LITE) turns it into a crisp world-locked fractal shoreline when a pixel is much smaller than a texel (fades back to the map blend far out). Noise uses `owoffL`/`owoff` (wrap 256 / 4.096 km, integer cell counts). Edge width = `fwidth`, so no shimmer. Globals `wcD` (km to shore, + = liquid) and `wcK`.
- Perf mode extras: close-up grain/pebbles (`k3`/`k4`, < ~40 m), wet beach strip and swash foam line from `wcD`; caustic strength 2.5 → 1.3.
- BLOCKY GROUND at 3–8 m (Performance mode): squares were in the normals. Causes: (1) `uv=uv0+dl` loses precision on big worlds (~1 m x / 0.5 m y on Titan), so map texels came back as blocks. Fixed by `mapPx(uv,dl,tpp)` (exact camera-relative `tfx` fetch when a texel is bigger than 2 pixels), the same in `hPre` (`lodM<1`) and `wmLandD` (water mask). (2) The new pebble noise had half-cell gradient seams; it now uses `vnD` (quintic value noise + exact derivative) in straight + 45°-turned copies. Also `hn()` fine octaves use `vnS` (offset split into whole cells of lam0/8 + remainder) to keep float32 exact. A faint soft variation and thin stripes remain in Performance mode; full mode looks natural.
- Giant car test (owner's car is ~156 km at 100% because new models are sized from the camera altitude; ×10 ×10 = 15,600 km, 3× Titan): drop does a splash impact; `fmtCr` stops crater/cavity text from claiming more than half the world.
- Fireball core: `strk(key,p,w,heat)` / `strkStep` (in AST, exposed as `AST.strk`): crisp camera-facing ribbon through the real recent path (planet frame), min 1.5 px wide (dims instead). Used by meteor trails (`stepRock`) and model re-entry (`reentry`). `strk` refreshes `OVL.t` (layer-1 overlay). Tested: old = faint scattered dots, new = continuous crisp line.
- 3D clouds: the final composite (`G.cm`) blurred the full-size TAA result again with a 2×2 tent sized to the small render. With the full-size picture (`fullT`) it now samples it directly plus a clamped sharpen (`shp` .8).
- Zoom: `#zoom292` CSS `:where(*){touch-action:pan-x pan-y}`. The Blogger page owns the pinch zoom of the iframe; `blogger/theme-25-zoomguard.xml` (not committed) locks the viewport while a lab tool is open and snaps the zoom back to 1 (tested: 2.5 → 1.00 in ~150 ms).
- Tides: oceans/methane seas really have tides (equilibrium tide ≈ Σ μ r²(3cos²θ−1)/(2 g d³); Moon on Earth ~0.36 m, Saturn on Titan ~100 m but static since Titan is locked). Not implemented as sea level yet.

## Freeze at "near: full detail", heat with memory, starlight, rock physics (v293)
- Freeze: `seamFix` read back the whole 8192 GPU canvas (412 ms) when crossing to near. Now it reads two edge strips drawn from the source image; `setMap` reuses any texture at least as wide; `preMap293()` builds the full-detail level ahead of time during the approach. Owner's save: crossing 442 → 0 ms, re-cross no rebuild.
- HEAT WITH MEMORY (SOL2): every body keeps `b.th293` (K), stepped on the game clock in `thStep` (called after `advance`). C dT/dt = absorbed flux of every star (1/d², real n-body positions, `flux293`) + inner heat − radiation / greenhouse (`gh293`, tau=.836 P^1.08, water vapour freezes out when cold). Heat capacity: 60 m ocean mixed layer × ocean fraction (`ocean293`, from the globe's water map via `window.__hm293`; SOL2 has a local `hm` that shadows the global) + rock + air column. Earth flung to 3 AU: 58°F → 56 (1 week) → 48 (1 month) → 31 (3 months) → −36°F (1 year); old build dropped to −161°F at once. Oceans boil above `373+30 ln P` (`ev293`, kept in saves).
- `temp264` returns the current Ts (and Teq it heads to). The top chip shows the planet average (old: temperature under the camera, changed when you moved). `#hzBadge` sits on the left under the info card and really hides (`[hidden]` override).
- `heat293-js`: `U.seaT` = T − 288 K shifts the whole climate (snow lines, caps, sea ice) in SEAG; `U.rgA` (shared with the red giant) shows boiling, dried seas, scorch, lava from the temperature; `PM_.uSL` / `G.cm.sl` = sqrt(flux/1361) (0.03–3) dims starlight in POST (background keeps its stars, only added sky light scales) and the 3D clouds.
- Desert snow: autoBump290's grey relief map made bright sand "high", so seasonal snow / permanent caps appeared on the Sahara. `U.bmA` = 1 when the bump is the auto one: its height is left out of snow lines and caps.
- Rocks (`stepRock`): run on the game clock (`rockK293`: paused frozen, slow motion, rate/275 above default) and are inertial: each step turned back by the spin (ω = 2π/day) over the step's physical time ds/v; big steps split, stop exactly at the surface. `throwAt` pre-turns the start by ω × flight time, so the rock still lands on the aimed point. Old: at 6 h/s the planet turned 2.5 rad while the rock stayed over the same ground; new: lands 0–3 km from the aim at 6 h/s, 1 day/s, 1 month/s.
- Restore models: the floating `#rst278` (above the time bar) is gone; `#rst293` sits in the menu's quick cleanup row beside "Clear craters, waves & dust".
- Test profile: scratchpad `prof293_e4k` (fresh, owner's 4K Earth only). Tests `h293.js` (heat/chip), `a293b.js` (rocks), `s293*.js` (snow).

## Water physics: tides, pouring, car splash, star mass (v294)
- Owner asked for water moved only by physics (no fixed rules), tested outside the game first. Test pages (scratchpad `www/w294/`): `cup.html` (2,600-particle PBF water in a cup: balls sink/float by density, tipping spills it) and `planet.html` (shallow-water ocean on an icosphere + mountain + n-body Moon that pulls tides, can be dropped on the mountain, and pours).
- `OCEAN294` (script `ocean294-solver`, same file as the lab's `ocean294.js`): icosphere (sub 5 = 10,242 nodes; sub 4 on phones/Mobile), pipe-flux shallow water: dQ/dt = −g·he·W·ΔH/L with H = ground + water + φ/g, he = water over the higher ground, quadratic bottom friction + linear loss (1.2e-5/s), outflow limiter (mass exact), Float64. Tidal potential φ = −GM[1/|d−r| − 1/|d| − r·d/|d|³]. Unit test: Moon at 384,400 km → sub-moon +0.360 m, pole −0.177 m (theory 0.363 / −0.181), volume error 1e-15.
- Game module `ocean294-js` (`window.OC294`): built for the focused body (ocean nodes from `AST.isWater`, 3.7 km deep, 150 m shelf next to land; land from `hCPU`); rebuilt when the map or height map changes. Steps on the game clock `SOL2.cal()` (days) with bodies from `SOL2.tideList()` (bodies whose tide < 1 mm are skipped), every 100 ms, budget 5 ms (3 ms phones). If the clock outruns the solver (>3 h of game time behind) the ocean shows the equilibrium tide (`equil`, volume-conserving level over the ocean-connected region) and `OC.mode='equilibrium'`.
- Tide visible: `U.td294` = (η at camera km, slope E, slope N, on) → `GVS` raises the tile water vertices by `wq*η` (land unchanged). Floating models: `buoy` adds `__td294(lat,lon)` (plane around the camera). From space (alt > 120 km): flood layer mesh (water on land, mud where the tide left the seabed dry), hidden when nothing is flooded. Per pixel it draws water where the solver's level (wet cells: b+h; dry cells next to water: the highest wet neighbour's level) is above the ground of `hm` (1024×512 heights + water mask, LuminanceAlpha texture `hTex`), and nothing over map sea, so shorelines follow the terrain. Its vertices are moved toward the camera along the view line by `dkOf()` km (cell sag + relief), otherwise the coarse flat cells sit under the round ground and are hidden. A rebuilt grid disposes and remakes the layer. Tested: 10 million km³ poured on the Sahara fills the low desert, high ground stays as islands; Moon in a circular orbit at 20,000 km at 1 day/s: dynamic solver keeps up on the phone grid (sea +1.2 / −1.6 km), no errors.
- Pour: Water panel → "Tap the globe to pour water" (1,000 km³ / 100,000 km³ / 10 million km³ over 1 game hour). Runs downhill; boils away below the vapour pressure or when hot (`373+30 ln P`), frozen below 262 K. Switch `#td294on` (`S.tide294`), status `#td294st`.
- Car splash ("looks fake"): (1) the floating state `m.fx` kept the heave of the model's old size: a car created huge then shrunk had `fxLift` −150 m and was drawn ~110 m under the sea, so it vanished at impact (measured old: car 81 m below sea while 34 m up). `pose()` resets the fx state when the size changes by >5% and flying higher than max(L/2, 2 m) is not floating. (2) The crown sheet was hidden whenever the live wave sim (RS) took the splash; now it stays. (3) `ae` uniform = aeration from the Weber number (ρv²L/σ): car-sized fast entries tear the sheet into opaque white spray (more and bigger spray clumps); pebbles keep a clear sheet. Spray drops are lit as clear water (were grey dots).
- Star mass: `RANGE.star.m` = 5,000 Earths … 1e10 Suns; `fmtMass` shows Earths with words (million/billion/…) and Suns in brackets from 0.3 Sun: the Sun = "332,954 Earths (1 Sun)".

## Bucket, plunge, model heat and light, cloud shadows (v295)
- Owner asked if the v294 water is new: it is physics underneath (whole-planet tide solver, pouring, flood view, splash). The close-up sea looks the same because real tides are < 1 m.
- Plunge: `MODFX.plunge(m,vU)` (called from `tossStep` when it hits water) gives the floating state a downward speed from momentum sharing with the added water mass (`vU/(1+ma)`), so a dropped car dives (4.5 m car from 30 m: roof under to −1.1 m) and buoyancy brings it back up past rest before it settles. Old: stopped dead at its floating line.
- Hollow bucket (`model295-js`, button `#modelCreateBucket`, `builtin:'hollow-bucket'`, saved `bkw`): 32 × 30 cm HDPE, 16.1 L. Water inside is a real volume: weir flow over the rim (`K=.4√(2g/s)`, level plane from gravity in the bucket frame, `Vof/kOf/kStar/arcOf` on a 6×16 column grid), fills when held under, pours when tilted (slows as the head drops), spilled drops via `AST.emW`. Carried water sets the draft (`m.dr=S0+w/VOUT`). Hold-drag can push a floating model under water (`drag.dip`). Water surface = own ShaderMaterial (Fresnel sky + sun glint, dark body); the paint pipeline washed a standard material out to pale lavender.
- Model heat `heatModel` (every 250 ms on the game clock): sun (per-channel transmittance `__tr295`, Kasten–Young airmass), sky and ground longwave, convection with real air density and speed, water contact, re-entry heat (`t.q295`), skin heat capacity; glows above 720 K. Shade from the 2D clouds (`__csVis295`, CPU copy of the cloud-shadow map) or the 3D clouds (`FALL.cvAt` at the low deck height), plus terrain. Cloud strength for physics is fixed (.85): the shadow slider only changes the look. Tested (owner's save): car in sun 14.6 °C, full overcast 3.4 °C (≈ air), night −8.3 °C; sun → cloud cools 14.6 → 6.7 °C in 12 min. Status line `#mT295`.
- Model light: sun colour/intensity from the same transmittance (reddens at sunset: 10° up r .55 g .38 b .24), 2D cloud shade, green aurora light `MOD.lights.aur` from `__aur295` (same oval as the POST aurora; peaks under ~70°).
- Cloud shadows at low sun: 2D `cloudShadow` samples only where the sun ray crosses the five layers (.737–1.263 × h0; the old smear reached .25–1.75×). Perf `pfCs` 2D: two taps at .82/1.18 × h0, mip bias .8 (was up to 3.1, ~300 km blur). Perf 3D (`pfCv`): each deck (r,g,b) is looked up at its own height (`U.pfCvH` = low/mid/high deck heights from `CLD`, ~2.9/5.6/9.4 km on Earth); it used the 2D layer height (~6.7–14 km), so shadows landed tens of km (up to ~190 km) from the clouds blocking the sun. 3D cloud shader ground shadow: `hsz=max(uSun.z,.035)` (was .12). Test switch `U.csOld295` (always 0).
- Tests (scratchpad): `pl2.js` plunge, `bk1.js`–`bk6.js` bucket, `cs3.js`/`cs6.js` shadows, `h295.js` heat.

## Surf in Performance mode (v296)
- Owner asked for realistic scenery that stays light on phones, starting with the Performance-mode ocean (chosen: "Ocean + surf first"; cliffs/beach and 3D forests are later parts).
- Old bug: the depth-limited breaking rule `brk` in GFS_LITE painted every shallow-looking sea (map blueness) solid white, kilometres out. Now `brk*(1-sfQ.x)`.
- `SURF` (GLSL in GVS and GFS_LITE), uniforms `sfP` = (wave amplitude, ω, phase ωt, mean beach slope 1/45) and `sfQ` = (on, g of the body, test view, 0), set in `owgTick` from the same wind as the Gerstner waves (period scaled by √(9.81/g)). `S.surf296===0` turns it off.
- Distance to shore: the vertex takes the map water mask `WM` at two points half a texel apart, distance = field / gradient, shoreline shifted by the same fractal noise as `wmCo` (`sfNz`; fine octaves only near the beach). `vSD` = (km to shore, direction to sea); 50 = far.
- Physics in `sfW`: depth = beach slope × distance (`sfSl` varies the slope 1/110–1/18 with noise; the map depth next to land is blended with land colour and read ~0.4 m, so it is not used). Phase from the shallow-water speed √(gh) (φ = ωt + 2ω√(D/(g·s))), Green's law a ∝ h^-1/4 from h = L0/4, breaking cap H = .78h, bore sawtooth when broken, white water from the dissipation behind each front. The mesh carries the part of the wave its cells can hold (`kv`); the pixel adds the rest as normal slope.
- Test view: `U.sfQ.value.z=1` shows distance bands (red), breaking (green), white water (blue).
- Tested (owner's save, Niihau coast, 412×860): old = white sheet over all shallow coastal water; new = clear shallow water with caustics and a white surf line at the shore. Cost: surf on 278/250/272 ms vs off 324/278/340 ms in the same page (no measurable cost). No shader or page errors.

## Perf switch, procedural mountains, methane seas, city lights, close-up landscapes, pinch (v297)
- Performance switch: in Mobile version the `#perf` checkbox was disabled, so taps did nothing. Never greyed out now; a real tap off also switches Version back to PC; `gp_perfman297` remembers a manual "off" and the lag guard then only lowers graphics, it does not force Performance mode back on.
- Mountains: the owner's bump (`b:earth`) is a colour copy, so the Sahara (bright) was higher than Everest. `procH297(img)` (2048×1024) builds heights in real km from the colour map when there is no bump or the bump looks like the colour map (`colourLike297`, correlation > .9): roughness (high-pass) on land → mountains (up to ~6 km), distance from the sea → plains rising inland, ice sheets from distance inside the ice (√ plastic-ice profile). Encoded 127.5 + h/8·127.5, LUT stretch skipped, `U.bmS` = 8 km × (S.bmp/1.5) × R/6371. `GU.bmp` no longer 0 at Low graphics. Measured: Everest 6.2 km, Alps 5.4, Sahara .6, Greenland 3.0 (old: Sahara 1.46 > Everest 1.09). Nepal foothills come out too high (~4.7); a real height map is better.
- Dune humps (v215 `hNz` `sdK`) scaled with `bmS`, so the real-km scale made 400 m humps with blob shadows; capped at `min(bmS,2.4R/6371)` (real draa ≤ ~120 m, and no longer depends on the graphics level).
- Methane: Atmosphere panel rows are grey see-through tap boxes (`.tb297`, switch removed): "Atmosphere" and "Methane" (`AT.air.m`, saved in `ls3d_atm246`). `__liqM297()` / `__tbL297(P,m)`: methane boils at Clausius–Clapeyron 1/(1/111.67 − R ln P/8190) and freezes at 90.7 K (`U.mth297` shifts the SEAG freeze point by 182.45 K); used by thStep, heat chip, OC294 pour (ice < 88 K), model heat and buoyancy (density .4225). On a warm planet methane seas boil away (physics).
- City lights on the near ground (GFS_LITE): `ntL` = the planet's night map (`U.ntL/hasNL/nlbL` copied from P every 500 ms). Up close, points of light in 60 m cells clumped by 420 m blocks; lit chance = map brightness, so the average equals the map; far out it is the map itself. Owner's Night-map brightness is .05 (very dim).
- Close-up landscapes (GFS_LITE only, by map colour, faded by pixel size so space views are unchanged): forests (`fo`) = groves from ~15 km, then single crowns `crn297` on two crossed 8 m grids with lit/dark sides and cast shadows (`tSh`); deserts (`de`) = transverse dunes 128 m apart, 80% windward / 20% slip face, slip slope fades when thinner than a pixel, wind ripples close up; snow (`sn`) = wind drifts + ice sparkle. All noise periods divide 4.096 km (owoff wrap). Cost ~5% (SwiftShader 400 m: 202/198/200 → 212/203/213 ms). Full-mode GFS does not have them yet.
- Pinch zoom near the planet: exponent 1 → 2 (spreading 2× = 4× closer); wheel 1 → 1.6.
- Tests (scratchpad): `pm1-5.js` perf switch, `mt*.js` heights, `at1.js` methane UI, `nl4.js` lights, `bio1-6.js` landscapes, `tm297.js` timing.

## 3D plants, real Earth heights, compact Add/Alter panel, placing far out, smooth pinch, orbit lines (v298)
- Owner at 2 m in Italy: "There are nothing!" (wanted light 3D trees/grass/rocks like their "lag free" reference video).
- `veg298-js` (`window.VEG298`, switch `#veg298` in Graphics, `S.veg298`): instanced card trees (2 crossed planes; broadleaf / conifer above |lat| 42–56° / bush / poplar), grass tufts (3 planes, only below 250 m), icosahedron rocks. World-locked cells (hash per cell = presence, type, size), so nothing changes when the camera moves; biome from a 2048×1024 copy of the colour map (forest/meadow/dry/bare/snow), none on water (`AST.isWater`), none without air or in the cold (`lifeK`). Only below 1.6 km on Earth-like worlds. Built in 10 ms slices, rebuilt after 60 m of movement (12 m below 250 m).
  - Anchored to the drawn ground under the camera (|cam − P| − st.alt), each instance at its own `hFullAt` height. Light = the ground's recipe (sun/sky colour, tone curve) and the same cloud shade as models (3D clouds `FALL.cvAt` or `__csVis295`). Wind sway from `S.cdr`/`spinK` on the game clock. Trees closer than 2.5–7 m fade with a screen-door so the camera is never inside a crown.
  - Cost not measurable (SwiftShader phone size: within run noise).
- The v297 flat shader crowns (`crn297`, `tSh`) were removed from GFS_LITE: seen from the side they made dark "stepped scale" patches.
- Earth heights: `TOPO298` = NASA grey topography (2048×1024, base64) → `topoH298()` in p297 coding (Everest 5.4, Tibet 4.8, Andes 4.1, Mongolia 1.9, Amazon 0.03 km). The v297 colour guess gave Mongolia 2.7 km (false snow) and Tibet 0.9.
- `nzR297` (in HF + CPU mirror): the fine noise relief keeps its old size when `bmS` is in real km (p297 maps), so the ground is not bumpier.
- `<style id="alter298">`: the Add/Alter panel is small and centred at the top (268 px wide, max 60vh), like the owner's second picture; Adjust position/direction are plain text; the temperature badge hides while it is open.
- Adjust position: a second finger now hands the first back to the camera (synthetic pointerdown flagged `__p298`), so a pinch zooms out while placing and a body can be put as far out as wanted (old: the pinch turned the view instead).
- Pinch: once a gesture is judged a zoom, it restarts from the current finger spread (`G.d0=d`). The 16 px dead zone with the ×2 exponent made the first step jump 18%; now steps are even.
- Orbit lines: `rib298` screen-space ribbons (~1.6 px, soft edges, shared `rib298Mat`), 512 points (was 192 one-pixel GL lines: stair steps, corners, a gap near the camera). Photos hide them (`userData.rib298`).
- Orbit another body: changing the parent in the panel keeps no old height (`AB.yoff=0`) and `orbitV` uses the 3D distance. Moon → Mars: was e 0.065 (129k–161k km), now e 0 at launch.
- Not changed yet: the tide look ("looks off"): need the owner's screenshot. Full-mode GFS still lacks the v297 shader detail.
- Tests (scratchpad): `vg1-8.js` plants, `hp1.js` heights, `al1.js` panel, `ap1.js` far placement, `pz1.js` pinch, `ol1.js` orbit lines, `ob2.js` orbit another body, `tdv*.js` tide views.

## Real heat grid instead of rule seasons, camera follows Add/Alter (v299)
- Owner: seasons were "super fake"; wanted pure thermodynamics (sunlight by angle, radiation to space, heat carried by the air biased by rotation, colour from local temperature, 73 °F = ideal for plants), tested standalone first.
- Standalone test: `heat-sphere-test.html` (rotating sphere + sun, sliders for time speed, day length, tilt, star power; surface / temperature view). Same core as the game.
- `CLIM299` (script `clim299-js`, core shared with the test page) = 96×48 lat-lon energy-balance grid:
  - sunlight per cell = cos(angle to every star) averaged over the step (substeps while the planet turns, or the exact daily mean for long steps), × (1 − albedo);
  - radiation out σT⁴ / greenhouse (implicit); greenhouse = 1 + .84·tau·(thins with height)·(water vapour: humidity and warmth);
  - heat carried by the air: implicit diffusion, K0 1.1e6 m²/s, east-west stronger and north-south weaker on fast spinners (√(spin/Earth spin)), energy conserved;
  - heat capacity: 60 m ocean mixed layer, land soil 1.2e6 + .4 × air column;
  - humidity from the ocean (diffused inland) → clouds (.2 + .45·hum) and snowfall (Clausius–Clapeyron); snow melts with latent heat; sea ice from temperature;
  - plants `grn` relax toward exp(−((T − 295.93 K)/11)²) (295.93 K = 73 °F), 25 days to green, 40 to brown; none under snow or on methane worlds.
- Glue `window.CL299`: runs on physics time `SOL2.physT299()` (= SYS.t, not the calendar, which can run ahead of the bodies); 3-year spin-up along the real orbit on load; 4 ms per 250 ms tick budget; texture `U.clT299` (R temp, G green, B snow, A sea ice) + `U.clP299` (on, km per bump unit, wet, heat-map view). The planet's average (`F.th293`) comes from the grid.
- SEAG branch `clP299.x>.5`: map ice melts where warm, snow from the grid plus mountain lapse rate (6.5 K/km), sea ice, vegetated land between dormant brown and lush; heat-map view with `clP299.w`.
- Settings: `#clim299` "Real heat & seasons" (`S.clim299`, on by default), `#clv299` "Show heat map" (`S.clv299`).
- Measured (owner's 4K Earth, 190 days of physics time to late November): global mean 13.9 °C (chip 57 °F), Siberia −11.9, Europe 0.8, Canada 1.2, Sahara 11.7, Amazon 24.7, Australia 20.3. ~1.5 ms per tick.
- `cam299(b)`: after Add (launch) or Alter (Apply) the camera flies to that body (`mnFlyTo` its proxy; the globe planet → `mnBack`). Old build stayed on the previous planet.
- v299b (owner's phone after the merge: Earth invisible, only its air glow, the Sun and orbit lines showing through): the globe sphere's pixel shader already used 17 texture samplers and `clT299` made 18; phone GPUs refuse such shaders (limit usually 16), so the planet was not drawn at all. Now the sphere reads the heat grid in its vertex shader (`PV`, varying `vCl299`, `#define CL299V` before SEAG); the pixel shader is back to the v298 count. Tiles (GFS/GFS_LITE, 15) still sample it per pixel. Heat map and cell values identical. The glue checks the sphere's program once (`currentProgram.diagnostics.runnable===false` → warning on screen, `CL299.shaderFail`). Lesson: never add a sampler to the globe sphere's fragment shader.
- v299c (owner asked to double-check the heat): live build had land far too cold (mid-May daily means: Sahara 12 °C, Europe −1, 40°N Atlantic 3; desert day/night swing 2 K). Causes: greenhouse tied to distance from the sea (dry inland air lost heat to space), north-south heat flow too weak, desert albedo .45, clouds .2 even over deserts, land heat capacity .4 × air column. Now:
  - greenhouse = 1 + GHK(.85)·tau·(thins with height)·vapour(T)·(.85+.15·humidity), vapour(T) = min(1.3, .55+.45·exp(.05(T−288))) (Clausius–Clapeyron, exponential);
  - humidity reaches far inland (keeps 94% per cell); clouds .1 + .55·hum^1.5 (deserts ~.2, oceans .65);
  - north-south `KY0` 1.9e6 m²/s (separate from `K0` 1.1e6 east-west); land capacity soil + .15 × air column; glue albedo of bright sand ≤ .38.
  - Measured mid-May sea-level daily means (cell height × 6.5 K/km added back): Sahara 28.4, Arabia 26.4, India 25.9, Texas 22.0, Europe 12.6, Siberia 7.3, Amazon 28.5, equatorial Pacific 26.5; global 15.3. Late November: global 15.9, Siberia 0.1, Canada 7.0, Europe 7.2.
  - Still too mild in continental winter (real Siberia late Nov ≈ −20): a one-layer column has no surface inversion. Next step if wanted: a surface skin temperature under the column (surface energy balance with downward longwave and weak mixing in stable air).
  - Tests: `hc1.js` (live check, time catch-up), `hc2.js` (24 h daily means at boot), `hc3.js` (snow / absorbed sun per cell), `cl3.js` (November).
- v299d (owner: "yes" to colder continental winters, heating/cooling must depend on pressure, heat map in the Atmosphere panel; Alter/Add camera must target the body while adjusting, not after Launch):
  - Ground skin `Ts` under the air column (land): sunlight reaching the ground (.8 Q) + downward air glow (grey emissivity 2−2/greenhouse) − ground glow + mixing H(T−Ts), H = 8·min(3,P) W/m²K, ×.3 when the ground is colder (stable inversion); evaporation takes a share of the surplus (`be` from humidity and map vegetation `vg`). Thermometer value `t2 = T + .6(Ts−T)` (bare ground with no air) drives snow, melt, plants, the texture, the mean and the chip. Column energy unchanged.
  - Pressure: tau ∝ P^1.08 (greenhouse), air heat capacity and transport ∝ P, ground–air mixing ∝ P (thin air = big day/night swings). Tested on Earth 60 days: 0.1 bar → global −0.7 °C (desert ground 16 K below the air), 3 bar → 15.8 °C.
  - Moisture: plants recycle water (`src = max(ocean, .6·vg)`), snowfall .6 m/yr at 15 °C, GHK .86.
  - Measured (owner's Earth): mid-May sea level Sahara 30.7, Arabia 29.5, India 28.7, Texas 25.8, Amazon 30.0, Europe 11.7, Siberia 0.3, global 14.6; late November Siberia −8.9, Canada 2.4, Europe 2.5, global 15.2.
  - Atmosphere panel: third tap box "Heat map" (`.hm299`, same `S.clv299` as Settings).
  - Camera: `cam299` no longer called after Launch/Apply. While Adjust position/direction is on, `MN.look={id:'__g299'}` turns the camera to the ghost when adjusting starts and after each drag (`AB.lk299`, not during a drag); the space-camera pitch return is held while adjusting (`__g299on`). Only when the camera is on the focused planet (not while following another body with `MN.cam`). Tests `cm2.js`, `at2.js`.
- Not done yet: "planets show through the atmosphere" (needs the owner's screenshot), tidal water lifted off the body and boiled in space.
- Tests (scratchpad): `www/th299/t1-4.js` model, `th1-2.js` test page, `ss1.js` subsolar point, `cl1-3.js` game cells and winter shots, `cm1.js` camera, `hs1.js` test page errors; `mk299.py` rebuilds the game script from `www/th299/clim299.js` + `clim299_glue.js`.

## Built-in Earth = the owner's Earth (v300)
- Owner (2026-12-17 save, 352 MB): "hard code this into the game ... refresh or clear data always bring it back, only Earth".
- Folder `earth300/` (served by Pages beside the game): Earth's pictures as separate files, 57 MB total. PNGs re-encoded as lossless WebP (decoded pixels hashed equal to the PNGs in Chromium); JPEGs unchanged; duplicates stored once (the 3 cloud layers are one file). `pack.json` = blob list {k: IndexedDB key, f: file, t: type, n: name, z: bytes}, `ls` (the owner's `ls3d` minus `names`/`perf`/`mob`/`mobPf`, plus `ls3d_wx`, `ls3d_cloudcode`, `ls3d_layers_earth`, `ls3d_specmerge_earth`, `ls3d_gm_earth`, `ls3d_specname_earth*`), `atm` (atm246 entry for earth), `dev` (perf/mob of the owner's phone).
- `e300Boot()` (runs right after `txnBoot()`): when Earth is the globe and IndexedDB has no `earth` picture, it downloads the pack (progress on the `#cp` cover, `__imp` lock), puts every key with `dbop` (`earth` last, so an interrupted install retries next start) and reloads. Not on `file:`; a failed download only shows a toast and retries next start.
  - Fresh browser (`gp_e300f`, set in the first `<head>` script when `ls3d` is missing): all pack settings; on phones (`LOWMEM284`) without `gp_gfx288` also the owner's Performance + Mobile.
  - Existing settings (storage evicted, or no Earth picture yet): only Earth's own keys and the look keys `E300LOOK` (layers count, specular, clouds, haze, sea/snow switches, bump, tilt) + `cg.earth`; everything else stays.
- The pack's settings are not written by the downloading page (its `sv()` / `saveLayerInfo` kept overwriting them while it ran and unloaded): they go into `gp_e300ls` = {key: value|null} and the first `<head>` script applies them on the next start, before any game code.
- `gp_e300` (device only) = {k: pack keys, z: Earth picture size}. `afterSignIn` treats "only the built-in Earth" as empty (`e300Only`), so Drive restore is still offered after a wipe.
- To change the built-in Earth later: rebuild `earth300/` from a new save (scratchpad `g300/` script steps: extract Earth blobs, PNG → lossless WebP, write pack.json).
