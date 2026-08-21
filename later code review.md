# Notes on Georgith/TurboBasicSolarSystemSimulator

Read `AAAPLAO8.BAS` (785 lines), the README and the help file. I can't run TurboBasic, so
anything about runtime behavior is inference from the code — flagged where that matters.

## The big one: `G` is almost certainly not what you think

Line 45:

```basic
G=6.67*E-8
```

`E` is an undeclared variable, so it evaluates as `6.67 * E - 8` = `6.67 * 0 - 8` = **-8**.
The intended literal was `6.67E-8` (correct cgs value, dyn·cm²/g²), but with the `*` in there
BASIC parses it as arithmetic, not as a number.

Consequences, and they line up exactly with what the README describes:

- `AC = G*mass/DXYZ2` then `OOBJECTS(C,7) = AC*RX + ...`, where `RX` points *toward* the other
  body. With `G` negative, that force points *away* — gravity is repulsive.
- Magnitude is ~8 orders too large on top of that.

So "it looks a lot like nuclear particles interacting and then flying off the screen" is likely
not a missing-stable-orbits problem at all — it's mutual repulsion at absurd strength. Whoever
ports this should fix the literal first and re-baseline before touching anything else.

## Second: it runs backwards by default

`TIME=-1` (line 46) feeds the kinematic update `x = ½aT² + vT + x₀`. Negative `T` flips the
velocity term but not the acceleration term, so this isn't a clean time reversal — it's a
half-reversed step. The `IF DIRECTION=-1` block (lines 347–363) is a verbatim copy of the block
above it and `DIRECTION` is never assigned, so the "run it backward" feature is dead code that
would do nothing even if it were reached.

## Numerics

- The integrator is forward Euler with a constant-acceleration position term. It doesn't conserve
  energy; orbits spiral out or collapse regardless of the `G` bug. Velocity-Verlet / leapfrog is
  the same cost per step and is symplectic — that is the single highest-value change for a port.
- No softening: `AC = G*m/DXYZ2` with `DXYZ2 → 0` on close approach gives unbounded acceleration
  and `SQR(0)` division in `RX/RY/RZ`. `ON ERROR GOTO SKIPPER` / `RESUME NEXT` (lines 374, 570)
  hides the resulting overflows instead of preventing them. Use `1/(r² + ε²)` with a softening
  length ε.
- `SQR` is computed once and reused for all three components — good, that's the efficient form.
- Newton's third law is implemented as `AA = -G*mC/d²` applied with `-RX`, i.e. a double
  negation that cancels. Correct, but confusing; `-AC_pair * R` on one side only would be clearer.
- The acceleration accumulation is inside the same loop as the position update, so objects
  updated later in the loop feel positions already advanced this step. Standard fix: two passes
  (accumulate all accelerations, then integrate all bodies).

## Dead / unreachable code

- Lines 251 and 301: `GOTO TESTS` / `GOTO TESTSS` jump over the off-screen culling loops entirely,
  so `OOBJECTS(*,19)` is never set to 1 and nothing is ever culled or reported in `OOFF$`. That
  answers the README's "I think it would keep track and add new bodies in when one went off
  screen but I can't remember" — it doesn't, in this version.
- `SLANT%` perspective shifting only fires when `DIMENSION=2` (line 211), but `DIMENSION=3` is
  hardcoded (line 172). The crude perspective code never runs.
- `SUB REDRAW` is an empty loop; `TRAILS()` is dimensioned and re-dimensioned but never written
  to or read. The visible trails are just the side effect of never clearing the viewport.
- `SUB BLACKOUT` is never called. `VWDS=2` is set and unused.
- `ERRORFIX:`/`RESUME 1000` sits above `LOADOBJECTS` but the `ON ERROR GOTO ERRORFIX` that would
  arm it is commented out (line 33).

## Actual bugs beyond the two above

- **Window 3 duplicates window 2.** Lines 401 and 418 both plot `(OOBJECTS(C,1), OOBJECTS(C,3))`,
  i.e. X-Z. So "3 views for X, Y and Z" renders X-Y, X-Z, X-Z. Window 3 presumably wanted
  `(OOBJECTS(C,2), OOBJECTS(C,3))`.
- **Joystick Y-range calibration writes the wrong variable.** Line 744:
  `if jy<jyn then jxn=jy` — should be `jyn=jy`. It clobbers the X minimum.
- **Range calibration starts from zero.** `jxm/jxn/jym/jyn/...` are never seeded from a first
  reading, so they start at 0 and `joycal2` can only ever record values above 0 as maxima and
  below 0 as minima. For `STICK()` values in 0–255 the minima stay 0.
- **The live-gravity joystick feature isn't wired up in this file.** `joyread` is only called from
  `joycal`/`joycal2` during startup; nothing in the `INTERACTION` loop reads the stick or modifies
  `G`. The README's headline feature — varying gravity live to make systems expand and contract —
  is present as plumbing only. Either this is an earlier snapshot than the version you remember,
  or that code was lost.
