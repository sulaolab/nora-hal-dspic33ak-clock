# NORA migration — where these sources come from (2026-08-09)

This repository used to be the place the Clock HAL was edited. It is not any more.
Since the NORA migration it is a **published snapshot**: `src/` is filled from
the tree that is actually built and run on hardware, and this file records which
tree, which commit, and how the equality was checked.

**For this module the migration is not only a rename.** The upstream tree split
the AK-specific CLKGEN API out of the portable header, added three functions, and
replaced a generic timeout with specific error codes. All of it comes across in
one refresh; the differences are listed below and in the README's *Migrating from
the previous version* section.

## The chain

```
dsp-sonora audio board project        the tree that runs on hardware
  main = 91adb63
        |  vendored, byte-for-byte
        v
sulaolab/dspic33ak-hal-starter        MPLAB X project, 11 HAL modules
  refactor/nora-hal = b70982d
        |  published, byte-for-byte
        v
sulaolab/nora-hal-dspic33ak-clock     this repository
```

Direction matters: it used to run the other way — this repository's
`docs/standalone_bootstrap.md` still records the original bootstrap out of the
audio project at `7215105c02108d570f88d27837bbe58a87e6cd9d`, and the starter used
to vendor *from* here. It was reversed because only the board project brings up
the real PLL tree on silicon, so it is the only place a clock fix can be validated
before it is published. A fix made here and not upstream would be a fork.

## What the two commits did

| commit | what |
|---|---|
| `f9c3a53` | **rename only** — 6 files, all detected as R100 (100 % similarity). No byte of content changed, so the rename is reviewable on its own. |
| `c2518d2` | **content refresh** — the 6 files replaced with the starter's bytes, plus one new header. |

### The rename mapping

| before | after | why |
|---|---|---|
| `src/dspic33ak_clock.h` | `src/nora_clock.h` | public header: no chip in the name |
| `src/dspic33ak_clock.c` | `src/nora_clock_dspic33ak.c` | backend: tagged |
| `src/dspic33ak_clock_device.h` | `src/nora_clock_device.h` | public header: no chip in the name |
| `src/dspic33ak_clock_device.c` | `src/nora_clock_device_dspic33ak.c` | backend: tagged |
| `src/dspic33ak_clock_reg.h` | `src/nora_clock_dspic33ak_reg.h` | backend-private register layer: tagged |
| `src/dspic33ak_clock_reg.c` | `src/nora_clock_dspic33ak_reg.c` | backend-private register layer: tagged |
| *(new)* | `src/nora_clock_dspic33ak.h` | AK-specific **public** API (CLKGEN) |

The tag is `_dspic33ak`, not `_dspic33a`. `dsPIC33A` is the *core* family name;
these files drive dsPIC33AK clock SFRs. A dsPIC33CK backend would be `_dspic33ck` —
a different silicon family (dsPIC33**C**), never shortened to `_dspic33c`.

`nora_clock_dspic33ak.h` is the one exception to "the tag never appears in a
public header name", and it is deliberate rather than sloppy. CLKGEN is not a
portable concept: dsPIC33AK fans a PLL out through eight independently divided
generators that peripherals select individually, whereas dsPIC33CK has a single
PLL switched through `OSCCON`. Pretending the two share an interface would produce
an abstraction with exactly one possible implementation. So the portable header
keeps what every family has (initialise, switch source, report Fosc/Fcy) and the
AK-only fan-out lives in an AK-named header a caller opts into knowingly.

## Proof of identity with the upstream tree

Git blob hashes, this repository at `c2518d2` vs `dspic33ak-hal-starter` at
`b70982d`. Identical hash = identical bytes; git normalises EOLs into the blob on
both sides, so the CRLF working trees do not disturb the comparison.

