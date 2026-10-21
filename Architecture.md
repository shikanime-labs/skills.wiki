<!-- owner: Automata | zone: technical | purpose: Catalog tree and provenance model of shikanime-labs/skills -->
# Architecture

How [shikanime-labs/skills](https://github.com/shikanime-labs/skills) is laid
out and what each piece is for.

## Tree

```
skills/<name>/SKILL.md    one directory per catalog skill (57 skills)
         /evals/evals.json    prompts + objective assertions
         /references/*.md     load-conditioned notes: org conventions + deep-dives
profiles/<name>/           one Hermes profile distribution per directory
modules/                   Nix flake modules (flake/home/nixos) for the devenv
skills.json                catalog manifest (name, description, path per skill)
package.json               npm mirror of the manifest (agents.skills)
pyproject.toml             Python dev stack manifest (ruff for catalog scripts)
README.md                  installation + full catalog table
AGENTS.md                  repo conventions (VCS, commits, protection)
.github/workflows/         CI (Integration, Nix, Release)
```

## Skill directories

Every skill is a directory holding a `SKILL.md` following the
[Agent Skills](https://agentskills.io/specification) spec — frontmatter
(`name` equal to the directory, `description` as an imperative `Use when …`
≤200 chars, `version`, `author`, `license: Apache-2.0`, `platforms`,
`metadata.hermes.tags`, `metadata.hermes.related_skills`) plus a body with the
fixed section order `When to Use / Procedure / Pitfalls / Verification /
See also`.

Three families share the catalog:

- `sks-*` (55) — shikanime org-neutral workflow skills.
- `cpn-*` (1: `cpn-release-patch`) — cloud-pi-native specifics.
- `nixpkgs-pr-review` (1) — upstream NixOS review.

Org specifics never live in the body: they sit in per-skill
`references/<org>.md` files (e.g. `skills/sks-commit/references/shikanime.md`,
`.../cloud-pi-native.md`) and load only when working in that org.
`references/` also holds org-neutral deep-dives pulled out of bodies —
long recipes, recovery tables — each behind an explicit load condition:
read the file only when its condition fires.

## Profiles

`profiles/<name>/` carries one Hermes profile distribution per directory:
`distribution.yaml` (name, version, description, author), `SOUL.md` persona,
`config.yaml` settings, `cron/jobs.json` scheduled prompts. Current profiles:
`coder`, `commander`, `designer`, `neuromancer` — each ships one
`weekly-veille-technologique` cron job. Install with
`hermes profile install --name <name> --force profiles/<name>`; credential
values are blanked in-repo and filled after install.

## Provenance model

- **Org-authored skills** carry `author: Automata` in frontmatter and are
  distilled from real executions under the authoring rules of
  `sks-skill-authoring`.
- **User-authored skills** stay user-local in the harness skill mirror and
  never ship in this repo; the catalog ships only its own families.
- **Registration is triple**: a skill exists only when it appears in the
  `skills/` tree, the `README.md` catalog table, and both manifests
  (`skills.json` + `package.json` `agents.skills`). All 57 entries are
  consistent across the four surfaces.

## Dev environment

`flake.nix` (flake-parts + devenv + devlib + git-hooks + treefmt-nix) exposes
`nix develop` — the shell carries the git hooks, `nix fmt`, and the rumdl
markdown linter used as local gates.
