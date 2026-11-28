# Changelog

All notable changes to this project will be documented in this file.

## 14.2 - 2026-11-27
- Allow OTP secrets with secrets between 80 and 112 bits to work again with
  pyotp 2.12.2 or newer when they are stored using a otpauth uri.

## 14.1 - 2026-11-20
- Allow OTP secrets with secrets with 80 bits again to be compatible with
  existing secrets with pyotp 2.12.1 or newer.
- Improvements on how clipboards are clean
- Prevent crashes when using attribute names reserved by pykeepass, e.g. 'otp'
- Updated translations
- Fix desktop entry validation

## 14.0 - 2026-09-17
- Fix displaying of file paths while sandboxed
- Update pykeepass to 4.2.0

## 13.0.1 - 2026-05-26
- Fix app version in meson.build

## 13.0 - 2026-05-26
- Allow reopening entries in mobile mode
- Fix crash when disconnecting fingerprint reader
- Add confirmation dialog when deleting attachments
- Minor performance improvements
- Updated translations

## 12.2 - 2025-12-23
- Fix regression where OTPs codes were not loaded from 12.1

## 12.1 - 2025-12-13
- Load Entry properties lazily
- Load Entry widgets in an add_idle with low priority
- Updated translations

## 12.0 - 2025-09-13
Use newer widgets from libadwaita 1.8 and update to the GNOME 49 SDK.
- Various bug fixes
- Improve performance when sorting and filtering entries
- Add Audit feature
- Updated translations

## 11.1.1 - 2025-04-13
Fixup ci release job

## 11.1 - 2025-04-13
Declare on meson that we depend on pygobject 3.52.
- Updated translations

## 11.0 - 2025-04-05
Use newer widgets from libadwaita 1.7. and update to the GNOME 48 SDK.
- Show real database path
- Update to pykeepass 4.1.1.post1
- Add quick unlock setting
- Add fingerprint reader support
- Improve sidebar's width
- Various bug fixes
- Updated translations

## 10.4 - 2024-12-26
Minor release.
- Fix crash when closing a dialog when the db is locked
- Fix crash when using zxcvbn-rs 0.2
- Various bug fixes

## 10.3 - 2024-11-11
Minor release.
- Do not allow multiple preferences dialogs simultaneously
- Fix crash when deleting trash bin

## 10.2 - 2024-10-17
Minor release.
- Correctly select element after creating it
- Prevents data corruption when saving on certain virtual file systems
- Prevents a crash when deleting elements in trash

## 10.1 - 2024-09-21
Minor release.

- Fixes crash while searching

## 10.0 - 2024-09-20
Use newer widgets from libadwaita 1.6 and update to the GNOME 47 Sdk.
- Add tag support
- Migrate from zxcvbn to zxcvbn-rs
- Various bug fixes
- Updated translations
