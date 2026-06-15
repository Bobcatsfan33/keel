# KEEL determinism contract

> **Status: v1 (documentation).** This file is the written contract. M1 ("Determinism
> You Can Trust") makes it airtight in code — a CI lint gate that blocks any
> nondeterminism source bypassing an L1 port, an effect ledger for side-effect-once,
> streaming determinism, and a conformance suite that replays a corpus byte-identically.
> Until those land, treat anything marked **partial** or **not yet** as not guaranteed.

## What "deterministic replay" means here

A *recorded run* is its append-only event log. **Replay** re-drives the executor while
feeding every nondeterministic value back from the log through L1 *replay ports*, so
the run reproduces. The guarantee is about the **final result and the event sequence**
of an executor-driven run — not wall-clock timing, not live stream pacing.

`keel replay <run_id>` performs a recorded replay and asserts byte-identity; a
divergence is reported, never silently re-executed live.

## Nondeterminism sources and their current guarantee

| Source | L1 port | Live | Replay | Guarantee today |
|--------|---------|------|--------|-----------------|
| Wall-clock time | `Clock.now()` | `SystemClock` | `ReplayClock` (recorded timestamps) | **Guaranteed** — `now()` returns the recorded value in order |
| Monotonic time | `Clock.monotonic()` | `SystemClock` | frozen counter | **By design not persisted** — used only for local scheduling/budget wall-clock, never folded into state |
| Identifiers | `IdGen.new()` | `UlidIdGen` | `ReplayIdGen` (recorded ids) | **Guaranteed** — every event id is replayed in order |
| Randomness | `Rng` | `SeededRng(seed)` | `SeededRng(0)` | **Partial** — replay uses a fixed seed and core handlers don't draw from `rng`; the seed is not yet recorded. Don't rely on `ctx.rng` for replayable decisions until M1. |
| Model calls | `ModelPort` | provider over httpx | `RecordedModelPort` (recorded responses) | **Guaranteed for executor-driven runs** — recorded `llm.response` text/tokens are fed back in call order; an extra/missing call is reported as divergence |
| Tool calls | tool gateway | in-proc / sandbox | — | **Partial** — tool *outputs* are recorded as `tool.response`, but recorded replay does not yet feed them back (M1 adds a recorded tool gateway + the effect ledger) |
| Streaming | `ModelPort.stream()` | provider stream | — | **Not yet** — streamed output is not recorded as an ordered chunk sequence; only non-streaming `complete()` is on the deterministic path (M1) |
| Environment reads | — | direct `os.environ` | — | **Not ported** — a handler reading env directly is invisible to replay (the M1 lint gate forbids new direct reads) |
| Filesystem | `BlobStore` (payloads) | `FileBlobStore` | content-addressed | Payloads are content-addressed and stable; arbitrary handler filesystem reads are **not ported** |
| Network | `ModelPort` / tool gateway | httpx | — | Model/tool network is mediated; arbitrary handler network is **not ported** (the sandbox blocks undeclared tool network; M1 lint forbids new unwrapped network in handlers) |

## Known limits (today)

- **Externally-appended events.** A human gate's `gate.approved`/`gate.rejected` is
  appended outside the executor. Recorded replay reproduces the executor's events; the
  external decisions are a documented extension and are re-injected, not re-derived.
- **Tool-containing graphs.** Recorded replay currently re-drives model nodes from the
  log; tool nodes are not yet replayed from recorded outputs (M1).
- **Parallel frontier ordering.** Independent frontier nodes run concurrently via
  `asyncio.gather`; event *interleaving* across independent branches is a function of
  the recorded sequence and is reproduced from it, not re-raced.

## The port discipline (how it's enforced)

Higher layers depend only on the L1 `Protocol`s (`Clock`, `IdGen`, `Rng`, `BlobStore`,
`ModelPort`) — never on a concrete clock, RNG, or network call. The executor injects a
live implementation at run construction and a replay implementation at replay
construction. `import-linter` already forbids upward imports; the **M1 nondeterminism
lint gate** adds an AST check that fails CI when a handler introduces a direct
`time.time()`, `datetime.now()`, `uuid4()`, `random.*`, or unwrapped socket/HTTP call
instead of going through a port.

## Versioning this contract

When a guarantee changes (e.g. tool replay moves from *partial* to *guaranteed* in
M1), this table is updated in the same PR that lands the enforcing test, and the README
claim is promoted only then. The event envelope and its versioning are documented
separately in [`EVENT-SCHEMA.md`](EVENT-SCHEMA.md) (M2).
