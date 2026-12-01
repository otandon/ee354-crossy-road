# Crossy Road on FPGA — Presentation Study Guide

Nov 30, 2026 · Om Tandon

## 1. Project at a glance

A five-level Crossy Road game written in plain Verilog-2001 for the Nexys A7-100T, drawn live over VGA at 640×480, 60 Hz, with no framebuffer. The chicken hops from the bottom row to the yellow goal row, dodging cars on roads and riding logs across rivers.

| Item | Value |
| --- | --- |
| Board / part | Nexys A7-100T, `xc7a100tcsg324-1` |
| Clock | One clock: `ClkPort`, 100 MHz. Everything else is an enable. |
| Screen | 640×480 split into a 20×15 grid of 32 px tiles. Row 0 = goal, row 14 = start. |
| Levels | 5. Each adds road/river lanes and speed. Timers 60 / 60 / 50 / 45 / 40 s. |
| Lives | 3. Shown on Ld2–Ld0. |
| Score | +10 per new row reached (once per level), +100 per level cleared. Max 1,200. |
| States | 7: TITLE, PLAY, PAUSE, DEATH, LEVEL_CLEAR, GAME_OVER, WIN. One-hot on LD15–LD9. |
| Modules | 12 Verilog files in `src/` + `crossy_defs.vh` (shared constants and the `occupied` function). |
| Tests | 14 self-checking testbenches in `sim/`, run with `scripts/sim.sh`. |
| Team split | Om: display and I/O (renderer, lane_engine, text_overlay, ssd_driver, debouncer, input_latch). Ahmed: game logic (game_fsm, player_ctrl, collision, level_rom). Both: crossy_top, integration. |

**Status.** Milestones 1–9 of 10 are built and committed; all 14 testbenches pass in Icarus Verilog. Per `PROGRESS.md`, synthesis, timing and the board checklists are not yet recorded as verified. Know which of those you have done before you present.

**One-sentence pitch.** "Each pixel's colour is computed on the fly from the VGA counters and a 26-bit description of each lane, so the whole game needs no RAM, and drawing and collision share one lookup function so what you see is exactly what kills you."

## 2. How to run it

Simulate on the Mac, build on the VM, program the board from the VM's Hardware Manager.

**Simulation (Mac, Icarus Verilog)**

```bash
cd final_project
scripts/sim.sh                 # all 14 testbenches
scripts/sim.sh player_ctrl     # just sim/tb_player_ctrl.v
scripts/sim.sh collision game_fsm   # several at once
```

- Needs `iverilog` (`brew install icarus-verilog`). Each testbench compiles with `iverilog -g2005 -Wall -I src` against every file in `src/`, then runs with `vvp`.
- Each testbench ends with exactly `PASS tb_<name>` or `FAIL tb_<name>`. The script exits non-zero if any fails or fails to compile. Logs are in `build/sim/`.
- Optional: `-P tb_playthrough.BLIND=1` runs the playthrough bot hopping blindly to prove the death checks are live.

**Build (VM with Vivado, non-project batch flow)**

```bash
vivado -mode batch -source scripts/build.tcl -log build/vivado.log -journal build/vivado.jou
```

`scripts/build.tcl` reads every `src/*.v` and `constr/crossy.xdc`, then runs `synth_design -top crossy_top -part xc7a100tcsg324-1`, `opt_design`, `place_design`, `route_design`, the reports, and `write_bitstream`. Outputs in `build/`:

| File | What to look at |
| --- | --- |
| `build/crossy_top.bit` | The bitstream to program |
| `build/timing_summary.rpt` | WNS must be ≥ 0 (no failing endpoints) |
| `build/utilization.rpt` | Latches must be 0 |
| `build/vivado.log` | No "inferring latch" or multi-driven net messages |
| Console line `BUILD SUMMARY latches=… WNS=…` | Quick pass/fail glance |

Expected, harmless: the counters inside the skeleton's `display_controller` reported as unclocked (it makes its own divided 25 MHz clock).

**Program the board.** Vivado Hardware Manager → Open Target → Auto Connect → Program Device → pick `build/crossy_top.bit`. Plug the VGA cable into the board's VGA port (an HDMI monitor needs an active VGA-to-HDMI converter).

**Controls on the board**

| Input | Action |
| --- | --- |
| BtnC | Start (title), pause / unpause (play), back to title (win, game over) |
| BtnU / BtnD | Hop forward / back one row |
| BtnL / BtnR | Hop left / right one tile |
| CPU_RESET | Back to the title from any state |
| SW2–SW0 | Debug: starting level 1–5, read only when BtnC starts a game (0, 6, 7 → level 1) |

