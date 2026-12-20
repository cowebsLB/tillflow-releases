# TillFlow releases

This repository is the public, binary-only distribution channel for signed
TillFlow Management Android releases. The application source remains private.

## Downloading

The direct release from 20 December2026 is
[Management0.13.1/code16](https://github.com/cowebsLB/tillflow-releases/releases/tag/v0.13.1).
Its metadata snapshot matches the anonymously verified immutable APK.
The APK is26,087,561bytes, SHA-256 `6C53D7734C98E9A5456DA187EFFCBC02D7592ED6E914E60E1A27D01D64C5FDA7`.

Version0.13.1 clarifies English/Arabic app privacy and network notices for the
existing scanner library. Scans stay on device; Google documents technical
diagnostics and usage metrics in its [ML Kit privacy notice](https://developers.google.com/ml-kit/terms).
SDK behavior, permissions, inventory and backup format are unchanged.

More → Practice with sample stock opens a separate sample shop for checking,
receiving and counting. Saved sample work resumes; the written sample header,
explicit Exit and confirmed sample reset keep real-shop work separate. Backups,
restore tests and catalog file exchange are unavailable in practice.

Enable Remove stock in Settings → My shop to record goods that physically leave
the shop. Save a draft, review exact before/after quantities, then post once.
Search history and use a reasoned linked correction for goods returned or removed
in error. Turning the tool off preserves drafts, history and corrections.
These operations create no sale, supplier return, credit or payment.

One combined Home/catalog, shop setup, shortcuts, stock explanations and backup
confidence remain available. Safe testing uses temporary storage without replacing
the shop.0.12 keeps complete backup summaries/outcomes visible after picker return,
including large English/Arabic text. Reminders do not schedule cloud backups.

This release uses Room19 and portable backup16, preserving older backup formats
and existing records/drafts. An older binary cannot open the upgraded database:
keep a pre-upgrade backup; ordinary downgrade/uninstall is not safe rollback.
The direct certificate introduced in0.7.1 is unchanged. Further specialists,
staff controls and POS checkout remain unfinished.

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
