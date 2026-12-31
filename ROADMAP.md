# PTV Labs roadmap

Each project has its own repository and release cycle. We keep shared documentation and playgrounds together on the planned PTV Labs website.

## Projects

| Project | Available now or planned first release | Next steps |
| --- | --- | --- |
| [Maulid API](https://github.com/ptv-labs/maulid-api) | Five books, static JSON, HTTP API, offline readers and TypeScript SDK | Review corrections, preserve stable IDs and verify publication rights for new editions. |
| [Pegon](https://github.com/ptv-labs/pegon) | Stable v0.1.0 with Indonesian and Javanese profiles, adjustable letter rules, 150 glossary entries and an offline playground | Review spelling conventions and ambiguous readings with pesantren teachers. |
|3 gelar|Parse leading and trailing titles, preserve the complete personal name including mononyms, normalize punctuation and sort by name using Indonesian collation. Test stacked academic, religious, honorary and professional titles and unknown tokens.|Version the title dictionary with sources and regression examples.|
|4 safe-frame|Compute title and action rectangles for 16:9, 9:16, 1:1, 4:5 and custom dimensions and margins. Reject impossible bounds. Test pixel coordinates and SVG export.|Add browser PNG export and playground. Date and cite broadcast, Instagram, TikTok and YouTube presets. Identify estimates and retest after UI changes.|
|5 hijri|Implement Gregorian ↔ tabular Hijri with explicit epoch, supported range and day offset. Test leap years, round trips and independently published reference dates.|Format month names and dates in id/en/ar. Document differences from observations and official calendars.|
|6 identity-sdk|First review existing Identity architecture privately with its owners. Confirm public protocol, session lifecycle, logout, profile, roles, permissions and error contract before choosing implementation.|Test approved utilities with mock responses and a web example. Enforce authorization on the server. Publish only reviewed public interfaces.|
|PTV Labs website|Static directory with status, English docs, API examples, releases, contribution guide and verified GitHub/npm links.|Embed playgrounds, Indonesian guides, acknowledgements and confirmed sponsors with consent.|

## Comparable projects and design decisions

Public listing and package metadata review, without a licensing audit.

- [Maulid Diba](https://github.com/Fhanafi/maulid-diba) is a single-work lead. Target one schema across editions, with page references and rights per edition. Do not import texts on discovery.
- [Translator Pegon](https://github.com/apoymoehammad/translator-pegon) describes Indonesian to Pegon. Prioritize bidirectional, configurable language profiles.
- [parse-full-name](https://www.npmjs.com/package/parse-full-name) decomposes first, middle and last names. Preserve Indonesian names intact when stripping titles.
- [YayFX](https://github.com/yayfxstudio/yayfx-logo-safe-area-templates) offers SVG and PNG logo templates. Expose computed rectangles to other applications.
- [moment-hijri](https://www.npmjs.com/package/moment-hijri) uses Umm al-Qura with Moment. Aim for dependency-free arithmetic with explicit method labels.
- [oidc-client-ts](https://www.npmjs.com/package/oidc-client-ts) supports OIDC and OAuth 2. Evaluate reuse only if the actual public protocol matches. Never publish core authentication code, private configuration, credentials or internal records.

## Shared release checklist

- Independent main branches, no shared runtime or production remotes. Use src/, test/, optional examples/, docs/ and .github/workflows/. Prefer strict TypeScript, pure functions, zero runtime dependencies and static assets. Add infrastructure only for demonstrated needs.
- English README with working example, supplementary Indonesian notes, MIT LICENSE for code, CONTRIBUTING, CHANGELOG and SECURITY. Track third-party content separately.
- Pull requests include tests and docs. GitHub Actions with read-only permissions runs clean locked install, lint, type checks, tests and build. Inspect package contents and run a clean consumer smoke test before npm publication.
- SemVer tags and release notes per project. Document data corrections and preserve IDs. Version breaking HTTP contracts by path. Verify namespace ownership, publication rights and package access before releasing.

## Ringkasan

Maulid API sudah tersedia untuk lima kitab. Pegon v0.1.0 sudah dirilis di GitHub. Gelar, Safe Frame, Hijri, dan PTV Identity SDK masuk rencana pengembangan berikutnya. Pengembangan sumber terbuka terpisah dari sistem operasional PTV.