| Output | Shows |
| --- | --- |
| 7-seg, left to right | `L`, level, timer tens, timer ones, score thousands, hundreds, tens, `0` (e.g. `L1 60 0000`) |
| Ld2–Ld0 | Lives: 3 lit = 3 lives |
| LD15–LD9 | One-hot state: TITLE, PLAY, PAUSE, DEATH, LEVEL_CLEAR, GAME_OVER, WIN |

**Demo tip.** Set SW2–SW0 to 5 before pressing BtnC to jump straight to level 5 and show the WIN screen without playing four levels.

## 3. Architecture

Game logic owns all state and changes it only on the frame tick; the renderer and display drivers only read it.

```mermaid
flowchart LR
  subgraph Board["Board inputs"]
    BTN["Buttons<br/>BtnU D L R C"]
    SW["SW2-SW0<br/>start level"]
    RST["CPU_RESETN<br/>2-flop sync reset"]
  end
  DB["debouncer x5<br/>2-flop sync, 21 ms settle<br/>1 pulse per press"]
  IL["input_latch<br/>holds each press until<br/>the next frame_tick"]
  DC["display_controller (skeleton, unchanged)<br/>hSync, vSync, hCount, vCount, bright"]
  subgraph Logic["Game logic"]
    FSM["game_fsm<br/>state, level, lives<br/>BCD timer and score<br/>makes play_tick"]
    PC["player_ctrl<br/>x in px, row, hops<br/>log ride, snap, goal"]
    LE["lane_engine<br/>15 scroll offsets +<br/>15 level_rom copies"]
    CO["collision<br/>3 sample points via<br/>occupied(): car, water"]
  end
  subgraph Out["Output"]
    RE["renderer<br/>pixel colour from<br/>counters + lanes"]
    TO["text_overlay<br/>letters per state"]
    SSD["ssd_driver<br/>8 digits: level, timer, score"]
    LED["LEDs<br/>lives, one-hot state"]
  end
  BTN --> DB --> IL -- "req_u/d/l/r/c" --> Logic
  SW -- "sw_level" --> FSM
  DC -- "frame_tick" --> Logic
  DC -- "counters, bright" --> Out
  FSM -- "play_tick, respawn, level_load" --> PC
  FSM -- "play_tick, level" --> LE
  LE -- "lane_p, off_p" --> CO
  LE -- "lane_p" --> PC
  PC -- "player_x" --> CO
  CO -- "hit_car, in_water" --> FSM
  PC -- "at_goal, new_row, carried_off" --> FSM
  TO --> RE
  Logic --> Out
```

Not drawn: the renderer sends the row it is drawing (`row_r`) back to `lane_engine`, which answers with that row's lane and offset (`lane_r`, `off_r`).

**What happens in one frame (16.7 ms)**

1. Visible lines (`vCount` 35–515): the renderer colours every pixel from the frozen state. Button presses arriving now are stored in `input_latch`.
2. `vCount` reaches 516 (vertical blanking): `crossy_top` emits one `frame_tick`.
3. On that one clock edge: `game_fsm` reads the latched requests and the collision result and picks the next state. If the state is PLAY, `play_tick` is high, so `player_ctrl` hops or rides and every lane offset moves.
4. `input_latch` clears. `lane_engine` and `collision` re-register their outputs within a few cycles, ready for the next tick.
5. The next frame draws the new state.

**Clocking.** One clock, `ClkPort` at 100 MHz, for every module we wrote. `display_controller` divides it by 4 internally (25 MHz pixel rate), so `hCount`/`vCount` hold each value for 4 board clocks. `frame_tick` (once per frame) and `play_tick` (frame_tick while in PLAY) are enables, never clocks. Reset is `CPU_RESETN` inverted and passed through two flops: synchronous and active high everywhere.

## 4. Module-by-module walkthrough

In signal-flow order: input, game logic, output. Line numbers are for `main` at commit `5fb3194`.

### crossy_defs.vh — shared constants

Every constant lives here once; each module does `` `include "crossy_defs.vh" `` inside its body.

- State codes TITLE=0 … WIN=6 (lines 20–26). Lane kinds GRASS=0, ROAD=1, RIVER=2, GOAL=3 (30–33).
- Pattern library `CAR_A/B/C`, `LOG_A/B/C` (42–47), colours (50–61), chicken body offsets 4 / 16 / 27 (64–68), start position x=320 row 14 (72–73).
- Tunable rules: 3 lives, 60-frame death hold, 120-frame clear hold, per-level timers as BCD `8'h60` etc. (80–91). Debounce = 2^21 cycles (94).
- **`occupied(pattern, offset, px)`** (99–108): un-scrolls the pixel, `u = px − offset` (adding 640 if negative), then returns `pattern[u[9:5]]`. Used by both `collision` and `renderer`.
- No include guard on purpose: each module needs its own copy of the localparams.

### crossy_top.v — wiring

