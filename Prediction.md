# Prediction

When you press a key, the server needs a moment to answer. If the client waited for it, every step would feel late. So the client **predicts**: it runs your movement itself, right away, and shows you where you'll be. When the server's answer arrives, the client checks its guess. If they disagree, that's a **prediction miss**, and you get nudged to where the server says you are.

Misses show as jitter or little jumps. OpenTech2 fixes several causes of them.

## Movement is game code

In stock Quake II, the engine had its own copy of the player movement code for prediction. A mod that changed movement (higher jumps, say) made every jump a miss.

In OpenTech2 the movement code lives in the game library. The server runs the game's copy, and the client predicts with the very same copy (the `optech2_pmove` extension, see [[Game Library Extensions]]). Change movement in a mod and prediction follows. The test mod doubles the jump height with no misses.

Re-release game libraries bring their own movement code too. The server sends their full movement state (exact position, velocity, all 16 movement flags, timers in milliseconds, view height) in a protocol 2027 block, so client and server agree exactly.

## Lifts

Stock Quake II predicted your position against where a lift was one tick ago. So standing on a moving lift gave a correction of about 3 units every frame: the familiar elevator jitter.

With `cl_predict_movers 1` (the default), prediction moves lifts and platforms ahead by their speed, and carries you along with the one under your feet. The error while standing drops from about 3.4 units to under 1.

## Other fixes

- In re-release games, projectiles and dead monsters are sent to the client as not solid. The server already let you pass through them, but the client's prediction used to bump into blaster bolts and push you up to 19 units.
- The miss check stores your exact position, so when a server frame confirms the same input twice it no longer counts as a miss.
- `cl_showmiss` doesn't report misses while single player is paused (no prediction runs then).

## Seeing it

| | |
|---|---|
| `cl_showmiss 1` | prints each miss |
| `cl_showmiss 2` | prints each axis of a miss |
| `cl_predict 0` | turns prediction off, to feel the difference |

## Known misses

- Jumping on a moving lift can miss a tick around takeoff and landing.
- In re-release games, being hit in combat can give 3-7 unit misses for a few frames.

The checks `pmove`, `lift` and `rr-prediction` cover prediction (see [[Testing]]).