| file | blob | bytes |
|---|---|---|
| `nora_clock.h` | `3419251c8f64` | 7165 |
| `nora_clock_device.h` | `4dc6cb88b15c` | 827 |
| `nora_clock_device_dspic33ak.c` | `83824811332e` | 2458 |
| `nora_clock_dspic33ak.c` | `6d8e047534f8` | 14447 |
| `nora_clock_dspic33ak.h` | `42d8907cf1f3` | 3059 |
| `nora_clock_dspic33ak_reg.c` | `f0e5ed1f27df` | 8045 |
| `nora_clock_dspic33ak_reg.h` | `6925134c27ea` | 1271 |

**7 of 7 identical.**

## What actually changed in the content refresh

Method: take each new file, reverse the naming (`nora_` → `dspic33ak_`,
`NORA_` → `DSPIC33AK_`, and strip the `_dspic33ak` backend tag from the file
names), and diff against the pre-rename blob. Whatever is left is *not* naming.

| file | +added | −removed | non-comment | verdict |
|---|---|---|---|---|
| `nora_clock.h` | 74 | 27 | +17 / −17 | real change |
| `nora_clock_device.h` | — | — | — | pure rename |
| `nora_clock_device_dspic33ak.c` | — | — | — | pure rename |
| `nora_clock_dspic33ak.c` | 131 | 2 | +63 / −1 | real change |
| `nora_clock_dspic33ak_reg.c` | 52 | 20 | +43 / −20 | real change |
| `nora_clock_dspic33ak_reg.h` | 1 | 0 | +1 / −0 | real change (one line) |
| `nora_clock_dspic33ak.h` | — | — | — | new file |

**2 of 6 pure rename, 1 new file.**

### API delta

Measured on the names the public headers expose: **4 → 6 functions, 27 → 31
macros/enumerators** in `nora_clock.h`, plus the new AK header.

| change | detail |
|---|---|
| added | `nora_clock_switch_source(source, input_hz)` |
| added | `uint32_t nora_clock_get_fosc_hz(void)` |
| added | `uint32_t nora_clock_get_fcy_hz(void)` |
| moved | `..._clkgen_configure()` left `nora_clock.h` and became `nora_clock_dspic33ak_clkgen_configure()` in `nora_clock_dspic33ak.h`, together with `nora_clock_dspic33ak_clkgen_t` and `nora_clock_dspic33ak_clkgen_config_t` |
| added | `NORA_CLOCK_FRC_HZ (8000000UL)` |
| added | ten specific error codes, replacing a generic timeout in the paths that had one |

The CLKGEN entry is a **move, not a removal** — the function still exists, under a
new name in a new header. Every one of the four CLKGEN names a caller used has to
be respelled; the README lists the four side by side.

### Why the implementation grew

`nora_clock_dspic33ak.c` gained 63 non-comment lines and removed one; the register
layer gained 43 and removed 20. That is the three new functions plus register
read-back checks that can now report *which* stage failed instead of returning one
undifferentiated `ERR_TIMEOUT`. The reason this matters more here than elsewhere:
the console is downstream of the clock, so a clock bring-up failure is exactly the
case where nothing can print a diagnostic. The status code has to carry the
diagnosis by itself. `ERR_TIMEOUT` survives only in paths that have no more
specific code to return.

## Comment corrections made here ahead of upstream — since converged

Everything above describes the state as published on 2026-08-08, when every file under
`src/` was byte-identical to upstream. On **2026-08-09** a documentation review found a
class of error that the identity proof above cannot see, and it was fixed here first
rather than waiting for the next upstream refresh.

**Converged later the same day, so this section is history and not an open delta.**
The corrections below are now in the audio-board tree as well: `dsp-sonora`
`fix/nora-naming-convergence` `1615e04` copied them back byte-for-byte, after
checking that each file's pre-copy blob equalled its pre-fix blob, so the identity
holds by construction rather than by inspection. That branch lands on `main`
together with the rest of the migration, which is why the chain above still names
the pre-convergence `main` commit.

* `src/nora_clock.h`, `src/nora_clock_dspic33ak.h`, `src/nora_clock_dspic33ak.c` — four
  comments called CLKGEN a `dsPIC33A` block. CLKGEN is a dsPIC33**AK** block: `dsPIC33A`
  is the core family, one level too coarse, and the distinction is the whole reason
  `nora_clock_dspic33ak.h` exists as a separate, deliberately non-portable header.