- Reset synchronizer (25–30): `CPU_RESETN` inverted and passed through two flops → synchronous, active-high `reset`.
- `display_controller` instance (35–36), unchanged skeleton.
- **`frame_tick`** (41–47): `vb0 <= (vCount >= 516)`, two more flops, `frame_tick = vb1 & ~vb2`. One 10 ns pulse per frame, at the start of vertical blanking.
- Switches through two flops (51–60). Five debouncers (64–68) → `input_latch` (71–75).
- Game logic instances (90–111), picture (118–123), seven-segment (128–131).
- Outputs (134–153): RGB, anodes/segments, `Dp=1`, lives LEDs (`Ld0 = lives≥1`, `Ld1 = lives≥2`, `Ld2 = lives==3`), one-hot state LEDs, `QuadSpiFlashCS=1`.

### debouncer.v — one pulse per press (Om)

- Two-flop synchronizer `s0, s1` (29–30) removes metastability.
- Counter `cnt` counts while `s1 != stable`, resets to 0 when they agree (31–34). Only after 2^21 consecutive differing cycles (~21 ms) does `stable` take the new value (35–38).
- `pulse <= s1` on acceptance: high only for a press (0→1), not a release.
- `CNT_W` is a parameter so testbenches can use a short count; the real build passes 21.

### input_latch.v — hold a press until the game reads it (Om)

- `req_x <= pulse_x | (req_x & ~frame_tick)` (23–27). A press sets the bit; the frame tick clears it.
- If a press and a frame tick land on the same cycle, **set wins**, so the press survives to the next frame. Why it exists: a 1-cycle button pulse arrives at any time, but the game only acts once per frame.

### game_fsm.v — state, level, lives, timer, score (Ahmed)

- **Event wires** (30–53): each condition is a named one-cycle wire, e.g. `goal_evt = tick_play && at_goal`, `death_evt = tick_play && !at_goal && dying`, `pause_evt = … && !dying && req_c`. This encodes the PLAY priority goal > death > pause.
- `dying = hit_car || in_water || carried_off || timer_zero` (33).
- `play_tick = frame_tick && state==PLAY` (55). It is the only enable for motion, which is how pause freezes everything.
- State register block (58–102): lives decrement on entering DEATH (80); `hold_cnt` loaded with 60 or 120 and counted down per frame (76, 81, 85–86); `respawn` and `level_load` are one-cycle registered pulses (59–60). Unused code 7 recovers to TITLE (100).
- Start level from switches: `start_level` = SW if 1–5 else 1 (30–31).
- **Timer** (104–149): `level_time()` maps level → BCD seconds; reloaded on start, respawn and next level; `frame_cnt` counts 60 play_ticks per second; BCD borrow (`ones==0` → 9 and tens−1); stops at 00.
- **Score** (151–181): `add_ten = play_tick && new_row`, `add_hundred = goal_evt`. Combinational BCD adder with carries tens → hundreds → thousands (161–169). Cleared on game start.

### player_ctrl.v — chicken position (Ahmed)

- `player_x` in **pixels** (0–608), `player_row` 0–14. Pixels because a log carries the chicken by 1–4 px per frame.
- One action per `play_tick`, priority (42–55): hop up > down > left > right > ride the log > snap to grid. A hop into an edge is ignored and falls through to ride/snap.
- `snapped = {player_x[9:5] + player_x[4], 5'd0}` (29): rounds to the nearest tile using bit 4 as the "≥ half a tile" bit. No divider.
- `carried_off` (38–40): on a river, the log would push x below 0 (left) or above 608 (right).
- `best_row` / `new_row` (23, 36, 57–62): `new_row` is high only on the tick a forward hop reaches a row above the best so far. Reset on `level_load`, *not* on respawn, so rows score once per level even across deaths.
- `at_goal = (player_row == 0)` (33).

### level_rom.v — the level layouts (Ahmed)

- Pure combinational `case ({level, row})` (40–95) returning a 26-bit descriptor `{kind, dir, speed, pattern}`. Missing rows default to grass.
- Speeds are named localparams at the top (26–38) so they can be tuned without touching logic.
- Rule: odd rows move right, even rows move left; "alternating" speeds give even rows the first value.

### lane_engine.v — scroll offsets (Om)

- `generate` loop of 15 rows (31–59). Each row has its own `level_rom` with a constant row number (so synthesis shrinks it to a few gates) and a 10-bit `offset` register.
- Offset update (43–54): right → add speed, subtract 640 if ≥ 640; left → subtract speed, add 640 if it would go negative. Explicit wrap at 640, not 1024. Cleared on `reset` or `level_load`.
- `lane_r / off_r` (62–69): combinational mux for the row being drawn (row from the renderer).
- `lane_p / off_p` (72–91): same lookup for the chicken's row, **registered** to cut the timing path into collision. Row 15 (the extra 481st line) returns grass, offset 0.

