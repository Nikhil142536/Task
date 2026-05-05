# Contract: Signup API Interface

## Purpose
Document the external interface between the frontend signup page and backend OTP/account services.

## Signup Request
`POST /api/signup-request`

Request body:
```json
{
  "email": "user@example.com"
}
```

Success response:
```json
{
  "message": "Verification code sent. Check your email.",
  "expiresIn": 600
}
```

Error responses:
- `400 Bad Request` — invalid email format
- `409 Conflict` — email already registered
- `503 Service Unavailable` — email delivery failure

## OTP Verification
`POST /api/verify-otp`

Request body:
```json
{
  "email": "user@example.com",
  "code": "123456"
}
```

Success response:
```json
{
  "message": "OTP verified.",
  "verified": true
}
```

Error responses:
- `400 Bad Request` — missing or malformed payload
- `401 Unauthorized` — invalid or expired code
- `404 Not Found` — no active OTP for email

## Account Creation
`POST /api/create-account`

Request body:
```json
{
  "email": "user@example.com",
  "password": "SecurePass123"
}
```

Success response:
```json
{
  "message": "Account created successfully.",
  "accountId": "<account-id>"
}
```

Error responses:
- `400 Bad Request` — password too short or payload invalid
- `401 Unauthorized` — OTP verification not complete
- `409 Conflict` — email already registered

## Frontend Contract Notes
- The frontend must not proceed to password setup until the OTP verification call returns success.
- Error messages returned by the API should be displayed directly to the user with clear failure state styling.
- The frontend must gracefully handle network failures and prompt the user to retry.
