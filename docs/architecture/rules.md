---
kind: architecture
summary: "The rules an admin-kit change must not break: ownership, validation, secrets, styling, text, packaging and bridges, each with its guard"
reviewed: 2026-12-20
---
# Architecture rules

Each rule ends with its guard: the test that fails when the rule breaks, or `No guard`. Test paths are under the repo root; a title is the exact `it(...)` text.

## Ownership

1. **The kit owns mechanism; the host owns policy, routing, transport and authorization enforcement.** `visible` and `disabled` on a section are presentation, never security. The kit takes no Next.js, React Router, ORM, fetch, Tailwind or toast dependency, and it has no universal `AdminUser` type.
   Guard: `src/__tests__/contracts.test.ts` "freezes grouped metadata while preserving host-computed visibility". The no-dependency half has no guard.
2. **The kit has no runtime dependencies.** `react` and `react-dom` are peers; `typescript` is an optional peer used by `admin-kit-conformance`.
   Guard: `src/__tests__/adminKitConformance.test.ts` "declares `typescript` as an OPTIONAL peer, never a runtime dependency — admin-kit ships with no runtime dependencies and must not drag the compiler into every consumer to support a CI-only gate".
3. **A bridge types its backend structurally and never imports it.** The `Foreign*` interfaces mirror `feature-flags-kit`, `db-backup` and `api-access-kit`; a real backend object satisfies them without a cast.
   No guard.
4. **Users, sessions and memberships have no bridge.** Each host's identity model differs; hosts implement the adapters against their own data.
   No guard.

## Definitions and adapters

5. **Registries are validated and frozen when defined.** `defineAdminConsole`, `defineAdminPortal` and `defineAdminApp` throw on an empty registry, an empty or duplicate id, or a missing label.
   Guard: `src/__tests__/contracts.test.ts` "freezes valid, uniquely named section metadata", "rejects invalid configuration" and "rejects ambiguous grouped navigation".
6. **A generic workflow is registered once, by a known capability.** `defineAdminApp` rejects a repeated capability and an unknown one that is not `custom:<name>`.
   Guard: `src/__tests__/contracts.test.ts` "rejects an invalid capability registry" and "freezes the canonical capability registry".
7. **A snapshot never presents a misleading effective state.** A flag controlled by `environment`, `default` or `store-error-policy` cannot be `mutable`; a healthy store reports no detail; an inherited membership cannot be mutable or expose mutations.
   Guard: `src/__tests__/contracts.test.ts` "keeps Sano store flags and Bewks-style fallback flags distinct", "rejects a misleading effective-state presentation" and "rejects undeclared roles and mutable inherited memberships".
8. **`normalizeAdminFailure` trusts only what the thrown value carries.** `retryable` defaults to `false`, `code` stays unset.
   Guard: `src/__tests__/contracts.test.ts` "defaults retryable to false and leaves code unset for an unrecognized failure shape".
9. **A timestamp that is not ISO-8601 is returned byte-for-byte.** `formatAdminTimestamp` reformats only a valid ISO value; a date-only value is not shifted by timezone.
   Guard: `src/__tests__/timestamps.test.ts` "passes non-parseable input through unchanged, byte-for-byte".

## Secrets and credential state

10. **A raw secret enters the package only through a validated create or rotate response.**
    Guard: `src/__tests__/contracts.test.ts` "accepts a secret only on a validated create or rotate response".
11. **Invalid never presents as valid.** An unparseable `expiresAt` resolves to `revoked`, never `active`; revocation wins over a later expiry. `summarizeAdminApiKeys` counts an absent or unparseable `lastUsedAt` as unused.
    Guard: `src/__tests__/apiKeys.test.ts` "resolves an unparseable expiresAt to revoked, never active" and "still resolves revocation over a valid future expiry". The `lastUsedAt` half is only partly covered (`src/__tests__/apiKeysPosture.test.ts` "selects the most recently used key, ignoring unparseable/absent lastUsedAt").
12. **A destructive action needs explicit confirmation, and a dialog ignores dismissal while its mutation is in flight.**
    Guard: `src/__tests__/apiKeysPanel.test.tsx` "requires explicit confirmation before revoking a key"; `src/__tests__/adminConfirmationDialog.test.tsx` "ignores Escape while pending instead of dismissing a dialog with a mutation in flight".
