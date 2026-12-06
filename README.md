# TillFlow releases

This repository is the public, binary-only distribution channel for signed
TillFlow Management Android releases. The application source remains private.

## Downloading

As verified on 6 December 2026, the current signed download is
[Management 0.7.0/code 8](https://github.com/cowebsLB/tillflow-releases/releases/tag/v0.7.0).
The repository metadata snapshot now matches that immutable release. Android
0.7.1/code 9 source corrections have passed local regression checks, but its APK
awaits recovery of the original Windows signing setup after migration to Linux.
No 0.7.1 binary release or replacement signing key has been published.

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