### collision.v — hit and water (Ahmed)

- Three sample points on the chicken's row via `occupied` (23–25): left edge `x+4`, right edge `x+27`, centre `x+16`.
- `hit_now = ROAD && (left || right)`: any overlap with a car kills. `water_now = RIVER && !center`: only the centre must be on a log, which feels fair (27–28).
- Both registered once (30–38). The FSM samples them at the next frame tick, 16.7 ms later, so the delay is invisible.

### renderer.v — the colour of each pixel (Om)

- `x = hCount − 145`, `y = vCount − 35` (23–24). `visible = bright && y < 480` drops the 481st line (25).
- Tile row and in-tile row are bit slices: `row = y[8:5]`, `yt = y[4:0]` (26–27). No dividers because tiles are 32 px.
- `band` = `yt` 4–27, so cars, logs and the chicken are 24 px tall with 4 px of lane colour above and below (35).
- `obj = band && occupied(pattern_r, off_r, x)` (36); `chicken` = box from `player_x+4` to `+27` in `player_row` (37–38).
- Priority if/else chain (41–59): blanking black → text white → TITLE black / GAME_OVER dark red / WIN dark green → chicken (red in DEATH) → car or log → lane background.
- Fully combinational from counters to pins, like the skeleton's `vga_bitchange`.

### text_overlay.v — block letters (Om)

- 8×8 glyphs at 8× scale: each character cell is 64×64 px, 10 per line. `idx = x[9:6]`, glyph column `x[5:3]`, glyph row `y[5:3]` (40–42).
- Two text lines: `y[8:6] == 2` (y 128–191) and `== 4` (y 256–319) (43–44).
- Message ROM `case ({state, line1, idx})` → glyph number (49–99). Glyph ROM glyph → 64 bits (104–126). Pixel bit picked at lines 128–129.
- 17 letters + space. Words centred: an n-letter word starts at cell (10 − n + 1) / 2.

### ssd_driver.v — seven-segment display (Om)

