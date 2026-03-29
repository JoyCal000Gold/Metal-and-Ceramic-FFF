# joy-k1c-macros

Custom Klipper macro suite for the **Creality K1C**, optimized for printing high-metal-content filaments such as [Virtual Foundry Filamet](https://thevirtualfoundry.com). Addresses metal particle settling, dwell-time clogging, and calibration sequencing issues specific to this filament class on this platform.

---

## Requirements

- Creality K1C
- Rooted firmware with [Guilouz Helper-Script](https://github.com/Guilouz/Creality-Helper-Script) community build
- Fluidd web interface
- OrcaSlicer (or any slicer with exclude_object support)
- MobaXterm or any SSH client (Route B only)

---

## Macros

| Macro | Description |
|---|---|
| `JOY_ESTEP_CALIBRATION` | Print instructions, no movement |
| `JOY_ESTEP_CALIBRATION READY=1` | Run full e-step calibration sequence |
| `JOY_LINE_WIDTH_TEST` | Print 3 test lines, measure with calipers |
| `JOY_LINE_PURGE` | Run two-line purge manually |
| `JOY_Z_OFFSET_START` | Full paper test + 9x9 bed mesh |
| `JOY_Z_OFFSET_REDO` | Clear session adjustments, redo paper test |
| `JOY_UNINSTALL` | Clear key runtime state, print uninstall checklist |

All macros appear in the Fluidd macro panel after installation.

---

## Installation

Choose one route. Do not mix steps from both.

- **Route A** — Fluidd browser editor. No extra software required.
- **Route B** — MobaXterm SSH terminal. Recommended if installing from this GitHub repository, because a single `wget` command pulls the file directly onto the printer without copy-pasting.

Both routes end at [Shared Steps](#shared-steps).

---

### Route A — Fluidd Browser Editor

**A1. Create `joy_macros.cfg`**

In Fluidd, click the **Configuration** tab in the left sidebar. A file list appears. Look for a **New File** button at the top of the file list panel (exact label varies by Fluidd version). Name the file `joy_macros.cfg`. Paste the entire contents of [`joy_macros.cfg`](joy_macros.cfg) into the editor. Click **Save**. Confirm the file appears in the file list before continuing.

**A2. Add the include line to `printer.cfg`**

In the Fluidd Configuration file list, click `printer.cfg`. Find the block of `[include]` lines near the top. Add this line **after all other `[include]` lines**:

```
[include joy_macros.cfg]
```

Click **Save**.

> **Important:** This line must be last in the include block. `joy_macros.cfg` uses `rename_existing` which requires KAMP and Helper-Script to already be loaded. If it loads before them, the file fails silently. See [Conflict Resolution](#conflict-resolution) for detail.

Continue to [Shared Steps](#shared-steps).

---

### Route B — MobaXterm SSH Terminal

**B1. Find the printer IP address**

Open Fluidd in the browser. The IP address is in the address bar before `/fluidd` or before any port number. Alternatively, check the router's connected devices list.

**B2. Connect via MobaXterm**

Open MobaXterm. Click **Session > SSH**. Enter:

| Field | Value |
|---|---|
| Remote host | [printer IP from B1] |
| Username | `root` |
| Port | `22` |

Click **OK**. When prompted for password, type `creality_2023` and press Enter. Nothing appears while typing.

> **Note:** `creality_2023` is the standard Guilouz default. If this password does not work, check the Guilouz documentation for the specific version installed on the machine.

A successful connection shows a prompt such as `[root@K1C ~]#`.

**B3. Pull the file from GitHub**

> **Prerequisite:** The GitHub repository must be set to **Public** before this command will work. If the repository is not yet created or is private, use the manual paste method below.

Run the following as **one single unbroken line**. Replace `[your-username]` and `[your-repo]` with actual values:

```bash
wget https://raw.githubusercontent.com/[your-username]/[your-repo]/main/joy_macros.cfg -O /usr/data/printer_data/config/joy_macros.cfg
```

**Manual paste method (no GitHub required):**

```bash
cd /usr/data/printer_data/config
nano joy_macros.cfg
```

Right-click inside the MobaXterm terminal to paste. Paste the full contents of `joy_macros.cfg`. Save and exit nano: `Ctrl+X` → `Y` → `Enter`.

Verify the file exists before continuing:

```bash
ls /usr/data/printer_data/config/joy_macros.cfg
```

**B4. Add the include line to `printer.cfg`**

```bash
nano /usr/data/printer_data/config/printer.cfg
```

Find the `[include]` block near the top. Add this line **after all other includes**:

```
[include joy_macros.cfg]
```

Save and exit: `Ctrl+X` → `Y` → `Enter`.

Continue to [Shared Steps](#shared-steps).

---

### Shared Steps

Complete these regardless of which route was used.

**Route A users:** perform file edits in the Fluidd browser editor.
**Route B users:** perform file edits using `nano` in the MobaXterm terminal.

---

**S1. Update `[bed_mesh]` in `printer.cfg`**

> Route A: Fluidd Configuration > `printer.cfg`
> Route B: `nano /usr/data/printer_data/config/printer.cfg`

Find the `[bed_mesh]` section. Change:

```
probe_count: 5,5
```

To:

```
probe_count: 9,9
algorithm: bicubic
```

> **Important:** These are config file lines, not gcode commands. Do not type them into the Fluidd gcode console — the console only accepts gcode and returns `Unknown command` errors for config syntax.
>
> `algorithm: bicubic` is required for any mesh grid larger than 6x6. Klipper throws an error without it.

Route A: Click **Save**.
Route B: `Ctrl+X` → `Y` → `Enter`

---

**S2. Reduce KAMP purge flow rate in `gcode_macro.cfg`**

> Route A: Fluidd Configuration > `gcode_macro.cfg`
> Route B: `nano /usr/data/printer_data/config/gcode_macro.cfg`

Find `_KAMP_Settings`. Change:

```
variable_flow_rate: 12
```

To:

```
variable_flow_rate: 6
```

High-metal-content filament is susceptible to particle packing at the nozzle tip under elevated flow pressure. Halving the purge flow rate prevents compaction during the KAMP line.

Route A: Click **Save**.
Route B: `Ctrl+X` → `Y` → `Enter`

---

**S3. Restart Klipper**

In the **Fluidd gcode console** (both routes):

```
FIRMWARE_RESTART
```

All `JOY_` macros will appear in the Fluidd macro panel after restart. If they do not appear, confirm `[include joy_macros.cfg]` is saved correctly and is positioned after all other includes in `printer.cfg`.

---

**S4. Update OrcaSlicer machine start gcode**

In OrcaSlicer: **Printer Settings > Machine G-code > Machine start G-code**

Delete all existing content. Replace with exactly this one line:

```
START_PRINT BED_TEMP={first_layer_bed_temperature[0]} EXTRUDER_TEMP={first_layer_temperature[0]}
```

The K1C `START_PRINT` macro handles homing, bed mesh, smart park, nozzle heating, and purge internally in the correct order. Adding any gcode before or after this line duplicates steps already inside `START_PRINT` and causes sequencing errors.

---

**S5. Enable Label Objects in OrcaSlicer**

**Print Settings > Others > Enable Label Objects > ON**

Required for KAMP adaptive meshing and adaptive purge line positioning. Without object footprint data, KAMP falls back to full mesh and classic corner purge line.

---

Installation complete. All `JOY_` macros are now active in Fluidd.

---

## Usage

### E-Step Calibration

```
JOY_ESTEP_CALIBRATION
```

Prints instructions to the Fluidd console. Mark filament cold at the extruder body reference point, then immediately run:

```
JOY_ESTEP_CALIBRATION READY=1
```

Printer heats bed, homes, moves to X110 Y110 Z90, heats nozzle, purges, extrudes 100mm, cools. Measure filament movement past the mark.

**Target: 100mm**

Formula: `new_rotation_distance = 6.90 × (actual_mm / 100)`

| Actual | Calculation | New value |
|---|---|---|
| 97mm | 6.90 × 0.97 | 6.693 |
| 103mm | 6.90 × 1.03 | 7.107 |

Edit `rotation_distance` in `printer.cfg` under `[extruder]`. Run `FIRMWARE_RESTART` in the Fluidd console. Repeat until result equals 100mm.

Optional parameters: `TEMP=xxx` `BED_TEMP=xxx`

---

### Line Width Test

```
JOY_LINE_WIDTH_TEST
```

Prints three 60mm lines. Allow to cool 2-3 minutes. Measure each line at start, mid, and end with calipers. Average all nine measurements. Target: 0.6mm.

- **Too wide:** reduce Flow Ratio in OrcaSlicer Filament settings
- **Too narrow:** increase Flow Ratio
- **Inconsistent start-to-end width:** tune Pressure Advance (PA), not flow rate

Adjustment formula: `((measured - 0.6) / 0.6)` as a percentage.

Optional parameters: `TEMP=xxx` `BED_TEMP=xxx` `FLOW_MULTIPLIER=x` (default `1.15`)

---

### Z-Offset and Bed Mesh

```
JOY_Z_OFFSET_START
```

Heats bed, homes, moves to bed center, pauses for paper test.

During pause, adjust Z in Fluidd console:

```
SET_GCODE_OFFSET Z_ADJUST=-0.05 MOVE=1   # lower
SET_GCODE_OFFSET Z_ADJUST=+0.05 MOVE=1   # raise
SET_GCODE_OFFSET Z_ADJUST=-0.025 MOVE=1  # fine
```

Do not click Resume until adjustment is complete.

When paper drag feels correct, click **Resume**. Macro saves offset, runs 9x9 mesh, saves profile, and restarts Klipper automatically. Fluidd reconnects on its own.

If paper test is unsatisfactory, do **not** click Resume. Run:

```
JOY_Z_OFFSET_REDO
```

Clears session adjustments, rehomes from the saved baseline, and repeats the paper test. Repeat as many times as needed.

---

## Uninstall

### Step 1 — Clear key runtime state

Run in the Fluidd gcode console:

```
JOY_UNINSTALL
```

This clears the active bed mesh, resets speed factor (M220), and resets flow factor (M221). It prints a checklist of the file edits required to complete uninstall. The Z offset is preserved — it is core calibration data and is not touched by uninstall.

### Step 2 — File edits

All changes made during installation are reversible text file edits. Nothing in K1C firmware, hardware, or EEPROM was modified.

**`printer.cfg`**

> Route A: Fluidd Configuration > `printer.cfg`
> Route B: `nano /usr/data/printer_data/config/printer.cfg`

- Remove the line: `[include joy_macros.cfg]`
- Change `probe_count: 9,9` back to `probe_count: 5,5`
- Remove the line: `algorithm: bicubic`

**`gcode_macro.cfg`**

> Route A: Fluidd Configuration > `gcode_macro.cfg`
> Route B: `nano /usr/data/printer_data/config/gcode_macro.cfg`

- Change `variable_flow_rate: 6` back to `variable_flow_rate: 12`

**Delete `joy_macros.cfg`**

> Route A: Fluidd Configuration file list > right-click `joy_macros.cfg` > Delete
> Route B:
> ```bash
> rm /usr/data/printer_data/config/joy_macros.cfg
> ```

### Step 3 — Restart Klipper

```
FIRMWARE_RESTART
```

### Step 4 — Restore OrcaSlicer start gcode

In OrcaSlicer: **Printer Settings > Machine G-code > Machine start G-code**

Restore the previous start gcode.

---

## Conflict Resolution

### `BASE_PAUSE` vs `PAUSE`

Creality overrides `PAUSE` to retract filament and park the toolhead. This is correct during a print but destructive during paper test and e-step calibration. Klipper renames the original `PAUSE` to `BASE_PAUSE` when any macro overrides it. `BASE_PAUSE` halts execution with zero movement side effects.

### `_LINE_PURGE` wrapper

`START_PRINT` calls `_LINE_PURGE` by that exact internal name. This file overrides it with a two-line wrapper routing to `JOY_LINE_PURGE`, preserving KAMP's original as `_KAMP_LINE_PURGE`.

**If `joy_macros.cfg` fails to load entirely** (syntax error or wrong include order): `rename_existing` never fires. `_LINE_PURGE` remains exactly as KAMP defined it. `START_PRINT` is completely unaffected.

**If `JOY_LINE_PURGE` has a runtime error:** `START_PRINT` errors at the purge step. Identical behavior to any broken purge macro.

The only real risk is include load order. `[include joy_macros.cfg]` must be last in the include block.

### `SAVE_GCODE_OFFSET` vs `Z_OFFSET_APPLY_PROBE`

`Z_OFFSET_APPLY_PROBE` is valid only for BL Touch style probes. The K1C uses `prtouch_v2`. Helper-Script's `SAVE_GCODE_OFFSET` writes to `variables.cfg`, reloaded on every home. Does not trigger a restart.

### Known architecture notes

The following are documented for future refactoring reference. They are not modified by this macro suite as doing so would require overriding Creality's core macros.

- **Heating order in START_PRINT:** Creality heats nozzle (M109) before bed (M190). Standard practice is bed first to reduce ooze before purge.
- **Nozzle wipe before accurate home:** Creality's G28 sequence runs `CX_NOZZLE_CLEAR` before `ACCURATE_G28`. Wiping after probing is generally preferred.
- **WAIT_TEMP_END followed by blocking M109/M190:** May result in redundant temperature waits in some print start scenarios.

---

## File Structure

```
joy-k1c-macros/
├── README.md
├── LICENSE
└── joy_macros.cfg
```

---

## License

MIT — see [LICENSE](LICENSE) or [https://mit-license.org](https://mit-license.org)
