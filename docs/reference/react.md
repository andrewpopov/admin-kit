---
kind: reference
summary: "Every runtime export and type of the admin-kit react entry (@andrewpopov/admin-kit/react): components, hooks and label helpers with props, defaults and behavior"
reviewed: 2026-12-20
---
# React entry

`@andrewpopov/admin-kit/react` holds the components, the label provider and the hooks. Import `@andrewpopov/admin-kit/styles.css` once. The root entry re-exports all of this. A component that uses a client-only React API starts with `"use client"`; `AdminApp`, `AdminTheme` and `AdminWorkspace` do not, and `AdminWorkspace` stays a Server Component. Behavior and examples are in the README sections named below; the core types a panel takes are in [`core.md`](core.md).

## Shell and navigation

| Export | Props that matter | Behavior |
|---|---|---|
| `AdminApp` | `groups: AdminAppReactGroup[]`, `activeSection`, `onSectionChange`, `renderNavigationItem?`, `frame?`, `theme?`, `palette?`, `labels?`, `locale?`, plus every `AdminPortal` prop | The canonical shell for a host admin area. Each section has a required `capability` and a `render`. Renders a "Skip to content" link first and installs an `AdminLabelsProvider` from `labels` and `locale`. `frame` is `{ title, description?, actions? }`; omit it when host chrome supplies identity |
| `AdminPortal` | `activeSection`, `groups: AdminPortalReactGroup[]`, `ariaLabel?`, `mobileNavigationLabel?` (default "Menu"), `className?`, `emptyState?`, `inactiveSectionState?(id)`, `stickyMobileToggle?` (default `false`) | Grouped, router-neutral navigation. Pass `onSectionChange` for the default controlled buttons, or `renderNavigationItem(props)` for a router link (then `onSectionChange` is optional). Hidden sections are not rendered; an active id that is unavailable shows `inactiveSectionState`, never another section; one visible section hides the nav |
| `AdminAppShell` | `renderNavigation(context)`, `children`, `frame?`, `ariaLabel?`, `mobileNavigationLabel?`, `mobileNavigation?` (default `true`), `theme?`, `className?` | A shell for hosts that render their own navigation. `mobileNavigation={false}` omits the shell's toggle when the host owns one. No skip link |
| `AdminConsole` | `activeSection`, `sections: AdminReactSection[]`, `onSectionChange`, `ariaLabel?`, `className?` | Deprecated: use `AdminApp`. A controlled tab console |
| `AdminTheme` | `theme?` (`"core"`), `palette?` (`"graphite"`), `as?` (`"div"`, default, `"section"`, `"main"`), `className?`, `children` | Applies the visual boundary and provides theme and palette to portaled dialogs. An omitted `palette` inherits the surrounding boundary |
| `AdminWorkspace` | `title`, `as?` (`"main"` default, `"section"`), `showHeader?` (`true`), `presentation?` (`"framed"` default, `"panel-led"`), `description?`, `actions?`, `summary?`, `summaryLabel?`, `toolbar?`, `collapsible?`, `className?` | Frames an operational page: title band, then summary and toolbar slots. `summaryLabel` must be passed localized |

## Panel building blocks

| Export | Props that matter | Behavior |
|---|---|---|
| `AdminPanelHeader` | `title`, `presentation?` (`"section"` default, `"page"`, `"none"`), `detail?`, `summary?`, `actions?`, `toolbar?`, `collapsible?`, `className?` | `section` renders an h2, `page` an h1 (an h2 under a frame that already has the h1), `none` nothing. `collapsible` adds the Hide/Show toggle for `detail`, `summary` and `toolbar` |
| `AdminPanelStateView` | `state: AdminPanelState`, `className?` | Renders `ready` (its children), `loading` (a polite label, or `skeletonRows` bars: whole numbers, capped at 12, `0` is the plain label), `empty` (`title`, `detail?`, `role="status"`) or `error` (`title?`, `detail`, a retry button when `onRetry` is set, `role="alert"`) |
| `AdminDataTable` | `columns`, `rows`, `rowKey`, `label?`, `storageKey?`, `busy?` (`false`), `fill?` (`false`), `renderDetails?`, `detailsLabel?`, `expandedKeys?`, `onExpandedChange?`, `rowBusy?`, `renderExpansion?`, `rowLabel?`, `className?`, `wrapClassName?` | The general data table: sticky header, drag and keyboard column resize, measured-fit column hiding by `priority`, labelled cards on a phone. See README, *Data tables* |
| `AdminMobileCellLabel` | `children` | The `aria-hidden` phone cell label (`data-admin-kit-part="mobile-cell-label"`) for a stacked table's first child of each `td` |
| `AdminPagination` | `page`, `pageCount`, `onPageChange`, `label` | Previous and next buttons and a polite "Page X of Y"; renders nothing when `pageCount <= 1` |
| `AdminFilterChip` | `label`, `onRemove`, `removeLabel?` | A removable applied-filter chip; `removeLabel` defaults to the catalog's "Remove filter: <label>". Inside a collapsed band, removing it focuses the toggle |
| `AdminStatusSummary` | `items: AdminOperationalStatus[]` | A definition list of status items; each carries `data-admin-kit-part="status"` and `data-admin-kit-tone` (`neutral` when `tone` is absent) |
| `AdminCard` | `title?`, `description?`, `actions?`, `children`, `className?` | A section card for host content; the header renders only when one of the three is set |
| `AdminField` | `label`, `hint?`, `error?`, `children`, `className?` | A labelled field; `error` renders with `role="alert"` |
| `AdminStack` | `children`, `gap?` (`"md"` default, `"sm"`, `"lg"`), `className?` | A vertical rhythm |
| `AdminSwitch` | `checked`, `label`, `description?`, `statusLabel?`, plus button attributes except `children` | A full-row `role="switch"`; `statusLabel` defaults to the catalog's on and off text; `type` defaults to `button` |
| `AdminActionButton` | `tone?` (`"neutral"` default, `"primary"`, `"danger"`), plus button attributes | A kit-skinned button; `type` defaults to `button` |

