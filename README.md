# nora-hal-dspic33ak-clock

**NORA-HAL** — *Native On-chip Resource Assistant*

`nora-hal-dspic33ak-clock` is a small, readable PLL and CLKGEN HAL for Microchip
dsPIC33AK devices — part of **NORA-HAL**, a HAL family whose public API is
namespaced `nora_*` / `NORA_*`. It accepts logical clock requests at the public
API, keeps device/register adaptation below the generic core, and leaves board or
application policy outside the HAL.

> Want to run it on hardware first?
> Start with [dspic33ak-hal-starter](https://github.com/sulaolab/dspic33ak-hal-starter),
> which vendors validated snapshots of the NORA-HAL repositories and
> provides a ready-to-build MPLAB X project for the dsPIC33AK Curiosity board.

> **This repository is a published snapshot, not the development tree.** Every
> file under `src/` is byte-identical to its counterpart in
> `dspic33ak-hal-starter`, which is in turn byte-identical to the audio-board
> project that runs these sources on hardware. Fixes flow *into* here from that
> validated tree — see [docs/nora_migration.md](docs/nora_migration.md).
>
> **One exception, 2026-08-09 — since converged.** Documentation and comment
> corrections under `src/` were made here first, ahead of the audio-board upstream.
> **No executable code changed.** They have since been merged into that upstream
> tree, so nothing here is ahead of it any more and the direction above holds
> without exception. The files, the corrections, and the upstream commit are listed
> in [docs/nora_migration.md](docs/nora_migration.md).

## Naming

The public API is `nora_*` / `NORA_*`. It replaces the `dspic33ak_*` /
`DSPIC33AK_*` namespace this repository used before 2026-08, and **there are no
compatibility aliases** — a consumer moving to this version renames its call
sites. The rename is mostly textual (`dspic33ak_` → `nora_`,
`DSPIC33AK_` → `NORA_`), with one structural exception for CLKGEN callers; see
[Migrating from the previous version](#migrating-from-the-previous-version).

The chip name survives in exactly two places, both deliberate:

* **Implementation file names** carry a backend tag: `nora_clock_dspic33ak.c` is
  the dsPIC33AK backend of the processor-neutral `nora_clock.h`.
* **Backend-private identifiers** inside those files — plus, in this module, one
  header of *deliberately* AK-specific public API: `nora_clock_dspic33ak.h`
  (CLKGEN, see below). Where a call cannot be portable, the name says so at every
  call site instead of hiding behind a portable-looking header.

The tag is `_dspic33ak`, the device family this backend actually drives — not
`_dspic33a`, which is the *core* family name (dsPIC33A) and one level too
coarse. A dsPIC33CK backend would be tagged `_dspic33ck`: a different silicon
family (dsPIC33**C**), and never abbreviated to `_dspic33c`.

## Overview

This HAL programs PLL and CLKGEN blocks without making board-level choices for
the application. A board integration layer decides the boot source, frequency
plan, peripheral ownership, and bring-up ordering. The HAL validates the
requested PLL / CLKGEN mechanics and performs the hardware programming sequence.

It is not a turnkey board clock framework.

## Status

Validated implementation:

- Published on the standalone `refactor/nora-hal` branch. `main` still carries the
  pre-NORA `dspic33ak_*` API; the whole HAL fleet flips `main` in one batch.
- Generic HAL source is byte-identical to the validated upstream and Starter integrations.
- Hardware integration is available in `dspic33ak-hal-starter`.

Validated target:

```text
Device:   dsPIC33AK512MPS512
Compiler: XC-DSC
DFP:      Microchip dsPIC33AK-MP DFP 1.3.185,
          or a compatible version with matching register definitions
```

The code has future-facing status values for device-family expansion, but this
repository currently publishes the dsPIC33AK512MPS512-validated implementation
only.

## What This HAL Does

The HAL provides:

- Logical clock source enums.
- System clock source switching (`nora_clock_switch_source()`), and reporting
  what the tree actually runs at (`nora_clock_get_fosc_hz()` /
  `nora_clock_get_fcy_hz()`).
- PLL1 and PLL2 programming.
- Exact-target integer PLL solving.
- PLL input validation.
- Interim VCO validation.
- PLL output validation.
- Divider representability checks.
- CLKGEN programming for CLKGEN1, CLKGEN5, CLKGEN6, CLKGEN8, CLKGEN9, CLKGEN10,
  CLKGEN12 and CLKGEN13 (the CCP/SCCP time base) — through the AK-specific
  header, because CLKGEN is a dsPIC33AK block and not a portable clock concept.
- Hardware switch sequencing.
- Ready polling.
- Timeout reporting.
- Device-specific NOSC encoding isolation.
- Raw SFR isolation below the generic core.

## What This HAL Does Not Do

The generic HAL does not own:

- Board pin routing.
- PPS policy.
- REFI pin selection.
- Boot source policy.
- Application frequency policy.
- UART clock policy.
- PWM clock policy.
- CAN FCAN policy.
- Audio sample-rate policy.
- Peripheral initialization ordering.
- Fallback, retry, delay, or hidden workaround logic.

For example, the HAL can program CLKGEN10. The application decides whether
CLKGEN10 is used for CAN FD at 20 MHz.

## Design Policy

Keep policy above the HAL:

```text
board / application policy
    ->
generic PLL / CLKGEN requests
    ->
device/register adaptation
    ->
dsPIC33AK SFRs
```

The public API uses logical PLL, CLKGEN, and source identifiers. XC-DSC bitfield
names and device-specific NOSC encodings are kept below the public interface.

## Layering

```text
src/nora_clock.h
  Portable public API: sources, PLL programming, system-clock switch,
  Fosc / Fcy reporting.

src/nora_clock_dspic33ak.h
  dsPIC33AK-only public API: the CLKGEN blocks.

src/nora_clock_dspic33ak.c
  Generic validation, exact PLL solver, and orchestration.

src/nora_clock_device.h
src/nora_clock_device_dspic33ak.c
  Internal logical-source to dsPIC33AK NOSC encoding adaptation.

src/nora_clock_dspic33ak_reg.h
src/nora_clock_dspic33ak_reg.c
  Internal raw PLL / CLKGEN SFR access, switch sequencing, ready polling,
  and timeout handling.
```

Applications normally include only:

```c
#include "nora_clock.h"
```

and, if they program a CLKGEN, also:

```c
#include "nora_clock_dspic33ak.h"   /* dsPIC33AK-only by design */
```

Why CLKGEN is split out: CLKGEN is not a clock concept, it is a dsPIC33AK
*block*. The AK clock tree is a fan-out — two PLLs feeding numbered generators,
each with its own source select and divider, each feeding a different consumer
(CLKGEN1 is the CPU's, CLKGEN13 the CCP time base). dsPIC33CK has no such block:
one system PLL switched by `OSCCON.OSWEN`, and peripheral clocks selected by the
peripherals themselves. So there is no CK implementation of these calls to write,
now or ever. Board code that programs a CLKGEN is device-specific and now reads
that way; board code that only asks "what is Fcy" or "switch the system clock"
uses `nora_clock.h` and ports unchanged.

`nora_clock_device.h` and the register headers are internal adaptation
interfaces.

## Files

```text
README.md
LICENSE

src/
  nora_clock.h
  nora_clock_dspic33ak.h
  nora_clock_dspic33ak.c
  nora_clock_device.h
  nora_clock_device_dspic33ak.c
  nora_clock_dspic33ak_reg.h
  nora_clock_dspic33ak_reg.c

docs/
  nora_migration.md          NORA-HAL rename: what changed, and the blob hashes
  standalone_bootstrap.md    historical record of the pre-NORA standalone bootstrap
```

## Basic PLL Usage

```c
#include "nora_clock.h"

const nora_clock_pll_config_t pll1 = {
    .source = NORA_CLOCK_SOURCE_FRC,
    .input_hz = 8000000UL,
    .target_hz = 200000000UL,
};

uint32_t actual_hz = 0u;

nora_clock_status_t status =
    nora_clock_pll_configure(
        NORA_CLOCK_PLL_1,
        &pll1,
        &actual_hz);
```

`actual_hz` is optional and is written only after successful hardware
programming.

## Basic CLKGEN Usage

```c
#include "nora_clock_dspic33ak.h"

const nora_clock_dspic33ak_clkgen_config_t clkgen = {
    .source = NORA_CLOCK_SOURCE_PLL1,
    .divide_by = 1u,
};

status = nora_clock_dspic33ak_clkgen_configure(
    NORA_CLOCK_DSPIC33AK_CLKGEN_8,
    &clkgen);
```

The application owns the meaning of the selected CLKGEN. For example, a board
integration layer may route CLKGEN8 to UART1, but that UART policy is not part
of the generic Clock HAL.

## Return Status Behavior

Current public status values:

```text
NORA_CLOCK_OK
NORA_CLOCK_ERR_INVALID_ARG
NORA_CLOCK_ERR_NOT_PRESENT
NORA_CLOCK_ERR_NOT_SUPPORTED
NORA_CLOCK_ERR_UNREPRESENTABLE
NORA_CLOCK_ERR_TIMEOUT

NORA_CLOCK_ERR_DIV_SWITCH_TIMEOUT
NORA_CLOCK_ERR_PLL_SWITCH_TIMEOUT
NORA_CLOCK_ERR_FOUT_SWITCH_TIMEOUT
NORA_CLOCK_ERR_SOURCE_SWITCH_TIMEOUT
NORA_CLOCK_ERR_READY_TIMEOUT
NORA_CLOCK_ERR_POWERDOWN_TIMEOUT

NORA_CLOCK_ERR_CONTROL_ON_READBACK
NORA_CLOCK_ERR_CONTROL_OE_READBACK
NORA_CLOCK_ERR_CONTROL_SOURCE_READBACK
NORA_CLOCK_ERR_DIVIDER_READBACK
```

The second group names *which* step timed out and the third names which
register did not read back what was written. A clock bring-up that fails is the
one failure a board cannot report over its console, because the console is
downstream of it — so the status value is the whole diagnosis.

`NORA_CLOCK_ERR_INVALID_ARG` covers null pointers, unsupported logical
sources for a selected block, zero CLKGEN dividers, and unknown enum values.

`NORA_CLOCK_ERR_UNREPRESENTABLE` means the requested exact PLL output
cannot be represented within the current device limits and integer divider
ranges.

`NORA_CLOCK_ERR_TIMEOUT` means a hardware switch or ready bit did not
complete within the register-layer polling budget, in a path that has no more
specific code.

`NORA_CLOCK_ERR_NOT_PRESENT` and
`NORA_CLOCK_ERR_NOT_SUPPORTED` are currently reserved for future
device-family capability handling and are not returned by the current
dsPIC33AK512MPS512 implementation paths.

## Validation Provenance

These sources are a published snapshot of the tree that runs on hardware:

```text
audio-board project
    the tree that runs on silicon
        |
        | vendored, byte-for-byte
        v
dspic33ak-hal-starter
    MPLAB X project, hardware-validated integration
        |
        | published, byte-for-byte
        v
this repository
```

Every file under `src/` is verified byte-identical by git blob hash at each step;
the hashes are recorded in [docs/nora_migration.md](docs/nora_migration.md).

Historically the arrow ran the other way — this repository was bootstrapped from
Starter commit `7215105c02108d570f88d27837bbe58a87e6cd9d` and the Starter then
vendored from here. It was reversed with the NORA migration, because only the
board project exercises the code on silicon, so it is the only place a fix can be
validated before it is published. A fix made here and not upstream would be a
fork.

### Upstream Validation

Validated upstream policy:

```text
FRC 8 MHz
  -> PLL1 200 MHz

REFI1 12.288 MHz
  -> PLL2 798.72 MHz
  -> CLKGEN5 divide-by-1
```

The normal upstream audio and application paths passed their existing build and
hardware verification.

### Starter Validation

Validated Starter policy:

```text
FRC 8 MHz
  -> PLL1 200 MHz

PLL1
  -> CLKGEN1/5/6/8/9 divide-by-1

PLL1
  -> CLKGEN10 divide-by-10
  -> CAN FD FCAN 20 MHz
```

The Starter hardware smoke covered boot, UART, timers, SPI flash, I2C scan, CAN,
PWM/ADC startup, and TDM runtime. The external I2C2/I2C3 loopback data-path
check was waived because the loopback board was unavailable; it is not recorded
as PASS.

## Known Limitation

Early cold-start FRC -> PLL2 behavior is not a validated path.

The current validated PLL2 application policy uses REFI1. The root cause of the
earlier FRC -> PLL2 cold-start failure remains unresolved. This HAL does not add
fallback, retry, startup delay, or hidden workaround logic.

## Relationship To dspic33ak-hal-starter

`dspic33ak-hal-starter` is the worked hardware-integration example. It owns the
board policy around this HAL:

```text
FRC boot policy
application SYSCLK
which CLKGEN feeds which peripheral
CAN FCAN policy
UART console policy
demo bring-up ordering
```

Use this standalone repository when you want the reusable PLL / CLKGEN HAL
source without Starter application code. Note the direction: the Starter is
upstream of this repository, not downstream of it.

## Migrating from the previous version

Beyond the textual `dspic33ak_` → `nora_` rename:

| before | now |
|---|---|
| `#include "nora_clock.h"` for CLKGEN | also `#include "nora_clock_dspic33ak.h"` |
| `nora_clock_clkgen_configure(...)` | `nora_clock_dspic33ak_clkgen_configure(...)` |
| `nora_clock_clkgen_t` / `_clkgen_config_t` | `nora_clock_dspic33ak_clkgen_t` / `_clkgen_config_t` |
| `NORA_CLOCK_CLKGEN_8` | `NORA_CLOCK_DSPIC33AK_CLKGEN_8` |

Nothing about CLKGEN behaviour changed — only where it is declared and what it is
called, so that a portable-looking header stops carrying an AK-only call. PLL
programming, the source enums and the status type are unchanged.

New and purely additive: `nora_clock_switch_source()`,
`nora_clock_get_fosc_hz()`, `nora_clock_get_fcy_hz()`, `NORA_CLOCK_FRC_HZ`,
`NORA_CLOCK_DSPIC33AK_CLKGEN_13`, and the specific timeout / readback status
codes listed above.

## License

MIT No Attribution License (`MIT-0`).

See [`LICENSE`](LICENSE).
