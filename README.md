# @andrewpopov/admin-kit

Router-neutral, capability-driven React primitives for administration surfaces.
It provides the common shell and interaction behavior for admin pages while
each application retains its routes, API client, user model, policy, server
authorization, and product-specific pages.

## What belongs here

- Controlled tab navigation and grouped, routed admin-portal composition.
- Shared loading, error, empty, and confirmation interactions.
- Serializable adapter contracts and consumer-shaped test fixtures.
- User-management, scoped-membership, feature-flag, and API-key modules. User management, memberships, backups, and operational jobs render through the same responsive semantic-table contract, with horizontal scrolling on narrow screens.
- `AdminPagination`, the one previous/next pager (`page`, `pageCount`, `onPageChange`, `label`) with a polite "Page X of Y" status, 44px coarse-pointer targets and RTL-mirrored arrows; it renders nothing for a single page, and `UsersPanel` and the operational panels use it.
- `AdminWorkspace`, the default header, summary, toolbar, and content framing for operational pages.
- Typed operational status, backup, and settings panels for consistent recovery and configuration surfaces.
- An operational-jobs panel for scheduled work where backup/restore semantics do not apply.
- An adapter-backed administrative events panel with declared filters, source
  context, safe metadata details, refresh, and paging.
- An adapter-backed runtime log viewer with source, bounded-tail, filter,
  search, refresh, polling, and copy interactions.
- Scoped-membership administration for workspaces, organizations, projects,
  and other host-defined scopes, including direct/inherited access, role
  changes, host-owned additions, and confirmed removals.
- Active-session administration with safe metadata, per-session revocation,
  host-defined bulk semantics, confirmations, and authoritative reloads.

## What does not belong here

- Authentication or authorization enforcement. Use `auth-kit` and `authz-kit`
  on the server; hiding an action in this package is never security.
- Next.js, React Router, an ORM, a fetch client, Tailwind, shadcn, or toast
  dependencies.
- A universal `AdminUser` database type. Apps provide their own data and
  optional capabilities.
- Product-specific administration screens.

## Install

```sh
npm install --save-exact @andrewpopov/admin-kit@0.49.1
```

