# Changelog

All notable changes to `hypersender-go` will be documented in this file.

## Unreleased

- `OTP.RequestCode` now sends `useNumber` (true), `useLetter` (false) and `allCapital` (false) when you leave them nil. The API rejects the request with a 422 error without them. `Name` is also required by the API.
- `OTP.GenerateLink` now sends `expires` (1800) and any empty message (prompt, success, failed, expired) with a default text, for the same reason. `Name` and both callback URLs are required by the API.

## v1.0.0

- First release: WhatsApp, WhatsApp contacts, SMS, OTP, and Enterprise instance management, covering every endpoint of the Hypersender v2 API.
