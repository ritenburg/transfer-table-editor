# Transfer Table Editor — v2.12a rc1

A standalone, browser-based transfer table visualizer, editor, live audio auditioner, and bit-exact HEX patcher designed for 259e firmware transfer table hex files (e.g. 259e_tables2.hex).

All functionality runs locally in a single self-contained browser app on Linux, Mac, and Windows with no build step or backend required.

## Features & How They Work

### 1. Hardware Memory Map & Bank Order Toggle (`GREEN` / `RED`)
The banks are displayed as **8 slots**:
- **Slot 1 (`SINE LUT`):** Read-only 2048-point firmware sine index driver used to scan the active transfer table.
- **Slots 2–8 (`TRANSFER TABLES`):** Seven editable transfer tables and output visualizer for either green or red banks.

Use the **GREEN / RED** toggle in the top header to switch the UI slot order between the two hardware bank permutations without losing edits or corrupting physical MCU addresses:

When switching modes, the app re-indexes your in-memory transfer tables by physical MCU address so the right data stays tied to the right address on export.

NOTE: when writing HEX files to a 259e, COMMON+BANK2 is the red table and COMMON+BANK3 is the green table.

### 2. Transport, Audition & Global Controls
- **Audition (`AUDITION` / Stop):** Plays the currently selected table that emulates the warp center-out LUT scan. You can also trigger/stop any individual slot directly from its `▶` button in the left sidebar or the dot indicator in the device header.
- **Pitch (`55Hz–1000Hz`):** Sets the live audio audition frequency and dynamically scales the number of cycles displayed on the right-hand Oscillator Output oscilloscope relative to the 55 Hz reference window. 55 Hz is displayed as one full cycle.
- **Load HEX:** Imports a compatible HEX (`.hex`) transfer table file, preserving raw lines, extended address records, headers, tails, and checksums.
- **Export HEX:**
  - *When an external HEX is loaded:* Performs a **bit-exact template patch**, modifying only changed table bytes within `0x8000–0xEFFF`, recalculating checksums per line, and leaving all other records untouched.
  - *When in Demo Set mode:* Exports a standalone `.hex` containing the 7 table banks.
- **Init:** Resets all slots back to the built-in algorithmic demo transfer tables.

### 3. Sidebar Navigation & View Modes
- **Transfer Tables:** Displays sparklines for all 8 slots, their current MCU address, and quick audition triggers. Click any slot to focus it.
- **SINGLE / ALL:** Toggle between viewing a single table or viewing all 8 tables stacked in a scrollable view.

### 4. Dual Oscilloscopes & Freehand Drawing
Each device module displays two synchronized scopes:
- **Left Scope — Transfer Curve (`DRAWABLE` on Slots 2–8):** Shows all 2048 entries of the transfer table. Click and drag directly on the canvas to freehand-draw waveforms with linear interpolation between pointer steps. The highlighted amber window indicates the active region scanned by the sine driver at the current `WARP` level.
- **Right Scope — Oscillator Output:** Simulates the direct firmware center-out lookup where the scan window expands symmetrically from **410 entries** at `0%` Warp to all **2048 entries** at `100%` Warp. The trace renders in either green in `GREEN` bank mode, or red in `RED` bank mode.

### 5. Device Parameters & Non-Destructive Shapers
- **WARP (`0%–100%`):** Per-slot scan width from center index `1024`.
- **SQUISH (`-100%` to `+100%`):** Non-destructive, pin-locked non-linear cycle compression/stretching. Endpoints (`0` and `2047`) stay locked while positive values crowd cycles toward the center and stretch the edges, and negative values crowd cycles toward the edges and stretch the center.
- **BEND (`-100%` to `+100%`):** Non-destructive bipolar parabolic bend paired with zero-crossing peak stretching.

### 6. Shaper DSP Strip (Slots 2–8)
One-click destructive operations applied directly to the active 2048-point table (transform bases reset automatically after each operation):
- **Wavefold:** Applies a sine wavefolder.
- **Soft Clip:** Applies saturation.
- **Normalize:** Scales the table so its peak reaches full amplitude.
- **Phase +128:** Rotates the table phase forward by 128 samples.
- **Smooth:** Each press reduces sharp edges. Press multiple times for maximum smoothing.  
- **Invert:** Flips waveform polarity.
- **Revert Original:** Restores the slot to the exact state loaded from the HEX file or initialized demo set.

### 7. Harm / FM / AM Synthesis Modal
Open via the **Harm / FM / AM** button on any editable slot (`2–8`). Configure **H1–H8** harmonic amplitudes (`0%–100%`), cycle count (`1–32`), and quick presets (**Sine**, **Saw**, **Square**, **Tri**), then choose one of three synthesis engines:
- **Additive:** Sums the normalized harmonic waveform onto the existing table (**Add to Table**) or replaces it (**Write New Table**).
- **FM Operator:** Phase-modulates the existing table as carrier (**Apply FM to Table**) or modulates a sine carrier (**Write New Table**) using the **FM Modulation Index** (`0%–100%`).
- **AM Operator:** Amplitude-modulates the existing table (**Apply AM to Table**) or a sine carrier (**Write New Table**) with **AM Modulation Depth** (`0%–100%`). Includes a **Bipolar Ring Mod** toggle for switching between unipolar envelope AM (`[0, 1]`) and bipolar ring modulation (`[-1, 1]`).

### 8. Envelope Shaper Modal (`Envelope`)
Multiplies the active table's amplitude by a unipolar (`0%` to `+100%`) or **Bi-Polar** (`-100%` to `+100%`) envelope/LFO curve:
- **Shapes:** ADSR Envelope, Exponential Decay, Linear Ramp Up, Pulse / Gate Window, Sine Wave, Sawtooth Wave, Triangle Wave.
- **Controls:** Cycle count (`1–32`), Attack / Width, Decay Time, Sustain Level, and Bi-Polar toggle.

## Usage
1. Open in any modern web browser.
2. Optionally click **Load HEX** to open an existing transfer table HEX file.
3. Select a slot (`2–8`), toggle **GREEN / RED** bank order if needed, and sculpt using freehand drawing, `WARP`, `COMPRESS`, `BEND`, the **Shaper DSP** strip, **Harm / FM / AM**, or **Envelope**.
4. Click **AUDITION** (or a slot's `▶` button) to preview your changes live.
5. Click **Export HEX** to save your patched or standalone Intel HEX file.

## License

This software is released under the **GNU Affero General Public License v3.0 (AGPL-3.0)**.

Copyright (C) 2026

This program is free software: you can redistribute it and/or modify it under the terms of the **GNU Affero General Public License** as published by the Free Software Foundation, either **version 3 of the License**, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but **WITHOUT ANY WARRANTY**; without even the implied warranty of **MERCHANTABILITY** or **FITNESS FOR A PARTICULAR PURPOSE**. See the GNU Affero General Public License for more details.

If you modify this program and make it available to users over a network, you must also make the complete corresponding source code available to those users under the same license.

You should have received a copy of the GNU Affero General Public License along with this program. If not, see <https://www.gnu.org/licenses/agpl-3.0.html>.
