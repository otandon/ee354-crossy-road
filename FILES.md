# What each file does

One entry per file in the repository, grouped by folder. For how the pieces fit together, see `STUDY_GUIDE.md`; for the full specification, see `DESIGN.md`.

## Top level

| File | What it is |
| --- | --- |
| `README.md` | Short project summary: what the game is, who is on the team, where things live, and the two commands to simulate and build. |
| `DESIGN.md` | The specification: requirements, architecture, data formats, port lists for every module, the state machine, reference logic, pin map, test plan and milestones. |
| `PROGRESS.md` | Running status log, one entry per milestone: what was built, which testbenches pass, what is still unverified, and the board checklist for that step. Also lists the places where the spec was ambiguous and how each was resolved. |
| `STUDY_GUIDE.md` | Presentation prep: overview, how to run, architecture, module walkthrough with line numbers, design choices, verification, code locator and likely proctor questions. |
| `FILES.md` | This file. |
| `proposal.pdf` | The approved project proposal: game description, rules, expected look, state diagram, timeline and task split. |
| `class_requirements.pdf` | The EE354 project requirements and deadlines the project is graded against. |
| `.gitignore` | Keeps generated output out of git: `build/`, simulation files (`.vvp`, `.vcd`), Vivado logs and project folders, and macOS `.DS_Store`. |

## `src/` — the hardware (synthesizable Verilog)

Listed in signal-flow order: shared definitions, top level, input, game logic, output.

| File | What it does |
| --- | --- |
| `crossy_defs.vh` | Shared header included by every module. Holds every constant once: game state codes, lane kinds, colours, the car/log pattern library, chicken size and start position, lives, hold times, per-level timers and debounce length. Also holds `occupied()`, the one function that answers "is there a car or log at this x on this lane?", used by both drawing and collision. |
| `crossy_top.v` | Top-level module that goes on the board. Keeps the skeleton's pin names, synchronizes the reset button and switches, makes `frame_tick` (one pulse per frame at the start of vertical blanking), instantiates and wires every other module, and drives the VGA pins, seven-segment display and LEDs. |
| `display_controller.v` | From the course skeleton, unchanged. Generates the VGA timing: `hSync`, `vSync`, the `hCount`/`vCount` position counters and `bright` (inside the visible area). Divides the 100 MHz clock to 25 MHz internally. |
| `debouncer.v` | One per button (five in total). Synchronizes the raw button, waits about 21 ms for it to stop bouncing, and outputs a single one-clock pulse per press. Holding a button gives one pulse. |
| `input_latch.v` | Remembers each button pulse until the next `frame_tick`, when the game reads it, then clears. Without it, a one-clock pulse would almost never line up with the one-clock frame tick. |
| `game_fsm.v` | The game's brain. Holds the state (title, play, pause, death, level clear, game over, win), the level, lives, the countdown timer and the score (both in BCD). Decides transitions, and makes `play_tick`, the enable that lets things move only during PLAY. |
| `player_ctrl.v` | The chicken. Tracks its x position (pixels) and row, applies hops, ignores hops into screen edges, carries it along on logs, snaps it to the grid when it lands, flags `carried_off` at a screen edge, and reports reaching the goal and each new row (for scoring). |
| `level_rom.v` | The five level layouts. Given a level and a row, returns that row's 26-bit lane descriptor: kind (grass, road, river, goal), direction, speed and 20-bit car/log pattern. Speeds are named constants at the top for tuning. |
| `lane_engine.v` | Moves the lanes. Keeps one scroll offset per row, advanced every `play_tick` by the row's speed and wrapped at 640 px. Answers two lookups: the row the renderer is drawing, and the row the chicken is on (registered, for timing). |
| `collision.v` | Checks the chicken's row at three points on its body (left, right, centre) with `occupied()`. Reports `hit_car` if either edge touches a car, `in_water` if the centre is not on a log. |
| `renderer.v` | Picks the colour of each pixel as the screen is scanned. Converts the VGA counters to screen x/y and tile row, then draws by priority: blanking, text, end-screen backgrounds, chicken, car or log, lane background. Replaces the skeleton's `vga_bitchange.v`. |
| `text_overlay.v` | Draws the big block-letter messages (CROSSY ROAD, PAUSED, LEVEL CLEAR, GAME OVER, YOU WIN). A message table picks the letter for each screen cell; a font table gives the letter's 8×8 bitmap, drawn 8× larger. |
| `ssd_driver.v` | Runs the eight-digit seven-segment display, lighting one digit at a time fast enough to look steady. Shows `L`, level, timer (2 digits), score (3 digits) and a fixed `0`. Adapted from the skeleton's `counter.v`. |

