# Test Cases — Rocket Boost (Unity Game)

**Game summary:** Player controls a rocket using thrust and rotation to navigate through a level filled with obstacles, reaching a designated landing pad without crashing.

**Platform:** PC (Unity Editor / Standalone Build)
**Test type coverage:** Functional, Physics/Collision, Input, UI, Edge Case, Regression

| Test ID | Description | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| RB-001 | Verify thrust input moves rocket upward | Game loaded, rocket on launch pad | 1. Press/hold thrust key (e.g. Space)<br>2. Observe rocket movement | Rocket accelerates upward in the direction it's facing, thrust particle effect plays | High |
| RB-002 | Verify rotation input rotates rocket left/right | Game loaded, rocket idle | 1. Press left rotation key<br>2. Press right rotation key | Rocket rotates smoothly in the corresponding direction without affecting velocity unexpectedly | High |
| RB-003 | Verify collision with obstacle triggers crash state | Game loaded, obstacle present in level | 1. Fly rocket directly into an obstacle | Crash sequence triggers (explosion/particle effect), level reloads or shows "game over" state | High |
| RB-004 | Verify successful landing on landing pad | Rocket near landing pad, low velocity | 1. Approach landing pad slowly and aligned<br>2. Touch down on pad | "Success" state triggers, level transitions or shows win UI | High |
| RB-005 | Verify landing at excessive speed counts as crash | Rocket approaching pad at high velocity | 1. Approach landing pad at high speed<br>2. Touch pad | Crash state triggers instead of success, even though rocket touched the pad | High |
| RB-006 | Verify rocket does not pass through solid geometry | Game loaded, wall/obstacle present | 1. Fly rocket at a wall at various angles/speeds | Rocket collides and does not clip through geometry regardless of speed | High |
| RB-007 | Verify fuel/thrust particle effect only plays while thrust key is held | Game loaded | 1. Hold thrust key, release, hold again | Particle effect starts/stops in sync with key press/release, no effect lingers after release | Medium |
| RB-008 | Verify pause functionality during flight | Game loaded, rocket mid-flight | 1. Press pause key/button | Game freezes (physics + input), pause menu displays, rocket state preserved on resume | Medium |
| RB-009 | Verify level restarts correctly after crash | Rocket has crashed | 1. Trigger crash<br>2. Wait for/trigger restart | Rocket resets to starting position and rotation, obstacles reset to original state, no leftover particle effects from previous attempt | Medium |
| RB-010 | Verify simultaneous thrust + rotation input | Game loaded | 1. Hold thrust and rotation keys together | Rocket thrusts and rotates simultaneously without input conflicts or dropped inputs | Medium |
| RB-011 | Boundary — rocket flying off-screen/level bounds | Game loaded | 1. Fly rocket beyond the level's visible boundary | Game handles this gracefully (camera follows, boundary wall, or reset) rather than rocket flying indefinitely into void or breaking physics | Low |
| RB-012 | Verify camera follows rocket smoothly | Game loaded, rocket moving | 1. Move rocket in various directions at various speeds | Camera tracks rocket without jitter, clipping, or lag that obscures gameplay | Low |

---

### Sample defect found during testing

**RB-BUG-001 — Rocket clips through obstacle at high velocity**
- **Steps to Reproduce:** Apply max thrust toward a thin obstacle from a distance, allowing rocket to build high velocity before impact.
- **Expected:** Rocket collides with the obstacle and triggers crash state.
- **Actual:** At sufficiently high velocity, the rocket's collider passes through the obstacle's collider without triggering a collision event (tunneling).
- **Likely cause:** Discrete collision detection not registering fast-moving colliders between physics frames.
- **Suggested fix:** Set the rocket's Rigidbody Collision Detection mode to "Continuous" or "Continuous Dynamic" in the Unity Inspector.
- **Severity:** High (breaks core game rule)
