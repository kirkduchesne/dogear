# Dogear

**Short notes for everyday code.** Browse 24 concise programming references, fold the corner on the ones worth coming back to, track what you've read, and move your list with reviewed JSON backups.

The name comes from folding down a page corner to mark your place. Saved notes show a vermilion folded corner, and the logo is a page with its corner turned down.

![Dogear showing JavaScript references](docs/preview.png)

## Design

- **Palette:** warm paper background, deep ink text, and one vermilion accent for the fold. Tokens are shadcn-style HSL CSS variables in `app/globals.css`, with a matching dark theme that follows `prefers-color-scheme`.
- **Type:** Fraunces for display headings, Inter for interface text, and JetBrains Mono for metadata. All three are self-hosted through Fontsource, so builds make no font network requests.
- **Components:** shadcn/ui-style primitives in `components/ui/`: Button, Input, Card, Alert, Progress, Skeleton, Textarea, and a styled `NativeSelect`. Native `<select>` elements keep the catalog form working without JavaScript.
- **Topic colors:** HTML, CSS, JavaScript, and Python each have a color that appears on badges, topic chips, and dots.
- **Icons:** Client components use `lucide-react`. Server components use inline copies of the same paths from `components/icons.tsx`.
- **Accessibility:** accessible names are unchanged from before the redesign. Focus rings are visible, brand fills meet WCAG AA contrast, and animation is disabled under `prefers-reduced-motion`.

## Run

Use Node 22.24.0 (`nvm install && nvm use`), then:

```sh
npm ci
npm run dev -- --hostname 127.0.0.1
```

Open `http://localhost:3000`. For a production build, run `npm run build` followed by `npm start -- --hostname 127.0.0.1`.

The project uses Next.js 16.5.3, React 19.3.1, TypeScript 5.9.3 and Tailwind CSS 3.4.19. Next.js uses Turbopack for development and production builds. Run `npm run typecheck` on a fresh checkout to generate route types before TypeScript validation.

## Browse and read

- Match an exact phrase or every search word, then combine topic and level filters.
- Sort by reference order, title in either direction, or topic and title; show six or twelve notes per page.
- Remove one active filter without discarding the rest. Empty results suggest specific constraints to relax.
- Open a reference and return to the same search, or follow adjacent and related references within its topic.

The native GET form, pagination, and reading links work without JavaScript. URLs preserve the submitted view. Search uses Unicode NFKC normalization, whitespace normalization, and the first 100 Unicode code points. Repeated parameters and unknown choices fall back to defaults. Page numbers are bounded to available results.

Topic counts apply search and level but ignore the selected topic; level counts apply search and topic but ignore the selected level. This explains why the choices can show counts beyond the current results.

The index is server-rendered. `generateStaticParams` enumerates the 24 allowed note identifiers, while detail pages read the request's validated return context. Unknown identifiers return HTTP 404. The index has no `loading.tsx` boundary. React outlines any completed Suspense boundary larger than its progressive chunk size, which would leave JavaScript-disabled visitors on the fallback. The index renders from in-memory data, so it streams as one response. Filtered index variants have noindex metadata.

## Save for later

Save references from cards (the card's corner folds over) or detail pages, mark them read, search and sort the saved list, and continue to the next unread entry. Confirm before clearing completed entries. Download the complete list or visible subset; paste a backup, review its counts, then merge. Existing saved entries keep their current status.

These features require JavaScript and stay in one browser. There is no account or synchronization. Invalid or blocked storage is preserved, with explicit reload recovery. Stale-write checks reduce accidental overwrites but localStorage is not transactional across tabs. Reading-list view filters reset when leaving the page. See [backup format and recovery](docs/reading-list.md).

![Saved references in the reading list](docs/reading-list.png)

## Checks and measurements

```sh
npm test
npm run typecheck
npm run build
npm run benchmark
```

Tests cover composed filters, ordering, facet counts, page bounds, Unicode, authored metadata, safe return URLs, reading state, backup bounds, and stale-write guards. Browser checks cover all 24 details, malformed-route 404 responses, keyboard navigation, 100-emoji searches, narrow screens, and JavaScript-disabled workflows. Reading-list browser checks cover reload persistence, status changes, filtered downloads, cancel/edit invalidation, current-state merging, stale tabs, corrupt/blocked storage, and focus recovery. The preview above is an actual application screenshot.

After `npm run build`, run `npm start -- --hostname 127.0.0.1 --port 8605` in one terminal and `npm run test:browser` in another. The tests use the pinned Playwright package and installed Chrome. Set `CHROME_PATH` to a Chromium executable to use a different browser build, or `CATALOG_URL` to test a different server. Screenshots go to the ignored `test-results/` directory.

A repeated-query microbenchmark on the real 24-entry collection measured a median **68.093 ms before and 6.614 ms after** for 2,400 evaluations in one run. Precomputed search text and shared facet passes reduce repeated query work. These are in-process measurements, not page-load timings or evidence of a noticeable user-facing improvement. See [the reproducible benchmark](benchmarks/README.md) for rounds, parity checks, and limitations.

## Scope and credits

Content is authored locally in `lib/catalog.ts`. Reading-list persistence uses browser localStorage; there is no account or database. Check the full dependency tree with `npm audit` and the production tree with `npm audit --omit=dev` before deploying.

The shadcn/ui Button and Input started from revision [`c21ecfb665214e18cd5914ea319f925cd676e786`](https://github.com/shadcn-ui/ui/tree/c21ecfb665214e18cd5914ea319f925cd676e786) and have since been restyled for the Dogear theme. The other primitives in `components/ui/` follow shadcn/ui patterns. The MIT notice is retained in `SHADCN-LICENSE.md`. Icon paths in `components/icons.tsx` come from Lucide (ISC).
