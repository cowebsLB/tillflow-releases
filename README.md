# TillFlow releases

This repository is the public, binary-only distribution channel for signed
TillFlow Management Android releases. The application source remains private.

## Downloading

Download APKs only from this repository's GitHub Releases page. Each release
includes:

- a signed `TillFlow-Management-<version>.apk` file;
- `tillflow-management-update.json` with the package, version, size, and SHA-256
  checksum used by the in-app update checker.

Android always asks the user to approve installation. TillFlow does not perform
silent updates.

## Verification

Before installing an APK manually, compare its SHA-256 checksum with the value
in `tillflow-management-update.json`. Android also requires every update to be
signed with the same certificate as the installed app.

Release tags and their assets are immutable. If a build needs to change, it is
published under a new version instead of replacing an existing asset.

## Support

For installation help, use the [TillFlow support page](https://tillflow.cowebslb.com/support/).
Do not include private business data in public issues.
