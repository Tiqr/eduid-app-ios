# Changelog
All notable changes to this project will be documented in this file.

## [1.6.0]
- Manage your security settings in the app: delete passkeys, remove the mobile app and change your phone number
- Verify your PIN for SMS recovery and handle expired sessions
- Show a dialog when changing your email address fails
- Update the tiqr core library
- Raise the minimum supported iOS version to iOS 15

## [1.5.3] - 2026-09-10
- Extend the security screen with more options, to match the web version
- Fix users getting stuck when there is no logged-in account
- Fix the case where a user had no secret
- Fix HTML being shown in the text of the delete account screen
- Fix a crash in the tiqr core library
- Fix capitalization in mobile app texts

## [1.5.2] - 2026-05-28
- Show the service name in push notifications
- Detect authentication and enrolment URLs correctly
- Handle authentication errors from deep links
- Improve notification handling

## [1.5.1] - 2026-02-10
- Fix localization issues
- Fix missing values in the personal info screen

## [1.5.0] - 2025-12-11
- Improve the verification screen, to make it clearer that you can verify your eduID with a student or employee account
- Remove the last references to magic links: a code is now sent by email when you change your email address or add a password
- Go to the fallback flow when you tap the contact support button
- Remove the "Are you studying in NL?" screen
- Improve push notifications
- Fix an infinite spinner
- Minor bug fixes and text improvements

## [1.4.8] - 2025-10-15
- Support time-sensitive notifications

## [1.4.7] - 2025-10-08
- Remove the ID verification fallback flow
- Fix personal information sometimes failing to load
- Fix a loading spinner issue

## [1.4.6] - 2025-09-25
- Change email address and password with a code instead of a magic link
- Add a reset password link, and allow deleting your password
- Fix an infinite spinner
- Fix texts that were not fully displayed or formatted

## [1.4.5] - 2025-07-11
- Offer both iDIN and eIDAS for identity verification
- Support autofill of the login code

## [1.4.4] - 2025-06-05
- Log in with a code sent by email instead of a magic link

## [1.4.3] - 2025-05-08
- Create an eduID with a native flow in the app

## [1.4.2] - 2025-04-10
- Handle external accounts that are already linked to another eduID

## [1.4.1] - 2025-04-03
- Verify your identity with your bank (iDIN), eIDAS or a fallback with a verification code
- Link and remove external accounts, and show them under verified information
- Log in and register via a web view
- Show error details when registration fails
- Update the offline screen
- Allow updating only an unverified first or last name
- Update texts and translations

## [1.4.0] - 2024-10-08
- Update screen layouts
- Update texts and translations
- Improve on-boarding flow
- Remove FIDO key
