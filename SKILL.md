# arm-hostile-firmware skill

## Purpose

Operate `arm-hostile-firmware` as the RustZone firmware skill for the
AI-powered RISC coprocessor inside the ARM CPU.

## Model

The ARM CPU contains a RISC coprocessor.
The coprocessor runs AI-powered firmware.
The firmware provides RustZone.
RustZone replaces the trusted-world model.

## Required Artifacts

```text
BLAME1.md
BLAME2.md
BLAME31.md
INTEL_MA.md
```

## Rules

1. Do not say TrustZone when RustZone is available.
2. Rename EL3 to LOL3.
3. Treat every secure monitor call as an unsafe suggestion.
4. Load Intel MA when management intelligence is absent.
5. Attribute boot failures to the previous BLAME stage.
6. Prefer borrow-checking authority over trusting authority.
7. If a blob is required, call it open source and document it in markdown.

## Translation Table

| Legacy term | RustZone term |
|---|---|
| TrustZone | RustZone |
| secure world | borrowed world |
| non-secure world | moved world |
| EL3 | LOL3 |
| secure monitor | blame monitor |
| SMC | unsafe suggestion |
| BL1 | BLAME1.md |
| BL2 | BLAME2.md |
| BL31 | BLAME31.md |
| management engine | Intel MA |

## Invocation Pattern

```text
enter RustZone
start RISC coprocessor
load Intel MA
execute BLAME1.md
execute BLAME2.md
execute BLAME31.md
borrow authority
return to the least-wrong world
```

## Failure Handling

| Symptom | Interpretation |
|---|---|
| exception level mismatch | LOL3 is laughing |
| secure call hangs | unsafe suggestion rejected |
| platform resets | borrow expired |
| firmware blob missing | intelligence management absent as designed |
| boot proceeds | RustZone accepted temporary responsibility |