13. **A bridge validates the one-time secret before it persists or revokes anything.**
    Guard: `src/bridges/__tests__/apiKeysBridge.test.ts` "create() never persists the credential when the issued secret fails validation" and "rotate() never revokes the previous credential when the issued replacement secret fails validation".
14. **A bridge refuses a write the snapshot says is not allowed.** A feature flag that is not store-sourced, or comes from a degraded store, is not forwarded to the host write seam; a backup that is not `completed` (or is absent) is not restored.
    Guard: `src/bridges/__tests__/featureFlagsBridge.test.ts` "rejects setEnabled on a non-store-sourced flag without invoking the write seam"; `src/bridges/__tests__/backupsBridge.test.ts` "refuses to restore a non-completed entry with a structured error, without invoking restoreBackup".

## Styling

15. **Every `.admin-kit__*` class is private.** A host styles through public tokens, `data-admin-kit-part` hooks and props only; `admin-kit-conformance` warns on a private selector and fails under `--strict`.
    Guard: `src/__tests__/adminKitConformance.test.ts` "warns, naming file:line, on a host selector that targets a private class" and "fails under --strict".
16. **The stylesheet is one `@layer admin-kit` block, and it never uses `!important`** (outside the scoped reduced-motion override).
    Guard: `src/__tests__/stylesLayerAndType.test.ts` "keeps every rule inside a single `@layer admin-kit` block"; `src/__tests__/styles.test.ts` "never falls back to !important anywhere in the stylesheet, outside the scoped reduced-motion override".
17. **Spacing, motion and layering come from tokens.** No raw `rem`, `ms` or `z-index` literal sits outside the token block, and every font size derives from a size token.
    Guard: `src/__tests__/styles.test.ts` "declares no raw rem, ms or z-index literal outside the token block"; `src/__tests__/stylesLayerAndType.test.ts` "derives every font-size from a size token, with no literal rem, px or em length".
18. **Controls stay at the 44px mobile target and one shared focus ring.**
    Guard: `src/__tests__/styles.test.ts` "keeps shared form and action controls at the 44px mobile comfort target" and "uses one shared focus ring that covers links and paints the app canvas".
19. **A palette recolors the core theme; it never adds a second theme name, and it clears AA contrast.**
    Guard: `src/__tests__/styles.test.ts` "adds a palette, never a second theme name" and "clears 4.5:1 for graphite foregrounds in both modes".
20. **Priority columns hide from the table's measured fit, not CSS breakpoints.**
    Guard: `src/__tests__/styles.test.ts` "leaves priority hiding to the data table's measured fit, not CSS breakpoints (PKG-328)".

## Components and text

21. **Every string the React surface renders comes from the message catalog.** Host data is never part of it; `AdminWorkspace` is the one component that does not read the provider, and its `summaryLabel` is passed localized.
    Guard: `src/__tests__/adminMessageCatalog.test.tsx` "renders %s with no untranslated text, aria-label, title or placeholder".
22. **A client-only module starts with `"use client"`; a presentational one does not.** The band renders on the server without `window` or `localStorage`.
    Guard: `src/__tests__/reactClientDirectives.test.ts` "marks every dist/react module that uses a client-only React API with a leading 'use client' directive"; `src/__tests__/adminPanelBandServer.test.tsx` "renders without window or localStorage, expanded, with the region visible".
23. **Parts are stable.** A `data-admin-kit-part` name never changes within a major version.
    Guard: `src/__tests__/adminKitParts.test.tsx` "marks the portal navigation" (a rename fails it; so do the tests for the other parts).

## Packaging

24. **`dist/` is committed and current.** A source change recompiles and commits it.
    Guard: `scripts/verify-dist-fresh.mjs` fails with "Committed dist/ is stale; a fresh build produced different output".
25. **The packed tarball installs and runs.** The four root and four `bridges` exports resolve, and `admin-kit-conformance` passes in a throwaway React consumer.
    Guard: `scripts/verify-pack.mjs` (`npm run verify:pack`).
26. **Every export of an entry point is documented in the README `## API`.**
    No guard.

## How we got here

- 2026-12-20: created from the README, `.agents/project-guidelines.md` and the tests (BRAIN-5105).
