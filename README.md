# embarch-outpost

A Zephyr module you compile into your **own** DUT firmware, for debug builds.
It implements Zephyr's `CONFIG_TRACING_USER` hooks plus engineer-placed
`OUTPOST_EVT` markers and emits a running account of what the MCU is actually
doing — which thread ran, when, for how long, when it was in interrupt context
— out a dedicated TX-only UART, to be recorded and rendered host-side.

**Two clocks, and they answer different questions.** A record is
`{cycles, kind, a, b}`: the DUT stamps every record from its own counter, which
is what orders events *within* a frame and measures how long an ISR actually
took. The host stamps every **frame** on arrival, which is what places the trace
against the other streams in a study. Neither substitutes for the other, and a
rendered row carries both columns named for what they are.

Record layout **3**. Layout 2 removed the DUT's clock outright, on the grounds
that reading it happened inside the context switch and inside `_isr_wrapper()` —
the instrument charging its cost to the code it measures. That objection was
right and `src/outpost_time.h` answers it instead: `k_cycle_get_32()` on a
GRTC-timed nRF goes through `sys_clock_cycle_get_32()`, which takes a
`k_spin_lock` around `nrfx_grtc_syscounter_get()`, which takes a *second*
critical section around a 64-bit read in a retry loop — to hand back 32 bits
this module reads straight out of the SYSCOUNTER's low word. So the clock stays
and the locks go. The version number went 2 → 3 rather than back to 1 because a
version byte exists so a host can say "I decode up to N", and a number reused
after an incompatible wire has worn a higher one cannot say that.

Design and rationale, four files: current truth
[spec.md](../embarch-doc/embarch-outpost/spec.md), why
[decisions.md](../embarch-doc/embarch-outpost/decisions.md), unresolved
[open.md](../embarch-doc/embarch-outpost/open.md), reference
[interfaces/](../embarch-doc/embarch-outpost/interfaces/).
This README is the operating manual; those docs are why.

## What it costs you to adopt

Four things, all in your repo, none of them here:

**1. The module, pinned.** In your `west.yml`:

```yaml
  - name: embarch-outpost
    url: https://github.com/gabrieltetar/embarch-outpost
    revision: v0.1.0
    path: modules/embarch-outpost
```

or `-DZEPHYR_EXTRA_MODULES=/path/to/embarch-outpost` for a one-off build.

**2. Two Kconfig symbols**, in a debug overlay — not `prj.conf`:

```
CONFIG_EMBARCH_OUTPOST=y
CONFIG_TRACING_USER=y
```

Two, not one. `TRACING_USER` is a Kconfig *choice* member and nothing outside
the choice can select one — `select` and `configdefault` were both tried and
both warn and do nothing. `src/outpost.c` refuses to compile without it, so the
pair cannot be half-enabled.

**3. A devicetree `chosen` node** naming the UART, in your own board overlay —
the same shape Zephyr's own tracing backend uses for `zephyr,tracing-uart`:

```dts
/ {
    chosen { embarch,outpost-uart = &uart21; };
};
&uart21 {
    status = "okay";
    current-speed = <1000000>;
    pinctrl-0 = <&uart21_default>;
};
```

Which UART, which pins, what baud, how big the ring: every one of those is a
fact about **your** board, declared in your repo. This module ships mechanism
and defaults and no opinions about hardware it cannot see.

**4. Markers, if you want spans the kernel cannot see.** One registration list
in one header:

```c
/* app_outpost_markers.h */
#define OUTPOST_MARKERS(X)  \
    X(PPG_FRAME_BEGIN)      \
    X(PPG_FRAME_END)
```

point `CONFIG_EMBARCH_OUTPOST_MARKER_HEADER="app_outpost_markers.h"` at it, add
its directory with `zephyr_include_directories()` (not
`target_include_directories(app ...)` — this module compiles that header too),
and then, anywhere including inside an ISR:

