# TillFlow releases

This repository is the public, binary-only distribution channel for signed
TillFlow Management Android releases. The application source remains private.

## Downloading

The12December2026 direct release is
[Management0.10.0/code12](https://github.com/cowebsLB/tillflow-releases/releases/tag/v0.10.0).
The metadata snapshot matches its anonymously verified immutable APK. Choose a
main shop type, add other types in Settings and use one combined Home/catalog.
Reorder shortcuts, review new-product unit suggestions and follow the guide
based on saved/posted outcomes. Backup verification distinguishes completed
write/read-back from tested restoration. Existing records stay intact; the
direct certificate introduced in0.7.1 remains unchanged.

This release uses Room16 and portable backup15. The old0.9 app cannot open the
new database: keep a pre-upgrade backup for controlled recovery; an ordinary
downgrade or uninstall is not a safe rollback. Specialist tools, practice,
staff controls and POS checkout remain in development.

**Direct 0.7.1 installs update in place.** Install the newer signed APK or use the
in-app update check; do not uninstall or clear app data for this update. Existing
records remain on the device. Export regular backups.

**Direct versions 0.7.0 and older require a fresh install.** Export any test
records you want to keep, uninstall the old test app, then install this APK.
Uninstalling deletes local app data. Android intentionally rejects an in-place
update signed by the new key. Switching from the Play test build also requires
a fresh install. See [installation reset](docs/installation-reset.md).

This publishes to the direct in-app update channel, not Google Play.
The separate Play upload-key reset still needs owner submission and approval.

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

The direct certificate SHA-256 for code 9 onward is
`21DD295230E56B1EE79157196C3BA311783EBE4F3F092563E354F53238664685`.

Release tags and their assets are immutable. If a build needs to change, it is
published under a new version instead of replacing an existing asset.

## Support

For installation help, use the [TillFlow support page](https://tillflow.cowebslb.com/support/).
Do not include private business data in public issues.
