# Readiness-steered degradation for `rt` DAGs

Status: problem formulation / research note. Nothing here is implemented yet.

## 1. Problem

An `rt` program is a multi-rate DAG: periodic sensors feed tasks, which converge on a
single sink (see the [README](../README.md)). At design time every node has a WCET,
but at run time execution drifts from that model. Tasks overrun and work piles up.
When that happens the system has to give something up. Without guidance a runtime
gives up whatever happens to be late, and that has two failure modes:

- **Too conservative**: it finishes stale work (a 3-frame-old camera image) because it
  was already queued, so outputs get older exactly when the system is struggling.
- **Too aggressive**: it drops something that looked unimportant but that safety or
  correctness depends on (an IMU sample an integrator needed, or a job on the reflex path).

Both failures are *reactive*: the runtime only acts once something is already late.

**Goal:** a compile-time process that extracts the structure of the DAG that matters for
degradation, and a runtime that uses it to **predict** which tasks will be ready to do
useful work in the next scheduling round, and **steers** execution so that critical
chains stay ready often enough. Concretely:

1. improve **freshness** (end-to-end data age at the sink) under overload;
2. **provably never** shed work that safety-critical outputs depend on, and never
   *voluntarily* exceed any node's declared skip budget;
3. keep *involuntary* contract misses (caused by overruns no policy can prevent) below a
   stated probability, by acting before they happen rather than after.

## 2. Core idea

> Compile the DAG into a **degradation plan**: the legal ways to shed work, a frame
> schedule, and a **readiness model** for every task (a prior probability that the task
> completes with valid, fresh inputs in a round). At run time, update the readiness
> model from observed execution times, and each round pick the least-degrading legal
> action whose predicted readiness keeps every critical chain above its threshold.

Readiness is the central quantity. It is not just a forecast: the scheduler *controls*
it. Running `detect` now is what makes `fuse` ready later; shedding a job ahead of
`plan` in the frame raises `plan`'s chance of finishing. So degradation becomes a
control problem: **state** (what has completed, how execution times are behaving),
**prediction** (readiness under each candidate action), **constraint** (per-chain
readiness thresholds), **action** (a legal ladder level and order).

The static/dynamic split is kept, and sharpened:

| | Static (compiler, `rt-passes`) | Dynamic (runtime) |
|---|---|---|
| **legality** | drop cones, criticality, `(m, k)` composition: the set of legal actions | checks `(m, k)` histories (bit ops) |
| **readiness** | frame order, input windows, demand priors, prior readiness per ladder level, derived thresholds | updates demand estimates, predicts readiness for the next round, tracks per-chain deficits |
| **decision** | the degradation ladder (candidate actions) | picks one candidate per round |
| **never** | depends on run-time state | invents an action the compiler didn't approve |

Safety and voluntary `(m, k)` compliance follow from legality, by construction.
Readiness only chooses *among* legal actions, so a bad prediction can cost freshness or
efficiency, never safety.

## 3. Execution model: frame-based rounds

Readiness "for the next round" needs a fixed notion of a round. We use frames.

- **Frame length `F`.** The period of the fastest sensor feeding a non-safety chain.
  Slower sensors are released in the frame containing their sample (ideally their
  periods are multiples of `F`; non-harmonic rates are an open question, §11).
- **Frame-released tasks.** Every non-safety task is released once per frame (or once
  every `j` frames for slower nodes) at the frame boundary. Within the frame, released
  jobs run in a **plan-chosen topological order** `π`, so a producer runs before its
  consumers in the same frame.
- **Firm frame deadline.** A frame-released job that hasn't finished by the end of its
  frame is aborted and counts as a miss. No work carries over between frames.
- **Safety tasks keep their own activation** (e.g. `actuate` on every `imu` sample), run
  at the highest priority, and are covered by a statically reserved per-frame
  interference budget `I` (computed at WCET). The mission budget per frame is
  `B = F − I`.
- **Communication.** Read inputs at job start, write outputs at completion (implicit
  communication). `latest` and `optional` edges are registers; `all` edges are queues,
  drained as a batch by the consumer's next job.

Why frames:

- They resolve the activation question. "Fire on any input" would let a fast sensor
  (imu at 5 ms) oversample everything downstream (§9.4); frame release runs each task
  once per frame and batches `all` inputs by construction.
