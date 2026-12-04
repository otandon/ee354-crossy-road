# Crossy Road on FPGA — Presentation Study Guide

Om Tandon · Ahmed Ataelfadeel

A 20-minute version: what the project is, what each file does, why we built it this way, and what was hard. Read top to bottom.

## 1. The 30-second pitch

We built a five-level Crossy Road game in Verilog on the Nexys A7 FPGA, shown on a VGA monitor. You hop a chicken from the bottom of the screen to the yellow goal row at the top, dodging cars and riding logs across rivers. Each level adds more lanes and faster traffic. You have 3 lives, a countdown timer, and a score on the seven-segment display.

**Controls:** BtnU/D/L/R hop, BtnC starts and pauses, CPU_RESET goes back to the title. SW2–SW0 pick the starting level (handy for demoing level 5).

## 2. How it works, in five steps

1. **Buttons** are cleaned up (debounced) so one press = one hop, and the press is held until the game is ready to read it.
2. **Once per frame** (60 times a second), the game logic updates everything at once: the chicken moves, every lane of cars and logs slides over, and the game checks for death or reaching the goal.
3. **Each lane** is stored as a 20-bit pattern (one bit per tile: car/log or empty) plus a scroll offset. Moving a lane just means changing the offset.
4. **The screen is drawn live**: for every pixel, the renderer works out which lane it is in and whether a car, log or the chicken is there, then outputs a colour. No image is stored in memory.
5. **Outputs:** VGA for the picture, seven-segment for level / timer / score, LEDs for lives and the current game state.

```mermaid
flowchart LR
  BTN["Buttons"] --> DB["debouncer x5<br/>1 pulse per press"] --> IL["input_latch<br/>holds press until next frame"]
  DC["display_controller<br/>(skeleton) VGA timing"]
  subgraph Logic["Game logic (updates once per frame)"]
    FSM["game_fsm<br/>state, lives, timer, score"]
    PC["player_ctrl<br/>chicken"]
    LE["lane_engine + level_rom<br/>moving lanes"]
    CO["collision<br/>car / water"]
  end
  subgraph Out["Output"]
    RE["renderer + text_overlay<br/>VGA picture"]
    SSD["ssd_driver<br/>7-seg display"]
    LED["LEDs<br/>lives, state"]
  end
  IL --> Logic
  DC -- "frame_tick" --> Logic
  DC -- "pixel position" --> RE
  LE --> CO --> FSM
  PC --> CO
  Logic --> Out
```

## 3. What each file does

All the hardware is in `src/`. Each file is one module.

| File | In one line | Who |
| --- | --- | --- |
| `crossy_top.v` | The top level: connects every module to each other and to the board's pins. Also makes the once-per-frame tick. | Both |
| `crossy_defs.vh` | Shared constants (colours, speeds, timers, state names) and the `occupied()` function that says "is there a car/log here?" | Both |
| `display_controller.v` | From the course skeleton, unchanged. Makes the VGA sync signals and the pixel position counters. | Course |
| `debouncer.v` | Turns a bouncy button press into one clean pulse. Five copies, one per button. | Om |
| `input_latch.v` | Remembers a button press until the next frame, so no press is ever missed. | Om |
| `game_fsm.v` | The game's brain: which screen we're on, level, lives, timer, score. | Ahmed |
| `player_ctrl.v` | The chicken: hopping, stopping at the edges, riding logs. | Ahmed |
| `level_rom.v` | The five level layouts: which rows are road, river or grass, and how fast each moves. | Ahmed |
| `lane_engine.v` | Slides every lane of cars and logs a few pixels each frame, wrapping around the screen. | Om |
| `collision.v` | Checks if the chicken touches a car or is standing in water. | Ahmed |
| `renderer.v` | Picks the colour of every pixel on screen. | Om |
| `text_overlay.v` | Draws the big words: CROSSY ROAD, PAUSED, LEVEL CLEAR, GAME OVER, YOU WIN. | Om |
| `ssd_driver.v` | Runs the 8-digit display: level, timer, score. | Om |

**Other folders, in one line each:** `sim/` has a test for every module (14 total, all pass). `constr/crossy.xdc` maps signals to board pins. `scripts/sim.sh` runs the tests; `scripts/build.tcl` builds the bitstream in Vivado. `skeleton/` is the original course demo, kept for reference. `DESIGN.md` is our full spec. `FILES.md` has more detail on every file.

## 4. Design choices (and the one-line reason)

1. **No frame buffer: draw every pixel on the fly.** Storing a whole screen image needs a lot of memory; computing each pixel from the lane data needs none. It is also how the course skeleton already draws.
2. **Each lane is a 20-bit pattern + a scroll offset.** 20 tiles across the screen, one bit each. Moving a whole lane of cars is just adding to one number.
3. **The same `occupied()` function is used for drawing and for collision.** What you see is exactly what kills you. The chicken can never die next to a car it isn't touching.
4. **32-pixel tiles.** 32 is a power of 2, so finding which tile a pixel is in is just picking bits. No division hardware needed.
5. **One clock (100 MHz) for everything.** Instead of extra clocks, we use "tick" signals that are high for one cycle per frame. Fewer clocks means fewer timing problems.
6. **Update the game only between frames (in the blanking time).** The picture never changes halfway through drawing it, so there's no tearing or flicker.
7. **Score and timer stored as decimal digits (BCD).** They go straight to the seven-segment display with no binary-to-decimal conversion.
8. **Pause works by stopping the tick.** Everything that moves only moves on `play_tick`, which is off unless we're in PLAY. So pause freezes everything in one place.

