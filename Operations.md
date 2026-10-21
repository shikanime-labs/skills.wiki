<!-- owner: Automata | zone: technical | purpose: Catalog maintenance operations: sweeps, curation, sync, releases -->
# Operations

Recurring maintenance of the
[skills catalog](https://github.com/shikanime-labs/skills). Every operation
ships through the normal dev loop — jj workspace off `main@origin`, commit per
`sks-commit`, PR per `sks-pr` — never a direct push (protected `main`:
1 approving review, linear history, signed commits, squash+rebase).

## Whole-catalog pass (`sks-selfupdate`)

The orchestration shell for "update / improve / resync the catalog":

1. **Scope** — default is every `SKILL.md` and `profiles/<name>/`
   distribution; narrow only to a named subset when the user lists skills.
2. **Curate** each target via `sks-curate`: rework the body, tighten it,
   refresh evals, keep it loadable.
3. **Ship** each unit through the dev loop (see [Process](Process)).
4. **Resync** landed skills to local Hermes agents via the tap
   (`hermes skills update` semantics per `references/shikanime.md`).

## Catalog sweeps

Scheduled or on-demand audits that enumerate the catalog against reality:

- **Manifest consistency** — `skills/` tree vs `skills.json` vs
  `package.json` `agents.skills` vs the `README.md` table. An unregistered
  skill is invisible to installers; grep all surfaces for the name.
- **Eval health** — every skill carries `evals/evals.json`; assertions must
  survive the final body edit and re-run after the last change.
- **Sync sweeps** on local agents compare installed skills against the
  catalog and adopt valuable missing shared skills; never edit user-owned
  skills (`created_by=None`) — suggest upstream edits instead.

## Skill lifecycle operations

- **Create** — `sks-skill-authoring`: ground the body in a real execution,
  write evals, register in all three surfaces, ship.
- **Curate** — `sks-curate`: rework/compress/token-optimize an existing
  skill; evals refreshed in the same commit.
- **Release** — `sks-release`: gate on green `main`, bump the manifest
  version in `skills.json` + `package.json`, signed tag (`git tag -s`, plain
  git where jj is refused), publish notes; RC pre-release when unproven.
  CI [Release](https://github.com/shikanime-labs/skills/blob/main/.github/workflows/release.yaml)
  runs the Nix checks on `main`, `release-*` branches, and `v*` tags.

## Profiles

Profile distributions version like skills: edit under `profiles/<name>/`,
keep `distribution.yaml` (name/version/description/author) accurate, and
reinstall with `hermes profile install --name <name> --force profiles/<name>`.
Installs never touch memories, sessions, or credentials.
