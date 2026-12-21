# admin-kit docs

Durable docs only. Release notes live in `CHANGELOG.md`; install and usage live in the root `README.md`, whose `## API` section indexes every export.

| Folder | What it holds | Default kind |
|---|---|---|
| [architecture/](./architecture/) | The numbered rules a change must not break, each with its guard | architecture |
| [design/](./design/) | The design-system anchor: tokens, shell, table, states, dialogs, copy | design |
| [reference/](./reference/) | The public API per entry point and the styling surface a host may rely on | reference |

## Where does X go

- What an export takes, returns and throws: `reference/<entry>.md` (`core`, `react`, `bridges`); the one `testing` export is in the root `README.md` `## API`.
- How a host themes or styles the kit: `reference/styling-surface.md`.
- A rule an implementer must not break: `architecture/rules.md`.
- A UI pattern to reuse (token, anatomy, state): `design/design-system.md`.
- Install and usage instructions: the root `README.md`.
- A user-facing change: a release fragment under `.changes/unreleased/`, not a doc.
