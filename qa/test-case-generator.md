# Test Case Generator

Generate test cases from a user story or acceptance criteria. Each test case is one row in a summary table, linked to a detail block at the end of the document.

## Workflow

1. **Read the story** from whatever the user gives: pasted text, a named file, or a folder (process each story file in it). Don't assume a fixed project layout. Extract the title, epic, acceptance criteria (ACs), UI/UX requirements, dependencies and flow diagrams. If the story has no ID or title, generate one and say so in the output header.
2. **Decide web or mobile app** (iOS/Android). For a mobile app, also apply the [Mobile App Rules](#mobile-app-rules). If it's unclear, ask the user.
3. **Generate test cases** in the sections below, covering every AC plus error paths, edge cases and non-functional concerns, within the [Scope](#scope) rules.
4. **Output** one document per story. Return it in the chat, or write a file if the user asks: `TC-US-[XXX]-[kebab-case-title].md`, saved next to the story or where the user says.

## Scope

Write only test cases that the story needs. Every test case must trace back to an AC, a UI/UX requirement, or a direct risk of the feature in the story (its own inputs, errors, security and layout).

- Cover every AC with at least one test case and cite it in Notes (`AC1`).
- Don't test features, screens or flows the story doesn't include. If another story covers it (e.g. OTP verification), mention the link in Notes instead of testing it.
- Don't write duplicates: one test case per behavior. Don't repeat the same check in Frontend, Backend and QA unless each level tests something different (e.g. frontend shows the inline error, backend rejects the request, QA checks the full flow).
- Skip focus areas below that don't apply. A story with no backend change gets no Backend test cases; a story with no UI gets no Frontend or Responsive test cases. Say so in one line under the section heading.
- The target counts are an upper guide, not a quota. Write fewer test cases when the story is small. Never pad to reach a number.

## Sections

### 1. Frontend Unit Test Cases

Component-level tests a frontend developer writes (e.g. Jest, React Testing Library, Vitest). Focus on:

- **Component rendering:** the UI shows the correct elements, fields and buttons
- **Client-side validation:** inline errors, format checks, field constraints
- **User interactions:** clicks, typing, focus/blur, hover states
- **State management:** form, loading, error and disabled states
- **Navigation:** redirects, link behavior, routing
- **Visual feedback:** toasts, spinners, success/error indicators
- **Accessibility:** ARIA labels, keyboard navigation, focus management

### 2. Backend Unit Test Cases

Service/API-level tests a backend developer writes (e.g. Jest, Mocha, pytest, JUnit). Focus on:

- **API endpoint behavior:** status codes, response bodies, headers
- **Server-side validation:** input sanitization, format enforcement, business rules
- **Database operations:** create, read, update, delete, constraints, transactions
- **Authentication and authorization:** token validation, role checks, session handling
- **Business logic:** uniqueness constraints, cross-field validation, state transitions
- **Security** (Type `Non-Functional`): password hashing, SQL injection, XSS, authentication bypass, rate limiting
- **Error handling:** graceful failures, correct error codes, meaningful messages

### 3. QA Test Cases

End-to-end scenarios a QA tester runs manually or automates (e.g. Cypress, Playwright, Selenium for web; Maestro, Appium for mobile apps). Split into four sub-sections:

- **3.1 Positive Scenarios:** happy path flows that confirm the feature works as intended.
- **3.2 Negative Scenarios:** invalid inputs, unauthorized access, duplicate data, error states.
- **3.3 Edge Cases:** boundary values, special characters, empty fields, max lengths, unusual but valid inputs, concurrent actions.
- **3.4 Responsive Test Cases:** layout and usability at 375px (mobile), 768px (tablet) and 1440px (desktop).

**Target counts per story** (upper guide, see [Scope](#scope)):

| Section | Simple | Moderate | Complex |
|---------|--------|----------|---------|
| Frontend Unit | 3–5 | 5–8 | 8–12 |
| Backend Unit | 3–5 | 5–8 | 8–12 |
| QA Positive | 2–3 | 3–5 | 5–7 |
| QA Negative | 2–4 | 4–6 | 6–8 |
| QA Edge Cases | 2–3 | 3–5 | 5–7 |
| QA Responsive / Device | 3–4 | 4–6 | 6–8 |

## Output Format

The document has the header, then sections 1, 2 and 3.1–3.4, each with its own summary table, then `## Test Case Details` with one detail block per test case in ID order. Separate the top-level sections with `---`. See the [Example](#example) for the full layout.

Every summary table has exactly these columns, in this order:

```markdown
| Test Case ID | Test Scenario | Type | Category | Priority | Automation | Status |
| --- | --- | --- | --- | --- | --- | --- |
| TC-001 | [Verify "Log in" on Choose Account Type opens Log In](#user-content-tc-001) | Functional | Positive | High | Yes | Not Run |
```

| Column | Values |
|--------|--------|
| **Test Case ID** | `TC-[NNN]`, zero-padded, numbered across the whole document from `TC-001` (don't restart per section) |
| **Test Scenario** | Concise "Verify ..." statement, linked to `#user-content-tc-[nnn]` (lowercase ID; GitHub adds the `user-content-` prefix to anchor ids) |
| **Type** | `Functional` (feature/behavior) or `Non-Functional` (performance, security, accessibility, responsiveness) |
| **Category** | `Positive`, `Negative`, `Edge Case`, `Responsive` (web) or `Device` (mobile). QA sub-sections fix it; frontend and backend cases use whichever of `Positive` / `Negative` / `Edge Case` fits |
| **Priority** | `High` (core flow or AC, blocks release), `Medium` (secondary or has a workaround), `Low` (cosmetic or rare) |
| **Automation** | `Yes` or `No` (manual only). Frontend and backend unit tests are always `Yes` |
| **Status** | `Not Run` when generating. Later: `Pass`, `Fail`, `Blocked`, `Skipped` |

Detail block:

```markdown
<a id="tc-[nnn]"></a>

### TC-[NNN] — [Test Scenario, same wording as the summary row]

- **Module:** [Functional area, e.g. "Registration Form", "User Registration API"]
- **Preconditions:** [User, data and navigation state before the test]
- **Steps:**
  1. [Specific action: what to click, enter or verify]
- **Test Data:** [Concrete, clearly fake values, e.g. `email: test@example.com`, or —]
- **Expected Result:** [Exact pass outcome: UI change, status code, error message, data state]
- **Actual Result:** —
- **Notes:** [AC reference, linked stories, edge case context]
```

Add these fields only when they apply:

- **Viewport:** after Module, on web responsive tests: `375px`, `768px` or `1440px`.
- **Platform**, **Device** and **Element ID:** mobile apps only, see below.

## Mobile App Rules

1. **Automation:** QA cases are automated with **Maestro** or **Appium**. Write steps as tap / enter text / swipe / assert actions on named elements, so they map directly to a Maestro flow or Appium script.
2. **Extra fields** in every QA detail block:
   - **Platform** (after Module): `iOS`, `Android` or `Both`.
   - **Element ID** (after Expected Result): the accessibility ID / `testID` of each element tapped or checked. Maestro finds elements with `id:` and Appium with `accessibility id`. If the story doesn't define IDs, propose snake_case IDs (`login_button`) and say so in Notes.
3. **Device tests replace responsive tests:** name sub-section 3.4 **Device Test Cases** and use Category `Device`. Test on a small phone (iPhone SE), a large phone (iPhone 15 Pro Max, Pixel 8 Pro) and a tablet (iPad, Android tablet). Add a **Device** field instead of Viewport.
4. **Mobile checks** in Negative and Edge Cases, where they apply: permission denied (camera, location, notifications), no internet, app goes to background and comes back, Android back button (Platform `Android`).

Mobile detail block:

```markdown
- **Module:** Choose Account Type
- **Platform:** Both
- **Preconditions:** App freshly installed and launched, user is on Choose Account Type screen
- **Steps:**
  1. Tap "Log in"
  2. Check the screen that opens
- **Test Data:** —
- **Expected Result:** Log In screen opens with Email field, Password field and "Log in" button visible
- **Element ID:** `choose_account_login_button`, `login_screen_title`
- **Actual Result:** —
- **Notes:** AC1
```

## Example

```markdown
# Test Cases: US-002 — Register With Email and Password

**Epic:** User Onboarding
**User Story:** US-002 — Register With Email and Password
**Generated:** 2026-01-15

---

## 1. Frontend Unit Test Cases

| Test Case ID | Test Scenario | Type | Category | Priority | Automation | Status |
| --- | --- | --- | --- | --- | --- | --- |
| TC-001 | [Verify registration form renders all required fields](#user-content-tc-001) | Functional | Positive | High | Yes | Not Run |

---

## 2. Backend Unit Test Cases

| Test Case ID | Test Scenario | Type | Category | Priority | Automation | Status |
| --- | --- | --- | --- | --- | --- | --- |
| TC-002 | [Verify password is hashed before storage](#user-content-tc-002) | Non-Functional | Positive | High | Yes | Not Run |

---

## 3. QA Test Cases

### 3.1 Positive Scenarios

| Test Case ID | Test Scenario | Type | Category | Priority | Automation | Status |
| --- | --- | --- | --- | --- | --- | --- |
| TC-003 | [Verify full registration happy path end-to-end](#user-content-tc-003) | Functional | Positive | High | Yes | Not Run |

### 3.2 Negative Scenarios

| Test Case ID | Test Scenario | Type | Category | Priority | Automation | Status |
| --- | --- | --- | --- | --- | --- | --- |
| TC-004 | [Verify registration blocked with duplicate email](#user-content-tc-004) | Functional | Negative | High | Yes | Not Run |

### 3.3 Edge Cases

| Test Case ID | Test Scenario | Type | Category | Priority | Automation | Status |
| --- | --- | --- | --- | --- | --- | --- |
| TC-005 | [Verify email with maximum length is accepted](#user-content-tc-005) | Functional | Edge Case | Medium | Yes | Not Run |

### 3.4 Responsive Test Cases

| Test Case ID | Test Scenario | Type | Category | Priority | Automation | Status |
| --- | --- | --- | --- | --- | --- | --- |
| TC-006 | [Verify registration form layout on mobile (375px)](#user-content-tc-006) | Non-Functional | Responsive | High | No | Not Run |

---

## Test Case Details

<a id="tc-001"></a>

### TC-001 — Verify registration form renders all required fields

- **Module:** Registration Form
- **Preconditions:** Component mounted
- **Steps:**
  1. Render Registration component
  2. Query for form elements
- **Test Data:** —
- **Expected Result:** Form contains Email input, Phone input with country code selector, Password input, "Create Account" button, Google option, Login link
- **Actual Result:** —
- **Notes:** AC1
```

TC-002 to TC-006 each get a detail block in the same format, in ID order.