- 20-bit free-running `refresh` counter (23–27); `sel = refresh[19:17]` picks one of 8 digits, each lit 2^17 cycles ≈ 1.3 ms, whole display ≈ 95 Hz (28).
- Anode/digit select case (31–45); digit-to-segment table from the skeleton's `counter.v` plus `L = 7'b1110001` (48–64). All active low.
- BCD in, so no `/` or `%` dividers.

### display_controller.v — skeleton, unchanged

- Divides 100 MHz by 4 into an internal `clk25` (40–43). Counts `hCount` 0–799 and `vCount` 0–524 (45–61).
- `hSync = hCount < 96`, `vSync = vCount < 2` (63–64). `bright` for `hCount` 144–783, `vCount` 35–515, registered one pixel late, which is why the renderer uses 145, not 144.

## 5. Key design choices and why

Every major decision trades a little generality for less hardware, fewer clocks, or one less place for a bug to hide.

| Decision | Why | Alternative we rejected |
| --- | --- | --- |
| **No framebuffer.** Each pixel's colour is computed from `hCount`/`vCount` as the beam scans. | 640×480×12 bits = 3.7 Mbit, about 75% of the chip's ~4.9 Mbit of BRAM, and the skeleton already draws this way. We use zero block RAM. | Frame buffer in BRAM written by game logic: more memory, a second port, harder timing. |
| **Lane = 20-bit pattern + 10-bit scroll offset.** | 20 bits = one bit per tile across 640 px. Moving a whole lane is one add. One lookup answers both "what colour" and "is the chicken hit". | Storing x positions of each car: many registers and comparators per object. |
| **Shared `occupied()` function** for drawing and collision. | What you see is exactly what kills you. If a death looks wrong, the bug is in one place. | Separate collision math: risk of dying next to a car, not on it. |
| **32 px tiles.** | Tile number and in-tile pixel are bit slices (`y[8:5]`, `y[4:0]`). No dividers anywhere. | Odd tile sizes need `/` and `%`, which synthesize into slow dividers. |
| **One clock (100 MHz) + enables.** `frame_tick` and `play_tick` are one-cycle enables, not clocks. | No clock-domain crossings inside our logic; a one-cycle pulse from one module is always seen by the next. | Running game logic on the 25 MHz pixel clock: the skeleton keeps it internal, and gated/derived clocks cause skew and timing trouble. |
| **Update once per frame, in vertical blanking.** | The renderer sees one frozen state for the whole visible frame: no tearing (P-3). Every rule can be reasoned about one frame at a time. | Updating mid-frame: objects shimmer or tear. |
| **Edge-detected `frame_tick`.** | `vCount` holds each value for 4 ClkPort cycles, so `vCount >= 516` is true for many cycles. The `vb1 & ~vb2` edge gives exactly one. | Using the compare directly: motion would happen 4× per value, ~36× per frame. |
| **Debouncer + input_latch.** | Debouncer: ~21 ms settle, one pulse per press, no repeat when held. Latch: holds that pulse until the next frame tick, so no press is lost; set wins on a tie. | Reading the raw button: bounce gives double hops; a 1-cycle pulse with no latch would almost never coincide with the 1-cycle frame tick (1 in 1.68 million cycles). |
| **BCD score and timer.** | Digits go straight to the seven-segment display; no binary-to-decimal conversion (dividers). | Binary counters + `/10`, `%10`: large slow logic. |
| **`player_x` in pixels, `player_row` in tiles.** | Logs move 1–4 px/frame and carry the chicken; rows only change by hops. Snap back to the grid on land. | Tile-only x: the chicken would jitter off the log. |
| **Car hit on left or right edge; water only if the centre is off the log.** | Cars kill on any overlap; logs are forgiving, which is what players expect. | Same rule for both: either unfairly hard rivers or cars you can clip through. |
| **Registered `lane_p/off_p` and collision outputs.** | Breaks the longest chain (row mux → ROM → subtract → 20-way select → FSM) to fit 10 ns. Inputs change once per frame, so a few cycles of delay are invisible. | Fully combinational: risk of failing timing. |
| **15 ROM instances, one per row, constant row input.** | Each reduces to a few gates; all 15 rows' data is available in parallel for the offset registers. | One shared ROM: would need time-multiplexing. |
| **Synchronous active-high reset, no `initial` blocks.** | `CPU_RESET` must return to the title from any state (IO-3). Synthesizable and testable. | Skeleton style `initial` only: no way to reset at run time. |
| **`default_nettype none`, widths on every constant, defaults in every combinational block.** | A typo becomes a compile error; defaults prevent inferred latches (C-3). | — |
| **Tunables as named constants** (`crossy_defs.vh`, top of `level_rom.v`). | Speeds, timers and holds can be changed after playtesting without touching logic. | — |

**Hardware budget.** Game state fits in under 250 flip-flops: 15 × 10-bit offsets (150), player x/row/best (18), FSM state, level, lives, hold, frame count, score and timer (~45), plus debouncer counters (5 × 21). Zero BRAM, zero DSPs expected; confirm in `build/utilization.rpt`.

## 6. Verification

All 14 self-checking testbenches pass in Icarus Verilog 12 as of Nov 30 (`scripts/sim.sh`: 14 passed, 0 failed, about a minute total). Each compares against expected values and prints `PASS tb_<name>` or `FAIL tb_<name>`, so no waveform reading is needed.

**Speed-up trick.** A real frame is 1.68 million clock cycles. Unit testbenches drive `frame_tick` directly, one pulse every few clocks. Only `tb_top` runs the real `display_controller`, for two frames, and shortens the debouncer with a `defparam`.

| Testbench | What it proves |
| --- | --- |
| `tb_lane_lookup` | `occupied()`: 2,048,077 checks, including every offset 0–639 for tiles 0, 1, 10, 18, 19, and wrap in both directions |
| `tb_level_rom` | All 5 layouts match the DESIGN table: kinds, odd-right/even-left, speeds, non-empty moving rows, lane counts never decrease (G-10) |
| `tb_lane_engine` | Each row's offset matches an integer model for 700 ticks at speeds 1–4, across the wrap; no motion without `play_tick`; `level_load` clears |
| `tb_debouncer` | Held press → one pulse; release, glitches, spikes → none; bouncy press → one; ten presses → ten |
| `tb_input_latch` | Set, hold, clear on tick; set wins on the tick cycle |
| `tb_player_ctrl` | One tile per hop; all four edges ignored; carry left/right at speeds 1–4; `carried_off` at 0 and 608; snap 47→32, 48→64; `new_row` once per row per level |
| `tb_collision` | Car under only the left / only the right sample point; narrow misses; car split across the wrap; centred on a log end vs one pixel off |
| `tb_game_fsm` | Every transition; goal + death + BtnC on one tick → LEVEL_CLEAR; third death → GAME_OVER; level 5 clear → WIN; DEATH lasts 61 ticks, LEVEL_CLEAR 121; reset from all 7 states |
| `tb_score_timer` | Score 90→100 and 990→1000; timer 60→59 and 10→09; exactly 60 ticks per second; timer 00 kills; frozen in PAUSE |
| `tb_renderer` | Every lane colour, band edges 4/27, car edges with offset, chicken edges, red chicken in DEATH, state backgrounds, text priority, blanking |
| `tb_text_overlay` | All 307,200 pixels for each of the 8 state codes against an independent font model |
| `tb_ssd_driver` | Two full scans: one anode at a time, 2^17 clocks each, every digit and L correct |
| `tb_playthrough` | Integration of FSM + player + lanes + collision: a look-ahead bot clears all 5 levels; an independent rules model predicts every death (0 mismatches; 45/45 in BLIND mode) |
| `tb_top` | Real VGA timing for 2 frames: syncs toggle, RGB = 0 when not bright, no X/Z, exactly one `frame_tick` per frame inside blanking, title then level 1 pixels, display reads `L1 60 0000` |

**Do the tests have teeth?** Yes: deliberate mutations were introduced and caught, e.g. `>` → `>=` in `carried_off`, moving the right sample point to the centre, checking death before goal, an off-by-one hold, a 59-tick second, a broken tens carry.

**Not verified by simulation** (check on the VM and board):

- Synthesis: no latches, no multi-driven nets; timing WNS ≥ 0.
- Picture: colours, no flicker or tearing, objects wrap smoothly at the screen edge.
- Buttons: 20 taps = 20 hops, holding gives one hop.
- Seven-segment brightness and ghosting.
- Playability of level 5 by a human (the bot sees the future).

## 7. Code locator

If the proctor says "show me where X happens", open this file at this line.

| Question | File : lines |
| --- | --- |
| Where is the frame tick made? | `src/crossy_top.v:41-47` |
| Reset synchronizer | `src/crossy_top.v:25-30` |
| Switch synchronizer (start level) | `src/crossy_top.v:51-60` |
| LEDs for lives and state | `src/crossy_top.v:139-151` |
| Debounce logic | `src/debouncer.v:21-42` |
| Press held until next frame | `src/input_latch.v:23-27` |
| State codes, colours, patterns, timers | `src/crossy_defs.vh:20-91` |
| The shared `occupied` lookup | `src/crossy_defs.vh:99-108` |
| Level layouts and speeds | `src/level_rom.v:26-95` |
| Lane scrolling and wrap at 640 | `src/lane_engine.v:43-54` |
| Chicken's-row lookup (registered) | `src/lane_engine.v:72-91` |
| Hop priority, edges, ride, snap | `src/player_ctrl.v:42-55` |
| Snap to nearest tile | `src/player_ctrl.v:29` |
| Carried off the screen | `src/player_ctrl.v:38-40` |
| Score once per row (`new_row`, `best_row`) | `src/player_ctrl.v:36, 57-62` |
| Car hit / water rule | `src/collision.v:23-28` |
| All state transitions (event wires) | `src/game_fsm.v:30-53` |
| PLAY priority goal > death > pause | `src/game_fsm.v:43-45` |
| Lives decrement, hold counters | `src/game_fsm.v:78-86` |
| `play_tick` (pause freezes motion) | `src/game_fsm.v:55` |
| Level timer (BCD countdown) | `src/game_fsm.v:108-149` |
| BCD score adder | `src/game_fsm.v:155-181` |
| Screen coordinates from counters | `src/renderer.v:23-28` |
| Draw priority / colours | `src/renderer.v:41-59` |
| Text messages per state | `src/text_overlay.v:49-99` |
| Letter bitmaps | `src/text_overlay.v:104-126` |
| Seven-segment scan and table | `src/ssd_driver.v:23-64` |
| VGA sync and `bright` (skeleton) | `src/display_controller.v:45-72` |
| Pin assignments | `constr/crossy.xdc` |
| Test runner | `scripts/sim.sh` |
| Vivado build | `scripts/build.tcl` |
| Full spec | `DESIGN.md` (sec. 6 ports, 7 FSM, 8 core logic, 12 tests) |
| Status log and board checklists | `PROGRESS.md` |

**Lane descriptor bit layout** (26 bits, used everywhere): `[25:24]` kind, `[23]` dir (0 right, 1 left), `[22:20]` speed in px/frame, `[19:0]` pattern (bit i = tile i occupied at offset 0).

## 8. Likely proctor questions

Short answers you can say out loud, grouped by topic. Numbers are worth memorising.

### VGA and drawing

**How do you draw the screen without memory?** The renderer is combinational. For the pixel the beam is on, it turns `hCount`/`vCount` into `x, y`, finds the tile row (`y[8:5]`), asks `lane_engine` for that row's descriptor and offset, and calls `occupied()` to see if a car or log is there. Then a priority chain picks the colour.

**What are the VGA numbers?** 800×525 total counts, 640×480 visible, 25 MHz pixel clock (100 MHz ÷ 4), so 60 Hz. `hSync` low for `hCount` < 96, `vSync` for `vCount` < 2. Each pixel lasts 4 board clocks (40 ns).

**Why subtract 145 and 35, not 144?** The skeleton registers `bright` one pixel late, so it is high for `hCount` 145–784 and `vCount` 35–515. That is 481 lines, so we also drop the last one (`y < 480`).

**Why must RGB be black outside the visible area?** Monitors calibrate black level during blanking; colour there makes them lose sync or show "out of range".

**How does the scrolling work?** Each row has a 10-bit offset. Every `play_tick` it moves by the lane's speed (1–4 px), wrapping at 640. To draw, we un-shift the pixel (`u = x − offset`, +640 if negative) and look up bit `u[9:5]` of the 20-bit pattern. Example: `CAR_A = 20'h00C03` has bits 0, 1, 10, 11 set, so two 2-tile cars.

