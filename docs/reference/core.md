---
kind: reference
summary: "Every runtime export and type of the admin-kit core entry (@andrewpopov/admin-kit/core): signatures, defaults, what each throws"
reviewed: 2026-12-20
---
# Core entry

`@andrewpopov/admin-kit/core` holds the router-neutral contracts, definition helpers and validators. It has no React import. The root entry `@andrewpopov/admin-kit` re-exports all of it, plus the `react` entry and `createAdminPageFixture`. Every `define*` returns a frozen copy of its input. Every validator throws a plain `Error` with the text shown and returns a frozen copy.

## Definitions

| Export | Signature | Behavior |
|---|---|---|
| `defineAdminConsole` | `(definition: AdminConsoleDefinition) => AdminConsoleDefinition` | Throws `An admin console needs at least one section.`, `Admin section IDs must not be empty.`, `Admin section <id> needs a label.`, `Duplicate admin section ID: <id>.` |
| `defineAdminPortal` | `(definition: AdminPortalDefinition) => AdminPortalDefinition` | Section ids are unique across groups. Throws `An admin portal needs at least one section group.`, `Admin section group IDs must not be empty.`, `Admin section group <id> needs a label.`, `Duplicate admin section group ID: <id>.`, `Admin section group <id> needs at least one section.`, and the section errors above |
| `defineAdminApp` | `(definition: AdminAppDefinition) => AdminAppDefinition` | Runs the portal checks, then each section's `capability`: throws `Unknown admin capability: <name>.` (not in `ADMIN_CAPABILITIES` and not `custom:<non-blank>`) and `Duplicate admin capability: <name>.` |
| `ADMIN_CAPABILITIES` | `readonly ["users","sessions","logs","events","feature-flags","api-keys","memberships","backups","operational-jobs","settings","release-notes"]` | The eleven generic workflows the kit owns |
| `defineAdminUsersAdapter` | `<User extends AdminUserSummary>(adapter: AdminUsersAdapter<User>) => AdminUsersAdapter<User>` | Checks `roles` and `statuses`: throws `Role values must not be empty.`, `Role value <v> needs a label.`, `Duplicate Role value: <v>.` (and `Status` likewise) |
| `defineAdminMembershipsAdapter` | `<InviteInput = never, Member extends AdminMembershipSummary = AdminMembershipSummary>(adapter) => adapter` | Throws `<description> must not be empty.` for a blank scope `id`, `label` or `kind` and a blank role `value` or `label`; `Membership roles must include at least one value.`; `Duplicate membership role: <v>.` |
| `defineAdminSessionsAdapter` | `<Session extends AdminSessionSummary = AdminSessionSummary>(adapter) => adapter` | Throws `<description> must not be empty.` for a blank scope `id`, `label`, `kind` and a blank `bulkRevoke` `label`, `confirmTitle` or `confirmDescription` |
| `defineAdminLogsAdapter` | `<Entry extends AdminLogEntry = AdminLogEntry>(adapter) => adapter` | `lineLimits` defaults to `[100, 200, 500, 1000]`; `defaultLineLimit` defaults to `lineLimits[0]`. Throws `Runtime log line limits must be positive integers.`, `Runtime log line limits must be unique.`, `The default runtime log line limit must be declared in lineLimits.`, and a blank `defaultSource` |
| `defineAdminEventsAdapter` | `(adapter: AdminEventsAdapter) => AdminEventsAdapter` | Copies and freezes `categories`, `severities` and `outcomes`; throws nothing |
| `defineAdminFeatureFlagsAdapter` | `(adapter: AdminFeatureFlagsAdapter) => AdminFeatureFlagsAdapter` | Freezes a copy; throws nothing |
| `defineAdminApiKeysAdapter` | `<CreateInput = never, UpdateInput = never>(adapter: AdminApiKeysAdapter<CreateInput, UpdateInput>) => adapter` | Freezes a copy; throws nothing |

## Validators

