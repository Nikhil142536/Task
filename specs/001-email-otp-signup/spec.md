# Feature Specification: Email-OTP Signup System

**Feature Branch**: `001-email-otp-signup`  
**Created**: 2026-05-05  
**Status**: Draft  
**Input**: Customer requirement: Email-based signup with OTP verification and password setup

## Clarifications

### Session 2026-05-05
- Q: What OTP format should be used? → A: 6-digit numeric OTP code.
- Q: What limit should apply to OTP resends? → A: Limit OTP resends to 10 per hour.
- Q: Should the password setup include a confirmation field? → A: Yes, use a confirm-password field.
- Q: What happens if the browser is closed before OTP entry? → A: User must restart signup and re-enter email.
- Q: Should first-try signup success rate tracking be implemented or treated as post-launch guidance? → A: Treated as post-launch monitoring guidance.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Email Verification with OTP (Priority: P1)

User wants to create a new account without using hardcoded credentials. They provide their email address and receive a One-Time Password (OTP) sent to that email for verification.

**Why this priority**: This is the core feature that enables secure account creation and replaces the hardcoded username/password approach.

**Independent Test**: Can be tested by entering valid email, receiving OTP, and successfully verifying with that code.

**Acceptance Scenarios**:

1. **Given** user is on signup page, **When** they enter valid email address and click "Sign Up", **Then** system displays "Check your email for verification code" message and sends OTP to that email
2. **Given** user receives OTP email, **When** they enter the OTP code on the verification screen, **Then** system confirms verification successful and allows password setup
3. **Given** user enters incorrect OTP code, **When** they submit it, **Then** system displays "Invalid code. Please try again." without creating account

---

### User Story 2 - Password Setup and Account Creation (Priority: P1)

After successful OTP verification, user sets up a password to secure their new account.

**Why this priority**: Critical for account security and completes the signup flow.

**Independent Test**: Can be tested by entering valid 8+ character password and confirming account is created and accessible.

**Acceptance Scenarios**:

1. **Given** user has verified OTP, **When** they enter password of 8+ characters and matching confirm-password and click "Create Account", **Then** system creates account and displays "Account created successfully" message
2. **Given** user has verified OTP, **When** they enter password less than 8 characters, **Then** system displays "Password must be at least 8 characters" and does not create account
3. **Given** user has verified OTP, **When** they enter password and confirm-password values that do not match, **Then** system displays "Passwords must match" and does not create account
4. **Given** account is created, **When** user attempts to sign up again with same email, **Then** system displays "Email already registered" message

---

### User Story 3 - OTP Resend (Priority: P2)

User can request a new OTP if they don't receive it or if it expires.

**Why this priority**: Improves user experience if OTP is lost or expired, but non-critical for MVP.

**Independent Test**: Can be tested by requesting resend and verifying new code is received.

**Acceptance Scenarios**:

1. **Given** user is on verification screen, **When** they click "Resend Code", **Then** system sends new OTP and displays "Code resent. Check your email."
2. **Given** user has received OTP, **When** 10 minutes have passed, **Then** code is no longer valid and system prompts user to resend

---

### Edge Cases

- What happens when user enters email that is not in valid email format? → System displays validation error before attempting to send OTP
- What happens if email service fails to deliver OTP? → System displays "Unable to send verification code. Please try again later."
- What happens if the user has already requested OTP too many times? → System displays "Resend limit reached. Try again later." and prevents additional resend requests until the limit window resets.
- What happens if user closes browser after entering email but before entering OTP? → User must restart signup and re-enter email address
- What happens if two signup attempts occur for same email simultaneously? → First successful verification creates account; second is rejected as email already registered

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST validate email address format before sending OTP
- **FR-002**: System MUST generate a unique 6-digit numeric OTP and send it to the provided email address
- **FR-003**: System MUST display input field for user to enter OTP code
- **FR-004**: System MUST verify entered OTP matches sent OTP before proceeding
- **FR-005**: System MUST display password and confirm-password input fields after OTP verification succeeds
- **FR-006**: System MUST validate password is minimum 8 characters long
- **FR-007**: System MUST validate confirm-password matches password before account creation
- **FR-008**: System MUST create account with email and password only after OTP verification and both password validations succeed
- **FR-009**: System MUST display clear, user-friendly error messages for all failure states (invalid email, wrong OTP, password too short, email already registered)
- **FR-010**: System MUST allow user to request OTP resend from verification screen, limited to 10 resends per hour
- **FR-011**: System MUST invalidate OTP after 10 minutes of generation

### Key Entities

- **User Account**: Email address (unique identifier), password (hashed, minimum 8 characters)
- **OTP Record**: Email address, 6-digit numeric OTP code, creation timestamp, expiration time (10 minutes), verification status

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users can complete signup from email entry to account creation in under 3 minutes
- **SC-002**: OTP delivered to email within 30 seconds of request
- **SC-003**: Track first-try signup success rate for valid email + OTP + password submissions and target at least 95%
- **SC-004**: Zero accounts created with invalid or unverified email addresses
- **SC-005**: All error messages appear immediately and are understandable by users without technical knowledge

## Assumptions

- Email service is available and operational for OTP delivery
- OTP expiration time is 10 minutes (industry standard for security)
- System will accept only one active OTP per email address at a time (new OTP invalidates previous)
- Password is only hashed and stored, never logged or displayed
- Signup session persists during email verification step (browser doesn't clear session when switching between email and OTP verification)
- Initial MVP does not include: social login, multi-factor authentication, password reset, email confirmation after signup
