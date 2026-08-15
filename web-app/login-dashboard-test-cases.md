# Test Cases — Login & Dashboard Flow (Generic Web Application)

**Scope:** A standard login page and post-login dashboard, representative of the kind of flow found in most SaaS / admin web applications.

**Test type coverage:** Functional, UI/UX, Input Validation, Error Handling, Responsiveness, Security-basics, Regression

## Login Page

| Test ID | Description | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| LG-001 | Verify login succeeds with valid credentials | User has a valid account | 1. Enter valid username/email<br>2. Enter valid password<br>3. Click Login | User is authenticated and redirected to the dashboard | High |
| LG-002 | Verify login fails with incorrect password | User has a valid account | 1. Enter valid username<br>2. Enter incorrect password<br>3. Click Login | Login is rejected, clear error message shown (e.g. "Incorrect username or password"), no account/email details leaked in the error | High |
| LG-003 | Verify login fails with non-existent username | — | 1. Enter a username that doesn't exist<br>2. Enter any password<br>3. Click Login | Login rejected with a generic error message (should not reveal whether the username exists, for security) | High |
| LG-004 | Verify empty field validation | — | 1. Leave username and/or password blank<br>2. Click Login | Inline validation messages appear (e.g. "This field is required"), form does not submit | High |
| LG-005 | Verify email/username field rejects clearly invalid formats | — | 1. Enter malformed input (e.g. "abc@", spaces only, special characters) | Field-level validation catches the issue before submission, or server returns a clear error | Medium |
| LG-006 | Verify password field masks input | — | 1. Type into password field | Characters are masked (dots/asterisks), with optional "show password" toggle working correctly if present | Medium |
| LG-007 | Verify "Forgot Password" link/flow works | Login page loaded | 1. Click "Forgot Password"<br>2. Follow flow | User is taken to password reset flow, receives reset instructions via valid channel (email/SMS) | Medium |
| LG-008 | Verify account lockout / rate limiting after repeated failed attempts | — | 1. Attempt login with wrong password multiple times in a row | After a defined threshold, account is temporarily locked or CAPTCHA is triggered, preventing brute-force attempts | High |
| LG-009 | Verify SQL injection / script injection attempts are safely handled | — | 1. Enter common injection strings (e.g. `' OR '1'='1`, `<script>alert(1)</script>`) into username/password fields | Input is sanitized/escaped, no script executes, no unauthorized access granted, no server error exposing stack trace | High |
| LG-010 | Verify login page renders correctly on mobile viewport | — | 1. Open login page on a mobile-sized viewport (e.g. 375px width) | Layout adjusts responsively, no overlapping elements, fields remain usable | Medium |
| LG-011 | Verify "Remember Me" checkbox persists session as expected | — | 1. Check "Remember Me"<br>2. Log in<br>3. Close and reopen browser | Session persists per the checkbox's intended behavior; unchecking it should NOT persist the session beyond the browser session | Low |
| LG-012 | Verify keyboard-only navigation (Tab, Enter) works through the login form | — | 1. Use only Tab and Enter to navigate and submit the form | All fields and the submit button are reachable and usable via keyboard alone (accessibility basic check) | Medium |

## Dashboard (Post-Login)

| Test ID | Description | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| DB-001 | Verify dashboard loads correct user-specific data | Logged in as a specific test user | 1. Land on dashboard after login | Data shown (name, stats, widgets) matches the logged-in user, not cached/stale data from another session | High |
| DB-002 | Verify logout functionality | User logged in, on dashboard | 1. Click Logout | User session ends, redirected to login page, cannot use browser "Back" button to re-access dashboard without logging in again | High |
| DB-003 | Verify session expires after prolonged inactivity | User logged in and idle | 1. Leave the dashboard idle past the defined session timeout | User is logged out automatically or prompted to re-authenticate | Medium |
| DB-004 | Verify dashboard UI elements load correctly with a slow network | User logged in | 1. Throttle network speed (e.g. via browser dev tools)<br>2. Reload dashboard | Loading states/skeletons display appropriately, no broken layout while data loads | Low |
| DB-005 | Verify unauthorized direct URL access redirects to login | User is logged out | 1. Attempt to navigate directly to a dashboard URL without logging in | User is redirected to the login page, dashboard content is never briefly exposed | High |

---

### Sample defect found during testing

**LG-BUG-001 — Error message reveals whether an email is registered**
- **Steps to Reproduce:** Attempt login with a registered email + wrong password, then with an unregistered email + any password.
- **Expected:** Both cases return the same generic error message.
- **Actual:** The registered-email case returns "Incorrect password" while the unregistered case returns "No account found," allowing an attacker to enumerate valid accounts.
- **Suggested fix:** Standardize both error paths to a single generic message such as "Incorrect email or password."
- **Severity:** Medium (security/information disclosure issue, not a functional break)