| Export | Signature | Throws |
|---|---|---|
| `validateAdminFeatureFlagsSnapshot` | `(snapshot: AdminFeatureFlagsSnapshot) => AdminFeatureFlagsSnapshot` | `Feature flag keys must not be empty.`, `Feature flag <key> needs a label.`, `Duplicate feature flag key: <key>.`, `Feature flag <key> cannot be mutable while <source> controls it.` (source `environment`, `default` or `store-error-policy`), `A healthy feature flag store must not report a health detail.` |
| `validateAdminApiKeys` | `(keys: readonly AdminApiKey[]) => readonly AdminApiKey[]` | `API key IDs must not be empty.`, `API key <id> needs a name.`, `API key <id> needs masked display material.`, `API key <id> has an invalid lifecycle state.`, `API key <id> has a revokedAt but its state is not "revoked".`, `API key <id> has a state inconsistent with its lifecycle timestamps.`, `Duplicate API key ID: <id>.` |
| `validateAdminApiKeyCreated` | `(created: AdminApiKeyCreated) => AdminApiKeyCreated` | `A newly created API key must include a one-time secret.`, plus the key errors above |
| `validateAdminApiKeyCreateRequest` | `(request: AdminApiKeyCreateRequest) => AdminApiKeyCreateRequest` | `A new API key needs a name.`, `API key expiry must be a positive whole number of days, or null.` (`undefined`, `null` or a positive integer pass), and a scope error. Scopes are de-duplicated in order |
| `validateAdminApiKeyScopeUpdate` | `(update: AdminApiKeyScopeUpdate) => AdminApiKeyScopeUpdate` | `API key scope update scopes must be an array of scope strings.` or `... must contain only non-empty scope strings.` (the create request uses the prefix `API key create request scopes`) |
| `validateAdminEventsPage` | `(page: AdminEventsPage) => AdminEventsPage` | `Admin events page total must be an integer at least as large as the returned items.`, `Admin events page number must be a positive integer.`, `Admin events page size must be a positive integer.`, `Admin events page cannot return more items than its page size.`, `Admin event IDs must not be empty.`, `Admin event <id> needs a timestamp.`, `Admin event <id> needs category, action, and message.`, `Admin event <id> has an invalid severity.` / `invalid outcome.`, `Duplicate admin event ID: <id>.` |
| `validateAdminLogsSnapshot` | `<Entry extends AdminLogEntry>(snapshot) => snapshot` | `Runtime log total must be an integer at least as large as the returned entries.`, `Duplicate runtime log source: <v>.`, `Runtime logs without sources cannot select a source or return entries.`, `Selected runtime log source <v> is not declared.`, `Runtime log entry <id> has an undeclared level.` / `undeclared category.` (only when the snapshot declares levels or categories), duplicate entry, level and category errors, and blank-text errors |
| `validateAdminMemberships` | `<Member extends AdminMembershipSummary>(members: readonly Member[], roles: readonly AdminMembershipRole[]) => readonly Member[]` | `Membership <id> has an undeclared role.`, `Inherited membership <id> cannot be mutable.`, `Inherited membership <id> cannot expose mutations.`, `Duplicate membership member: <id>.`, and blank id or label |
| `validateAdminSessions` | `<Session extends AdminSessionSummary>(sessions: readonly Session[]) => readonly Session[]` | `Duplicate active session: <id>.` and blank id, label, `createdAt`, detail label or detail value |
| `validateReleaseNote` | `(value: unknown) => ReleaseNoteSummary` | `Invalid release note.`, `Invalid release <key>.` for a blank `id`, `product`, `version`, `releasedAt` or `summary`, `Invalid release date.` |
| `validateReleaseNoteDetail` | `(value: unknown) => ReleaseNoteDetail` | the note errors, and `Invalid release notes.` when `notesMarkdown` is blank |
| `validateReleaseNotesPage` | `(value: unknown) => ReleaseNotesPage` | `Invalid release page.` unless `items` is an array of at most `pageSize`, `hasMore` is boolean, `page >= 1` and `1 <= pageSize <= 50` are safe integers |

## Helpers

