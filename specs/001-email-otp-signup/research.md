# Research: Email-OTP Signup Flow

## Decision
Use a lightweight single-page web flow with strong separation between UI and behavior. The page will collect an email address, send an OTP via an external email service, verify the OTP, and then prompt the user to create a password of at least 8 characters.

## Rationale
- The requirement explicitly rules out hardcoded credentials and requires email-based verification.
- A client-only static page cannot satisfy real email delivery, so the solution must support a backend/email API contract for OTP issuance and account creation.
- Keeping the frontend framework-free preserves simplicity and matches the existing project structure.
- Using explicit states (email entry → verification → password setup) supports predictable behavior and clear user feedback.

## Alternatives Considered
- Client-only OTP mock with local browser storage
  - Rejected because it does not meet the requirement for sending an OTP to email.
- Full authentication platform or third-party auth provider
  - Rejected for MVP because it adds unnecessary complexity and moves beyond the current minimal implementation goal.
- Native app or multi-page signup flow
  - Rejected because the existing project is a single-page web layout and the requirement calls for minimal, intuitive user flow.

## Resolved Clarifications
- OTP verification will be performed via an email delivery service and backend API call.
- Password setup happens only after OTP verification succeeds.
- Password must be at least 8 characters, with immediate validation on the client.
- Failure states must be displayed clearly and deterministically without hidden behavior.
