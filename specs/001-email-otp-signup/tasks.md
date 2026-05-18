---
description: "Task list template for feature implementation"
---

# Tasks: Email-OTP Signup System

**Input**: Design documents from `/specs/001-email-otp-signup/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: The feature spec does not explicitly request automated test work, so this task list focuses on implementation and validation. If test automation is later requested, add tasks under the relevant user story phases.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Prepare the existing landing page and feature documentation for the new signup flow.

- [ ] T001 Review `specs/001-email-otp-signup/spec.md` and `specs/001-email-otp-signup/plan.md` to confirm the email signup, OTP, and password setup requirements
- [ ] T002 Update `index.html` markup to support the new signup flow: email entry, OTP verification, password + confirm-password setup, resend button, and message area
- [ ] T003 Add base styling to `index.html` for the signup form, verification state, password state, and error/success messaging
- [ ] T004 Add structural comments in `index.html` documenting state transitions and required UI elements

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Implement the core client-side state and validation infrastructure that all stories depend on.

- [ ] T005 Implement a deterministic state machine in `index.html` for the three signup states: email entry, OTP verification, and password setup
- [ ] T006 Implement client-side validation functions in `index.html` for email format, 6-digit OTP format, password minimum length, and password/confirm-password matching
- [ ] T007 Implement reusable UI update helpers in `index.html` for success, error, loading, and state transition messages
- [ ] T008 Confirm the frontend behavior against `specs/001-email-otp-signup/contracts/signup-api.md` and make any contract-readiness notes in that file

---

## Phase 3: User Story 1 - Email Verification with OTP (Priority: P1)

**Goal**: Allow a user to request OTP verification by entering a valid email address and receiving a code by email.

**Independent Test**: Enter a valid email, submit the signup request, and verify the UI shows a "Check your email for verification code" message.

- [ ] T009 [US1] Implement the email submission flow in `index.html` to call `POST /api/signup-request` or a mocked equivalent
- [ ] T010 [US1] Display success state and transition the UI to OTP verification when the signup request returns success
- [ ] T011 [US1] Display the error message "Invalid email format" for invalid email input before sending any request
- [ ] T012 [US1] Display backend error responses from `POST /api/signup-request`, including `400 Bad Request`, `409 Conflict`, and `503 Service Unavailable`

---

## Phase 4: User Story 2 - Password Setup and Account Creation (Priority: P1)

**Goal**: Allow a verified user to set a password with confirmation and create their account.

**Independent Test**: Verify that entering a valid password and matching confirm-password creates an account and shows the success message.

- [ ] T013 [US2] Implement OTP verification handling in `index.html` to call `POST /api/verify-otp` and transition to password setup on success
- [ ] T014 [US2] Display the error message "Invalid code. Please try again." when OTP verification fails
- [ ] T015 [US2] Add password and confirm-password inputs to `index.html` and ensure the confirm-password field is shown only after OTP verification succeeds
- [ ] T016 [US2] Validate password length and matching confirm-password in `index.html` before calling `POST /api/create-account`
- [ ] T017 [US2] Implement account creation in `index.html` using `POST /api/create-account` and display "Account created successfully." on success
- [ ] T018 [US2] Display backend error responses from `POST /api/create-account`, including `400 Bad Request`, `401 Unauthorized`, and `409 Conflict`

---

## Phase 5: User Story 3 - OTP Resend (Priority: P2)

**Goal**: Enable the user to request a new OTP code when needed and prevent excessive resend abuse.

**Independent Test**: Request a resend multiple times and verify the UI enforces the 10-per-hour limit while showing success or rate-limit messages.

- [ ] T019 [US3] Add a `Resend Code` button to `index.html` that is enabled during OTP verification state
- [ ] T020 [US3] Implement resend behavior in `index.html` to call `POST /api/signup-request` again for the same email and show "Code resent. Check your email."
- [ ] T021 [US3] Enforce a resend rate limit of 10 per hour in `index.html` and display "Resend limit reached. Try again later." when the limit is exceeded
- [ ] T022 [US3] Ensure expired OTP behavior is handled in `index.html` by prompting the user to resend the code after 10 minutes and preventing verification of expired codes

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Clean up the feature, document behavior, and ensure the flow is deterministic and user-friendly.

- [ ] T023 [P] Refactor `index.html` JavaScript into clear helper functions and add inline comments for state transitions
- [ ] T024 [P] Review `specs/001-email-otp-signup/quickstart.md` and ensure it matches the final behavior implemented in `index.html`
- [ ] T025 [P] Review `specs/001-email-otp-signup/contracts/signup-api.md` and confirm the frontend error handling matches the documented responses
- [ ] T026 [P] Verify all visible messages in `index.html` are clear, deterministic, and accessible, including error feedback and success confirmations
- [ ] T027 [P] Confirm `specs/001-email-otp-signup/contracts/signup-api.md` includes OTP delivery timing expectations (30 seconds) and first-try signup success tracking guidance
- [ ] T028 [P] Implement browser/session abandonment handling in `index.html` so closing or reloading before OTP entry resets the signup flow to email entry and discards partial OTP state
- [ ] T029 [P] Add inline documentation in `index.html` for browser/session abandonment and resend/expiration recovery behavior

---

## Dependencies & Execution Order

- **Setup (Phase 1)**: No dependencies, start immediately
- **Foundational (Phase 2)**: Depends on Phase 1 completion and blocks all user stories
- **User Stories (Phases 3–5)**: Depend on foundational work; each story is independently testable after Phase 2
- **Polish (Phase 6)**: Can begin after all user story implementation tasks are complete

### User Story Dependencies

- **User Story 1 (US1)**: Can start after Phase 2 and does not require other stories
- **User Story 2 (US2)**: Can start after Phase 2 and should remain independently testable once OTP verification support exists
- **User Story 3 (US3)**: Can begin after the OTP verification path and resend UI exist

### Parallel Opportunities

- T002, T003, and T004 can be executed in parallel because they all target different UI layers in `index.html`
- T006 and T007 can run in parallel once the page structure exists
- T019–T021 can be worked on in parallel with US2 tasks once verification state support is implemented
- T023–T027 are polishing tasks that can run in parallel after core story delivery

### Parallel Example: Independent Workstreams

- **Team member A**: Complete Phase 1 and Phase 2 groundwork in `index.html`
- **Team member B**: Build User Story 1 email submission and OTP transition flows in `index.html`
- **Team member C**: Build User Story 2 password setup and account creation behavior in `index.html`
- **Team member D**: Build User Story 3 resend flow and limit enforcement in `index.html`

### Implementation Strategy

1. Complete Phase 1 and Phase 2 to establish the page structure, state machine, and validation helpers
2. Deliver User Story 1 as the MVP increment and validate the email-to-OTP flow independently
3. Deliver User Story 2 next and validate the verified password setup and account creation path
4. Deliver User Story 3 and validate resend/expiration behavior
5. Finish with Phase 6 polish, contract alignment, and user-facing clarity verification