- No backlog crosses a frame boundary, so the state that readiness depends on is small:
  completion bits for recent frames, `(m, k)` histories, and demand estimates.
- **Data age becomes a count of frames.** A sink-facing task that completes in frame `r`
  used sensor data sampled at the start of frame `r`; the sink holds that value until
  the next completion. So if a chain is satisfied every round, its age at the sink is at
  most `2F`, and each consecutive unsatisfied round adds `F`. Freshness bounds and
  `(m, k)` contracts are therefore the same kind of object, which is what makes
  thresholds derivable (§6.5).

This replaces the free-standing sink deadline `D` of the earlier draft. The wave
deadline is the frame. The end-to-end bound is data age at the sink, derived from `F`
and the contracts.

## 4. What structure alone tells you

These properties come from the DAG as it is today, with no new annotations.

| Structure | Computed by | Why the runtime cares |
|---|---|---|
| **Cause-effect chains** (every sensor→sink path) | path enumeration (or DP over topo order) | the unit for data age, thresholds and readiness targets |
| **Chain heads** | the last frame-released node on each chain | a chain is satisfied in a round iff its head completes with valid inputs (§6.1) |
| **Frame prefixes** | position in the frame order `π` | a job completes iff everything before it in the frame fits in `B` (§6.2). What runs *before* a head is what threatens it |
| **Post-dominators** | post-dominator tree, which is well defined because there's exactly one sink | choke points: an overrun there affects every chain. They should run early in the frame, and shedding should happen before them |
| **Rate skew at joins** | propagate each node's set of source periods forward | where fast and slow data meet; determines which inputs are batched and which are held |
| **Parallel / redundant branches** | sibling paths with a common source and a common join | candidates for best-effort work; in the frame model, candidates for running *after* the heads |
| **Bypass (reflex) paths** | a short sensor→sink path alongside a long one from the same sensor | the natural safety floor: keep the short path while shedding the long one |
| **Critical path and slack** | longest path on WCET | on one core, the frame prefix replaces it; it returns as the relevant quantity on multicore (§11) |

## 5. What structure cannot tell you: minimal annotations

Topology can't tell an IMU integrator, which must see *every* sample, from an object
detector, which only wants the *newest* frame. That distinction is the whole
freshness-vs-correctness question, so we add a few annotations. Everything else is
derived, including the readiness thresholds.

### 5.1 Edge consumption policy (per `rt.task` operand)

| policy | meaning | may the runtime discard values? |
|---|---|---|
| `latest` | consumer wants the newest value, and it must be younger than the edge's `max_age` | yes: overwrite older values. Dropping *improves* freshness |
| `all` | consumer processes every value, in order (integrators, filters, counters) | **never.** Jobs may be *deferred* and values batched, but not discarded |
| `optional` | consumer may run with a held (stale) value, or none | yes, and dropping the producer doesn't block the consumer |

`latest` and `all` edges are **required**: the consumer can't fire validly without them.
`optional` edges are not.

Under frames, a `latest` edge with `max_age` has an **input window**
`j_e = ⌊max_age / F⌋`: the edge is satisfied in round `r` iff its producer completed in
at least one of rounds `r, r−1, …, r−j_e+1`. With no `max_age`, `j_e = ∞`, so any past
value will do.

### 5.2 Node criticality

`safety > mission > best_effort`, in the mixed-criticality sense. Users mark only the
obvious nodes, usually the sink or the reflex path. A pass propagates the level
**upstream along required edges**. If a `safety` node requires `x`, then `x` is at least
`safety`. Propagation stops at `optional` edges, which is what lets a safety-critical
sink tolerate a mission-level planner being shed.

### 5.3 Timing contracts

- **`max_age`** on `latest` edges: the freshness bound, which becomes the window `j_e`.
- **Weakly-hard `(m, k)`** per node: in any `k` consecutive rounds, at least `m` jobs
  complete. `safety` defaults to `(k, k)`, i.e. never miss. `best_effort` defaults to
  `(0, k)`.
- **One system-wide tolerance `ε`**: the acceptable probability that any `k`-window of
  a contracted node is violated by *involuntary* misses. This is the only new number;
  per-chain thresholds are derived from it (§6.5).