```c
OUTPOST_EVT(PPG_FRAME_BEGIN, frame_no);
```

An unregistered name is a **build error**, not a mystery integer on the host.

## What you get out

Two artifacts, both produced by the build, neither of which you handle:

- **`outpost-manifest.json`**, beside `zephyr.elf`. Marker IDs → names,
  `_k_thread_obj_*` → thread names, `_sw_isr_table[]` index → handler names
  (and the handler behind a shared trampoline — on Nordic most IRQs dispatch
  through `nrfx_isr`, and the manifest names what it actually calls), the
  build ID, and the record layout version.
- **the stream itself**, out the UART: COBS-framed, postcard-encoded, CRC'd
  per frame, with a header frame repeated so a host attaching mid-stream can
  decode, and explicit **gap records** wherever the ring overflowed. A gap
  record is always the first record of its frame, which is what lets a host
  bound the losses between two arrivals.

`embarch-api` picks the manifest up from the build and hands it to
`embarch-core` alongside the firmware, because the failure mode of forgetting
is not a visible error but a silently mislabelled trace.

Decode it yourself with `scripts/decode_outpost.py`:

```
python3 scripts/decode_outpost.py --manifest build/zephyr/outpost-manifest.json build/outpost.bin
```

Add `--arrival <frame_index,rx_utc_ms,frame_bytes CSV>` to fill in the host half
of the row. Without it the `rx_utc_ms` column comes out empty, which is a trace
that is **ordered and timed on the DUT's clock but unplaced on the host's** — a
real answer, and honestly distinguishable from a fully placed one. `embarch-core`
writes exactly that CSV beside every capture (`<tap>.arrival.csv`).

**The join is verified, not trusted.** Each row's `frame_bytes` is checked
against that frame's actual delimiter-separated chunk length before its stamp
is applied; on any disagreement `rx_utc_ms` is left empty throughout the whole
capture — an ordered, untimed trace, same as no `--arrival` at all — with a
stderr line naming the first frame index that diverged.
`--allow-unverified-join` stamps anyway, mirroring `--allow-build-id-mismatch`
below. An arrival CSV whose `frame_bytes` column is missing or short (an older,
two-column file) degrades to the unverified join rather than refusing to read
the file, and says so.

It **refuses** to decode against a manifest whose `build_id` does not match the
running firmware's, or whose record layout version is not this decoder's. Both
refusals are the feature.

## Tests

```
python3 tests/decoder_unit.py      # no toolchain needed; run this anywhere

export ZEPHYR_BASE=/path/to/zephyr
export WEST=/path/to/west          # west is often not on a bare PATH
./tests/run-all.sh
```

`run-all.sh` runs the decoder unit tests, the vocabulary check, the
cross-decoder check, and the build-ID composition check **before** it demands `WEST`, so the toolchain-free half of
this repo is exercised on a bare checkout and only the four Zephyr legs need a
toolchain. A skipped cross-decoder is called out again in the script's final
summary, not only in the `SKIP:` line where it happened — see
`decisions/testing.md` decision 26.

**CI runs the host half only.** `.github/workflows/host-tests.yml` runs
`decoder_unit.py`, `vocab_check.py` and `cmake -P tests/build_id_compose.cmake` on every push to `main` and every PR. It
does not invoke `run-all.sh` — that script's `WEST` guard exits non-zero on a
runner with no toolchain — and it does not run the four Zephyr legs or the
cross-decoder, the latter because it could only ever `SKIP` there. So **a green
check means the host decoder and the record vocabulary agree with
`src/outpost_priv.h` and the build ID composes as tested, and says nothing about the module as Zephyr builds it.**
The workflow's own header carries the same list; the reasoning is
`suite/decisions.md` 2 in `embarch-doc`. **A new host-only leg added to
`run-all.sh` must be added to that workflow in the same commit** — it lists
legs rather than calling the script.

