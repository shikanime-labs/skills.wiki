<!-- owner: Automata | zone: technical | purpose: Catalog tree and provenance model of shikanime-labs/skills -->
# Architecture

How [shikanime-labs/skills](https://github.com/shikanime-labs/skills) is laid
out and what each piece is for.

## Tree

```
skills/workflow/<name>/SKILL.md   lifecycle skills (one directory per skill)
skills/edit/<name>/SKILL.md       authoring skills; `sks-edit` is the umbrella
                                  routing to the `sks-edit-<subject>` skills,
                                  and `sks-edit-text` carries the shared
                                  references/
skills/audit/<name>/SKILL.md      audit surfaces; `sks-audit` is the umbrella
                                  routing to the `sks-audit-<surface>` skills
                                  (66 skills total)
         /evals/evals.json    prompts + objective assertions
         /references/*.md     load-conditioned notes: org conventions + deep-dives
docs/                      canonical agent-facing knowledge: agent-workflow.md
                           (skill map by concern) + authoring-practices.md
profiles/<name>/           one Hermes profile distribution per directory
modules/                   Nix flake modules (flake/home/nixos) for the devenv
skills.json                catalog manifest (name, description, path per skill)
package.json               npm mirror of the manifest (agents.skills)
pyproject.toml             Python dev stack manifest (ruff for catalog scripts)
README.md                  installation + full catalog table
AGENTS.md                  repo conventions (VCS, commits, protection)
.github/workflows/         CI (Integration, Nix, Release, Format)
```

## Skill Directories

Every skill is a directory holding a `SKILL.md` following the
[Agent Skills](https://agentskills.io/specification) spec. The frontmatter carries
`name` equal to the directory, `description` as an imperative `Use when …`
of at most 200 chars, `version`, `author`, `license: Apache-2.0`, `platforms`,
`metadata.hermes.tags`, and `metadata.hermes.related_skills`. The body follows the
fixed section order `When to Use / Procedure / Pitfalls / Verification /
See also`.

The catalog splits into two directories:

- `skills/workflow/` — the `sks-*` lifecycle skills (org-neutral workflow),
  sharing the `sks-context` ecosystem skill that sets the environment
  assumptions and doctrine every sibling builds on.
  `sks-review` routes both the org-repo PR pass and the upstream NixOS
  review strategy (`skills/workflow/sks-review/references/nixpkgs.md`).
  `cpn-release-patch` covers cloud-pi-native specifics.
- `skills/edit/` — the authoring family: `sks-edit` is the umbrella whose
  match table routes to the `sks-edit-<subject>` skills (ts, nix, text,
  github-text, skill, sops-secrets, kubernetes-manifests).
- `skills/audit/` — the audit family: `sks-audit` is the umbrella routing
  each surface to its `sks-audit-<surface>` sibling.

Org specifics never live in the body: they sit in per-skill
`references/<org>.md` files such as
`skills/workflow/sks-commit/references/shikanime.md`
and `.../cloud-pi-native.md`, and load only when working in that org.
`references/` also holds org-neutral deep-dives pulled out of bodies —
long recipes and recovery tables — each behind an explicit load condition.
Read the file only when its condition fires.

## Profiles

`profiles/<name>/` carries one Hermes profile distribution per directory:
`distribution.yaml` with name, version, description, and author; a `SOUL.md` persona;
`config.yaml` settings; `cron/jobs.json` scheduled prompts. Current profiles are
`coder`, `commander`, `designer`, and `neuromancer` — each ships one
`weekly-veille-technologique` cron job. Install with
`hermes profile install --name <name> --force profiles/<name>`. Credential
values are blanked in-repo and filled after install.

## Canonical docs

`docs/` is canonical for agent-facing knowledge: `docs/agent-workflow.md` maps
the catalog skills by concern with their load conditions, and
`docs/authoring-practices.md` carries the loading model and authoring rules.
Agents read the repository, not the `.wiki.git` remote, so a workflow fact that
lives only in the wiki is invisible at runtime — the wiki stays a rendered human
index that links outward to these files. Entry pointers to `agent-workflow.md`
sit in `sks-context`, `sks-doc`, `sks-plan` and `sks-curate`.

## Provenance model

- **Org-authored skills** carry `author: Automata` in frontmatter and are
  distilled from real executions under the in-repo
  [`docs/authoring-practices.md`](https://github.com/shikanime-labs/skills/blob/main/docs/authoring-practices.md)
  rules.
- **User-authored skills** stay user-local in the harness skill mirror and
  never ship in this repo; the catalog ships only its own families.
- **Registration is triple**: a skill exists only when it appears in the
  `skills/` tree, the `README.md` catalog table, and both manifests,
  `skills.json` plus `package.json` `agents.skills`. All 66 entries are
  consistent across the four surfaces.

## Dev Environment

`flake.nix` combines flake-parts, devenv, devlib, git-hooks, and treefmt-nix. It exposes
`nix develop`. The shell carries the git hooks, `nix fmt`, and the rumdl
markdown linter used as local gates.