| Export | Signature | Behavior |
|---|---|---|
| `normalizeAdminFailure` | `(error: unknown) => AdminAdapterFailure` | `message` is the `Error` message, else `The administration request failed.`; `retryable` is the thrown value's boolean `retryable`, else `false`; `code` is its string `code`, else unset. Never throws |
| `formatAdminTimestamp` | `(value: string, format?: (iso: string) => string) => string` | With `format`, returns `format(value)`. Otherwise reformats a valid ISO-8601 value with `Intl.DateTimeFormat` (`dateStyle: "medium"`, plus `timeStyle: "short"` when a time is present); a date-only value is not shifted by timezone, and an impossible date such as `2026-02-31` is returned unchanged. Any other string is returned unchanged |
| `resolveAdminApiKeyState` | `(key: Pick<AdminApiKey, "state" \| "expiresAt" \| "revokedAt">, now = new Date()) => AdminApiKeyState` | `revoked` if `revokedAt` or state `revoked`; an unparseable `expiresAt` is `revoked`; `expired` if `expiresAt <= now` or state `expired`; else `active` |
| `summarizeAdminApiKeys` | `(keys: readonly AdminApiKey[], now = new Date()) => AdminApiKeysSummary` | Counts by resolved state. An active key with an absent or unparseable `lastUsedAt` is `unusedActive`; `mostRecentlyUsedKey` is the active key with the latest `lastUsedAt` |
| `deriveAdminApiKeysPosture` | `(summary: AdminApiKeysSummary) => AdminApiKeysPosture` | `no-active`/`danger` when none active; else `unused-active`/`warning`; else `healthy`/`positive`. Carries no copy |
| `deriveAdminApiKeysQueue` | `(summary: AdminApiKeysSummary) => readonly AdminApiKeyQueueItem[]` | In order: `create-first` (none active), `review-unused` (oldest unused by `createdAt`), `confirm-owner` (most recently used), `audit-history` (any revoked) |

## Types

Sections and registries: `AdminSectionId` (a section id string), `AdminSectionDefinition` (`id`, `label`, `description?`, `disabled?`), `AdminConsoleDefinition` (`sections`), `AdminPortalSectionDefinition` (adds `visible?`), `AdminSectionGroupDefinition` (a group of portal sections), `AdminPortalDefinition` (`groups`), `AdminKitCapability` (one `ADMIN_CAPABILITIES` value), `AdminCustomCapability` (`custom:${string}`), `AdminCapability` (either), `AdminAppSectionDefinition` (a portal section with a required `capability`), `AdminAppGroupDefinition` (a group of those), `AdminAppDefinition` (`groups`).

Paging and failure: `AdminPageQuery` (`page?`, `pageSize?`, `search?`, `sort?`, `order?`), `AdminSortDirection` (`"asc" | "desc"`), `AdminPage<T>` (`items`, `page`, `pageSize`, `total`), `AdminAdapterFailure` (`message`, `retryable`, `code?`).

Users: `AdminUserSummary` (`id`, `label`, optional role, status, permissions, badges, details), `AdminUserValue` (`value`, `label`, `tone?`), `AdminUserDetail` (label and value), `AdminUserMutation<Input, Result>` (`execute`), `AdminUserRoleChange` (`userId`, `role`), `AdminUserStatusChange` (`userId`, `status`), `AdminUsersAdapter` (`list`, optional `roles`, `statuses`, `setRole`, `setStatus`).

Memberships: `AdminMembershipRole` (`value`, `label`, `tone?`), `AdminMembershipScope` (`id`, `label`, `kind`), `AdminMembershipSummary` (`memberId`, `label`, `role`, `source` explicit or inherited, `mutable`, `permissions?`), `AdminMembershipRoleChange` (`memberId`, `role`), `AdminMembershipMutation<Input, Result = void>` (`execute`), `AdminMembershipsAdapter` (`scope`, `roles`, `list`, optional `invite`, `setRole`, `remove`).

Sessions: `AdminSessionScope` (`id`, `label`, `kind`), `AdminSessionDetail` (label and value), `AdminSessionSummary` (`id`, `label`, `createdAt`, optional `lastSeenAt`, `expiresAt`, `current`, `details`, `permissions`), `AdminSessionMutation<Input>` (`execute`), `AdminSessionBulkAction` (`label`, `confirmTitle`, `confirmDescription`, `execute`), `AdminSessionsAdapter` (`scope`, `list`, optional `revoke`, `bulkRevoke`).