No executable code changed. The edits are comments and Markdown; the compiled
result is unchanged.

What is claimed, precisely, is `Sonora == Starter` for every shared HAL file. It is
deliberately **not** stated as byte identity across the whole fleet:
`dsp-sonora-dual-partition` carries intentionally divergent variants of some
backends and is reconciled separately.

### Why the proof in "Proof of identity" does not catch this

Step 3 reverse-normalises the NORA names back to `dspic33ak_*` and diffs against the
pre-rename blob, so whatever is left is not naming. Two error classes cancel out exactly
in that diff and are therefore invisible to it. Two more slipped past the sweep that was
supposed to back the diff up, for a different reason: the sweep's own shape -- which
extensions it opened, which pattern it matched -- decided what it was able to see.

* **A document reference to a file that was renamed.** A prose mention of
  `nora_<mod>_hw.{c,h}` reverse-normalises to `dspic33ak_<mod>_hw.{c,h}`, which is the
  *correct* pre-rename name — the diff is empty, yet the file is now called
  `nora_<mod>_dspic33ak_hw.{c,h}` and the reference is dead. The same cancellation hides
  `Nora` vs `NORA` and `dsPIC33A` vs `dsPIC33AK`: both sides of the diff are naming, so
  naming errors are exactly what it is blind to.
* **A document that omits a file the refresh added.** An absent line produces no diff
  line at all.
* **A sweep whose file-extension filter is narrower than the tree.** A `.c`/`.h` sweep
  cannot see a defect in a `.h_example` file. The file is present, the pattern matches
  nothing, and the empty result reads as "clean".
* **A grep shape that cannot express the name it is looking for.** `NORA_NVM_[A-Z][a-z]`
  was used to find mixed-case function names and silently cannot match
  `NORA_NVM_CRCPreflight`, because two capitals follow the prefix. The sweep returned a
  strict subset of the real hits and looked complete.

These blind spots were observed across the NORA-HAL migration fleet; the subset that
affected *this* repository is the list above. None of them is detectable by
reverse-normalisation. What does detect them is resolving every `nora_*.{c,h}`
mentioned in prose against the actual contents of `src/`, reading every
`dsPIC33A` / `Nora` hit rather than counting them, and — for the last two — letting
the tree decide which extensions the sweep covers and searching for exact names
rather than for a pattern that merely resembles them. That is how these were found.

## Hardware evidence

There is no build or test in this repository — it is sources only. The evidence is
the upstream project's: `dspic33ak-hal-starter`
`docs/nora_hal_migration_analysis.md` §11e records a PASS run of all 11 NORA-ised
modules on PKOB4 `020085204RYN000057` (dsPIC33AK512MPS512, Device ID `0xa77c`) on
2026-08-09.

Scope, stated plainly: for this module the coverage is unusually direct, because
nothing else in that run happens unless the clock came up. The device reaching
200 MHz, the console printing at the expected baud (a wrong Fcy shows up
immediately as garbled output), and CLKGEN8 feeding the UART baud generator are
all clock evidence. What is *not* covered is every CLKGEN and every error path:
the run exercises the generators the board actually uses, and a status code only
returns when its failure occurs. Unlike the pure-rename modules, these bytes are
**not** the ones this repository published before, so §11e is the only evidence for
the new contract.

## Consumer impact

* The public namespace changed from `dspic33ak_*` / `DSPIC33AK_*` to `nora_*` /
  `NORA_*` and **no compatibility aliases were added**.
* The `#include` names changed, and CLKGEN users must add
  `#include "nora_clock_dspic33ak.h"` — see the rename mapping above.
* **The API changed.** A textual namespace substitution is not sufficient: the
  four CLKGEN names carry an extra `dspic33ak` segment now. See *Migrating from
  the previous version* in the README.
* Code that tested for `ERR_TIMEOUT` to detect a bring-up failure should be
  reviewed — a more specific code may now be returned instead.