- **`LASTPT` is re-dimensioned without being dynamic.** It's `DIM LASTPT(1:10,10:12)` at line 86,
  then `ERASE`d (line 124) and `DIM`ed again at line 149. `OOBJECTS` and `TRAILS` are explicitly
  `DIM DYNAMIC`; `LASTPT` is not. In TurboBasic, `ERASE` on a static array only zeroes it, so the
  second `DIM` should raise a duplicate-definition error — and with `ERRORFIX` disarmed there's
  nothing to catch it. I'd expect this to fail at startup as written, which makes me think this
  file was saved mid-edit while `LASTPT` was being added.
- **`hat` decoding is order-dependent and inconsistent.** `strig(1) and strig(5) and strig(3)`
  (no `strig(7)`) → `hat=4`, but the equivalent 3-button combo without `strig(3)` → `hat=3`; the
  two-button case only tests buttons 1 and 5. Several real hat positions map to `hat=0`.
- `IV=O` (line 171) assigns the *variable* `O`, not zero. It happens to work because `O` is 0 and
  `DEFDBL O` makes it a double, but combined with the "all variables begin with O" convention
  this is a trap — `O`, `OX`, `OTOBJS` all live in the same namespace as that stray `O`.
- Body 1 is force-pinned to the origin (lines 223–231) while `FIXEDOBJS=2` pins two bodies, and
  the pinned bodies still accumulate acceleration that is then discarded. `CIRCSIZE` case 2/3 also
  divides by `OOBJECTS(1,0)`, so body 1 is implicitly assumed to be the most massive sun — fine
  while `OTSUNS≥1`, but `RNDNUM=1` lets `OTSUNS` roll 0, in which case body 1 is whatever object
  loaded first and the size scaling goes strange.
- Vertical window layout was half-abandoned: `WH%` divides by `HWDS` (not a vertical count) and
  the row terms in `COORD%(*,3)`/`COORD%(*,4)` are commented out, so all views share one row.
- The viewport/window setup block (recompute `WW%`/`WH%`/`BW%`/`TBW%`, `ERASE COORD%`, re-`DIM`,
  loop, `VIEW`, `CLS`) is copy-pasted four times: `LOADOBJECTS`, `CASE "H"`, `CASE "1","2","3"`,
  and `SUB BLACKOUT`. `BLACKOUT` was clearly meant to be that shared routine but is never called.

## What holds up well

- **Massless test particles.** Splitting bodies into gravitating (suns/planets/moons/comets/ships)
  vs. dust/probes that feel forces but don't exert them turns the cost from O(n²) over everything
  into O(g²+g·d). That is exactly how modern N-body codes treat tracer particles, and doing it on
  an 8088 for the right reason is the best idea in the file.
- **Object class taxonomy driven by `OINFO()` with per-class mass and spawn-radius ranges** is a
  clean data-driven setup; a port can lift that table directly.
- **`SUB VCARDSET`** — probing `SCREEN 13` downward with `ON ERROR` to find the best mode the card
  supports is a genuinely nice piece of pragmatic DOS engineering.
- Multiple simultaneous orthographic projections, screen-space-scaled body radii (`CIRCSIZE` with
  six different mass→radius laws, including cube-root scaling, which is physically right for
  constant density), and zoom that optionally rescales bodies — that's a thoughtful visualization
  layer for 1988.
- Erase-by-redraw-in-color-0 for the previous position/circle instead of clearing the screen is
  the right trick for that hardware.

## If you port it to Python

The README asks for this. Concretely, in the order I'd do it:

1. Keep the class taxonomy and the massless-tracer split — they're the design's strength.
2. Fix `G` to `6.674e-8` (cgs) or switch to SI/AU units consistently.
3. Velocity-Verlet with softened gravity. Vectorize the pairwise force with numpy
   (`r = pos[None,:,:] - pos[:,None,:]`) — a few thousand bodies becomes trivial. Barnes-Hut only
   if you want 10⁵+.
4. Seed circular orbits so the system holds together, which is the thing you said you never
   finished: place each body at radius r from the central mass and give it
   `v = sqrt(G*M_central/r)` perpendicular to r, with a small random inclination and eccentricity
   kick. That alone turns the "nuclear particles" behavior into a recognizable solar system.
5. Matplotlib for a static/animated port, pygame if you want the live keyboard and joystick
   interaction back — pygame reads modern gamepads, so the live-gravity knob becomes easy, and
   it's worth implementing since it never actually made it into this file.
6. Launching probes on arcs is a two-line addition once bodies carry an initial velocity vector.

One historical note worth adding to the README: the `NEATENED ON 01-12-1994` header means this
file is a 1994 pretty-printer output of code first written ~1988, so what's on GitHub is a later
snapshot — which may explain why the joystick-gravity coupling described in the README isn't in
it, and why `LASTPT` looks mid-refactor.