**Why wrap at 640 explicitly?** A 10-bit counter would naturally wrap at 1024, and objects would vanish for 384 px and then jump.

**How is the text drawn?** Each letter is an 8×8 bitmap scaled 8×, so a cell is 64×64. Cell index is `x[9:6]`, bitmap column `x[5:3]`, row `y[5:3]`: just bit slices. A message ROM maps (state, line, cell) → letter; a glyph ROM maps letter → bits.

**Why no tearing?** All game state changes only on `frame_tick`, which happens at `vCount` 516, in vertical blanking. The whole visible frame sees one frozen state.

### Clocking and timing

**How many clocks does the design have?** One for our logic: `ClkPort`, 100 MHz. The skeleton's `display_controller` divides it internally to 25 MHz for its counters; we left that untouched. `frame_tick` and `play_tick` are one-cycle enables, never clocks.

**Why not run the game on the 25 MHz clock?** It is internal to the skeleton and made from flip-flops, not a clock manager. Using a ripple-derived clock elsewhere invites skew and crossing problems. Enables on one clock are the standard safe approach.

**How is `frame_tick` generated, and why the edge detector?** `vCount` holds each value for 4 board clocks, so `vCount >= 516` is true for many cycles. Three flops and `vb1 & ~vb2` give a pulse exactly one cycle long, once per frame. Two of those flops also synchronize the signal from the 25 MHz domain.