`(m, k)` **composes**: skipping `n` also skips every node in `n`'s *drop cone* (§5.4)
for that round, so a skip of `n` spends budget on all of them. The static pass checks
that the budgets are consistent.

### 5.4 Drop legality, in one rule

The **drop cone** of skipping `n` in round `r` is the set of downstream nodes, through
required edges, that lose readiness in `r` as a result (because the skip leaves some
input window empty). Dropping a job of `n` (or a value on edge `e`) is **legal** iff

1. no value is discarded from an `all` edge;
2. no node in the drop cone has effective criticality `safety`; and
3. every node in the drop cone (including `n`) still meets its `(m, k)` after the skip.

Conditions 1 and 2 are fully static. For condition 3, the compiler precomputes the
cone (which depends only on how many rounds since `n` last completed, a small counter)
and the strictest budget, so the runtime check is a few bit operations.

### 5.5 Voluntary vs. involuntary misses

The guarantees split cleanly:

| miss kind | cause | guarantee |
|---|---|---|
| **voluntary** | the runtime skipped or cancelled a job | legality: never violates `safety`, `all` edges or `(m, k)`. Deterministic, by construction |
| **involuntary** | a job didn't fit in the frame because demand ran long | no policy can rule these out if demand is unbounded. Readiness steering keeps the predicted window-violation probability ≤ `ε` |

Safety jobs are protected separately: they run at the highest priority inside their
reserved budget `I`, so their guarantee holds as long as they respect their own WCET.

## 6. The readiness model

### 6.1 Definitions

Round `r` is frame `r`. For a frame-released node `n`:

- `Ready_n(r)`: at its release, every required input edge `e = (u, n)` is satisfied,
  i.e. `S_u(r−i)` holds for some `0 ≤ i < j_e`.
- `Done_n(r)`: the job was released (not skipped) and finished before the end of frame `r`.
- `S_n(r) = Ready_n(r) ∧ Done_n(r)`: `n` **succeeded** in round `r`.

`S` is defined recursively along the DAG. A chain `C` is **satisfied** in round `r`
iff `S_{h_C}(r)` holds for its head `h_C`. That's the event the thresholds are about,
and the event `(m, k)` on the head counts.

The **readiness** of `n` for the next round, under candidate action `a` and current
state `s`, is

```
R_n(r+1 | s, a) = P( S_n(r+1) | s, a )
```

### 6.2 Readiness = a structural indicator × a completion probability

Two facts make this cheap to compute on one core:

1. **Past rounds are observed.** Whether an input window is already satisfied by an
   earlier round is known exactly. The only uncertainty is about *this* frame's
   execution demands (the only randomness considered for now; §11).
2. **Completion is monotone in the frame prefix.** With topological order `π` and a
   firm frame end, `n` completes iff
   `Σ_{m ⪯_π n, m released} c_m ≤ B`, where `c_m` is `m`'s demand this frame. If `n`
   completes, everything before it completed too, so the producers it waits on in this
   frame have already succeeded.

So

```
R_n(r+1 | s, a) = Ok_n(s, a) · P( Σ_{m ⪯_π n} c_m ≤ B )
```

where `Ok_n` ∈ {0, 1} says whether every required input is either already inside its
window from past rounds or produced earlier in this frame by a job `a` releases.
`Ok_n` is a table lookup. The second factor is the CDF of a sum of demands, evaluated
at `B`.

This removes the independence problem that a product-of-edge-probabilities model would
have at joins with a shared ancestor (e.g. `fuse`'s `detect` and `segment` inputs, both
from `cam`): on one core, completions within a frame are nested, not independent.

It also shows what each action buys. **Shedding `x` raises `R_n` only if `x` runs
before `n` in the frame.** Reordering is therefore an action too, often a free one:
moving best-effort work after every chain head gives the heads the same readiness as
shedding it, at no cost to the best-effort work when there's room.

### 6.3 Static priors

