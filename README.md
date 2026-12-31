# ScreenCard

> ⭐ **Gold Star Project — v1.4.2**
> I consider this project complete. Fixes, maintenance and good new ideas are still welcome.
> [About Gold Stars](https://www.loganpendragonforge.com/open-source/?gold=1)
>
> Research movie and TV titles with your own TMDB token, compare cards, maintain a local viewing library and private notes, and export or merge your research.

ScreenCard is a local-first movie and TV research desk powered by your own TMDB API Read Access
Token. Search for titles, organize a device-local viewing library, compare up to four complete research cards,
add private notes, and export the result as Markdown or JSON.

There is no ScreenCard server, account, analytics, advertising, or tracking. The production build is
a static site that can run from GitHub Pages, any ordinary web host, or a local static server.

## What makes it useful

- Search movies and TV series together without mixing people into the results.
- Search your local library by title, movie/TV ID, or tags without a token.
- Export the visible library to spreadsheet-safe CSV, with private notes omitted by default.
- Compare rating, runtime or episode structure, status, genres, directors or lead producers, cast,
  synopsis, trailers, and TMDB pages side by side.
- Organize titles into named local lists with viewing state, priority, personal rating, and tags.
- Add private research notes to comparison cards.
- Export comparison cards and notes as portable Markdown or versioned JSON.
- Sort comparisons, highlight meaningful differences, and save reusable comparison sets.
- Export or merge a versioned local backup with a conflict preview before incoming values win.
- Create shareable research exports that deliberately omit private notes.
- Cache fetched TMDB responses for 24 hours to reduce repeated requests.
- Keep the API token session-only by default, with an explicit remember-on-this-device option.
- Self-host the compiled static files without a database or backend.

## Try it

The public build is published at:

<https://loganpendragonmultiverse.github.io/screencard/>

You need a TMDB API Read Access Token before searches will work. ScreenCard does not include or
proxy a shared token.

## Get a TMDB token

1. Create or sign in to a [TMDB account](https://www.themoviedb.org/signup).
2. Open the API section of your TMDB account settings and request developer API access.
3. Copy the **API Read Access Token** (the long Bearer token, not a username or password).
4. Open ScreenCard, select **Token**, paste it, and decide whether it should persist on the device.

Treat this token like a password. Session-only storage is the safer option on shared computers.
ScreenCard sends it only as a Bearer token to `https://api.themoviedb.org`.

## Run locally

Requirements: Node.js 24 LTS, Node.js 22.13 or later in the 22 line, or Node.js 26 and later, plus npm.

```shell
npm ci
npm run dev
```

Build and validate the production package:

```shell
npm run validate
npm run preview
```

The deployable static site is written to `dist/`.

## Self-host

Run `npm run build`, then serve the contents of `dist/` from an HTTPS website or a local static
server. ScreenCard uses relative assets, so it can live at a domain root or a subdirectory. The host
must allow browser connections to:

- `https://api.themoviedb.org`
- `https://image.tmdb.org`

No server-side environment variables are required. Do not bake a private token into a public build.

## Local data and exports

ScreenCard uses browser `sessionStorage` and `localStorage`:

| Data                | Default location | Notes                                                    |
| ------------------- | ---------------- | -------------------------------------------------------- |
| TMDB token          | Session storage  | Moves to local storage only when “Remember” is checked.  |
| Library             | Local storage    | IDs, named lists, viewing state, priority, rating, tags. |
| Research notes      | Local storage    | Plain text, never transmitted by ScreenCard.             |
| Comparison sets     | Local storage    | Names and TMDB movie/TV references.                      |
| TMDB response cache | Local storage    | Expires after 24 hours.                                  |

Markdown and JSON exports are created entirely in the browser. They can contain TMDB data and your
notes, so review them before sharing.

## Limitations

- Remote search shows the first page of TMDB results; it is not an exhaustive title index.

- ScreenCard needs a user-supplied TMDB developer token and an internet connection for uncached
  title data and images.
- A browser application cannot hide a token from someone who controls that browser or device.
- Libraries do not synchronize automatically between devices and do not integrate with a TMDB
  user account. Versioned backup files can be moved manually and expose a merge summary first.
- Ratings are TMDB community ratings, not personal recommendations or review scores.
- Availability by streaming provider is deliberately outside version 1; showing that data would add
  separate JustWatch attribution and regional-state requirements.
- TMDB controls its API availability, rate limits, data, and images.

## Current release

[ScreenCard 1.5.1](https://github.com/loganpendragonmultiverse/screencard/releases/tag/v1.5.1) refreshes the static build and validation dependencies. The local library works without a token. Use your own TMDB token for connected searches.

## Research notes

Version 1.4.2 reports research-note save failures and keeps unsaved drafts across internal navigation, sorting and other rerenders in the open tab. Use **Retry saving note** after freeing storage. The last saved note stays unchanged until a write succeeds. Unsaved drafts are not included in research exports or backups; copy them before closing or reloading. A browser may warn before leaving, but tab/process termination can still lose an unsaved draft. This repair does not add synchronization or change token storage.

Version 1.4.1 gives the saved comparison selector a visible, programmatically associated label, including on an empty comparison desk.

Version 1.4.0 keeps saved titles editable when TMDB refreshes fail, using cached details or clearly labeled local references. Rename or delete custom lists, saved comparison sets and saved filter views. Deleting a custom list retains titles and notes; titles with no other list move to Watchlist. The default Watchlist cannot be renamed or deleted. Saved views referencing a deleted list reopen across all lists.

Version 1.3.2 repairs local-data recovery and validates backups before changing local state. Invalid backup records are rejected, colliding list identities are remapped, and handled storage-write failures restore completed writes before retry. Optional cache-write failures no longer discard successful provider responses; cache eviction never removes library, notes or token records. These are handled failures, not a guarantee against browser/process termination during a write.

Version 1.3.0 added local library text search and CSV export of the current filtered, sorted view.
Search terms match titles, IDs and tags together; private notes are not searched. CSV includes
viewing metadata and list names, preserves the visible order, and includes notes only when the
separate checkbox is enabled. Formula-like cells are prefixed with an apostrophe for spreadsheet
safety. Uncached titles remain searchable by their local IDs; fictional demos have no TMDB link.

## Attribution

This product uses the TMDB API but is not endorsed or certified by TMDB.

The included TMDB logo is an approved attribution asset from TMDB's official logo page. TMDB data,
images, name, and logo remain subject to TMDB's terms and the rights of their respective owners.

## Project documents

- [DEVELOPMENT.md](DEVELOPMENT.md)
- [TESTING.md](TESTING.md)
- [PRIVACY.md](PRIVACY.md)
- [SECURITY.md](SECURITY.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [SUPPORT.md](SUPPORT.md)

## License

ScreenCard's original source code is available under the [MIT License](LICENSE). That license does
not grant rights to TMDB content, images, name, or logo.

## More open-source projects

ScreenCard is part of the [Logan Pendragon Forge open-source collection](https://www.loganpendragonforge.com/open-source/).

## Version 1.2.0: reviewed improvements

Keep local workflows available without a token, add fictional offline samples and accessible naming, and save comparison fields and filter views.

Opening ScreenCard or its empty library no longer forces a token dialog. Search and uncached remote detail requests require an explicit connection; cached library details remain available with age/stale labels, while uncached references remain editable. Three fictional, clearly labeled demo cards work without TMDB requests or remote images. Native prompt dialogs for lists/comparison sets are replaced by labeled in-page dialogs. Quick, credits and complete comparison presets plus custom visible fields persist locally; up to 30 named library filter views can be saved and replaced. Column selection changes the view, not the complete research export payload. Private notes default to omitted from research and backup exports; an explicit checkbox includes them. Backup serialization uses defined library fields and excludes stored tokens/cache. Cache storage is capped at 100 entries, retaining stale details for offline review. Tests and desktop/mobile UI checks cover local behavior; no real TMDB-token/API acceptance is claimed. Existing workflow/package formatting failures are corrected.

Validation: `npm run validate` and `npm audit`.

Recovery reads preserve existing v2 source bytes and normalize usable lists and entries independently. A valid legacy watchlist migrates automatically only when v2 source is absent. If that migration write is blocked, the legacy library remains usable in memory and the original legacy data stays untouched.

## Acceptance evidence

On October 17, 2026, the owner reported completion of the requested human tests, including the real TMDB connection test using their own token entered securely in the app. This is user-reported acceptance, not an independently observed automated provider test. No token was requested or received through chat, source files or test output. The 1.3.2 patch changes local storage and backup handling; the TMDB request and token functions remain unchanged.

## Developer runtime support

The paired Vitest 5 and coverage upgrade ends developer-tool support for Node.js 20, which is end-of-life. Use Node.js 24 LTS, Node.js 22.13 or later in the 22 line, or Node.js 26 and later. Odd-numbered Node.js 23 and 25 are unsupported. This build-tool requirement does not change browser support or require Node.js to use a downloaded ScreenCard build.

## Search pagination (1.5.0)

Movie/TV search now includes Previous and Next page controls and the successful query's page number. A new search starts at page 1. The interface retains one page at a time and caps navigation at 500 pages. TMDB multi-search totals include people, so a page can contain no movie/TV titles while later pages remain available. Each query/page has a separate key in the existing bounded cache. Missing pagination fields in older cached responses safely expose only page 1.

Failed requests retain the previous cards and page label for retry. Superseded requests cannot replace a newer search or the fictional offline demo. Search input survives rerenders. No accounts, provider credentials, permissions or export fields are added.
