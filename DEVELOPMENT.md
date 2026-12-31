# Development

## Product boundary

ScreenCard is a static, local-first research and comparison tool. The core product must remain
usable without a ScreenCard account, backend, analytics service, or shared API credential.

Version 1 owns these capabilities:

- user-supplied TMDB Bearer-token authentication;
- movie and TV search;
- local watchlist references and notes;
- named local lists, viewing metadata, and versioned backup/merge;
- side-by-side research cards;
- Markdown and JSON export;
- saved comparison sets, sorting, and difference highlighting;
- bounded local response caching;
- complete TMDB attribution.

It does not own social recommendations, streaming-provider aggregation, TMDB account mutation,
commercial API licensing, or a hosted token proxy.

## Architecture

- `src/tmdb.ts` is the only TMDB request boundary and handles error translation and caching.
- `src/storage.ts` owns local persistence and keeps watchlist records intentionally minimal.
- `src/storage.ts` migrates version 1 watchlists into the version 2 local library and owns
  deterministic backup conflict previews and merges.
- `src/export.ts` creates deterministic portable research packages with attribution.
- `src/app.ts` owns DOM rendering and user interactions.
- `public/assets/tmdb-logo.svg` is an unmodified approved TMDB attribution asset.

All untrusted text from TMDB and local research notes is escaped before HTML rendering. API tokens
must never enter logs, exports, repository files, URLs, analytics, or error messages.

## Release contract

Every release must update the version, changelog, documentation, tests, GitHub release, live Pages
build, Forge open-source catalog, and portfolio index together. Release only from protected `main`
after CI and CodeQL pass.

Any expansion that uses streaming-provider data must implement the applicable JustWatch attribution
and regional semantics before merging. Any commercial deployment must independently satisfy TMDB's
commercial licensing requirements.

Version 1.1 retains the static, account-free boundary. Backup import must preview counts and named
conflicts before writing. TMDB tokens and cached API responses must never enter backup or research
exports. Share exports must let the user omit private notes without leaving empty note fields.

## Version 1.2.0: reviewed improvements

Keep local workflows available without a token, add fictional offline samples and accessible naming, and save comparison fields and filter views.

Opening ScreenCard or its empty library no longer forces a token dialog. Search and uncached remote detail requests require an explicit connection; cached library details remain available with age/stale labels, while uncached references remain editable. Three fictional, clearly labeled demo cards work without TMDB requests or remote images. Native prompt dialogs for lists/comparison sets are replaced by labeled in-page dialogs. Quick, credits and complete comparison presets plus custom visible fields persist locally; up to 30 named library filter views can be saved and replaced. Column selection changes the view, not the complete research export payload. Private notes default to omitted from research and backup exports; an explicit checkbox includes them. Backup serialization uses defined library fields and excludes stored tokens/cache. Cache storage is capped at 100 entries, retaining stale details for offline review. Tests and desktop/mobile UI checks cover local behavior; no real TMDB-token/API acceptance is claimed. Existing workflow/package formatting failures are corrected.

Validation: `npm run validate` and `npm audit`.

## Version 1.3.0

`src/library.ts` owns pure local query matching and CSV serialization. Search operates only on titles, typed IDs and tags and combines with existing filters. CSV receives the already filtered/sorted cards, uses explicit metadata fields, never reads tokens or cached payloads, and omits private notes by default. Quote all cells, escape embedded quotes, and neutralize spreadsheet formula prefixes including leading whitespace/control characters. No storage migration or network endpoint is added.

## Version 1.3.1: local data and backup recovery

Validate complete backup structure, enum values, note types, unique identities and list references before preview or any write. Remap imported ID collisions without moving existing entries between lists. Recovery readers ignore malformed persisted records while leaving the stored source untouched. Keep provider/token functions unchanged.

Backup writes are staged in memory, with prior values recorded. On a handled write failure, restore only completed writes whose values are still unchanged. Report incomplete recovery without overwriting intervening changes. This is not a crash-safe browser storage transaction. Regression tests exercise malformed stored/imported data, list/comparison identity collisions and each write-failure position followed by retry.

The owner's October 17, 2026 message reports both requested human tests complete, including the previously requested live TMDB token/connection test. Treat this as user-reported provider acceptance; automated API tests still use fixtures. No credential was requested, accessed or recorded.

### Optional cache failures

Cache writes must not discard a successful provider response. Only `screencard:cache:` entries may be evicted for quota or the 100-entry cache bound. Security/permission failures skip caching; notes, library, comparison and token keys are never eviction candidates. Fixture tests cover successful search/details with quota failures, oldest-cache eviction, non-quota failure preservation and the cache bound. Provider request and token functions remain unchanged.

## Version 1.3.2: legacy migration and malformed roots

Normalize v2 lists and entries independently and never rewrite present malformed/unsupported v2 source during recovery reads. Only migrate a valid legacy watchlist when the v2 key is absent, recheck absence before writing, preserve the legacy source, and treat failed migration writes as best effort so the usable legacy view remains available. Tests cover malformed lists with a valid v2 entry plus retained legacy data, absent-v2 writable migration, quota/blocked-write migration, and preservation of malformed/unsupported v2 bytes. Provider and token functions remain unchanged.

## Version 1.4.0: provider fallback and saved-item management

Exercise per-reference refresh failures with a retained synthetic token: stale cached and uncached library titles must remain visible/editable, warning labels must identify fallback, and successful siblings must still load. Search errors remain explicit. Test rename/delete/cancel for custom lists, comparison sets and saved views. List deletion retains entries, notes, other memberships and metadata; entries with no remaining membership move to Watchlist. The default Watchlist is protected. Saved views whose list was deleted reopen across all lists. Provider/token request functions remain unchanged; automated provider acceptance uses fixtures.

## Version 1.4.1: saved comparison label

The visible Saved comparison set label must be associated with its selector. Check the programmatic combobox name, save a set, reload to an empty desk, then load, rename and delete it in the built app across supported browser engines. Provider and token behavior is unchanged.

## Developer runtime transition for Vitest 5

The paired Vitest 5 and V8 coverage update retires end-of-life Node.js 20 from the developer-tool contract. The complete dependency set supports `^22.13.0 || ^24.0.0 || >=26.0.0`; ESLint sets the Node.js 22 floor, while Vitest excludes Node.js 23 and 25. Node.js 24 LTS remains the recommended build runtime and the required `validate` job. Separate compatibility jobs retain the same format, lint, types, 56-test coverage, build and audit gates. No browser-runtime, provider, token or storage behavior changes.

## Research-note save recovery (1.4.2)

Keep volatile note drafts separate from persisted notes and exports. Input events capture drafts before a rerender; only a successful storage write clears a draft or reports saved status. Failure must leave the prior saved note intact, show a visible unsaved warning and permit retry. Do not evict other data or change token/security settings to make a write succeed.

## Search pagination (1.5.0)

Movie/TV search now includes Previous and Next page controls and the successful query's page number. A new search starts at page 1. The interface retains one page at a time and caps navigation at 500 pages. TMDB multi-search totals include people, so a page can contain no movie/TV titles while later pages remain available. Each query/page has a separate key in the existing bounded cache. Missing pagination fields in older cached responses safely expose only page 1.

Failed requests retain the previous cards and page label for retry. Superseded requests cannot replace a newer search or the fictional offline demo. Search input survives rerenders. No accounts, provider credentials, permissions or export fields are added.

## 1.5.1

Build the static site with the locked Vite toolchain. Keep the TMDB token out of the build and deployment environment.