## Dialogs

| Export | Props that matter | Behavior |
|---|---|---|
| `AdminDialog` | `open`, `title`, `children`, `onClose`, `actions?`, `description?`, `closeDisabled?` (`false`), `className?` | A portaled labelled dialog for host forms. Focuses its first field; closes on Escape, the close button and the backdrop unless `closeDisabled` |
| `AdminConfirmationDialog` | `open`, `title`, `description`, `confirmLabel`, `onCancel`, `onConfirm`, `cancelLabel?`, `danger?` (`false`), `pending?` (`false`), `className?` | A confirmation built on the dialog. Traps Tab, restores focus to the trigger, and while `pending` disables both buttons and ignores Escape |

## Panels

Each panel takes an `adapter` from `core` and owns its load, retry, empty and mutation lifecycle. The default `title` comes from the message catalog. `className` is a host class on the panel; `storageKey` persists the viewer's column widths; `tableFill` is `AdminDataTable` `fill`; `formatTimestamp` replaces `formatAdminTimestamp`; `headerPresentation` is `AdminPanelHeader` `presentation` (default `"section"`); `headerCollapsible` takes `AdminPanelBandOptions` (`storageKey`, `defaultCollapsed?`, `activeCount?`, `renderCollapsedSummary?`).

| Export | Adapter | Panel-specific props and defaults |
|---|---|---|
| `UsersPanel` | `AdminUsersAdapter` | Title "Users". `pageSize` 25, `query?`, `search?` (`false`, or `{ label?, placeholder? }`), `presentation` `"table"`, `columns?: AdminUserTableColumn[]`, `defaultSort?`, `renderHeaderActions?`, `renderHeaderPrimaryActions?`, `renderUserActions?`, `headerSummary?` |
| `FeatureFlagsPanel` | `AdminFeatureFlagsAdapter` | Title "Feature flags". Only `title?` and `className?` |
| `ApiKeysPanel` | `AdminApiKeysAdapter` | Title "API keys". `vocabulary?` (`{ singular, plural }`), `presentation` `"responsive"` (also `"cards"`, `"table"`), `scopeGroups?` (turns on the built-in create and edit flows, with `minimumScopeCount?`), `createInput?`, `renderCreate?`, `renderEdit?`, `renderKeyActions?`, `renderKeys?`, `renderPosture?`, `renderShortcuts?`, `headerActions?`, `dialogClassName?` |
| `EventsPanel` | `AdminEventsAdapter` | Title "Administrative events". `pageSize` 25, `presentation` `"feed"` (or `"table"`), `columns?` (default all five of `EventsPanelColumn`), `search?`, `refreshLabel?`, `emptyState?`, `headerSummary?` |
| `MembershipsPanel` | `AdminMembershipsAdapter` | Title "Members". `renderAddMember?`, `renderMemberActions?`, `getRemoveDescription?`, `dialogClassName?` |
| `LogsPanel` | `AdminLogsAdapter` | Title "Runtime logs". `pollIntervalMs?` (polls only when a positive finite number), `defaultAutoRefresh` `false` |
| `SessionsPanel` | `AdminSessionsAdapter` | Title "Active sessions". `renderSessionActions?`, `getRevokeDescription?`, `dialogClassName?` |
| `ReleaseNotesPanel` | `ReleaseNotesAdapter` | Title "What's new". `hrefForRelease`, `listHref` and `renderNotes` are required; `releaseId?` shows one release; `renderLink?`; `pageSize` 10. The host's Markdown renderer must escape raw HTML and reject unsafe URL schemes |
| `OperationalJobsPanel` | `AdminOperationalJobsAdapter` | Title "Operational jobs". `runLabel?`, `pageSize` 25, `emptyState?: { title, detail? }`, `headerSummary?` |
| `BackupsPanel` | `AdminBackupsAdapter` | Title "Backups". `runLabel?`, `pageSize` 25 |
| `SettingsPanel` | `AdminSettingsAdapter` | Title "Settings". Only `title?` and `className?` |
| `AdminApiKeyForm` | none | The create or edit form `ApiKeysPanel` uses, for hosts that compose their own: `mode` (`"create"` or `"edit"`), `scopeGroups`, `pending`, `onSubmit`, `initialName?`, `initialExpiresInDays?`, `initialScopes?`, `minimumScopeCount?` (0), `onCancel?`, `submitLabel?`, `itemNoun?` |
| `AdminScopePicker` | none | A controlled grouped scope selector: `groups`, `value`, `onChange(next)`, `disabled?`, `className?`. Turning a scope on appends it; off removes it; a group toggle selects or clears the group |