This package is published to the fleet registry. Point the `@andrewpopov` scope
at it in `.npmrc` (`@andrewpopov:registry=https://npm.tail615381.ts.net/`), pin
an exact version you've verified against, and bump it deliberately rather than
using a range. Each version is an annotated `vX.Y.Z` tag on
[andrewpopov/admin-kit](https://github.com/andrewpopov/admin-kit/tags).

`react` and `react-dom` are peer dependencies (`^18 || ^19`). `react-dom` is
required because confirmation dialogs render through a portal.

Import the stylesheet for every Admin Kit surface. `AdminApp`, `AdminWorkspace`,
and `AdminTheme` apply the named `core` preset, which is the supported visual
contract across products.

```ts
import "@andrewpopov/admin-kit/styles.css";
```

### Cascade layer and host layer order

The whole stylesheet is wrapped in `@layer admin-kit`, so any host rule that is
not in an earlier layer, and every Tailwind utility, beats it regardless of
specificity. A host using Tailwind v4 declares the layer order once, before
importing Tailwind and the kit stylesheet:

```css
@layer theme, base, admin-kit, components, utilities;
@import "tailwindcss";
```

```ts
import "./index.css"; // the order statement above must be seen first
import "@andrewpopov/admin-kit/styles.css";
```

This puts the kit above Tailwind's preflight (`base`) and below `utilities`.
`admin-kit-conformance` fails when no host stylesheet declares an `@layer` order
statement naming `admin-kit`. Any unlayered reset (including the Tailwind 3
preflight) beats the kit, so move it into a layer declared before `admin-kit`.

The generic button, input and select rules (`font: inherit`, the outlined
44px button box, hover and disabled states) apply only to:

- controls carrying an `admin-kit__*` class (for example `admin-kit__button`);
- bare controls inside the kit's own roots: the keys, users, events, flags,
  memberships, sessions, logs, operations and settings panels, plus `.admin-kit__dialog`
  (including host children passed to `AdminDialog`), `.admin-kit__state`,
  `.admin-kit__column-menu`, and, for input/select/textarea font only,
  `.admin-kit__key-form` and `.admin-kit__field`.

A host control elsewhere under `.admin-kit` (panel header actions, workspace
toolbars, card actions) is not restyled and needs `admin-kit__button` to get the
kit look. A host control rendered inside a panel root or a dialog (a panel
render prop, dialog children) is restyled; give it a utility class, which
beats the `admin-kit` layer, to opt out.

## API

Five entry points ship in `package.json` `exports`: `.`, `./core`, `./react`, `./testing` and `./bridges`, plus `./styles.css` and the `admin-kit-conformance` bin. The root entry re-exports everything in `./core` and `./react` and `createAdminPageFixture` from `./testing`; `./bridges` is import-only by subpath. Signatures, defaults, thrown errors and every exported type are in [`docs/reference/core.md`](docs/reference/core.md), [`docs/reference/react.md`](docs/reference/react.md) and [`docs/reference/bridges.md`](docs/reference/bridges.md).

### `@andrewpopov/admin-kit/core` (29 runtime exports)

| Export | What it does |
|---|---|
| `ADMIN_CAPABILITIES` | The eleven generic capability names |
| `defineAdminConsole`, `defineAdminPortal`, `defineAdminApp` | Validate and freeze section, grouped and capability registries; throw on empty, blank or duplicate ids and on an unknown or repeated capability |
| `defineAdminUsersAdapter`, `defineAdminMembershipsAdapter`, `defineAdminSessionsAdapter`, `defineAdminLogsAdapter`, `defineAdminEventsAdapter`, `defineAdminFeatureFlagsAdapter`, `defineAdminApiKeysAdapter` | Validate declarative options and freeze an adapter; the host keeps its mutation functions |
| `validateAdminFeatureFlagsSnapshot`, `validateAdminApiKeys`, `validateAdminApiKeyCreated`, `validateAdminApiKeyCreateRequest`, `validateAdminApiKeyScopeUpdate`, `validateAdminEventsPage`, `validateAdminLogsSnapshot`, `validateAdminMemberships`, `validateAdminSessions`, `validateReleaseNote`, `validateReleaseNoteDetail`, `validateReleaseNotesPage` | Reject a misleading or malformed adapter result with a plain `Error` and return a frozen copy |
| `normalizeAdminFailure(error)` | Turns any thrown value into `{ message, retryable, code }`; `retryable` defaults to `false` |
| `formatAdminTimestamp(value, format?)` | Formats a valid ISO-8601 value; returns any other string unchanged |
| `resolveAdminApiKeyState(key, now?)` | The effective state: revoked beats expired, an unparseable `expiresAt` is `revoked` |
| `summarizeAdminApiKeys(keys, now?)`, `deriveAdminApiKeysPosture(summary)`, `deriveAdminApiKeysQueue(summary)` | Counts, posture kind and tone, and the ordered follow-up queue for a key list |

### `@andrewpopov/admin-kit/react` (40 runtime exports)

| Export | What it does |
|---|---|
| `AdminApp`, `AdminPortal`, `AdminAppShell`, `AdminConsole` (deprecated) | Shells: capability-registry app, grouped portal, host-navigation shell, tab console |
| `AdminTheme`, `AdminWorkspace`, `AdminPanelHeader`, `AdminPanelStateView` | Theme boundary, operational page frame, panel title band with a collapsible region, loading, empty and error states |
| `AdminDataTable`, `AdminMobileCellLabel`, `AdminPagination`, `AdminFilterChip`, `AdminStatusSummary` | Table, its phone cell label, pager, applied-filter chip, status list |
| `AdminCard`, `AdminField`, `AdminStack`, `AdminSwitch`, `AdminActionButton`, `AdminDialog`, `AdminConfirmationDialog` | Containers, controls and dialogs for host content |
| `UsersPanel`, `FeatureFlagsPanel`, `ApiKeysPanel`, `EventsPanel`, `MembershipsPanel`, `LogsPanel`, `SessionsPanel`, `ReleaseNotesPanel`, `OperationalJobsPanel`, `BackupsPanel`, `SettingsPanel` | Adapter-backed panels |
| `AdminApiKeyForm`, `AdminScopePicker` | The credential create and edit form, and the grouped scope selector |
| `AdminLabelsProvider`, `useAdminMessages`, `useAdminLabels`, `defaultAdminMessages`, `defaultAdminLabels`, `adminCountMessage`, `formatAdminCount` | Localization: provider, hooks, English defaults, plural-aware counts |

### `@andrewpopov/admin-kit/testing` (1 runtime export)

`createAdminPageFixture<T>(items: readonly T[], page = 1, pageSize = items.length, total = items.length): AdminPage<T>` builds a frozen `AdminPage` for adapter and consumer tests. It throws `createAdminPageFixture: total cannot be smaller than the number of items.` when `total < items.length`, and `createAdminPageFixture: page <page> with pageSize <n> and <count> items exceeds total <total>.` when the earlier pages plus these items exceed `total`. It has no exported types.

### `@andrewpopov/admin-kit/bridges` (4 runtime exports)

| Export | What it does |
|---|---|
| `createFeatureFlagsAdapter({ flags, registry, setEnabled? })` | `AdminFeatureFlagsAdapter` over a `feature-flags-kit` front end |
| `createBackupsAdapter({ listBackups, runBackup?, restoreBackup? })` | `AdminBackupsAdapter` over a `db-backup` listing, paginated in memory |
| `createApiKeysAdapter({ store, listCredentials, issue, issueReplacement, prefix, peppers, nameOf, now? })` | `AdminApiKeysAdapter` over an `api-access-kit` credential store |
| `BackupNotRestorableError` | Thrown by `restore.execute` for a backup that is not `completed` |

Behavior of the three factories is described under [Reference bridges](#reference-bridges).

### `@andrewpopov/admin-kit/styles.css` and `admin-kit-conformance`

The stylesheet is one `@layer admin-kit` block (see [Styling contract](#styling-contract)). `admin-kit-conformance` is the consumer gate: it fails a consumer that omits the stylesheet or the layer order, overrides an internal token, or picks a low-contrast brand token, and warns on a private class selector (fails under `--strict`).

## Release notes for signed-in users

`ReleaseNotesPanel` is a read-only product page, available from
`@andrewpopov/admin-kit/react`. Mount it in the normal signed-in shell,
**outside an admin-role gate**. Every live user session should be able to read
both the history and a linked release. The host owns authentication, routes,
API transport and the notes' source of truth; release-kit supplies a reader for
dated Markdown files committed to each app's repository.

```tsx
<ReleaseNotesPanel
  adapter={{ list: query => api.releases.list(query), get: id => api.releases.get(id) }}
  releaseId={routeReleaseId}
  listHref="/releases"
  hrefForRelease={id => `/releases/${encodeURIComponent(id)}`}
  renderLink={(href, children) => <Link to={href}>{children}</Link>}
  renderNotes={markdown => <Markdown skipHtml>{markdown}</Markdown>}
/>
```

Use a stable adapter object. `get` returns `null` for a missing release. List
queries carry `page` and `pageSize` and return `{ items, page, pageSize,
hasMore }`. A preview has `id`, `product`, `version`, `releasedAt` and
`summary`; details add `notesMarkdown`. The host's Markdown renderer must
escape raw HTML and reject unsafe link schemes. No raw HTML is rendered by
this package. The panel provides its own theme boundary, loading, retry,
empty/not-found states and paging, and discards outdated requests when routes
change. The host supplies the page's H1. Add a “What's new” link to account or
help navigation and preserve detail URLs through login. Optional admin
navigation can register the `release-notes` capability using this same reader.

## Consumer migration policy

Use the kit by default whenever an administration feature matches one of its
capability contracts: portal navigation, users, sessions, logs, events,
feature flags, API keys, memberships, backups, operational jobs, or basic
settings. Keep one small host adapter beside the page; it translates the host
API and domain vocabulary while the kit owns loading, error, confirmation,
pagination, filtering, and safe mutation state.

Keep a host-owned page when the workflow is genuinely product-specific—for
example catalog curation, AI-provider configuration, restore/import wizards,
or a policy-specific credential form. A host page may compose one or more kit
panels; it should not reimplement a matching panel merely to use local routing,
styling, or transport.

### Canonical application shape

Use `AdminApp` as the single shell for a host administration area. It is the
same router-neutral portal interaction model, but its sections carry a required
capability name. This makes the host registry the explicit answer to “where is
our users/logs/settings/admin workflow?”, and rejects duplicate generic
workflows before the UI renders.

```tsx
import { AdminApp, UsersPanel } from "@andrewpopov/admin-kit/react";

<AdminApp
  frame={{ title: "Administration", description: "Manage access and operations." }}
  activeSection={routeSection}
  groups={[
    {
      id: "access",
      label: "Access",
      sections: [
        {
          id: "users",
          label: "Users",
          capability: "users",
          render: () => <UsersPanel adapter={usersAdapter} />,
        },
      ],
    },
  ]}
  renderNavigationItem={renderRouterLink}
/>;
```

`AdminApp` renders a "Skip to content" link as its first focusable element
(WCAG 2.4.1). It is hidden until it receives keyboard focus, then shows with the
kit focus ring; activating it moves focus into the content region (a `div` with
a stable id and `tabindex="-1"`, deliberately not a second `main`, since hosts
render `AdminWorkspace` as `main`) without changing the URL hash. Localise the
text with `labels={{ skipToContent: "Aller au contenu" }}`; the default is
"Skip to content". `AdminAppShell` and a standalone `AdminPortal` do not render
the link.

`frame` is optional. Include it when the admin surface needs its own visible
application title, description, or actions. Omit it when the host product
chrome and grouped admin navigation already establish that context; the shared
portal, navigation, spacing, and responsive behavior remain unchanged without
adding a duplicate masthead.

The supported capability names are `users`, `sessions`, `logs`, `events`,
`feature-flags`, `api-keys`, `memberships`, `backups`, `operational-jobs`,
`settings`, and `release-notes`. Product-specific sections use a descriptive
`custom:<name>` value, such as `custom:catalog` or `custom:home-assistant`. Keep
a small adapter next to a generic route and let the panel own the generic
interaction lifecycle.

`AdminConsole` is deprecated. Existing consumers may migrate incrementally,
but new administration areas must use `AdminApp`. `AdminPortal` remains a
lower-level escape hatch for a genuinely product-specific navigation surface;
it is not the default for a normal admin application.

The stylesheet follows a host `.dark` class automatically. Its defaults are
also available for portaled confirmations outside the themed surface.

The default stylesheet supplies a restrained visual system: raised panel
surfaces, responsive controls, clear primary/destructive action hierarchy, and
matching light and dark palettes. Hosts can tune it without forking component
styles by overriding the `--admin-kit-*` variables on an app or admin wrapper.

## Message catalog

Every string the React surface renders (text, `aria-label`, `title`, `placeholder`) comes from one typed catalog, `AdminMessages`, grouped by component or panel: `common`, `dialog`, `shell`, `portal`, `band`, `table`, `scopePicker`, `apiKeyForm`, `users`, `events`, `logs`, `sessions`, `memberships`, `featureFlags`, `releaseNotes`, `jobs`, `backups`, `settings` and `apiKeys`. The English defaults are the frozen `defaultAdminMessages`. Host data (labels, names, adapter messages) is never part of the catalog, and props such as `title` and `refreshLabel` still win over their catalog default. `AdminWorkspace` is the one exception: it stays a Server Component, so it cannot read the provider; pass its `summaryLabel` localized.

Hosts override entries through `AdminLabelsProvider` (or `AdminApp`'s `labels` prop) with a deep partial, and pass `locale` for plural rules and number formatting; omit it to use the runtime default. Providers compose, and an `undefined` value keeps the inherited string.

```tsx
<AdminLabelsProvider
  locale="fr"
  labels={{
    cancel: "Annuler", // the original flat keys still work: loading, errorTitle, retry, cancel, previousPage, nextPage, skipToContent, pageStatus
    dialog: { close: "Fermer" },
    users: {
      title: "Utilisateurs",
      count: (count, locale) => `${new Intl.NumberFormat(locale).format(count)} utilisateur${count === 1 ? "" : "s"}`,
    },
  }}
>
  <UsersPanel adapter={usersAdapter} />
</AdminLabelsProvider>
```

Entries that depend on a count are functions `(count, locale) => string`; the defaults use `Intl.PluralRules` (build your own with `adminCountMessage({ one, other })`) and `Intl.NumberFormat`, so counts read `1,234 users`. Other parameterized entries take the values they interpolate, such as `users.roleFor(label)`. `useAdminMessages()` returns `{ messages, locale }` for custom sections, and `useAdminLabels()` keeps returning the flat labels.

## Styling contract

### Enforcement

Add `"verify:admin-kit": "admin-kit-conformance"` to every consumer and run
it in the local verification lane. The command rejects consumers that omit the
stylesheet or override an internal `--admin-kit-*` token from host CSS;
overriding one of the public theme tokens (see [Theming](#theming) below) is
allowed. Both framed and frameless `AdminApp` layouts are supported.

It also checks the contrast of the rebrand tokens. For the light, `.dark` and
`[data-admin-kit-theme="auto"]` scopes (the last under
`prefers-color-scheme: dark`) it resolves the literal colors your CSS declares
for `--admin-kit-accent`, `--admin-kit-on-accent` and `--admin-kit-dark-accent`,
falls back to the kit default for any token you leave unset, and fails on
WCAG 2.x ratios of accent/on-accent below 4.5:1, accent/surface below 3:1, or
text/surface below 4.5:1. Hex, `rgb()`, `hsl()`, `oklch()` and `color-mix(in
srgb, ...)` values are computed, with alpha composited over the surface. Each
failure prints the pair, its ratio, the threshold and `file:line`. A value it
cannot compute (a `var()` from outside your CSS, another `color-mix` space) is
skipped with a `WARN` line, not failed.

### Private classes and parts

`.admin-kit__*` classes are private. Hosts use public tokens, `data-admin-kit-part`
hooks and props, listed with the migration table in
[`docs/reference/styling-surface.md`](docs/reference/styling-surface.md). Conformance warns on a
host selector that targets a private class and fails on it with `--strict`.

### Theming

Admin Kit is opinionated by default — it ships its own blue accent, corner
radii, and a matched light/dark palette, and `admin-kit-conformance` locks
that down. Hosts MAY override a small set of public brand tokens to rebrand
the surface; every other token is internal and fails conformance if
redeclared.

Public theme tokens (safe to override): `--admin-kit-accent`,
`--admin-kit-accent-strong`, `--admin-kit-accent-soft`,
`--admin-kit-on-accent`, `--admin-kit-radius`, `--admin-kit-radius-sm`,
`--admin-kit-dark-accent`, `--admin-kit-dark-accent-strong`,
`--admin-kit-dark-accent-soft`, `--admin-kit-muted`, `--admin-kit-dark-muted`
(secondary copy; conformance fails a value below 4.5:1 against the surface).

Public type tokens (safe to override, on `:root` or any `.admin-kit` wrapper):

| Token | Default |
| --- | --- |
| `--admin-kit-font-family` | `ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif` |
| `--admin-kit-text-page-title-size` / `-leading` | `1.5rem` / `1.5` |
| `--admin-kit-text-title-size` / `-leading` | `1.125rem` / `1.5` |
| `--admin-kit-text-body-size` / `-leading` | `1rem` / `1.5` |
| `--admin-kit-text-body-sm-size` / `-leading` | `0.875rem` / `1.5` |
| `--admin-kit-text-caption-size` / `-leading` | `0.75rem` / `1.5` |
| `--admin-kit-weight-title` | `600` (page and panel titles) |
| `--admin-kit-weight-strong` | `600` (column headers, pills, badges, labels) |
| `--admin-kit-table-heading-transform` | `none` (set `uppercase` to restore uppercase column headers) |

Public layout token (safe to override, on `:root` or any `.admin-kit` wrapper):

| Token | Default |
| --- | --- |
| `--admin-kit-app-min-block-size` | `100dvh` (the minimum height of `AdminApp` and `AdminAppShell`; subtract a host header, for example `calc(100dvh - var(--header-height))`, so a page that fits does not scroll) |

`.admin-kit` sets its `font-size` from the body token, and every `font-size`
in the stylesheet reads one of the size tokens, so a host maps its own scale
onto the kit by overriding these.

Admin Kit declares its tokens on `.admin-kit--theme-core`, and a host
stylesheet often loads before admin-kit's, so a same-specificity host rule can
lose. Use a compound selector — `.admin-kit.admin-kit--theme-core` — so the
override wins on specificity regardless of load order, and
`.dark .admin-kit.admin-kit--theme-core` for the dark variant:

```css
.admin-kit.admin-kit--theme-core {
  --admin-kit-accent: #4f46e5;
  --admin-kit-accent-strong: #4338ca;
  --admin-kit-accent-soft: #eef2ff;
  --admin-kit-radius: 0.5rem;
}

.dark .admin-kit.admin-kit--theme-core {
  --admin-kit-dark-accent: #a5b4fc;
  --admin-kit-dark-accent-strong: #c7d2fe;
  --admin-kit-dark-accent-soft: #312e81;
}
```

Locked (internal) tokens — surfaces (`surface`, `surface-subtle`), borders
(`border`, `border-strong`, `control-border`), text (`text`), and the semantic
palettes (`danger*`, `success*`, `warning*`), plus their `dark-*`
counterparts and `dark-text` — stay fixed. They carry the admin
surface's legibility and contrast contract, so `admin-kit-conformance` fails
any consumer CSS that redeclares them.

`control-border` is the border of text inputs, selects, textareas and the
switch track. It is a separate token from `border-strong` because WCAG 1.4.11
needs a form control's boundary to reach 3:1 against the adjacent surface;
`border-strong` is a decorative divider and stays lighter. The shipped values
(`#7c8798` light, `#6f80a0` dark) clear 3:1 against both `surface` and
`surface-subtle`, and a stylesheet test recomputes that from the CSS.

Admin Kit also ships one opt-in palette, `graphite`, which swaps the accent,
surface, border and text tokens for a neutral grey-blue ramp. It is a palette,
not a theme: `theme` stays `core`, `data-admin-kit-theme` stays `core`, and
conformance keeps enforcing the same contrast contract against the palette's
own values in both light and dark.

```tsx
<AdminApp palette="graphite" groups={groups} /* … */ />
```

`palette="graphite"` on `AdminApp` or a standalone `AdminTheme` adds
`admin-kit--palette-graphite` to that boundary, and every nested Admin Kit
boundary inherits it — including `AdminAppShell` and `AdminPortal`, which take
no `palette` of their own and simply pick up the surrounding one, and the
dialogs and confirmations that portal to `document.body`, whose wrapper
re-enters the palette the same way it re-enters the theme. A boundary that
omits `palette` inherits the surrounding one, so there is no way to opt a
nested surface back out of graphite: the default palette is not nameable, and
`AdminPaletteName` is `"graphite"` only. Leave `palette` off everywhere to get
the unchanged default surface, which is what every existing consumer keeps
getting.

Admin Kit is intentionally opinionated about shared administrative UI. Every
admin route must import `@andrewpopov/admin-kit/styles.css` and render through
`AdminApp`, `AdminWorkspace`, or `AdminTheme`; those boundaries apply the named
`core` preset, including typography, spacing, color, controls, and responsive
behavior. Product-specific content belongs inside the package's `AdminCard`,
`AdminField`, and `AdminStack` primitives rather than a second local admin
design system.

```tsx
<AdminTheme>
  <AdminCard title="Credential policy">
    <AdminStack>
      <AdminField label="Expiry">
        <select>{/* host-owned options */}</select>
      </AdminField>
    </AdminStack>
  </AdminCard>
</AdminTheme>
```

```css
.product-only-detail {
  max-inline-size: 56rem;
}
```

`className` is available on every panel — the shells (`AdminConsole`,
`AdminPortal`), the directory panels (`UsersPanel`, `FeatureFlagsPanel`,
`EventsPanel`, `LogsPanel`, `ApiKeysPanel`, `MembershipsPanel`, `SessionsPanel`), the operational panels
(`OperationalJobsPanel`, `BackupsPanel`, `SettingsPanel`), and
`AdminPanelStateView`. Their stable
`admin-kit__*` classes are supported layout hooks. Do not override internal
tokens, button treatments, or component structure; use the extension
primitives for product-specific content, or the public theme tokens (see
[Theming](#theming)) to rebrand, instead.

Package selectors keep their pseudo-classes inside `:where()`, so an equally
targeted host rule wins without `!important` — and the package itself ships no
`!important` declarations.

`AdminDialog` and `AdminConfirmationDialog` render through a portal on
`document.body`. Opened from inside an `AdminTheme` (so `AdminApp`,
`AdminAppShell` and `AdminPortal` too), the portaled surface is wrapped in an
element carrying the same `admin-kit admin-kit--theme-core` classes, so the
host rule from [Theming](#theming) — `.admin-kit.admin-kit--theme-core { --admin-kit-accent: … }` —
rebrands the dialogs along with the page. The wrapper adds no box and keeps the
host's font and colour (`display: contents`). Outside any `AdminTheme` nothing
changes: dialogs use the document-level defaults, so override tokens on an
app-level wrapper or target the supplied `className`. (During server rendering
the dialog falls back to inline markup, so the kit remains server-renderable.)

A dialog is capped at the viewport height (`100dvh` minus the backdrop padding)
and only its body scrolls: the title, Close button and actions stay in place,
so a tall form on a phone never overflows off screen and a keyboard-focused
field is never hidden behind a bar (WCAG 2.4.11). `AdminConfirmationDialog`
puts its description in that scrolling body. The Close button is a 44px target.
Under `data-admin-kit-theme="auto"` on `body` with a dark OS, portaled dialogs
follow the dark palette like the rest of the page.

For a host-owned create or edit flow, use `AdminDialog` with `AdminStack`,
`AdminField`, and `AdminActionButton`; keep only the API call and business rules
in the host:

```tsx
<AdminDialog
  open={open}
  title="Invite user"
  description="Send a one-time setup link."
  onClose={close}
  actions={
    <>
      <AdminActionButton onClick={close}>Cancel</AdminActionButton>
      <AdminActionButton tone="primary" type="submit" form="invite-user">
        Send invite
      </AdminActionButton>
    </>
  }
>
  <form id="invite-user">
    <AdminStack>
      <AdminField label="Email">
        <input type="email" />
      </AdminField>
    </AdminStack>
  </form>
</AdminDialog>
```

### Spacing, motion, layering and density

Spacing, motion and stacking come from internal tokens, so the conformance
check rejects a host override of any of them:

- `--admin-kit-space-*` is a spacing scale in multiples of 0.25rem
  (`space-4` is 1rem, `space-1-5` is 0.375rem). Values between whole steps
  sit on the 0.125rem grid and keep a named step, for example `space-2-5`
  (0.625rem).
- `--admin-kit-target-size` (2.75rem) is the minimum touch target.
- `--admin-kit-duration-fast` (150ms) and `--admin-kit-ease-standard`.
- `--admin-kit-z-raised`, `-pinned`, `-menu`, `-sticky`, `-dialog` and
  `-skip-link`, from table cells up to dialogs and the focused skip link.

Density is the one supported way to change spacing. Set
`data-admin-kit-density="compact"` on the document root or on a `.admin-kit`
wrapper to tighten the mid-range space steps (`space-1-5` through `space-4`)
that tables, lists and controls use. The touch target size does not change.

```html
<div class="admin-kit" data-admin-kit-density="compact">...</div>
```

### Dark mode

`.dark` on any ancestor is the authoritative signal and is unchanged:

```html
<body class="dark"></body>
```

Hosts that follow the OS setting instead of an in-app toggle can opt into system
dark mode:

```html
<body data-admin-kit-theme="auto"></body>
```

This is deliberately opt-in. Applying `prefers-color-scheme` unconditionally would
force dark tokens on a class-mode host whose user had explicitly selected light
while their OS was set to dark.

## Controlled shell

The host owns the active section and maps it to any URL or router shape.

```tsx
import { AdminConsole } from "@andrewpopov/admin-kit/react";

<AdminConsole
  activeSection={section}
  onSectionChange={setSection}
  sections={[
    { id: "users", label: "Users", render: () => <UsersPanel /> },
    { id: "settings", label: "Settings", render: () => <SettingsPanel /> },
  ]}
/>;
```

## Grouped admin portal

Use `AdminPortal` for a routed administration area with multiple groups and
application-specific pages. The package owns grouping, current-page and
disabled semantics, responsive layout, and empty or unavailable-section states. The host
still owns URLs and renders its router's link component.

When only one section is visible there is nothing to navigate to, so the portal
(and `AdminApp`) omits the section rail and the phone Menu toggle and lets the
content span the full width.

When using the default button navigation, `onSectionChange` is required. A
custom router-link renderer satisfies navigation by itself and may optionally
receive `onSectionChange` as a selection notification.

```tsx
import { AdminPortal } from "@andrewpopov/admin-kit/react";

<AdminPortal
  activeSection={routeSection}
  groups={[
    {
      id: "core",
      label: "Core administration",
      sections: [
        { id: "users", label: "Users", render: () => <UsersPanel /> },
        { id: "logs", label: "Logs", visible: canViewLogs, render: () => <Logs /> },
      ],
    },
    {
      id: "application",
      label: "Application",
      sections: [{ id: "catalog", label: "Catalog", render: () => <Catalog /> }],
    },
  ]}
  renderNavigationItem={({ section, className, ariaCurrent, ariaDisabled, tabIndex, onClick }) => (
    <RouterLink
      aria-current={ariaCurrent}
      aria-disabled={ariaDisabled}
      className={className}
      onClick={onClick}
      tabIndex={tabIndex}
      to={`/admin/${section.id}`}
    >
      {section.label}
    </RouterLink>
  )}
/>;
```

If `activeSection` is hidden or missing, the portal does not render an unrelated
fallback page. Supply `inactiveSectionState` to render the host's not-found or
access-denied presentation; otherwise the portal renders a neutral unavailable state.

`visible` is a host-computed presentation input, not an authorization guard.
The server must still authorize every route and operation. A disabled custom
link must spread the supplied `ariaDisabled`, `tabIndex`, and `onClick` values
so it cannot navigate.

## Core contracts

`@andrewpopov/admin-kit/core` has no React dependency. It exports console and
grouped-portal definition validation, paged-resource types, and
transport-neutral failure normalization. `defineAdminPortal` rejects empty
groups and duplicate group or section IDs before ambiguous routes reach the
UI. `@andrewpopov/admin-kit/testing` exports small immutable fixtures for
adapter and consumer-shaped tests.

### Users adapter

`AdminUsersAdapter` exposes only the user operations an application actually
supports: paged listing plus the shared role and status mutations. It
deliberately takes presentation data (`label`, optional role and status
values), not an ORM-shaped `User`. Product-specific create, invite,
credential-reset, and delete flows are not adapter members — `UsersPanel`
never consumes them, so declaring one on the adapter would be a no-op.
Compose those flows through `renderHeaderActions` and `renderUserActions`
instead (see below): a Savoro adapter can provide its own owner/status
vocabulary while composing a token-confirmed purge flow through
`renderUserActions`; a Sano OS adapter can derive `disabledAt` into a status
and expose password-reset the same way. The host owns the transport and
every policy decision.

```ts
import { defineAdminUsersAdapter } from "@andrewpopov/admin-kit/core";

const users = defineAdminUsersAdapter({
  list: async (query) => ({
    items: [],
    page: query.page ?? 1,
    pageSize: query.pageSize ?? 25,
    total: 0,
  }),
  roles: [{ value: "admin", label: "Admin" }],
  setRole: { execute: async ({ userId, role }) => api.setRole(userId, role) },
});
```

`UsersPanel` renders the paged normalized directory, optional account details,
and declared role/status controls. An account can set
`permissions.canChangeRole` or `permissions.canChangeStatus` to `false` to
render its current value without exposing a control, even when the adapter
offers that mutation for other accounts. Supply `search` only when the host adapter
maps query text to its list request, and use `renderHeaderActions` for
host-owned create or invite forms. Header actions remain available while the
directory is loading, empty, or failed. Supply `renderUserActions` for
product-specific edit, reset, deactivate, and deletion flows; its callback
receives a `reload` function after a successful host mutation. The generic
panel never assumes destructive-action semantics or collects password,
confirmation, or purge inputs.

For a route where the directory is the page, set
`headerPresentation="page"` inside an `AdminWorkspace
presentation="panel-led"`. The panel renders the route `h1` and groups search
plus host filters/actions into one toolbar below the identity band, leaving the
table as the only nested surface. The default `section` presentation keeps the
reusable `h2` panel contract.

```tsx
<UsersPanel
  adapter={users}
  search={{ placeholder: "Search by email" }}
  renderHeaderActions={({ reload }) => <InviteUserDialog onSuccess={reload} />}
  renderUserActions={(user, { reload }) => <UserActions user={user} onSuccess={reload} />}
/>
```

Map stable account facts such as creation time and last login through
`AdminUserSummary.details`; do not pass raw audit records or user database
objects into the package.

The table only includes Details when at least one returned account supplies
`details`, and Actions only when the host supplies `renderUserActions`; the
directory never leaves a blank column for omitted capabilities.

For a richer, scan-first directory, pass `columns`. Each column declares its
label and typed cell renderer; the host retains product-specific account facts
and actions while the kit keeps pagination, loading, empty, and error states.
Set `sortable: true` on columns backed by host API sorting, and declare
`defaultSort` when the directory should open in a known order. The panel sends
the stable column `id` as `query.sort` with `query.order`; the host must validate
and map that value rather than interpolating arbitrary database fields. Use
custom columns instead of overloading the default identity cell with unrelated
facts. Custom columns may use `nowrap` for concise timestamps and `priority`
(`primary`, `secondary`, or `tertiary`) to collapse low-value columns before
the table becomes difficult to scan on narrow screens.

### Scoped memberships

Use `MembershipsPanel` for access within a host-defined scope, not for global
account administration. This distinction lets Cairn model organization and
project roles and lets Savoro model shared-list or household access without
inventing one tenant schema.

```tsx
const memberships = defineAdminMembershipsAdapter({
  scope: { id: workspace.id, label: workspace.name, kind: "workspace" },
  roles: [
    { value: "ADMIN", label: "Administrator" },
    { value: "MEMBER", label: "Member" },
  ],
  list: () => api.listMembers(workspace.id),
  invite: { execute: ({ email, role }) => api.inviteMember(workspace.id, email, role) },
  setRole: { execute: ({ memberId, role }) => api.setMemberRole(workspace.id, memberId, role) },
  remove: { execute: ({ memberId }) => api.removeMember(workspace.id, memberId) },
});

<MembershipsPanel
  adapter={memberships}
  renderAddMember={({ submit, isPending }) => (
    <InviteMemberForm disabled={isPending} onSubmit={submit} />
  )}
/>;
```

`source: "inherited"` is always informational and cannot expose mutation
controls. For direct memberships, use `permissions.canChangeRole` and
`permissions.canRemove` when the current administrator may mutate some rows
but not others. These values only control presentation; the server must enforce
the same scope and actor policy. The host retains identity search, invitation
delivery, acceptance, inheritance, and removal impact language.
Extend `AdminMembershipSummary` in the host when `renderMemberActions` or
`getRemoveDescription` needs product-specific presentation data; the generic
adapter and panel preserve that subtype without exposing it to the package.

### Active sessions

Use `SessionsPanel` for list-safe active-session metadata and revocation
workflows. The host declares the scope and exact bulk action language, so the
same panel can represent Bewks' application-wide operator view, Smarthome's
per-user revoke-one/revoke-all behavior, or Sano OS's self-service
revoke-others behavior without pretending those policies are equivalent.

```tsx
const sessions = defineAdminSessionsAdapter({
  scope: { id: user.id, label: user.email, kind: "user" },
  list: () => api.listSessions(user.id),
  revoke: { execute: ({ sessionId }) => api.revokeSession(user.id, sessionId) },
  bulkRevoke: {
    label: "Revoke other sessions",
    confirmTitle: "Keep this device?",
    confirmDescription: "Every other device will need to sign in again.",
    execute: () => api.revokeOtherSessions(user.id),
  },
});

<SessionsPanel adapter={sessions} />;
```

Map only safe presentation facts such as client, IP-derived display location,
creation, last-seen, and expiry timestamps. The host retains session/token
storage, current-device rotation, authentication epochs, resource and actor
authorization, audit recording, and the exact meaning of every revoke action.
`permissions.canRevoke` only hides an unavailable control; it is not an
authorization boundary. After each mutation the panel reloads the host's
authoritative session list and preserves the last good list if a later load or
mutation fails.

### Feature flags

`FeatureFlagsPanel` and `AdminFeatureFlagsAdapter` require the host to declare
each flag's effective source and store health. A flag controlled by an
environment value, a default, or a store-error policy is shown as read-only;
the panel never suggests a toggle can change it. After a successful mutation,
the panel reloads the host snapshot rather than assuming the requested value
won precedence.

### API keys

`ApiKeysPanel` lists only safe metadata and supports create, rotation, and
revocation confirmations. A raw key secret can enter the panel only as a
validated create or rotate response; it is never part of `AdminApiKey`, so a
list response cannot accidentally re-reveal it. The panel provides a real
clipboard copy action with visible success or failure feedback; it never
persists the secret. A failed metadata refresh after a successful create or
rotation leaves the one-time secret visible and shows a retryable inline error.

`AdminApiKey.scopes` is the credential's operation-scope list — exact strings
the host's API layer checks before performing an operation category (for
example `requests.write`). A scope never grants access to a particular
organization, project, or resource by itself; that authorization principal is
a separate concept a host may track independently (in `api-access-kit`, an
`ApiAccessPrincipalBinding`, distinct from `ownerId`, which is only the
accountable issuer, not the resource the credential acts for). `ApiKeysPanel`
deliberately never renders or edits a principal binding as if it were a
scope: the scope chip list and the built-in scope editor only ever read and
write `AdminApiKey.scopes`. If a host wants a binding's organization, project,
or resource identity visible, it belongs in `AdminApiKey.details` as a
labeled fact (`{ label: "Project", value: "acme/infra" }`), never merged into
`scopes` — conflating the two would let a resource identity read as if it
were a permission grant, or a permission grant read as if it implied resource
access, either of which is the exact bug this boundary exists to prevent.

Use `renderCreate` when the host needs a product-specific input form (for
example, name, expiry, scopes, or an audit reason). The callback receives the
package-owned create operation and pending state; its promise resolves to
`true` only when creation succeeded, so the host can safely clear its form.
Use `title` for the route heading and `vocabulary={{ singular: "token", plural:
"tokens" }}` to apply the same product term to counts, states, actions, forms,
and confirmations. The host retains its form schema and validation.
Use `headerActions` for host-owned actions such as opening that create form.
With `headerPresentation="page"`, those actions share the single route header
instead of creating a second title/action row above the credential table.

Set `expiresAt` and `revokedAt` to the durable timestamps returned by the host.
The package resolves lifecycle state at render time, so an active key becomes
non-actionable when its expiry passes even before the next list refresh.
Revocation takes precedence over expiry. The server remains responsible for
enforcing both timestamps.

Use `AdminApiKey.details` for safe policy facts such as allowed paths, actions,
list IDs, IP restrictions, expiry, or a rate limit. Use `renderEdit` only when
the host provides the optional `update` mutation; it receives a package-owned
reload lifecycle but retains the edit form, policy schema, and server-side
authorization.

Use `renderKeys` when the host needs to retain a richer credential list or
empty state. It receives only safe key metadata plus package-owned revoke,
optional rotate, and optional metadata-update callbacks, so the package still
owns destructive confirmation and the secret-safe lifecycle.

The default `presentation="responsive"` renders a scan-first framed table on
desktop with separate Key, Scope, State, Created, Last used, Expires, and
Actions fields, then changes to compact progressive-disclosure cards on narrow
screens. Hosts may force `presentation="table"` or `presentation="cards"`
for a specialized operational view. Use `renderKeyActions` for a narrow
host control such as expiry selection; it receives the current key, pending
state, and optional package-owned update callback. Prefer this over
`renderKeys` so the host retains its policy control without replacing the
shared collection surface or lifecycle/action semantics.

### Administrative events

`EventsPanel` normalizes list-safe audit, access, and operational records while
the host retains log parsing, storage, retention, transport, and authorization.
Map source provenance, actor, resource, outcome, and safe metadata into the
adapter rather than leaking raw log lines into the component. Declare only the
filters the host can execute.

```tsx
<EventsPanel
  adapter={events}
  presentation="table"
  search={{ placeholder: "Action, actor, or resource" }}
/>
```

The default `feed` presentation favors narrative inspection. Use `table` for
high-volume audit trails where operators compare timestamps, actors, resources,
outcomes, and details across rows.

The `table` presentation is an `AdminDataTable`: the Event column fills the
remaining width, the others can be resized by drag or keyboard, long values
truncate with the full value in a tooltip and in the row's expandable details,
and timestamps show the absolute time with a relative one beneath. Pass
`storageKey` to keep each viewer's column widths across visits. The table scrolls
inside its own box so the header stays pinned; set
`--admin-kit-data-table-max-height: none` to scroll with the page instead.

### Data tables

`AdminDataTable` is the kit's general data table. Each column has an `id`,
`header` and `cell`; `defaultWidth` (px) makes it resizable, and the one column
without a width fills the rest. Handles are `role="separator"` controls: drag,
arrow keys (Shift for larger steps), PageUp/PageDown, End for the maximum, and
Home or double-click to reset. `truncate` clips a cell to one line; pair it with
`title` and `renderDetails` so the clipped value stays reachable by hover,
keyboard and touch. The header is sticky inside the table's own scroll area
(`--admin-kit-data-table-max-height`, default `min(70vh, 48rem)`), and below
48rem rows become labelled cards with resizing and truncation off.

Set `fill` on a page's one table and it takes the viewport instead: its height
is the space from its top down to whatever sits below it (pagination, the
frame's padding), measured again whenever anything above or below it resizes,
with a floor of 20rem or 60% of the viewport, whichever is smaller. The table
scrolls inside its own box under the pinned header and the page does not
scroll; stacked cards keep the page flow. Each table panel passes it through as
`tableFill`. Focus moves clear of the pinned header (`scroll-padding`).

The one column without a `defaultWidth` prefers `fillWidth` px (default 280):
sized columns shrink toward their `minWidth` before it drops below that. A
`UsersPanel` custom column set takes it as `fillWidth` on its first column.

```tsx
<AdminDataTable
  columns={[
    { id: "name", header: "Name", defaultWidth: 200, truncate: true, title: (r) => r.name, cell: (r) => r.name },
    { id: "note", header: "Note", cell: (r) => r.note },
  ]}
  label="Restaurants"
  renderDetails={(r) => <RestaurantDetails restaurant={r} />}
  rowKey={(r) => r.id}
  rows={restaurants}
  storageKey="restaurants"
/>
```

`renderExpansion` shows a caller-controlled full-width row under a row, and
`rowBusy` marks a row `aria-busy`. `UsersPanel`, `MembershipsPanel`,
`SessionsPanel`, `ApiKeysPanel` (table presentation), `OperationalJobsPanel` and
`BackupsPanel` render through it and each take an optional `storageKey` to
persist column widths; their existing table and wrapper class names are kept.

With `headerPresentation="page"`, the title becomes the route `h1`. Search and
the severity/outcome/category filters sit in the header toolbar and Refresh sits
in the title row, so `headerCollapsible` can fold the toolbar away (see
[Collapsible page band](#collapsible-page-band)). The table's Event cell shows
the action and `returned <metadata.status>` (the message when the event has no
`status`); the request path appears once, in the Resource cell, which wraps to
two lines with the full value in a `title`.

### Loading skeletons

`AdminPanelStateView` renders a plain polite "Loading…" line by default. Pass
`skeletonRows` on the loading state to show that many placeholder bars instead
(whole numbers from 1 to 12; `0` or omitted keeps the plain line):

```tsx
<AdminPanelStateView state={{ kind: "loading", label: "Loading users…", skeletonRows: 5 }} />
```

The bars are `aria-hidden`; the label stays in the polite live region, visually
hidden, so screen readers still hear it. The bars pulse only under
`prefers-reduced-motion: no-preference`.

### Stacked tables on phones

Wide tables scroll sideways inside `admin-kit__table-wrap`. For a table that
must be readable on a phone, opt in to the stacked layout: add
`admin-kit__table-wrap--stack` to the wrap and `admin-kit__table--stack` to the
table, and render an `AdminMobileCellLabel` as the first child of every `td`.
Below the phone breakpoint each row becomes a labelled card; the label is
hidden everywhere else, and the table stays one semantic table with its
headers and focus order. `EventsPanel` and `OperationalJobsPanel` use this.

```tsx
<div className="admin-kit__table-wrap admin-kit__table-wrap--stack">
  <table className="admin-kit__table admin-kit__table--stack">
    <thead>{/* th headers as usual */}</thead>
    <tbody>
      <tr>
        <td><AdminMobileCellLabel>Name</AdminMobileCellLabel>Casa Mono</td>
      </tr>
    </tbody>
  </table>
</div>
```

### Runtime logs

`LogsPanel` is deliberately separate from `EventsPanel`. Events are normalized
audit or operational records with actor/resource/outcome semantics. Runtime
logs are bounded process or file output intended for operator inspection.

```tsx
const logs = defineAdminLogsAdapter({
  defaultSource: "api.log",
  lineLimits: [100, 200, 500, 1000],
  defaultLineLimit: 200,
  read: async (query) => {
    const result = await api.readLogTail(query.source, query.limit);
    return {
      source: result.file,
      sources: result.availableFiles.map((file) => ({
        value: file.name,
        label: file.name,
        detail: file.size,
      })),
      entries: result.lines.map((line, index) => ({
        id: `${result.file}:${result.offset + index}`,
        message: line.message,
        raw: line.raw,
        timestamp: line.timestamp,
        level: line.level,
        category: line.category,
      })),
      total: result.totalLines,
      levels: result.levels,
      categories: result.categories,
    };
  },
});

<LogsPanel adapter={logs} pollIntervalMs={5_000} defaultAutoRefresh />;
```

The output opens in **Follow latest** mode, so the newest bounded line is in
view. Turn that switch off to inspect earlier output; refreshing then preserves
the scroll position. The output is a named, keyboard-focusable scroll region,
so standard arrow, Page Up/Down, Home, and End keys work without moving focus
to the document.

The host adapter owns source discovery, parsing raw lines, server-side search,
file-path safety, retention, redaction, and authorization. The panel validates
the list-safe snapshot, ignores stale responses, filters the loaded window for
immediate feedback, and sends the applied search back to the adapter. Bewks can
map its application/PM2 sources and structured categories; Savoro can map its
combined/error sources and server search; Smarthome can map its dynamic file
list and split the selected raw tail into entries. Product-specific links into
audit tools or incident workflows belong around the panel in `AdminWorkspace`.

### Operational workspace

Use `AdminWorkspace` as the default frame for every administrative route. It
owns semantic page framing and consistent layout; the host still owns route
guards, product wording, and action semantics. It renders a `main` landmark by
default. If the host page already owns the sole `main`, use `as="section"` so
landmarks remain valid. Put dense records in tables and put health facts in
`AdminStatusSummary` rather than creating one-off metric cards.

Use `presentation="panel-led"` when `UsersPanel`, `EventsPanel`, or
`ApiKeysPanel` is the route. Pair it with the panel's
`headerPresentation="page"` so the panel renders the sole `h1` and owns its
search/actions in that header band. The workspace keeps its spacing and
accessible content label but removes the duplicate title and content card.
`showHeader={false}` remains available for older section-led compositions.

Use `AdminActionButton` for actions supplied through a host-owned workspace,
toolbar, or render callback. `tone="primary"` is for the one dominant action
on a view, `tone="danger"` is for destructive actions, and the default neutral
tone is for secondary actions. The primitive provides only presentation and a
safe `type="button"`; route guards and server authorization remain host-owned.

```tsx
<AdminWorkspace
  as="section"
  title="Backups"
  actions={<AdminActionButton tone="primary">Run backup</AdminActionButton>}
>
  <BackupsPanel adapter={backups} />
</AdminWorkspace>
```

`BackupsPanel` is only for hosts that expose real backup artifacts and an
authorized restore operation. Use `OperationalJobsPanel` for scheduled tasks,
imports, synchronizations, and retention work. `SettingsPanel` maps a
host-owned load/save adapter to typed text, sensitive, and boolean fields; it
does not infer setting keys or make policy decisions. Give
`OperationalJobsPanel` an `emptyState` when policy remains active before the
first recorded run; the panel keeps the run action visible without showing an
unexplained empty table.

Boolean settings use the same labelled `AdminSwitch` treatment as other admin
policy controls, so the label, description, current state, and hit target remain
one coherent control while the panel preserves its explicit save flow.

Use `AdminSwitch` for consequential binary settings whose label, current state,
and impact should form one large target. It owns presentation and accessible
switch semantics while the host owns persistence and authorization.

### Collapsible page band

Everything above a table can fold away so the table takes the screen.
`AdminPanelHeader` takes `summary` (a status line or tiles, between `detail` and
`toolbar`) and `collapsible`:

```tsx
<AdminPanelHeader
  title="Deliveries"
  presentation="page"
  detail={<p>Outbox deliveries</p>}
  summary={<StatusLine />}
  toolbar={<StatusFilter />}
  actions={<AdminActionButton tone="primary">Send test alert</AdminActionButton>}
  collapsible={{
    storageKey: "deliveries",
    collapsedSummary: <span>1,957 deliveries</span>,
    activeCount: 1,
  }}
/>
```

- `detail`, `summary` and `toolbar` collapse. The title, `actions` and anything
  you render after the header (warning or danger notices, pagination) never do.
- The toggle is a `button` with `aria-expanded` and `aria-controls`, labelled
  "Hide controls" or "Show controls" with a chevron; collapsed, it adds
  "(N)" for `activeCount` applied filters. The hidden region leaves the tab
  order, and focus stays on the toggle.
- Collapsed, `collapsedSummary` shows in the title row (inline from 64rem, on its
  own line below it). Put applied filters there as `AdminFilterChip`s; removing
  a chip returns focus to the toggle. On a phone the title (at least 8rem wide,
  wrapping by words), the toggle and `actions` share one row when they fit and
  only the summary takes the line beneath; at 30rem or narrower the toggle shows
  just its chevron and "(N)" and keeps "Show controls" / "Hide controls" as its
  accessible name.
- `defaultCollapsed` is `"auto"`: collapsed below 64rem wide or 45rem tall,
  expanded otherwise; pass a boolean to fix it. The viewer's choice is stored in
  `localStorage` as `admin-kit:header:<storageKey>:<regular|compact>`, one key
  per width class, never in the URL or on a server. Storage that throws is
  ignored (the choice then lasts for the visit). A client-rendered host reads
  the stored state before first paint; a server-rendered host renders expanded
  and collapses on hydration, which can shift the layout once. The summary line
  wraps instead of scrolling or fading: each text item clamps at two lines with
  an ellipsis, and chips (an item that is, or contains, an `AdminFilterChip`)
  are never clipped, so a long list of chips grows the band by whole rows.
  Keep other controls (links, buttons) out of summary items: a clamped item
  can hide them.
  `AdminFilterChip`'s remove button is at least 28px on a fine pointer and 44px
  on a coarse one.
- Give each page its own `storageKey`. With no description, summary or toolbar
  there is nothing to collapse and no toggle renders.

`AdminWorkspace` takes the same `collapsible` prop and then renders its framed
header through `AdminPanelHeader` (it has no effect with `showHeader={false}` or
`presentation="panel-led"`). `EventsPanel`, `UsersPanel`, `ApiKeysPanel` and
`OperationalJobsPanel` take `headerCollapsible` (`storageKey`, `defaultCollapsed`,
`activeCount` for host-owned filters, and `renderCollapsedSummary` to replace
the summary line) and `headerSummary`; `UsersPanel`'s `renderHeaderActions` fold
away with the band, so put a primary action in `renderHeaderPrimaryActions`, so kit panels and host pages share one
band. `EventsPanel` and `UsersPanel` show their applied search and filters as
chips in the collapsed summary.

### Delivery operations composition

admin-kit ships no dedicated "deliveries" panel or adapter, and none is
justified yet — see the extraction threshold below. A delivery surface (for
example Cairn's webhook/notification integrations, sending an event to a
consumer's endpoint) composes entirely from panels that already exist:
`EventsPanel` for delivery history, `OperationalJobsPanel` for delivery-worker
health, `SettingsPanel` for non-secret delivery policy, and a host-owned
`AdminActionButton` for a one-off test delivery. This composition is
admin-kit's first Cairn integration.

```tsx
const deliveryHistory = defineAdminEventsAdapter({
  list: (query) => api.listIntegrationDeliveries(integration.id, query),
  categories: [
    { value: "webhook", label: "Webhook" },
    { value: "notification", label: "Notification" },
  ],
  outcomes: [
    { value: "success", label: "Delivered" },
    { value: "failure", label: "Failed" },
  ],
});

const deliveryWorkerHealth: AdminOperationalJobsAdapter = {
  list: (query) => api.listDeliveryWorkerRuns(integration.id, query),
};

const deliveryPolicy: AdminSettingsAdapter = {
  load: () => api.loadDeliveryPolicy(integration.id),
  save: { execute: ({ values }) => api.saveDeliveryPolicy(integration.id, values) },
};

<AdminWorkspace
  as="section"
  title="Delivery"
  actions={
    <AdminActionButton
      tone="primary"
      disabled={sendingTest}
      onClick={() => void api.sendTestDelivery(integration.id)}
    >
      Send test delivery
    </AdminActionButton>
  }
>
  <EventsPanel adapter={deliveryHistory} presentation="table" />
  <OperationalJobsPanel adapter={deliveryWorkerHealth} title="Delivery workers" />
  <SettingsPanel adapter={deliveryPolicy} title="Delivery policy" />
</AdminWorkspace>;
```

`api.loadDeliveryPolicy` returns only non-secret fields as `AdminSettingField[]`
(retry count, timeout, backoff, an enabled toggle) — the delivery target URL
and any signing secret never enter this shape; see secret redaction in
"Extraction threshold" below. `api.sendTestDelivery` is a host route that owns
its own authorization and the delivery attempt; the button supplies only
presentation, exactly like every other `AdminActionButton` use in this
document. **Release editing — cutting a release, its changelog, its version —
is unrelated and stays entirely host/product owned; admin-kit renders no
release UI at all**, the same way it renders no deliveries UI beyond this
composition.

### Extraction threshold: a dedicated deliveries capability

A dedicated `AdminDeliveriesAdapter`/`DeliveriesPanel` is justified only when
every item below is true, evaluated against real fleet usage rather than
anticipated design. Until then, delivery operations stay host composition of
`EventsPanel`, `OperationalJobsPanel`, `SettingsPanel`, and a host action, as
shown above — adding a deliveries subsystem before this evidence exists
recreates the union-of-every-product-page anti-pattern the users/sessions/
memberships boundary below already rejects.

1. **N ≥ 3 independent consumers** implement the same delivery-history +
   worker-health + policy composition using the existing panels, with no
   product-specific escape hatch (a custom `renderKeys`/`renderPosture`, or a
   bespoke column) required to make it fit. Fewer than three is still
   product-specific evidence, not fleet evidence.
2. **No secret material crosses the adapter boundary** for any of them: the
   delivery target URL (and any credential embedded in it, such as
   `https://user:pass@host/...` or a `?token=` query parameter), signing
   secret, or webhook shared secret never appears in adapter-visible
   metadata — only safe, list-worthy delivery outcomes do, exactly like
   `AdminApiKey` never carrying a raw secret.
3. **No host-authorization dependency** in the capability itself: "run a test
   delivery," "list delivery history," and "read worker health" can be
   expressed as a package-owned adapter over a structural foreign contract
   (the way `createApiKeysAdapter` wraps `api-access-kit`), without the
   bridge encoding any one host's authorization model.
4. **One reference shape** across the N consumers, not three consumers each
   bent into a different pretend-common interface through escape hatches.

Any one of these failing keeps delivery operations as composition, not a new
adapter contract.

## Reference bridges

The `./bridges` subpath ships adapter factories that translate three common
backend packages onto admin-kit's core adapter contracts, so consumers stop
hand-writing the same glue. admin-kit does **not** depend on any of these
backends at runtime — each factory's input is typed against a structural
interface that mirrors the backend's real shape (documented in each bridge
file as a "foreign contract"). A consumer passes its real backend objects
in; structural typing does the rest, and the bridge compiles even when the
backend package isn't installed.

```ts
import {
  createFeatureFlagsAdapter,
  createBackupsAdapter,
  createApiKeysAdapter,
} from "@andrewpopov/admin-kit/bridges";
```

### `createFeatureFlagsAdapter({ flags, registry, setEnabled? })`

Wraps a `feature-flags-kit` `SyncFlags`/`AsyncFlags` front end and its
registry into an `AdminFeatureFlagsAdapter`.

- `flags.loadSnapshot()` is called on every `list()` and before/after every
  `setEnabled()` — it must return a FRESH read, never a cached one. Pass
  `() => flags.snapshot()` for `SyncFlags` (every call already re-evaluates),
  or `() => flags.loadSnapshot()` for `AsyncFlags`. Do **not** pass `() =>
flags.snapshot()` for `AsyncFlags` — that returns its cached last-known-good
  snapshot, so both `list()` and the post-write re-read in `setEnabled` would
  silently observe a stale value instead of the write that was just made.
- Store health maps `ok` -> `healthy`, `store-unavailable` -> `unavailable`,
  with a fixed detail message on the latter.
- `label`/`description` are joined from `registry` by key; `label` falls
  back to the key itself, since the backend registry has no `label` field.
- `mutable` is true only when a flag's `source` is `store`, the host supplied
  `setEnabled`, **and** the snapshot's health is `ok` — `AsyncFlags` keeps
  serving last-known-good rows with `source: 'store'` while the snapshot is
  degraded, and a write against an unavailable store cannot be trusted to
  land, so those rows are never presented as mutable.
- `updatedAt` is always omitted: the backend records no such timestamp.
- `setEnabled` (when wired) rejects with a structured error rather than
  calling the write seam when the target flag is not store-sourced, or when
  the snapshot's health is not `ok`. Otherwise it calls the host's seam, then
  re-evaluates the snapshot and returns the resulting `AdminFeatureFlag`
  rather than assuming the write took effect as requested (an env override or
  store-error policy could still shadow it).

### `createBackupsAdapter({ listBackups, runBackup?, restoreBackup? })`

Wraps a `db-backup` listing (and optional run/restore) into an
`AdminBackupsAdapter`.

- `listBackups` returns the full backup list; pagination is computed
  in-memory over it, since db-backup has no server-side paging of its own. A
  non-finite `page`/`pageSize` in the query (e.g. `NaN`) falls back to the
  defaults (page `1` / the full list as one page) instead of producing an
  empty page with `page: NaN` echoed back.
- `id` is the backup's `fileName`; `label` strips db-backup's `.gz`/`.gpg`
  suffixes from it.
- `size` is formatted from `sizeBytes` into a human-readable string (`B` /
  `KB` / `MB` / ...).
- `state` mirrors db-backup's `BackupEntry.state` (`'completed'` /
  `'running'` / `'failed'`); an absent `state` defaults to `'completed'` for
  back-compat with entries that predate the field. `detail` prefers a
  `'failed'` entry's `error` over `retentionLabel`/`retentionReason`.
- `restore.execute` refuses (throwing `BackupNotRestorableError` rather than
  calling `restoreBackup`) when the target entry's state is not
  `'completed'` — a running or failed job has no on-disk artifact to restore
  from.
- `run`/`restore` are present on the returned adapter only when
  `runBackup`/`restoreBackup` are supplied.

### `createApiKeysAdapter({ store, listCredentials, issue, issueReplacement, prefix, peppers, nameOf, now? })`

Wraps an `api-access-kit`-shaped credential store into an
`AdminApiKeysAdapter`.

- `listCredentials` is host-supplied: `api-access-kit` has no built-in
  "list all credentials" query.
- `issue`/`issueReplacement` are host closures that call the backend's own
  `issueApiAccessCredential`/`issueReplacementApiAccessCredential` (which own
  the crypto and the pepper); this bridge only persists the result via
  `store.create`/`store.replaceActive` and maps it for display.
- `maskedKey` reimplements the backend's mask format (`${prefix}${id}.…`)
  without importing it.
- State mapping: `revokedAt` set -> `revoked`; an `expiresAt` in the past ->
  `expired`; otherwise `active`. A credential signed under a pepper version
  absent from `peppers`, or with an unparseable `expiresAt`, folds to
  `revoked` (documented in the bridge) rather than `expired`, since an
  invalid credential must never present as merely time-expired.
- `scopes`/`createdAt`/`expiresAt`/`revokedAt` pass through directly from the
  foreign credential.
- `name` has no backend equivalent — supply `nameOf(credential)` to derive
  it.
- `create`/`rotate` return `{ key, secret }`; `revoke` calls
  `store.revokeActive`.

### What bridges intentionally do not cover

Users, sessions, and memberships are host-owned by design: admin-kit has no
generic bridge for them because there is no single reference backend shape
to bridge to across the fleet — each host's identity/session model differs
enough that generalizing it would recreate the union-of-every-product-page
anti-pattern this package avoids elsewhere. Hosts implement
`AdminUsersAdapter`/`AdminSessionsAdapter`/`AdminMembershipsAdapter`
directly against their own data.

## Fleet capability boundary

The kit is a behavioral superset of repeated administration workflows, not a
union of every product page.

| Capability                                           | Fleet evidence                                        | Shared package ownership                                                                                     |
| ---------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Accounts                                             | Bewks, Cairn, Sano OS, Savoro, Smarthome              | Directory state, declared role/status controls, host action seams                                            |
| Scoped memberships                                   | Cairn organizations/projects, Savoro shared resources | Direct/inherited presentation, role mutation, add composition, confirmed removal                             |
| Active sessions                                      | Bewks, Sano OS, Smarthome                             | Safe metadata, current-session presentation, confirmed individual revoke, host-defined bulk revoke semantics |
| Credentials                                          | Bewks, Cairn, Sano OS, Savoro, Smarthome              | Secret-safe list and create/rotate/revoke/update lifecycle                                                   |
| Administrative events                                | Bewks, Cairn, Savoro, Smarthome                       | Normalized records, declared filters, source context, paging                                                 |
| Settings and operations                              | Bewks, Cairn, Savoro                                  | Typed fields, status summaries, backups, jobs, retry and confirmation behavior                               |
| Runtime log tails                                    | Bewks, Savoro, Smarthome                              | Sources, bounded snapshots, level/category/search controls, refresh/polling, copy, stale-response safety     |
| Delivery operations (webhook/notification delivery)  | Cairn (first integration)                             | None — host composes `EventsPanel` + `OperationalJobsPanel` + `SettingsPanel` + a host action; below the extraction threshold |
| Imports, catalogs, integrations, security enrollment | Product-specific                                      | Host pages composed inside `AdminPortal`; do not generalize their domain policy                              |

## Release requirements

Before migrating an application, compare behavior against its local admin
implementation. The package must be a behavioral superset of the behavior it
replaces; do not work around missing package seams locally.

Run:

```sh
npm test
npm run typecheck
npm run compile
npm run verify:pack
npm run test:browser
```

### Supported browsers

Chromium runs the full browser suite. WebKit (Safari's engine) runs the cross-engine
specs: `admin-layout`, `admin-panel-band`, `admin-shell`, `a11y` and `text-resilience`
(`crossEngineSpecs` in `playwright.config.ts`). `a11y.spec.ts` scans every
`tests/browser/*.html` fixture with axe for WCAG 2.x A/AA in light, dark, RTL, graphite
and graphite dark; `text-resilience.spec.ts` applies WCAG text spacing, 200% text with a
wide font and 1.3x longer text at 1280, 768 and 375px, and fails on clipped text,
untitled truncation, overlapping controls or sideways page scroll. `npm run test:browser`
installs the WebKit browser before it runs.

Firefox runs the same cross-engine specs on a Linux pull runner, because it cannot launch on
the maintainer's Mac (`browserType.launch` times out on a `sandbox_extension` error). The
`firefox` project exists only when `ADMIN_KIT_FIREFOX` is set, so `npm run test:browser` never
needs Firefox locally. Run it through the remote `firefox` lane in `.lane-broker.json`, which
installs dependencies on the runner. The lane requires the `firefox` runner tag, which only the
Linux runners carry: on macOS runners, two concurrent headless Firefox instances leave a focused
dialog field short of its scroll target, so a Mac placement fails `admin-shell.spec.ts` at random.

```sh
lane run --repo admin-kit --lane firefox -- npm run test:browser:firefox
```

### Layout snapshots

`tests/browser/layout-snapshots.spec.ts` snapshots geometry, not pixels, so it holds across
lane runners with different OSes and fonts. For every `tests/browser/*.html` fixture, at
1280x800 and 375x812, in LTR and RTL, it records each `.admin-kit__*` element's rect
relative to its offset parent plus computed `display`, `justify-content`, `align-items`,
`text-align` and `font-weight`, and compares them with
`tests/browser/__layout__/<fixture>.<viewport>.<dir>.json` (2px tolerance on numbers,
exact match on strings). A failure names the element path, the property, and the
expected and actual values. Baselines are keyed by `browserName`, so another engine adds
its own entry beside `chromium`.

When a layout change is intended, regenerate and review the JSON diff in the same change:

```sh
npm run compile && node scripts/render-browser-fixture.mjs
UPDATE_LAYOUT=1 npx playwright test tests/browser/layout-snapshots.spec.ts
```

`tests/browser/gallery.html` shows every fixture with theme, palette and direction
toggles for manual review; serve the repository over HTTP to use it (see the page).

GitHub Actions is disabled for this repository; the local `.githooks/pre-push`
gate runs release hygiene, checks any pushed `v*` tag, then runs `npm run verify` (lint, typecheck, unit, Chromium and WebKit, compile, dist
freshness, pack, bins, and the production and full-tree audits). A release tag
must equal the package version and have a matching changelog heading. After a
tag is published, consumers bump their exact registry pin, verify the installed
version in `node_modules/@andrewpopov/admin-kit/package.json`, and run their
affected admin journey.

## Migration guidance

Start by adapting existing server-authorized operations; do not replace a
backend service or duplicate a security guard in the browser. Map the app's
transport envelopes into `AdminUsersAdapter`, `AdminFeatureFlagsAdapter`, or
`AdminApiKeysAdapter`, then use the matching panel. Keep app-specific fields,
confirmation inputs, query state, and navigation outside the package.

Before deleting a local admin page, compare its behavior against the adapter:
account protections and audits remain server-owned; environment-controlled
flags must remain read-only; and API-key list responses must never carry a raw
secret. Run the package tarball verification and the consumer's normal local
admin journey after installation.
