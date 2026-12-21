---
kind: reference
summary: "Every runtime export and type of the admin-kit bridges entry: three adapter factories, one error class and the foreign contracts they accept"
reviewed: 2026-12-20
---
# Bridges entry

`@andrewpopov/admin-kit/bridges` translates three backend packages onto the core adapters. admin-kit does not depend on any of them: each `Foreign*` type is structural, so a real backend object satisfies it without a cast. The root entry does not re-export bridges. Behavior in prose, with the reasons: README, *Reference bridges*.

## Runtime exports

| Export | Signature | Behavior |
|---|---|---|
| `createFeatureFlagsAdapter` | `(options: CreateFeatureFlagsAdapterOptions) => AdminFeatureFlagsAdapter` | `list()` reads `flags.loadSnapshot()` fresh, maps health `ok` to `healthy` and `store-unavailable` to `unavailable` (detail `The feature flag store is unavailable; showing last-known values.`), joins `label` (falls back to the key) and `description` from `registry`, and validates the result. A flag is `mutable` only when its source is `store`, `setEnabled` was supplied and the snapshot health is `ok`. `setEnabled` exists only when supplied; it re-reads the snapshot first and throws `Unknown feature flag: <key>`, `Feature flag <key> is not mutable (source: <source>)` or `Feature flag <key> is not mutable (store health: <health>)` without calling the seam, then calls it, re-reads, and returns the re-evaluated flag (throws `Unknown feature flag after update: <key>` if it vanished) |
| `createBackupsAdapter` | `(options: CreateBackupsAdapterOptions) => AdminBackupsAdapter` | `list(query)` reads `listBackups()` and paginates in memory: `page` defaults to 1 and `pageSize` to the whole list; a non-finite or sub-1 value falls back or clamps (`NaN` becomes the default, never an empty `NaN` page). `id` is `fileName`, `label` strips `.gz` and `.gpg`, `size` is formatted (`B` to `TB`, `unknown` for a negative or non-finite count), `state` defaults to `completed`, `detail` is `error`, else `retentionLabel`, else `retentionReason`. `run` exists only when `runBackup` is supplied, `restore` only when `restoreBackup` is; `restore.execute` throws `BackupNotRestorableError` unless the entry exists and is `completed` |
| `createApiKeysAdapter` | `<Credential extends ForeignApiAccessCredential, CreateInput = never>(options: CreateApiKeysAdapterOptions<Credential, CreateInput>) => AdminApiKeysAdapter<CreateInput>` | `list()` maps and validates `listCredentials()`. State: `revokedAt` gives `revoked`; a pepper version absent from `peppers` or an unparseable `expiresAt` gives `revoked` with a `Note` detail; a past `expiresAt` gives `expired`. `maskedKey` is `<prefix><id>.…`. `create` validates the issued secret, then `store.create`. `revoke` calls `store.revokeActive` and throws `API credential revoke failed for <id>: <reason>`. `rotate` throws `API credential not found: <id>`, validates the replacement secret before `store.replaceActive`, and throws `API credential rotation failed for <id>: <reason>` |
| `BackupNotRestorableError` | `new BackupNotRestorableError(backupId: string, state: "running" \| "failed" \| "unknown")` | An `Error` named `BackupNotRestorableError` with readonly `backupId` and `state`. Message: `Backup <id> is not restorable (state: <state>).`, or `Backup <id> is not restorable: no such backup exists.` for `unknown` |

## Option types

- `CreateFeatureFlagsAdapterOptions`: `flags: { loadSnapshot() }` (must return a fresh read: for `AsyncFlags` pass `() => flags.loadSnapshot()`, never the cached `snapshot()`), `registry: ForeignFlagDefinition[]`, `setEnabled?({ key, enabled })`.
- `CreateBackupsAdapterOptions`: `listBackups()` (newest first), `runBackup?()`, `restoreBackup?({ backupId })`.
- `CreateApiKeysAdapterOptions<Credential, CreateInput>`: `store`, `listCredentials()`, `issue(input)`, `issueReplacement({ credential })`, `prefix`, `peppers`, `nameOf(credential)`, `now?()`.

## Foreign contracts

- `ForeignEvaluatedFlag`: `key`, `enabled`, `source: FeatureFlagSource`, `health` (`ok` or `store-unavailable`).
- `ForeignFlagSnapshot`: `all()` and `health`.
- `ForeignFlagDefinition`: `key`, `description?`, `label?`.
- `ForeignBackupEntry`: `fileName`, `createdAt`, `sizeBytes`, optional `retentionReason`, `retentionLabel`, `state`, `error`.
- `ForeignApiAccessCredential`: `id`, `scopes`, `createdAt`, `pepperVersion`, optional `expiresAt`, `revokedAt`.
- `ForeignIssuedApiAccessCredential<Credential>`: `{ credential, secret }`.
- `ForeignApiAccessCredentialLifecycleStore<Credential>`: `findById`, `create`, `replaceActive`, `revokeActive` (each of the last two resolves `{ applied: true }` or `{ applied: false, reason }`).
- `ForeignApiAccessPepper`: `{ version, value }`.