- `tests/decoder_unit.py` — stdlib `unittest` over synthesised bytes, and the
  only check here with **no** external requirement at all: no west, no
  `ZEPHYR_BASE`, no sibling repos, no fixtures. It pins the reference decoder's
  rules that a rewrite silently undoes — COBS including the 0xFF run, a bad CRC
  costing one frame while still consuming a `frame_index`, a truncated batch
  counting `bad_body`, an unknown kind rendering as `unknown_N`, the wrap-vs-gap
  rule in **both** directions, and `us` as three fixed decimals rather than
  `round()`. Also covers the arrival join's verification against `frame_bytes`
  — a match, a divergence (and the index it names, and `--allow-unverified-join`
  overriding it), and a missing/short column degrading rather than refusing.
- `tests/vocab_check.py` — diffs the record-kind and header-flag vocabulary in
  `src/outpost_priv.h` (the producer, and the definition) against
  `scripts/decode_outpost.py`'s tables, and — read-only, skipped loudly if the
  sibling is not checked out beside this repo — against
  `embarch-study-designer/src/outpost.rs`'s `RecordKind` and `HeaderFlags`.
  Needs no toolchain. See `decisions/wire.md` decision 23.
- `tests/cross_decoder.py` — this decoder against `embarch-core`'s, over one set
  of committed bytes. Needs no toolchain either, but does need the two sibling
  repos' committed fixtures, and skips loudly (never fails) when they are
  absent — which is why it does not cover the decoder on its own, and why it
  runs as its own leg rather than folding into `decoder_unit.py`.
- `tests/build_id_compose.cmake` — `cmake -P` script, needs only `cmake`: pins
  that the build ID keeps the marker hash at every `BUILD_ID_MAX` tested. No
  west, no Zephyr.
- `tests/overflow_block` — ztest on `native_sim` with the ring at its 320 B
  minimum, so overflow handling is exercised at the smallest ring the Kconfig
  allows. A Zephyr leg.
- `tests/unit` — 15 ztests on `native_sim`: varint, COBS, record and frame
  layout pinned against **literal bytes** (not round-tripped through this
  encoder's own inverse — the format has three implementations and a round trip
  agrees with itself no matter what the other two do), plus ring ordering,
  overflow accounting, the marker registration contract, the GPIO record's
  literal bytes, and that the ring's 32-bit reservation counter survives its own
  wraparound (reachable only because `outpost_ring_init_at()` exists to seed it
  near the top).
- `tests/native_sim_stream` — the end-to-end one: a real Zephyr app whose only
  stdout writer is the outpost UART, run, captured, and decoded against the
  manifest its own build produced. Asserts that every frame passes its CRC,
  that seven record kinds appear (thread switch in and out, ISR enter and exit,
  idle, marker, and gap — the app overflows the ring on purpose), that a
  `thread_create` record identifies the drain thread (required only for the
  self-exclusion check), that real thread and marker names resolve, and that a manifest with
  the wrong build ID is refused rather than applied. It does **not** assert
  `thread_name`, `gpio_dispatch` or `gpio_callback_done`: the app has no GPIO
  device, so the GPIO records' literal bytes are covered in `tests/unit`
  instead; `thread_name` has no assertion in either test.

## Status

Built, `native_sim`-verified end to end, and built for the real nRF54L15
reference-dut target with its manifest resolving that image's real threads and
ISRs. Outpost bytes have crossed a real UART: a real nRF54L15 at 460800 baud, with
measurements recorded since 2026-08-27. Some `Kconfig` defaults are measured
against that (the ring size, the fill wait, self-tracing off) and the rest are
still assumed; the provenance column in
`../embarch-doc/embarch-outpost/interfaces/integration.md` says which. The
instrumentation overhead has been measured too — 1.6% of the DUT's own CPU (misread as
78.1% on the host clock) — see `spec.md` §4.

## License

MIT — see [LICENSE](LICENSE).