**What is your critical path, and how did you meet timing?** Row select → level ROM → subtract → 20-way bit select → FSM. We register `lane_p/off_p` in `lane_engine` and the outputs of `collision`, which splits it into short stages. Those values change once per frame, so the extra cycles don't matter. (Have your WNS number from `build/timing_summary.rpt` ready.)

**Is the renderer timed?** It is combinational from the counters to the pins, like the skeleton. A pixel lasts 40 ns, so brief glitches at pixel boundaries are not visible.

### Inputs

**How does debouncing work?** Two flops synchronize the button. A counter runs while the synchronized input differs from the stable level, and resets if they agree. Only after 2^21 cycles (~21 ms) of steady difference is the new level accepted, and a one-cycle pulse is sent on a press only.

**Why do you need `input_latch`?** The pulse is 1 cycle; the game only acts on the 1 cycle of `frame_tick` every 16.7 ms. The latch holds the press until the next frame tick consumes it. If both land on the same cycle, set wins, so nothing is lost.

**Holding a button: why only one hop?** The debouncer pulses once on the 0→1 change of the stable level. Holding produces no further edges.

**Two buttons in the same frame?** One action per frame, priority up > down > left > right. The latch clears all requests at the frame tick, so the lower-priority press is dropped. In practice the 21 ms debounce makes this rare.

**Can one button register twice in one frame?** No. Press, release and press again each need 21 ms of stable input, more than one 16.7 ms frame.

**What about metastability?** Every asynchronous input goes through two flops: buttons (in the debouncer), switches (`crossy_top.v:51-60`) and `CPU_RESETN` (`crossy_top.v:25-30`).

### Game logic

**Walk me through the state machine.** TITLE → PLAY on BtnC. From PLAY: goal → LEVEL_CLEAR (2 s, +100), death → DEATH (1 s, lives −1), BtnC → PAUSE. DEATH returns to PLAY with a respawn if lives remain, else GAME_OVER. LEVEL_CLEAR loads the next level, or WIN after level 5. WIN and GAME_OVER return to TITLE on BtnC. Reset goes to TITLE from anywhere.

**What if two things happen on the same frame?** Priority is goal > death > pause. Reaching the goal on the tick the timer hits 0 clears the level.

**How does pause freeze everything?** Motion, the timer and scoring all run only on `play_tick = frame_tick && state == PLAY`. In PAUSE, `play_tick` is never high, so nothing changes.

**How does the chicken ride a log?** On a river row, if no hop is requested, `player_x` moves by the lane's speed in its direction on the same `play_tick` as the offset. Same speed, same tick, so the chicken stays fixed on the log.

**What happens when it steps off a log onto grass?** It snaps to the nearest tile next frame: `{x[9:5] + x[4], 5'b0}`. Bit 4 means "at least half a tile", so 47 → 32 and 48 → 64. At most 16 px.

**How are collisions detected?** Three sample points on the chicken's 24 px body: left (x+4), right (x+27), centre (x+16), each checked with the same `occupied()` the renderer uses. Road: dead if left or right is on a car. River: dead if the centre is not on a log. Plus `carried_off` and timer = 00.

