# Sample Bug Reports

These are written in a standard bug-tracking format (similar to how they'd be logged in Jira), pulled from the defects identified during test execution documented in this repository.

---

## BUG-001

**Title:** Rocket clips through obstacle at high velocity
**Project:** Rocket Boost (Unity Game)
**Environment:** Unity Editor 2022.3 LTS, Windows 11
**Severity:** High
**Priority:** High
**Status:** Open

**Steps to Reproduce:**
1. Position rocket at a distance from a thin obstacle.
2. Apply maximum thrust directly toward the obstacle to build high velocity.
3. Observe rocket passing through the obstacle on impact.

**Expected Result:** Rocket collides with the obstacle and triggers the crash sequence.

**Actual Result:** At high velocity, the rocket's collider tunnels through the obstacle without registering a collision.

**Suggested Fix:** Change the Rigidbody's Collision Detection setting from Discrete to Continuous (or Continuous Dynamic) in the Unity Inspector.

---

## BUG-002

**Title:** Player briefly overlaps obstacle geometry on frame-perfect jump timing
**Project:** Obstacle Course Game (Unity Game)
**Environment:** Unity Editor 2022.3 LTS, Windows 11
**Severity:** Low
**Priority:** Low
**Status:** Open

**Steps to Reproduce:**
1. Approach an obstacle and time a jump input to land on the exact frame the player's collider first touches the obstacle.
2. Observe a brief visual overlap before the jump takes effect.

**Expected Result:** A single deterministic outcome — either a clean jump or a blocked collision — with no visual overlap.

**Actual Result:** A one-frame visual glitch occurs where the player model overlaps the obstacle before the jump resolves. Gameplay outcome is unaffected.

**Suggested Fix:** Apply jump velocity consistently within `FixedUpdate` rather than mixing frame-rate-dependent `Update` calls with physics-driven movement.

---

## BUG-003

**Title:** Login error message reveals whether an email is registered
**Project:** Login & Dashboard Flow (Generic Web App)
**Environment:** Chrome 126, desktop
**Severity:** Medium
**Priority:** Medium
**Status:** Open

**Steps to Reproduce:**
1. Attempt to log in using a registered email with an incorrect password. Note the error message.
2. Attempt to log in using an email that is not registered at all. Note the error message.
3. Compare the two messages.

**Expected Result:** Both failed login attempts should return the same generic error message, regardless of whether the email exists in the system.

**Actual Result:** The system returns "Incorrect password" for registered emails and "No account found" for unregistered emails, allowing an attacker to enumerate valid user accounts (username/email enumeration vulnerability).

**Suggested Fix:** Standardize both failure paths to return a single generic message, e.g. "Incorrect email or password."
