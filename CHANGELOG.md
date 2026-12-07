# Changelog

## [0.7.1] - 2026-12-06

Management 0.7.1/code 9 direct testing publication after the owner confirmed all existing data is synthetic/test data.

- Published the signed APK and schema-1 update metadata under immutable tag `v0.7.1`; final bytes are recorded in `metadata/tillflow-management-update.json` and verified by anonymous download.
- Started a new direct signing identity. Direct test installs through 0.7.0 must export desired records, uninstall and freshly install; uninstall deletes local data. No signature or TLS bypass was added.
- Documented the independent pending Play upload-key reset and unpublished POS boundary. No Play or production rollout occurred.
- No runtime cache or data schema exists in this binary-only repository; no cache-version bump applies.

Earlier same-day coordination, superseded by the signed testing publication:

- Synchronized the metadata snapshot with the independently verified public 0.7.0/code 8 APK: 25,659,562 bytes and SHA-256 `B7DC5068853C2E457BE677EF3CAC7EC540F57C7C39D8B5E6895B29C463442D2D`.
- Documented the 0.7.1 signing-key recovery blocker. Existing release tags and assets remain immutable.
- No runtime cache or data schema exists in this binary-only repository; no cache-version bump applies.
