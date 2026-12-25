# Belowlight Lab

A separate copy of Belowlight for performance testing on a Quest 2. The playable game in `../belowlight/` is not changed by anything here, and the swimming code is byte-for-byte the same.

Open: https://finthalva.github.io/wizard-wildlands/belowlight-lab/

## Benchmark procedure

1. Charge above 50%, unplug, and let the headset cool for five minutes. Close other tabs and apps.
2. Open the page, enter VR, and wait a minute.
3. Press the **right thumbstick in** to open the lab panel. Point and pull the trigger.
4. Run the benchmarks in this order, with a five-minute rest between them:
   1. **Quick check** (about 35 seconds): five fixed places with the current settings.
   2. **Find bottleneck** (about 3 minutes): switches one thing off at a time at the coral head.
   3. **Coral systems** (about 2 minutes): three ways of drawing coral, two materials, three places.
   4. **Live v candidate** (just over a minute): the live game's settings against the optimised set.
5. Hold still and look straight ahead during a run. Press the thumbstick in again to stop.
6. Leave VR after each one and press **Copy results** before starting the next, because only the last run is kept.
7. Run each benchmark twice. Trust a difference only if it appears both times and is bigger than the gap between the baselines.

## Reading the results

- **ms** is the time per frame. 72 fps needs 13.9 ms or less.
- **Script** is JavaScript time: the world, choosing coral, and submitting draws.
- If *Resolution 60%* saves a lot, pixels are the limit. If it saves almost nothing and script time is high, draw calls and JavaScript are the limit.
- If the baseline already sits at 13.9 ms, savings are hidden. Set the resolution to 130% and run it again.
- Graphics-chip time appears only if the browser offers a timer.

## Coral systems

| | How it works |
|---|---|
| current | The live game's method: plants are sorted a few times a second and their data copied into dynamic buffers |
| chunked | Plants grouped in 16 m blocks with fixed data. Whole blocks are culled and given a detail level |
| packed | All plant data in one texture. Only a short list of plant numbers is sent, and multi-draw calls draw many kinds at once |

## Engines

- `?engine=standard`: three.js r170, as in the live game (default).
- `?engine=r188`: three.js r188, still drawing each eye separately.
- `?engine=multiview`: super-three 0.185.0 (MIT licence) with three small fixes, able to draw both eyes in one pass. Experimental.
- `stereo-probe.html`: a small standalone test of one-pass stereo.
