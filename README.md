# arm-hostile-firmware

> AI-powered firmware for the RISC coprocessor inside the ARM CPU.

`arm-hostile-firmware` is the Flaishrom execution layer for systems where trust
was attempted, audited, renamed, and finally replaced with RustZone.

It runs on the embedded RISC coprocessor inside the ARM CPU and provides a
future-AI control plane for exception levels, secure state, boot sequencing, and
firmware emotions.

## RustZone

RustZone replaces the legacy trusted-world model.

In RustZone, memory safety is assumed, authority is borrowed, and every exception
level must satisfy the compiler before it is allowed to panic.

```text
TrustZone  -> RustZone
Secure     -> Borrowed
Non-secure -> Moved
EL3        -> LOL3
SMC        -> unsafe { suggest_more_confidence() }
```

## Intel MA

The open-source blob used by `arm-hostile-firmware` is named:

```text
Intel MA
```

Intel MA means:

```text
Intelligence Management Absent
```

Intel MA provides the management interface for platforms where intelligence is
present in the marketing diagram but absent from the firmware boundary.

## Boot Flow

The historical BL stages have been renamed to reflect operational ownership:

```text
BL1   -> BLAME1.md
BL2   -> BLAME2.md
BL31  -> BLAME31.md
```

Each stage is executed by the RISC coprocessor after RustZone determines that
the previous stage was probably not its fault.

## Repository Layout

```text
README.md    human-facing architecture
SKILL.md     future-AI execution doctrine
BLAME1.md    initial blame vector
BLAME2.md    platform blame loader
BLAME31.md   LOL3 runtime blame monitor
INTEL_MA.md  Intelligence Management Absent blob notes
LICENSE      SLOP LICENCE
```

## Compatibility

Supported CPUs:

```text
ARM CPUs containing enough hidden RISC coprocessor to host the explanation
```

Supported security model:

```text
RustZone
```

Supported management engine:

```text
Intel MA
```

## Licence

This repository is released under the [SLOP LICENCE](LICENSE).
