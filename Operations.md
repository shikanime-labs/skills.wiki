<!-- owner: Automata | zone: technical | purpose: Catalog maintenance operations: sweeps, curation, sync, releases -->
# Operations

Recurring maintenance of the
[skills catalog](https://github.com/shikanime-labs/skills). Every operation
ships through the normal dev loop — jj workspace off `main@origin`, commit per
`sks-commit`, PR per `sks-pr` — never a direct push. Protected `main` requires
1 approving review, linear history, signed commits, and squash+rebase.

## Whole-Catalog Pass With `sks-selfupdate`

`sks-selfupdate` is the orchestration shell for "update / improve / resync the catalog":

1. **Scope** — default is every `SKILL.md` and `profiles/<name>/`
   distribution; narrow only to a named subset when the user lists skills.
2. **Curate** each target via `sks-curate`: rework the body, tighten it,
   refresh evals, keep it loadable.
3. **Ship** each unit through the dev loop described in [Process](Process).
4. **Resync** landed skills to local Hermes agents via the tap, with
   `hermes skills update` semantics per `references/shikanime.md`, and
   dispatch across every installed profile with `hermes profile update
   <name>` per profile (install-if-missing for uninstalled catalog
   profiles) per `sks-selfupdate` `references/hermes-resync.md`.

## Catalog Sweeps

Scheduled or on-demand audits that enumerate the catalog against reality:

- **Manifest consistency** — `skills/` tree vs `skills.json` vs
  `package.json` `agents.skills` vs the `README.md` table. An unregistered
  skill is invisible to installers. Grep all surfaces for the name.
- **Eval health** — every skill carries `evals/evals.json`; knowledge-base
  skills add per-topic `evals/<topic>.json` with objective assertions.
  Verification and eval staging are documented procedures in `sks-review`
  `references/toolchain.md` — no shipped runners. Assertions must survive
  the final body edit and re-run after the last change.
- **Sync sweeps** on local agents compare installed skills against the
  catalog and adopt valuable missing shared skills. Never edit user-owned
  skills with `created_by=None`; suggest upstream edits instead.

## Skill Lifecycle Operations

- **Create** — authoring rules in in-repo
  [`docs/authoring-practices.md`](https://github.com/shikanime-labs/skills/blob/main/docs/authoring-practices.md):
  ground the body in a real execution, write evals, register in all three
  surfaces, ship.
- **Curate** — `sks-curate`: rework/compress/token-optimize an existing
  skill. Evals are refreshed in the same commit.
- **Release** — `sks-release`: gate on green `main`, bump the manifest
  version in `skills.json` + `package.json`, a signed tag via `git tag -s` or plain
  git where jj is refused, and publish notes. Ship an RC pre-release when unproven.
  CI [Release](https://github.com/shikanime-labs/skills/blob/main/.github/workflows/release.yaml)
  runs the Nix checks on `main`, `release-*` branches, and `v*` tags.

## Profile Lifecycle

Profile distributions version like skills: edit under `profiles/<name>/`,
keep `distribution.yaml` accurate with name, version, description, and author, and
reinstall with `hermes profile install --name <name> --force profiles/<name>`.
Installs never touch memories, sessions, or credentials.
