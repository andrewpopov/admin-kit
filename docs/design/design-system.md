---
kind: design
summary: "The shared admin UI patterns admin-kit implements for the fleet: tokens, shell, table, states, dialogs, copy; each names its component and guard"
governs: src/react/**, src/styles.css
owner: architect
reviewed: 2026-12-20
---
# Design system

admin-kit is the fleet's one admin UI. A fleet app reuses a pattern below instead of building its own; an app's design system links here and adds only what it does differently. Each pattern names its canonical component and the guard that fails when it drifts, or says `No guard`. Test paths are under the repo root, and a title is the exact `it(...)` text. Rules a pattern must not break are in [`../architecture/rules.md`](../architecture/rules.md); what a host may override is in [`../reference/styling-surface.md`](../reference/styling-surface.md).

## Tokens

All tokens are `--admin-kit-*`, declared on `.admin-kit.admin-kit--theme-core` in `src/styles.css`. The host may override only the public ones; any other override fails `admin-kit-conformance`.

| Pattern | Rule | Component or file | Guard |
|---|---|---|---|
| Brand color | Public: `accent`, `accent-strong`, `accent-soft`, `on-accent`, `dark-accent`, `dark-accent-strong`, `dark-accent-soft`. Foreground-on-fill pairs clear 4.5:1 in light and dark | `src/styles.css` | `src/__tests__/styles.test.ts` "defines the foreground-on-fill and semantic tokens introduced in Stage 2" |
| Secondary copy | Public `muted` and `dark-muted`; a host value below 4.5:1 fails conformance | `src/styles.css` | `src/__tests__/adminKitConformance.test.ts` "accepts the public muted tokens and checks their contrast" |
| Semantic color | `danger*`, `success*`, `warning*` and their `dark-*` pairs are internal and fixed | `src/styles.css` | `src/__tests__/adminKitConformance.test.ts` "still rejects a source-level internal token override" |
| Radius | Public `radius` (0.75rem) and `radius-sm` (0.5rem) | `src/styles.css` | No guard |
| Type scale | Public `font-family`, `text-{page-title,title,body,body-sm,caption}-{size,leading}`, `weight-title`, `weight-strong`, `table-heading-transform`; every `font-size` reads a size token | `src/styles.css` | `src/__tests__/stylesLayerAndType.test.ts` "declares the public type tokens in the root token block" |
| Spacing | Internal `space-*` in 0.25rem steps, `target-size` 2.75rem; no raw `rem`, `ms` or `z-index` outside the token block | `src/styles.css` | `src/__tests__/styles.test.ts` "declares no raw rem, ms or z-index literal outside the token block" |
| Density | `data-admin-kit-density="compact"` is the one way to tighten `space-1-5` to `space-4`; the touch target does not change | `src/styles.css` | `src/__tests__/styles.test.ts` "keeps the new tokens internal-only and defines compact density" |
| Layering | `z-raised`, `-pinned`, `-menu`, `-sticky`, `-dialog`, `-skip-link` | `src/styles.css` | `src/__tests__/styles.test.ts` "keeps the new tokens internal-only and defines compact density" |
| App height | Public `app-min-block-size` (default `100dvh`) sets the minimum height of `AdminApp` and `AdminAppShell` | `AdminApp`, `AdminAppShell` | `src/__tests__/styles.test.ts` "reads the public min-block-size token on both frames" |
| Cascade | One `@layer admin-kit` block; no `!important`; generic control rules scoped to kit-owned controls | `src/styles.css` | `src/__tests__/stylesLayerAndType.test.ts` "scopes every generic control rule (base, hover, disabled, font) to kit-owned controls" |

## Themes and modes

| Pattern | Rule | Component or file | Guard |
|---|---|---|---|
| Theme boundary | `AdminTheme` applies `admin-kit--theme-core` and `data-admin-kit-theme="core"`; `as` picks `div`, `section` or `main` | `AdminTheme` | `src/__tests__/adminPrimitives.test.tsx` "keeps product-specific content inside the named core theme" |
| Palette | `palette="graphite"` adds a class only; nested boundaries inherit it; omitting it keeps the default | `AdminTheme` (`AdminPaletteName`) | `src/__tests__/adminPalette.test.tsx` "adds only a palette class, never a second theme name" |
| Dark mode | `.dark` on an ancestor is authoritative; `data-admin-kit-theme="auto"` opts into `prefers-color-scheme` | `src/styles.css` | `src/__tests__/styles.test.ts` "keeps .dark authoritative and only opts a host into media-driven dark mode explicitly" |
| Portaled layer | A dialog opened inside `AdminTheme` renders in a themed layer that keeps the palette | `AdminDialog`, `AdminConfirmationDialog` | `src/__tests__/adminThemeLayer.test.tsx` "wraps AdminDialog in a themed layer when opened inside AdminTheme" |
| Reduced motion | The kit's own transitions and animations collapse under `prefers-reduced-motion` | `src/styles.css` | `src/__tests__/styles.test.ts` "honors prefers-reduced-motion by neutralizing admin-kit's own transitions and animations" |

## Shell and page anatomy

| Pattern | Rule | Component or file | Guard |
|---|---|---|---|
| Admin area | One `AdminApp` per host admin area; each section carries a required `capability`; optional `frame` supplies the title, omit it when host chrome already does | `AdminApp`, `defineAdminApp` | `src/__tests__/adminPortal.test.tsx` "uses the portal interaction contract while preserving an explicit application frame" |
| Grouped navigation | Router-neutral: `renderNavigationItem` receives `AdminPortalNavigationItemProps`; one visible section hides the nav; a hidden or unmatched section shows an explicit state, never another section | `AdminPortal` | `src/__tests__/adminPortal.test.tsx` "does not substitute another section when the active route is unavailable" |
| Mobile navigation | A `Menu` toggle below the mobile breakpoint; `stickyMobileToggle` pins it; `AdminAppShell` takes `mobileNavigation={false}` when the host owns it | `AdminPortal`, `AdminAppShell` | `src/__tests__/adminAppShell.test.tsx` "omits the mobile toggle when mobileNavigation is false" |
| Skip link | `AdminApp` renders "Skip to content" first; it moves focus to the content region without changing the URL hash | `AdminSkipLink` (inside `AdminApp`) | `src/__tests__/adminSkipLink.test.tsx` "is the first tabbable element in document order, ahead of the frame header and navigation" |
| Operational page | `AdminWorkspace` frames title, description, actions, summary and toolbar; `as="main"` (default) or `section`; it stays a Server Component | `AdminWorkspace` | `src/__tests__/adminWorkspace.test.tsx` "provides semantic page framing and optional operational slots" |
| Panel header | `presentation` is `section` (h2), `page` (h1, or h2 under a frame that already has an h1) or `none` | `AdminPanelHeader` | `src/__tests__/adminPanelHeader.test.tsx` "still renders an h1 for the page presentation" |
| Collapsible band | The title and `actions` never collapse; `detail`, `summary` and `toolbar` do, behind a Hide/Show toggle; the choice persists per viewer and width class; `"auto"` collapses below 64rem wide or 45rem tall | `AdminPanelHeader`, `adminPanelBand.ts` | `src/__tests__/adminPanelBand.test.tsx` "collapsed region is hidden and out of the tab order, while title and actions stay" |
| Applied filter | A removable chip; removing one inside a collapsed band returns focus to the toggle | `AdminFilterChip` | `src/__tests__/adminPanelBand.test.tsx` "returns focus to the toggle when a chip in the collapsed summary is removed" |
| Extension content | `AdminCard`, `AdminField` and `AdminStack` give product-specific content the kit's spacing and error treatment | `AdminCard`, `AdminField`, `AdminStack` | `src/__tests__/adminPrimitives.test.tsx` "keeps product-specific content inside the named core theme" |

## Tables and paging

| Pattern | Rule | Component or file | Guard |
|---|---|---|---|
| Data table | One semantic table: sticky header, resizable columns, `truncate` with a `title`, `priority` hiding from measured fit, labelled cards on a phone; widths persist under `storageKey` | `AdminDataTable` | `src/__tests__/adminDataTable.test.tsx` "persists widths per storage key and restores them" |
| Fill | `fill` sizes the page's one table to the viewport; the page does not scroll | `AdminDataTable` (`tableFill` on panels) | `tests/browser/admin-data-table-fill.spec.ts` (Playwright, chromium) |
| Row detail | `renderDetails` adds a disclosure column; `renderExpansion` shows a caller-controlled row; `rowBusy` marks `aria-busy` | `AdminDataTable` | `src/__tests__/adminDataTable.test.tsx` "expands a full-width details row from a disclosure button" |
| Paging | One previous/next pager with a polite "Page X of Y"; it renders nothing for one page | `AdminPagination` | `src/__tests__/adminPagination.test.tsx` "renders nothing for a single page" |
| Table panels | Users, memberships, sessions, API keys, jobs and backups render through `AdminDataTable` and `AdminPagination` | the `*Panel` components | `src/__tests__/usersPanel.test.tsx`, `src/__tests__/membershipsPanel.test.tsx`, `src/__tests__/sessionsPanel.test.tsx`, `src/__tests__/operationalPanels.test.tsx` (per-panel behavior) |

## States and feedback

| Pattern | Rule | Component or file | Guard |
|---|---|---|---|
| Panel state | Every adapter-backed panel renders `ready`, `loading`, `empty` or `error` through one view; `error` offers `onRetry` and `role="alert"` | `AdminPanelStateView` | `src/__tests__/adminLabels.test.tsx` "overrides the loading, retry, and error labels rendered by AdminPanelStateView" |
| Skeleton | `skeletonRows` (1 to 12) shows `aria-hidden` bars; the label stays for screen readers; the pulse needs motion allowed | `AdminPanelStateView` | `src/__tests__/adminPanelState.test.tsx` "caps the number of bars" |
| Status tone | `healthy`, `warning`, `critical` or `neutral` through `data-admin-kit-tone` | `AdminStatusSummary` | `src/__tests__/adminKitParts.test.tsx` "marks each status with its part and tone" |
| Header stays mounted | The page header and host action stay mounted while loading and on the first load error | the `*Panel` components | `src/__tests__/apiKeysPanel.test.tsx` "keeps the page header mounted on the first load error" |

## Dialogs, actions and controls

| Pattern | Rule | Component or file | Guard |
|---|---|---|---|
| Dialog | Portaled, labelled, focuses its first field, closes on Escape, close button and backdrop; `closeDisabled` blocks every dismissal | `AdminDialog` | `src/__tests__/adminDialog.test.tsx` "does not permit dismissal while close is disabled" |
| Confirmation | Destructive actions confirm first; Tab is trapped; Confirm and Cancel disable while `pending`; focus returns to the trigger | `AdminConfirmationDialog` | `src/__tests__/adminConfirmationDialog.test.tsx` "traps Tab and Shift+Tab within the dialog" |
| Stacked dialogs | A dialog opened over another keeps key handling with the top one | `AdminDialog` | `src/__tests__/adminStackedDialogs.test.tsx` (per-dialog behavior) |
| Action button | `tone` is `neutral`, `primary` or `danger`; `type` defaults to `button` | `AdminActionButton` | `src/__tests__/adminActionButton.test.tsx` "uses a safe button type and applies its declared tone" |
| Switch | A full-row labelled `role="switch"` for a consequential binary setting | `AdminSwitch` | `src/__tests__/adminPrimitives.test.tsx` "renders a labelled full-row switch with explicit state" |
| Scope selection | A controlled grouped picker; the host owns the vocabulary and the selection | `AdminScopePicker`, `AdminApiKeyForm` | `src/__tests__/adminScopePicker.test.tsx` (picker behavior) |
| Touch target | Form and action controls reach 44px on coarse pointers; one shared focus ring | `src/styles.css` | `src/__tests__/styles.test.ts` "keeps shared form and action controls at the 44px mobile comfort target" |
| Form control border | Text inputs, selects, textareas and the switch track use `control-border`, which clears 3:1 | `src/styles.css` | `src/__tests__/styles.test.ts` "draws every text input, select and textarea border and the switch track from it" |

## Copy and localization

| Pattern | Rule | Component or file | Guard |
|---|---|---|---|
| Message catalog | Every rendered string, `aria-label`, `title` and `placeholder` comes from `AdminMessages`; `title` and `refreshLabel` props still win | `AdminLabelsProvider`, `useAdminMessages` | `src/__tests__/adminMessageCatalog.test.tsx` "renders %s with no untranslated text, aria-label, title or placeholder" |
| Overrides | A deep partial layers over inherited providers; `undefined` keeps the inherited string; the flat label keys alias the catalog | `AdminLabelsProvider` | `src/__tests__/adminMessageCatalog.test.tsx` "deep-merges a partial catalog over the English defaults and inherited providers" |
| Counts and plurals | `adminCountMessage` picks the noun by `Intl.PluralRules`; `formatAdminCount` formats the number for the locale | `adminCountMessage`, `formatAdminCount` | `src/__tests__/adminMessageCatalog.test.tsx` "selects the singular form for one and formats the count" |
| Timestamps | A panel shows a host timestamp through `formatAdminTimestamp`, or the host's `formatTimestamp` | `formatAdminTimestamp` | `src/__tests__/timestamps.test.ts` "lets a host-supplied formatter fully override presentation" |
| Stable hooks | `data-admin-kit-part` names are the only public hooks into the markup | `src/react/*.tsx` | `src/__tests__/adminKitParts.test.tsx` "marks the data table scroll region" |

## Accessibility

- Browser fixtures are scanned with axe for WCAG 2.x A and AA in light, dark, RTL and graphite. Guard: `tests/browser/a11y.spec.ts` (Playwright).
- Text spacing, 200% text and longer text may not clip, overlap or scroll the page sideways. Guard: `tests/browser/text-resilience.spec.ts` (Playwright).

## How we got here

- 2026-12-20: created as the design-system anchor from the README, the stylesheet and the tests (BRAIN-5105).