Feature flags: `FeatureFlagSource` (`store`, `environment`, `default`, `store-error-policy`), `FeatureFlagStoreHealth` (`healthy`, `degraded`, `unavailable`), `AdminFeatureFlag` (`key`, `label`, `enabled`, `source`, `mutable`, optional `description`, `updatedAt`), `AdminFeatureFlagsSnapshot` (`flags`, `storeHealth`, `storeHealthDetail?`), `AdminFeatureFlagsAdapter` (`list`, optional `setEnabled`).

API keys: `AdminApiKeyState` (`active`, `revoked`, `expired`), `AdminApiKey` (list-safe metadata, never a secret), `AdminApiKeyDetail` (label and value), `AdminScopeOption` (`value`, `label`, `description?`), `AdminScopeGroup` (`id`, `label`, `scopes`), `AdminApiKeyCreateRequest` (`name`, `expiresInDays?`, `scopes`), `AdminApiKeyScopeUpdate` (`scopes`), `AdminApiKeyCreated` (`key`, `secret`), `AdminApiKeysAdapter` (`list`, `create`, `revoke`, optional `rotate`, `update`), `AdminApiKeysSummary` (counts, `activeKeys`, `unusedActiveKeys`, `mostRecentlyUsedKey?`, `hasRevoked`), `AdminApiKeysPostureKind`, `AdminApiKeysPostureTone`, `AdminApiKeysPosture` (`kind`, `tone`), `AdminApiKeyQueueItem` (a union by `kind`).

Events: `AdminEventSeverity` (`info`, `warning`, `error`), `AdminEventOutcome` (`success`, `failure`, `unknown`), `AdminEventActor`, `AdminEventResource` (each `label`, `id?`), `AdminEvent` (`id`, `occurredAt`, `category`, `action`, `message`, `severity`, `outcome`, optional `actor`, `resource`, `metadata`), `AdminEventsQuery` (a page query plus `category`, `severity`, `outcome`), `AdminEventFilterOption` (`value`, `label`), `AdminEventsPage` (a page of events plus `source?`), `AdminEventsAdapter` (`list`, optional `categories`, `severities`, `outcomes`).

Logs: `AdminLogTone` (`neutral`, `info`, `success`, `warning`, `danger`), `AdminLogFilterOption` (`value`, `label`), `AdminLogSource` (`value`, `label`, `detail?`), `AdminLogValue` (`value`, `label`, `tone?`), `AdminLogEntry` (`id`, `message`, optional `raw`, `timestamp`, `level`, `category`), `AdminLogsQuery` (`limit`, optional `source`, `level`, `category`, `search`), `AdminLogsSnapshot` (`source`, `sources`, `entries`, `total`, optional `generatedAt`, `levels`, `categories`), `AdminLogsAdapter` (`read`, optional `lineLimits`, `defaultLineLimit`, `defaultSource`).

Operations: `AdminHealthTone` (`healthy`, `warning`, `critical`, `neutral`), `AdminOperationalStatus` (`label`, `value`, `tone?`, `detail?`), `AdminBackupSummary` (`id`, `label`, `createdAt`, `state`, optional `size`, `detail`), `AdminBackupsAdapter` (`list`, optional `run`, `restore`), `AdminSettingField` (`id`, `label`, `value`, optional `type`, `sensitive`, `description`), `AdminSettingsAdapter` (`load`, `save`), `AdminOperationalJob` (`id`, `label`, `startedAt`, `state`, optional `finishedAt`, `detail`), `AdminOperationalJobsAdapter` (`list`, optional `run`).

Release notes: `ReleaseNoteSummary` (`id`, `product`, `version`, `releasedAt`, `summary`), `ReleaseNoteDetail` (adds `notesMarkdown`), `ReleaseNotesPage` (`items`, `page`, `pageSize`, `hasMore`), `ReleaseNotesAdapter` (`list`, `get`).