## 5. Challenges and how we solved them

| Challenge | What went wrong / the risk | How we solved it |
| --- | --- | --- |
| **Button bounce** | A physical button flickers on/off for a few milliseconds, so one press could count as several hops. | Debouncer waits ~21 ms for the button to settle, then sends one pulse per press. Holding the button gives one hop. |
| **Missed button presses** | The debounced pulse lasts 10 ns, but the game only looks at buttons once every 16.7 ms. It would almost always miss it. | `input_latch` holds the press until the next frame reads it. |
| **Getting exactly one tick per frame** | The VGA counter stays at each value for 4 clock cycles, so a simple "is it blanking time?" check would fire many times per frame and move things too fast. | Edge detection: compare the signal with its value one cycle earlier, so the tick fires only once, on the rising edge. |
| **Screen alignment** | The skeleton's visible area starts one pixel later than expected and is 481 lines tall, which would shift or wrap the picture. | Use offsets 145 and 35 (read from the skeleton code), and ignore the 481st line. |
| **Cars jumping at the screen edge** | A 10-bit counter naturally wraps at 1024, not 640, so cars would disappear for a while and then pop back. | Wrap the scroll offset at 640 explicitly. |
| **Keeping the chicken on a log** | If the chicken and the log moved at different times or speeds, the chicken would slide off. | The chicken moves by the log's speed on the same tick the log moves. |
| **Fair collisions** | Too strict feels unfair; too loose lets you clip through cars. | Check 3 points on the chicken: either edge touching a car kills you; in a river only the centre has to be on a log. |
| **Meeting timing at 100 MHz** | The chain "find the chicken's lane, look it up, check for a car, update the state machine" is a long chain to fit in one 10 ns clock cycle. | Added registers in the middle. They only change once per frame, so a few cycles of delay is invisible. |
| **Testing was slow** | One real frame is 1.68 million clock cycles, too slow to simulate many frames. | Tests drive the frame tick directly every few clocks. Only the top-level test uses real VGA timing. |

## 6. Numbers to remember

| Thing | Number |
| --- | --- |
| Screen | 640×480 at 60 Hz, a 20×15 grid of 32 px tiles |
| Clock | 100 MHz board clock; VGA pixel rate 25 MHz |
| Levels / lives | 5 levels, 3 lives |
| Timers | 60, 60, 50, 45, 40 seconds |
| Score | +10 per new row, +100 per level, max 1,200 |
| Game states | 7: Title, Play, Pause, Death, Level Clear, Game Over, Win |
| Debounce time | about 21 ms |
| Lane speeds | 1 to 4 pixels per frame |
| Tests | 14 testbenches, all passing |

## 7. Quick Q&A

**What is the game?** Crossy Road: get the chicken to the top, avoid cars, ride logs. 5 levels, 3 lives, a timer and a score.

**How do you draw the screen?** Every pixel's colour is calculated as the monitor scans it, from which lane it's in and whether a car, log or the chicken is there. Nothing is stored in memory.

**How do cars move?** Each lane has an offset that goes up or down by its speed every frame and wraps at the screen width. Moving the offset slides every car in that lane at once.

**How do you detect a crash?** We check three points on the chicken (left, centre, right) against the lane, using the same function the screen uses to draw cars.

**How does the state machine work?** Title → Play on BtnC. From Play: reach the top → Level Clear; get hit → Death; BtnC → Pause. Death goes back to Play if you have lives left, otherwise Game Over. After level 5, Level Clear goes to Win. BtnC on Game Over or Win returns to Title.

**How does debouncing work?** The button has to stay in its new position for about 21 ms before we accept it, and then we send one pulse.

**How did you test it?** Every module has its own self-checking testbench that prints PASS or FAIL; there are 14 and all pass. One test has a bot play all five levels while a separate model predicts every death.

**What did you use from the course skeleton?** The VGA controller (unchanged), the pin file, the top-level port names, and the seven-segment digit table.

**How did you split the work?** Om did display and I/O (drawing, scrolling lanes, text, seven-segment display, buttons). Ahmed did game logic (state machine, chicken movement, collision, levels, scoring). We did the top level and testing together.

**Where do the switches come in?** SW2–SW0 choose the starting level, which also lets us jump to level 5 for the demo.

**What would you add with more time?** Pixel-art sprites instead of squares, sound, an endless mode, and a high score.

**Was it hard to meet timing?** The longest path was looking up the chicken's lane and checking for a car. We split it with registers; since the values only change once per frame, the extra delay doesn't matter.
