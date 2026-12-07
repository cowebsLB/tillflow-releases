# December 2026 testing installation reset

Management 0.7.1/code 9 uses a replacement direct signing key because the original Windows key is unavailable. The owner confirmed existing installs contain test data only. Android correctly rejects an update over direct builds through 0.7.0/code 8, or over a Play-signed test build.

1. In the old app's Settings, export a backup if you want to preserve test records. Keep the file outside the app sandbox; backups contain business records and must be protected.
2. Uninstall the old test app. **This deletes its local data.**
3. Download the official signed APK and compare its SHA-256 with the attached update metadata.
4. Install, then optionally use Settings to import your backup. Review the complete replacement preview before confirming.

After this reset, future direct upgrades must retain the new signing key and increase version code. Never disable Android signature verification, TLS validation or the application's downloaded-file integrity checks.

On an old Android device whose trust store cannot reach GitHub assets, use an updated trusted device to download the official APK and metadata, verify the checksum, and transfer the file. Do not use an untrusted mirror or turn off certificate checks.

Google Play App Signing uses its separate identity. A replacement upload certificate has been prepared, but owner submission and Google registration are still required before a new internal-test upload. No Play rollout is implied. TillFlow POS remains unpublished.