## `sim/` — testbenches (simulation only, not built into hardware)

Each one is self-checking: it compares the module's outputs with expected values and ends by printing `PASS tb_<name>` or `FAIL tb_<name>`. Run them with `scripts/sim.sh`.

| File | What it tests |
| --- | --- |
| `tb_lane_lookup.v` | The `occupied()` function: millions of checks across every offset, both pattern ends and the wrap point at 640. |
| `tb_level_rom.v` | All five layouts match the design table: lane kinds, directions, speeds, and that each level is at least as hard as the one before. |
| `tb_lane_engine.v` | Lane offsets match a simple model for 700 frames at every speed, wrap correctly in both directions, stop without `play_tick`, and reset on a new level. |
| `tb_debouncer.v` | One pulse per real press; none for releases, glitches or short spikes; one for a bouncy press; ten presses give ten pulses. |
| `tb_input_latch.v` | A press is held until the frame tick, then cleared; a press arriving on the tick itself is kept. |
| `tb_player_ctrl.v` | Hops move one tile; edges block hops; log riding at every speed; `carried_off` at both edges; grid snapping; each row scores only once per level. |
| `tb_collision.v` | Cars touching only the left or right edge, near misses, cars split across the screen edge, and standing on or just off a log end. |
| `tb_game_fsm.v` | Every state transition, priorities when events coincide, death and level-clear hold times, game over after three deaths, win after level 5, and reset from every state. |
| `tb_score_timer.v` | BCD score carries (90→100, 990→1000), timer borrows (60→59, 10→09), 60 frames per second, timer running out causes a death, and freezing during pause. |
| `tb_renderer.v` | Every colour, the exact edges of cars, logs and the chicken, the red chicken on death, end-screen backgrounds, text priority, and black during blanking. |
| `tb_text_overlay.v` | Every pixel of every screen's text against an independent font model. |
| `tb_ssd_driver.v` | Digit scan order and timing, and the correct segments for 0–9 and L. |
| `tb_playthrough.v` | Integration test of the game logic: a bot plays all five levels while an independent rules model predicts every death. |
| `tb_top.v` | The whole design with the real VGA timing for two frames: sync signals, black blanking, one frame tick per frame, title then level 1 on screen, and the display reading `L1 60 0000`. |

## `constr/` — pin constraints

| File | What it does |
| --- | --- |
| `crossy.xdc` | Maps every top-level port to a physical pin on the Nexys A7 and sets the 100 MHz clock constraint. A copy of the skeleton's `vga_demo.xdc` with the reset, extra buttons, switches and LEDs uncommented. |

## `scripts/` — tools

| File | What it does |
| --- | --- |
| `sim.sh` | Runs the testbenches on the Mac with Icarus Verilog. `scripts/sim.sh` runs all of them; `scripts/sim.sh player_ctrl` runs one. Prints PASS/FAIL per testbench and exits with an error if any fail. Logs go to `build/sim/`. |
| `build.tcl` | Vivado batch build for the VM: reads the sources and constraints, synthesizes, places, routes, writes timing and utilization reports and the bitstream to `build/`. Run with `vivado -mode batch -source scripts/build.tcl`. |

## `skeleton/` — original course files (reference only, never built)

| File | What it is |
| --- | --- |
| `vga_top.v` | The course demo's top module. `crossy_top.v` replaces it and keeps its port names. |
| `vga_bitchange.v` | The course demo's drawing module. `renderer.v` replaces it. |
| `counter.v` | The course demo's seven-segment driver. `ssd_driver.v` is adapted from it. |
| `vga_demo.xdc` | The course demo's pin file. `constr/crossy.xdc` is a copy of it with more pins enabled. |

## `build/` — generated output (not in git)

Created by the scripts: simulation logs in `build/sim/`, and on the VM the bitstream `crossy_top.bit`, timing and utilization reports, and Vivado checkpoints. Safe to delete; the scripts recreate it.
