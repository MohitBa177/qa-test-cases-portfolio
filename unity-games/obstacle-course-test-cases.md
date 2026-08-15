# Test Cases — Obstacle Course Game (Unity Game)

**Game summary:** Player controls a character that must run, jump, and dodge through a course of obstacles to reach the finish point.

**Platform:** PC (Unity Editor / Standalone Build)
**Test type coverage:** Functional, Physics/Collision, Input, UI, Edge Case, Regression

| Test ID | Description | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| OC-001 | Verify player movement (forward/back/left/right) | Game loaded, player at start | 1. Press each movement key individually | Player character moves in the corresponding direction at expected speed | High |
| OC-002 | Verify jump input clears standard obstacle height | Player approaching a jumpable obstacle | 1. Approach obstacle<br>2. Press jump at correct timing | Player clears the obstacle without collision | High |
| OC-003 | Verify collision with obstacle registers as a hit/fail | Player approaching obstacle | 1. Run into obstacle without jumping/dodging | Collision registers, player takes damage / loses a life / restarts, as designed | High |
| OC-004 | Verify player cannot jump while already airborne (no double-jump unless intended) | Player mid-jump | 1. Press jump once<br>2. Press jump again while airborne | No second jump occurs (unless double-jump is an intended mechanic — confirm against design doc) | High |
| OC-005 | Verify finish line triggers course completion | Player near finish line | 1. Cross the finish line | "Level complete" state triggers, time/score recorded, appropriate UI shown | High |
| OC-006 | Verify player collider matches visible character model | Game loaded | 1. Move player close to obstacle edges from multiple angles | Collision boundaries feel accurate to what's visually shown — no invisible-wall or pass-through feel | Medium |
| OC-007 | Verify player falling off course triggers respawn/fail state | Course has a pit/void area | 1. Move player off the course edge | Player respawns at last checkpoint or restart point, does not fall indefinitely | Medium |
| OC-008 | Verify checkpoint system saves progress correctly | Course has checkpoints, player has passed checkpoint 1 | 1. Pass checkpoint 1<br>2. Fail/die after checkpoint 1 | Player respawns at checkpoint 1, not at course start | Medium |
| OC-009 | Verify timer starts and stops correctly | Game loaded | 1. Start run, observe timer<br>2. Cross finish line, observe timer stop | Timer starts on run begin, stops precisely at finish line crossing, displays accurate elapsed time | Medium |
| OC-010 | Verify obstacles behave consistently across repeated attempts | Player has failed and restarted the course | 1. Run the course multiple times | Obstacle positions, timing, and movement patterns (if animated) are consistent each run, unless randomization is an intended feature | Medium |
| OC-011 | Boundary — testing jump timing at the very edge of the input window | Player approaching obstacle | 1. Attempt jump just before / just after the "ideal" timing window | Confirm the forgiveness window (coyote time) behaves as intended, neither too strict nor too lenient | Low |
| OC-012 | Verify UI (timer, lives, score) updates in real time without lag | Game loaded, player actively playing | 1. Observe UI elements during gameplay | All UI values update immediately in sync with game state, no delayed or stale values | Low |

---

### Sample defect found during testing

**OC-BUG-001 — Player briefly passes through obstacle when jump is pressed at the exact frame of collision**
- **Steps to Reproduce:** Time a jump input to occur on the same frame the player's collider first touches an obstacle's collider.
- **Expected:** Either the jump succeeds cleanly and clears the obstacle, or the collision registers and blocks the jump — one deterministic outcome.
- **Actual:** In rare cases, the player briefly overlaps with the obstacle geometry for a single frame before the jump takes effect, causing a visual glitch (though gameplay outcome remains correct).
- **Likely cause:** Order of operations between the physics update and input-driven jump velocity application within the same frame.
- **Suggested fix:** Apply jump velocity within `FixedUpdate` consistently rather than mixing `Update`/`FixedUpdate` timing for physics-affecting input.
- **Severity:** Low (visual only, does not affect gameplay outcome)