For each node, the compiler takes a **demand prior**: a discrete distribution of
execution time (from a profile, or the simulator's execution model). If none is given,
it falls back to a point mass at WCET, and readiness degenerates to classic 0/1
schedulability of each frame.

For every ladder level `L` (which fixes the order and the skip pattern), it convolves
the demand priors along each head's prefix and stores

- `R⁰_n(L)`: prior readiness of every node at level `L`, from a clean state;
- `v⁰_C(L)`: the prior probability that a `k`-window of `h_C` is violated at level `L`
  (from `R⁰` and the level's skip pattern, §6.5).

These give the starting point for the runtime and, with WCET point masses, a
deterministic check of every level.

### 6.4 Runtime update

- **Demand estimates.** Each node keeps a histogram of observed demand with a forgetting
  factor, seeded from its prior, so a regime change (e.g. `detect` running 2.5× longer)
  shows up within a few frames. A job aborted at frame end gives a *censored*
  observation (demand > executed), which must be recorded as such, not as its executed
  time.
- **Prediction.** At each frame boundary, recompute `R_{h_C}(r+1 | s, L)` for each
  chain head and each candidate level, by convolving the current histograms along the
  prefix. Cost is `O(|levels| · |V| · bins)` per frame, with no graph search. Cheaper
  variants: a normal approximation from running mean and variance, or a one-sided
  (Cantelli) bound for a conservative estimate.
- **Within the frame (optional refinement).** Once a job has run for `t`, its remaining
  demand is conditioned on `c > t`, so readiness can be re-estimated mid-frame. That
  enables cancelling a job that almost surely won't finish (see "useful" below) before
  it burns the rest of the frame.

A job is worth starting only if it's **useful**: it's ready, it's likely to complete,
and its output will be read before it's overwritten. Under firm frames, a job with
completion probability near 0 is pure waste, because it will be aborted. Starting it
is legal but pointless; not starting it is a voluntary skip and must pass legality.

### 6.5 Derived thresholds

Thresholds come from the contracts and `ε`, not from new annotations.

**Stationary case.** If head `h_C` has contract `(m, k)` and succeeds independently each
round with probability `p`, a window is violated with probability

```
tail(p; m, k) = Σ_{i<m} C(k, i) pⁱ (1−p)^{k−i}
```

The chain threshold is the smallest per-round readiness that keeps this under `ε`:

```
ρ_C = min { p : tail(p; m, k) ≤ ε }
```

For `plan`'s `(3, 4)`: `tail = 1 − p⁴ − 4p³(1−p) ≈ 6(1−p)²` for `p` near 1, so
`ρ ≈ 0.96` for `ε = 10⁻²` and `ρ ≈ 0.987` for `ε = 10⁻³`.

**Per level.** Ladder levels with skip patterns (e.g. `detect` every other frame) aren't
stationary per round, so the general quantity is the window-violation probability
`v_C(L)` computed for that level's pattern; `ρ_C` is its special case for patterns
that repeat every round. The runtime's test is `v_C(L | s) ≤ ε`.

**History-aware rounds.** The runtime knows each head's `(m, k)` history. If one more
miss would violate the window, round `r+1` is a **must-hit** round for that chain: the
runtime picks the level that maximises `R_{h_C}`, whatever it sheds (within legality).
The stationary threshold governs the long run; must-hit rounds handle the edge of the
window exactly.

**Backward to producers.** A chain's requirement can be pushed upstream through input
windows: a producer with window `j` needs only one completion every `j` rounds for its
consumer to be ready. This is what makes `skip_ratio` hints for oversampled nodes
derivable instead of hand-picked.

### 6.6 Choosing an action each round

Two candidate policies, to be compared:

**A. Threshold rule.** Pick the lowest ladder level `L` with `v_C(L | s) ≤ ε` for every
chain (and `R_{h_C} = max` for must-hit chains). Step down only when the lower level
also passes, with hysteresis.

**B. Drift-plus-penalty** (Lyapunov virtual queues, as in Age-of-Information
scheduling). Each chain keeps a deficit counter

```
Q_C(r+1) = max(0, Q_C(r) + ρ_C − 1[S_{h_C}(r)])
```

and each round picks the legal level maximising

```
Σ_C Q_C · R_{h_C}(r+1 | s, L) − V · Shed(L)
```

where `Shed(L)` is the criticality-weighted demand that level `L` sheds and `V` trades
freshness against shedding. When every chain is on track (`Q_C = 0`), this picks the
level that sheds least. When a chain falls behind, its weight grows until shedding for
it pays off. Keeping the `Q_C` stable meets the long-run thresholds, and hysteresis
comes for free.

A is simple and predictive; B also compensates for past deficits and has a known
theory behind its long-run guarantee. Both only choose among legal levels.

## 7. Compile-time output: the degradation plan

Global:

- `F`, `I`, `B`, `ε`
- chains, their heads, and derived `ρ_C`

Per node:

- `effective_criticality` (after propagation), `post_dominators`, `chains`
- `frame_order` position and release divisor (every `j` frames)
- input windows `j_e` per incoming edge
- `drop_cone` as a function of rounds since last completion; `drop_legal`;
  `skip_budget` (effective `(m, k)` after composing over the cone)
- `drop_gain`: demand freed by the skip, including the cone
- `demand_prior` (histogram or WCET point mass)
- `skip_ratio` hint, from §6.5's backward propagation

Plus the **degradation ladder** `L0 … Ln`. Each level is an order `π_L` and a skip
pattern, annotated with prior `R⁰_n(L)` and `v⁰_C(L)`. Levels are ordered by gain per
unit of criticality lost; reorderings that move best-effort work after the heads come
first because they're free. Levels that stay within every `(m, k)` are
*contract-preserving*. A final level may be a mixed-criticality **mode switch** that
suspends `mission` contracts and keeps only the `safety` floor.

The plan would be attached to the IR as `rt.analysis.*` attributes (visible and
snapshot-testable) and exported as a flat table (e.g. JSON) for the runtime.

## 8. Runtime: observe → predict → act

**Monitors**, updated per job:

- demand histograms (with censoring for aborted jobs)
- completion bits for the last few rounds (input windows)
- `(m, k)` histories
- per-chain deficits `Q_C` (policy B)
- data age at the sink, for reporting

**At each frame boundary:**

1. Fold last frame's observed demands into the histograms.
2. For each candidate level, compute `Ok` from the completion bits and the head
   readiness `R_{h_C}` by convolution along the prefix; derive `v_C`.
3. Mark must-hit chains from the `(m, k)` histories.
4. Choose a level with policy A or B, restricted to levels whose skips pass the
   legality check for the current histories.

**Within the frame:** dispatch by the level's order; safety jobs preempt. Optionally,
cancel a job whose conditional completion probability drops below a threshold, if the
cancellation is legal.

**Invariant.** `safety` jobs, `all`-edge values and voluntary `(m, k)` compliance are
never violated at contract-preserving levels, whatever the readiness model says, because
the runtime only picks among precomputed legal actions.

## 9. Worked example: `examples/pipeline.dot`

```
cam   (wcet 200,  T 33 ms)  ──► detect  (8000) ──┐
                            └─► segment (6000) ──┤
lidar (wcet 150,  T 100 ms) ──► localize (3000) ─┼─► fuse (2500) ─► plan (4000) ─► actuate (300)
imu   (wcet 20,   T 5 ms)   ──► localize          │                                  ▲
                            └────────────────────────────────────────────────────────┘
```

Times in µs.

### 9.1 Annotations

```dot
cam      -> detect   [policy=latest, max_age=70000];   // ~2 cam periods
cam      -> segment  [policy=latest];
lidar    -> localize [policy=latest, max_age=150000];
imu      -> localize [policy=all];                     // integrator
detect   -> fuse     [policy=latest, max_age=70000];
segment  -> fuse     [policy=optional];                // fuse degrades without it
localize -> fuse     [policy=latest];
fuse     -> plan     [policy=latest];
plan     -> actuate  [policy=optional];                // actuate holds last plan
imu      -> actuate  [policy=latest];
actuate  [criticality=safety];
plan     [criticality=mission, mk="3,4"];
// system-wide: epsilon = 1e-2
```

(DOT syntax sketch: attribute names are not final. In MLIR, edge policies would be a
`policies` array on `rt.task` aligned with its operands.)

**Propagated criticality:**

| node | effective | why |
|---|---|---|
| actuate, imu | safety | marked / required by actuate (imu → actuate is `latest`) |
| plan, fuse, detect, localize, cam, lidar | mission | required chain into plan. `plan → actuate` is `optional`, so safety stops there |
| segment | best_effort | only reaches fuse through an `optional` edge |

So the safety floor is exactly the reflex path `imu → actuate`, derived from two
annotations.

### 9.2 Frames

- `F = 33 000` (cam is the fastest sensor feeding a non-safety chain). lidar is
  released every 3rd frame.
- Safety interference: `imu` + `actuate` = 320 per 5 ms, at most 7 releases per frame,
  so `I = 2 240` and `B = 30 760`.
- Input windows: `detect → fuse` has `j = ⌊70 000 / 33 000⌋ = 2`; `lidar → localize`
  has `j = 4`; the other `latest` edges have no `max_age`, so `j = ∞`.
- Average utilisation is ≈ 0.78 (0.79 in a frame with a lidar sample).

### 9.3 Chains and heads

| # | chain | head |
|---|---|---|
| C1 | cam → detect → fuse → plan → actuate | plan |
| C2 | cam → segment → fuse → plan → actuate | plan (segment reaches it only via `optional`) |
| C3 | lidar → localize → fuse → plan → actuate | plan |
| C4 | imu → localize → fuse → plan → actuate | plan |
| C5 | imu → actuate | n/a: safety, outside the frame budget |

All mission chains share the head `plan`, so in this example there is effectively one
threshold: `ρ_plan ≈ 0.96` for `(3, 4)` and `ε = 10⁻²` (§6.5).

### 9.4 Why not fire on any input

If tasks fired on *any* input arrival, imu's 5 ms rate would propagate to localize, fuse
and plan, giving utilisation 3000/5000 + 2500/5000 + 4000/5000 ≈ 1.9 for those three
alone, which is infeasible on one core. Frame release runs localize once per frame,
draining the ~6.6 queued imu samples as a **batch**. That respects the `all` edge
without running every job. (Open question: the batch demand needs its own bound.)

### 9.5 Post-dominators and frame order

| node | post-dominators | immediate |
|---|---|---|
| cam | fuse, plan, actuate | fuse |
| lidar | localize, fuse, plan, actuate | localize |
| imu | **actuate only** | actuate |
| detect, segment, localize | fuse, plan, actuate | fuse |
| fuse | plan, actuate | plan |
| plan | actuate | actuate |

`fuse → plan → actuate` is the choke spine. `imu`'s only post-dominator is the sink,
which is how the bypass is detected structurally.

Order at L0 puts best-effort `segment` *after* the head (fuse then uses the previous
frame's segmentation through the `optional` edge). Prefix demand at WCET, against
`B = 30 760`:

| order | node | prefix (WCET) | slack to `B` |
|---|---|---|---|
| 1 | cam | 200 | 30 560 |
| 2 | lidar (every 3rd frame) | 350 | 30 410 |
| 3 | detect | 8 350 | 22 410 |
| 4 | localize | 11 350 | 19 410 |
| 5 | fuse | 13 850 | 16 910 |
| 6 | plan (head) | 17 850 | 12 910 |
| 7 | segment | 23 850 | 6 910 |

`plan`'s readiness depends on everything above it and nothing below it. Moving `segment`
after the head costs nothing at L0 (it still fits) and protects `plan` from segment's
demand for free.

### 9.6 Drop cones and legality

| skip one job of | drop cone | legal? | gain |
|---|---|---|---|
| segment | ∅ (optional edge) | yes, any rate | 6 000 per frame |
| detect | ∅ if detect succeeded last round (window `j = 2`, fuse uses that detection, age ≤ 66 ms < 70 ms). {fuse, plan} otherwise | yes, but not two rounds in a row | 8 000 per skipped frame |
| localize | {fuse, plan} for that round. imu samples are *deferred* to the next batch | only if plan's (3,4) history allows | 3 000 |
| fuse / plan | {plan} / ∅ | only within plan's (3,4) | 2 500 / 4 000 |
| imu, actuate | n/a | **never** (safety) | n/a |

The `max_age` on `detect → fuse` is what lets detect skip without spending plan's
budget. Loosening a freshness bound directly buys shedding headroom. That trade-off is
explicit and analysable, which is the point.

### 9.7 Ladder

| level | action | plan prefix (WCET) | contracts |
|---|---|---|---|
| L0 | order above, nothing shed | 17 850 | all |
| L1 | L0 + skip segment | 17 850 | all preserved |
| L2 | L1 + detect every other frame | 17 850 / 9 850 | all preserved |
| L3 (mode switch) | everything but imu → actuate, which holds the last plan | n/a | `mission` contracts suspended, safety kept |

Under the frame order, L1 doesn't change `plan`'s prefix at all: shedding segment
protects nothing that ordering hadn't already protected. Its role changes to the
"useful" rule: when segment can't fit before the frame ends, it would only be aborted,
so not starting it saves wasted work. This is a direct consequence of thinking in
readiness rather than in utilisation.

### 9.8 Scenario: detect overruns at 2.5×

`detect` now takes ≈ 20 000. `plan`'s prefix becomes 29 850 at WCET for the others,
just inside `B = 30 760`. So `plan` completes iff detect's demand stays under
≈ 20 900 (with the others at WCET; more when they run below WCET). Let `p` be that
probability under the current demand estimate. segment, ordered after plan, now has
prefix 35 850 > `B` and essentially never completes, so the useful rule stops starting
it.

The numbers below use an illustrative `p = 0.95`; real values come from the demand
histograms.

- **L0/L1:** plan succeeds each round with `p = 0.95 < ρ ≈ 0.96`. Window-violation
  probability `tail(0.95; 3, 4) ≈ 0.014 > ε`. Not enough.
- **L2:** in frames without detect, plan's prefix is 9 850 and it succeeds with
  probability ≈ 1. A 4-window holds two detect frames, and a violation needs both to
  miss: `v ≈ (1 − p)² ≈ 0.0025 ≤ ε`. Passes. If a detect frame misses, the next round
  can't skip detect (its cone would include plan, and plan's history has no room), so
  the runtime runs detect again. That's the legality check and the must-hit rule
  agreeing.
- **Freshness at L2:** fuse sees detections at most 66 ms old (< `max_age`); with plan's
  (3, 4) met, C1's age at the sink stays at most `3F ≈ 99 ms`.

**Where readiness beats the slack-triggered version.** A reactive runtime escalates
after plan misses, i.e. after spending budget on the very contract it's protecting. The
readiness runtime sees detect's histogram shift within a few frames and moves to L2
when `v_C(L1)` crosses `ε`, *before* the first miss. Conversely, if the overrun is mild
(say `p = 0.99`, `tail ≈ 6 · 10⁻⁴`), it stays at L1 where a slack-triggered runtime
reacting to a single negative-slack frame might over-escalate.

A naive runtime would instead queue late camera frames (staleness grows without bound),
or drop whichever job is late. That could be localize, which loses imu samples and
corrupts the integrator.

## 10. Research framing

**Question.** Can a runtime that tracks per-task readiness, initialised from static
analysis of the DAG's structure and data-flow semantics and updated online from observed
execution times, keep critical chains above derived readiness thresholds, while
shedding less work and producing fresher outputs than reactive (slack- or miss-triggered)
degradation, and without ever violating safety or voluntarily violating weakly-hard
contracts?

**Claims to test:**

1. **Freshness.** Lower sink data age and reaction time under overload than no-shedding
   (FIFO, EDF), naive drop-oldest / drop-late, and a reactive slack-triggered ladder.
2. **Hard guarantees.** Zero `safety` drops, zero `all`-edge discards and zero
   *voluntary* `(m, k)` violations at contract-preserving levels, by construction.
   Naive shedding is expected to violate these.
3. **Probabilistic guarantee.** The observed rate of *involuntary* window violations
   stays at or below `ε` when the demand model is calibrated, and predicted readiness is
   calibrated (reliability diagram / Brier score against simulator ground truth).
4. **Efficiency.** For the same violation rate, less work is shed than with the reactive
   ladder: earlier escalation when it's needed, less escalation when it isn't.
5. **Overhead.** Per-frame decision cost is `O(|levels| · |V| · bins)` with no graph
   search, and small in absolute terms.

**Related work to position against:**

- end-to-end analysis of cause-effect chains (data age, reaction time), e.g. Becker et
  al., Dürr et al.
- mixed-criticality scheduling (Vestal; the Burns & Davis survey)
- weakly-hard / (m,k)-firm real-time (Hamdaoui & Ramanathan; Bernat, Burns & Llamosí)
- probabilistic timing analysis and pWCET (the Davis & Cucu-Grosjean survey); stochastic
  response-time analysis (e.g. Díaz et al.)
- Age-of-Information scheduling (e.g. Kadota, Modiano et al.) and Lyapunov
  drift-plus-penalty optimisation (Neely)
- imprecise and anytime computation (Liu et al.); elastic task model (Buttazzo et al.)
- frame-based / cyclic-executive scheduling; Logical Execution Time
- ROS 2 executor and processing-chain analysis (e.g. Casini et al.)

*Gap to argue:* chain analysis is mostly offline and worst-case; probabilistic analysis
is mostly offline per task; AoI scheduling optimises freshness online but has no notion
of data-flow semantics or hard criticality floors; load shedding mostly reacts. The
proposed contribution is (a) deriving drop legality and input windows from the DAG's
`latest`/`all`/`optional` semantics, (b) a readiness model whose structure (frame
prefixes, windows) is compiled and whose probabilities are learnt online, and (c)
thresholds derived from `(m, k)` and one tolerance `ε`, enforced predictively within
the legal action set.

## 11. Open questions

- **Choosing `F`, non-harmonic rates.** What to do when sensor periods aren't multiples
  of `F` (lidar's 100 ms vs. 3 × 33 ms), and whether a node can belong to frames of
  different lengths.
- **Correlation across rounds.** The derived `ρ` assumes rounds are independent, but
  overruns are bursty (scene complexity persists). A Markov-modulated demand model, or
  making the window computation conditional on the current regime, may be needed.
- **Firm frames vs. carry-over.** Aborting at frame end makes readiness simple but
  wastes nearly-finished work. Allowing carry-over brings back backlog state.
- **Censored observations and cold start.** How quickly histograms converge, how to
  treat aborted jobs, and how much to trust the prior early on.
- **Batch demand** for jobs that drain an `all` queue after deferral.
- **Action space.** Ladder levels only, or also free reorderings and per-round
  optimisation over legal skip sets (e.g. a small ILP or exhaustive search, since the
  ladder is short).
- **Multicore.** Completion is no longer monotone in a single prefix, so correlation
  between inputs returns and critical path / slack matter again.
- **Other sources of randomness.** Sensor jitter, lost samples, and interference are
  out of scope for now; execution-time variation comes first.
- **Where the plan lives.** MLIR attributes vs. a separate runtime artefact, and whether
  analyses run on `Dag` or as MLIR passes over `!rt.token` use-def chains.

## 12. Implementation roadmap

1. **Model and dialect**: criticality and `(m, k)` on nodes; `policy` and `max_age` on
   edges; system-wide `ε`, and an optional override for `F`. `rt-schema` model plus DOT
   frontend; optional attributes in IRDL with a `policies` array on `rt.task`;
   `verify_rt` checks it matches the operand count.
2. **Structural analyses (`rt-passes`)**: chains and heads → post-dominators → rate
   propagation → criticality propagation → frame model (`F`, `I`, `B`, order, windows)
   → drop cones and legality. Build on `Dag::predecessors`, `Dag::topo_order` and
   `Dag::sink`.
3. **Readiness analyses**: demand priors (profile or WCET point mass) → prefix
   convolution per level → `R⁰`, `v⁰` → derived `ρ_C` → ladder.
4. **Emit / CLI**: `rt-cli analyze <file.dot>` prints the plan. JSON export. `viz`
   colours nodes by criticality, marks droppable ones and shows the frame order.
5. **Simulator (`rt-sim`)**: discrete-event, periodic sensors, frame-based release,
   pluggable policies (baselines, reactive ladder, readiness policies A and B).
   Specified in [simulator-spec.md](simulator-spec.md), which needs updating for frame
   release and the readiness policies.
6. **Experiments**: random DAG generator with several rate mixes; heavy-tailed, bursty
   and regime-switching execution-time models.

## 13. Evaluation plan

- Unit tests per analysis against the hand-computed tables in §9.
- Snapshot of `rt-cli analyze examples/pipeline.dot`, following the existing import
  snapshot pattern.
- Property test in the simulator: for any execution-time trace, the readiness-driven
  policies never drop a `safety` job or an `all`-edge value, and never *voluntarily*
  violate `(m, k)` at contract-preserving levels.
- Calibration: predicted `R_{h_C}` vs. observed success frequency, per level and
  scenario.
- Metrics: sink data-age distribution, involuntary window-violation rate vs. `ε`,
  deadline misses per criticality class, fraction of work shed, decision overhead per
  frame.
