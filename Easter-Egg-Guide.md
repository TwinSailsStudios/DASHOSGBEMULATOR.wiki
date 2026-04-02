# Easter Egg Guide

Five hidden secrets built into DASH OS. Find them all.

---

## Rainbow Mode

**Unlock:** Enter the Konami Code on the controller

```
Up Up Down Down Left Right Left Right B A
```

**What it does:** Triggers a rainbow color cycling effect across the UI. All theme colors shift through the spectrum. Enter the code again to disable it.

**Where to enter it:** From the ROM menu or in-game. Works anywhere the controller is connected.

---

## Snake Game

**Unlock:** Watch the credits sequence all the way to the end without skipping

**What it does:** After the credits finish, a fully playable Snake game launches on the display. Uses the D-Pad to control direction. The game ends when you hit a wall or yourself.

**How to access credits:** From the ROM menu, navigate to the credits option. Sit through the whole thing — skipping cancels the unlock.

---

## Dev Mode

**Unlock:** Press Select exactly 10 times while inside the settings screen (X+Y to open settings)

**What it does:** Unlocks a hidden developer overlay showing internal diagnostics — heap fragmentation map, SD read counter, bank switch log, and raw FPS without smoothing. Useful for debugging and optimization work.

**To disable:** Press Select 10 more times to toggle it off, or restart the board.

---

## Matrix Mode

**Unlock:** Hold **X + Y + Start** simultaneously for 3 seconds

**What it does:** Replaces the display with a "Matrix falling characters" animation — green characters cascading down the 480x320 screen. Runs at ~15 FPS.

**To exit:** Press any button to return to whatever you were doing.

**Technical note:** Implemented with under 2KB of heap using fixed column state arrays — no dynamic allocation. See [[Future Work]] for the implementation target.

---

## Speedrun Timer

**Unlock:** Press **Start + Select + B + A** simultaneously

**What it does:** Activates a speedrun timer overlay on the game screen. The timer starts counting from zero and displays in the corner. Press the same combination again to stop and display your final time.

**Use case:** Time your runs of any game. The timer persists across save/load within the same session.

---

*Think there might be more? There might be. Keep exploring.*