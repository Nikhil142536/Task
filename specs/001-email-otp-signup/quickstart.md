# Quickstart: Email-OTP Signup Feature

## Running the Prototype
1. Open `index.html` in a modern web browser.
2. Enter your email address in the signup field.
3. Click `Sign Up`.
4. Check your email for the OTP code.
5. Enter the OTP code in the verification step and submit.
6. After verification succeeds, enter a password with at least 8 characters.
7. Click `Create Account` and confirm the success message.

## What to Observe
- The page should display clear feedback after each step.
- Invalid email format should show an inline validation error immediately.
- A wrong OTP should show a red error message without advancing the flow.
- A password shorter than 8 characters should be rejected with a precise message.
- A successful flow should end with a visible account creation confirmation.

## Notes for Developers
- This feature should remain framework-free and maintain a clean separation between HTML, CSS, and JavaScript.
- In a production build, backend support is required for real email delivery and persistent account storage.
- If the email API is unavailable during testing, use a mocked OTP and explicit debug mode to verify the flow.