## Labels and messages

| Export | Signature | Behavior |
|---|---|---|
| `AdminLabelsProvider` | `({ labels?: AdminLabelsOverride, locale?: string, children })` | Layers a deep partial of `AdminMessages` and the flat label keys over the inherited context; an `undefined` value keeps the inherited string; `locale` feeds plurals and number formatting |
| `useAdminMessages` | `() => AdminMessageContext` | `{ messages, locale }` from the nearest provider, or the English defaults |
| `useAdminLabels` | `() => AdminLabels` | The flat labels (`loading`, `errorTitle`, `retry`, `cancel`, `previousPage`, `nextPage`, `skipToContent`, `pageStatus(page, pageCount)`) for the current locale |
| `defaultAdminMessages` | `AdminMessages` | The deep-frozen English catalog, grouped by component |
| `defaultAdminLabels` | `AdminLabels` | The frozen flat English labels |
| `adminCountMessage` | `(forms: { other: string } & Partial<Record<Intl.LDMLPluralRule, string>>) => AdminCountMessage` | Builds a count message: `Intl.PluralRules(locale).select(count)` picks the noun, falling back to `other` |
| `formatAdminCount` | `(count: number, locale?: string) => string` | `Intl.NumberFormat(locale).format(count)` |

## Types

Props: `AdminActionButtonProps`, `AdminApiKeyFormProps`, `AdminAppProps`, `AdminAppShellProps`, `AdminCardProps`, `AdminConfirmationDialogProps`, `AdminConsoleProps`, `AdminDataTableProps`, `AdminDialogProps`, `AdminFieldProps`, `AdminFilterChipProps`, `AdminPaginationProps`, `AdminPanelHeaderProps`, `AdminPortalProps`, `AdminScopePickerProps`, `AdminStackProps`, `AdminStatusSummaryProps`, `AdminSwitchProps`, `AdminThemeProps`, `AdminWorkspaceProps`, `ApiKeysPanelProps`, `BackupsPanelProps`, `EventsPanelProps`, `FeatureFlagsPanelProps`, `LogsPanelProps`, `MembershipsPanelProps`, `OperationalJobsPanelProps`, `ReleaseNotesPanelProps`, `SessionsPanelProps`, `SettingsPanelProps`, `UsersPanelProps`: the props of the component of the same name.

Other types:

- `AdminActionTone`: `neutral`, `primary` or `danger`.
- `AdminThemeName`: `core`. `AdminPaletteName`: `graphite`.
- `AdminAppFrame`: `{ title, description?, actions? }`.
- `AdminAppReactSection`, `AdminAppReactGroup`: an app section (with `capability`) or group plus `render`.
- `AdminPortalReactSection`, `AdminPortalReactGroup`: a portal section or group plus `render`.
- `AdminReactSection`: a console section plus `render`.
- `AdminPortalNavigationItemProps`: what `renderNavigationItem` receives (`section`, `active`, `className`, `onClick`, optional `ariaCurrent`, `ariaDisabled`, `tabIndex`).
- `AdminAppShellNavigationContext`: `{ idPrefix, onNavigate? }` passed to `renderNavigation`.
- `AdminDataTableColumn<Row>`: `id`, `header`, `cell`, optional `defaultWidth`, `minWidth`, `maxWidth`, `fillWidth`, `resizable`, `truncate`, `title`, `sort`, `priority`, `cardSlot`.
- `AdminPanelState`: the four-kind union `AdminPanelStateView` takes.
- `AdminPanelHeaderPresentation`: `section`, `page` or `none`.
- `AdminPanelHeaderCollapsible`: `{ storageKey, collapsedSummary, activeCount?, defaultCollapsed? }`.
- `AdminPanelBandOptions<Context>`: the panel-level collapsible options listed above.
- `AdminUserTableColumn<User>`: a custom `UsersPanel` column (`id`, `label`, `render`, optional `sortable`, `nowrap`, `width`, `minWidth`, `fillWidth`, `priority`).
- `AdminUserTableSort`: `{ columnId, direction }`.
- `AdminUserTableCellContext`: `{ reload, isPending, setRole, setStatus }`.
- `ApiKeysPanelVocabulary`: `{ singular, plural }`.
- `EventsPanelColumn`: `occurred`, `event`, `actor`, `resource` or `outcome`.
- `AdminLabels`: the flat label shape. `AdminLabelsOverride`: a partial of it plus a deep partial of the catalog.
- `AdminMessages`: the catalog type. `AdminMessagesOverride`: its deep partial. `AdminMessageContext`: `{ messages, locale }`.
- `AdminCountMessage`: `(count: number, locale?: string) => string`.