**Why share the lookup between collision and drawing?** So that a death always matches what the player sees. Any mismatch would be a single-function bug.

**How is the score kept, and why can't you farm it by hopping back and forth?** BCD digits. `best_row` remembers the furthest row this level; +10 only when a forward hop beats it. It resets on a new level, not on respawn.

**How does the BCD adder work?** Add to the tens digit; if the sum ≥ 10, subtract 10 and carry into hundreds, then thousands (`game_fsm.v:161-169`). Max score is 1,200, so four digits suffice.

**How does the timer work?** `frame_cnt` counts 60 play_ticks = 1 s. Then the BCD timer decrements: if ones is 0, ones becomes 9 and tens decrements. It stops at 00, which counts as a death.

**How are levels stored?** A combinational ROM: `case ({level, row})` gives a 26-bit descriptor. Only road and river rows need entries; everything else defaults to grass. `lane_engine` has 15 copies, each with a fixed row, so each synthesizes to a few gates.

**How do levels get harder?** Roads 2/4/5/6/7, rivers 1/2/4/4/5, speeds 1 → 3–4 px/frame, tighter car patterns, smaller logs, and shorter timers 60/60/50/45/40 s.

### Hardware, process and requirements

**How do you avoid latches?** Every combinational `always @(*)` assigns a default to every output at the top, and every `case` has a `default`. Sequential blocks use only `<=`. Check: zero latches in the utilization report.

**Why no `initial` blocks?** They are not a run-time reset. We use a synchronous reset so CPU_RESET works from any state. On power-up all flops are 0, which is TITLE anyway.

**How did you test it?** 14 self-checking testbenches in Icarus, one per module plus two integration tests. A bot plays all five levels while an independent model predicts every death; mutation tests show the checks catch bugs. See section 6.

**The course says switches and buttons are controls. Where are the switches?** SW2–SW0 select the starting level, read when BtnC starts the game. Buttons are the natural Crossy Road controls; switches serve as level select, which also makes demoing level 5 easy.

**What did you take from the skeleton?** `display_controller.v` unchanged; port names from `vga_top.v`; the pin file `vga_demo.xdc` (copied, extra pins uncommented); the segment table from `counter.v`. `renderer` replaces `vga_bitchange`.

**What changed from the proposal?** Nothing in scope. Additions: debug state LEDs, the timer on the seven-segment display, a debug start-level switch, and timed DEATH/LEVEL_CLEAR holds.

**What would you add with more time?** Pixel-art sprites from small ROMs, sound on the audio jack, an endless mode with LFSR-generated lanes, train lanes, and a high score.

## 9. Known quirks, limitations and stretch goals

None of these break the game, but a sharp proctor may find them. Knowing them first reads as understanding, not as a bug.

| Quirk | Explanation |
| --- | --- |
| Level digit shows `0` after programming, `1` after CPU_RESET | No `initial` blocks, so flops power up at 0. State 0 is TITLE, so the game is correct; only the level register differs until a game starts. |
| One extra frame of motion when PLAY ends | `play_tick` is high on the same tick the FSM leaves PLAY, so lanes advance once more and a pending hop still runs. At most one frame, 16.7 ms. |
| Death is detected one frame after the overlap | Collision is registered and sampled at the next frame tick. The overlap is visible for one frame before the chicken turns red. |
| `frame_tick` samples a 25 MHz-domain counter | Vivado does not time that crossing. It is synchronized by two flops, and because the 25 MHz clock is derived from 100 MHz the phase is fixed. Board check: motion should be perfectly even. |
| Two buttons in one frame: only one acts | One action per frame by design (up > down > left > right). |
| `lane_lookup` is a function, not a module | DESIGN.md counts it as a module; it lives as `occupied()` in `crossy_defs.vh`. Tested by `tb_lane_lookup`. |
| Switches used only for start level | Course text says switches and buttons are controls; see the answer in section 8. |
| Timescale lines in every file | Only to stop Icarus warnings, because the skeleton file has one. No effect on synthesis. |

**Remaining work (milestone 10).** Run the full acceptance checklist on the board (DESIGN.md section 12): 20 taps = 20 hops, edges ignored, car and water deaths, log carry-off, timer death, respawn, GAME OVER, LEVEL CLEAR, YOU WIN, score rules, pause, CPU_RESET from every state, display and LEDs, timing clean, and a person clearing level 5. Tune speeds and patterns in `level_rom.v` if level 5 is too hard.

**Cut order if something fails on the day:** text screens (background colours still distinguish states), then pause, then the timer, then levels 4–5. Keep collision and input reliability.

**Stretch goals (not started):** pixel-art sprites from 32×32 ROMs, sound, endless mode with LFSR lanes, train lanes with a warning light, best score kept until reset.
