# Data Model: Email-OTP Signup

## Entities

### User Account
- `email` (string, unique) — primary identifier for account creation
- `passwordHash` (string) — hashed password after user sets it
- `createdAt` (timestamp) — account creation time
- `status` (string) — e.g. `pending`, `active`

### OTP Record
- `email` (string) — linked to the signup attempt
- `code` (string) — one-time verification code
- `createdAt` (timestamp) — when the code was generated
- `expiresAt` (timestamp) — must be 10 minutes after creation
- `verified` (boolean) — whether the code was successfully validated
- `attempts` (integer) — number of verification attempts made

## Relationships
- One `User Account` is identified by one unique `email`.
- One active `OTP Record` may exist for a given `email` at a time.
- A verified `OTP Record` transitions the signup process to password setup for that `email`.

## Validation Rules
- `email` must be syntactically valid and unique for signup.
- `code` must match the active OTP for the email and be submitted before `expiresAt`.
- `passwordHash` is created only after password validation passes.
- Passwords MUST be at least 8 characters long.

## State Transitions
1. `email` entry creates or refreshes an `OTP Record` with `verified=false`.
2. OTP submission sets `verified=true` if the code matches and is not expired.
3. Password setup completes account creation and sets `status=active`.

## Implementation Notes
- For prototype/demo, the flow may be modeled in browser session state while preserving the above entity contract.
- In production, persistent storage should hold `User Account` and `OTP Record` data to enforce uniqueness and validation across page reloads.
