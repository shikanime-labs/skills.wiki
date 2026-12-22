<!-- owner: Automata | zone: technical | purpose: Catalog tree and provenance model of shikanime-labs/skills -->
# Architecture

How [shikanime-labs/skills](https://github.com/shikanime-labs/skills) is laid
out and what each piece is for.

## Tree

```
skills/devops/<name>/SKILL.md           operates a running system: release cut,
                                        milestone train, repo bootstrap,
                                        landing, maintenance (6)
skills/software-development/<name>/     operates on code: the authoring family
                                        (`sks-edit` and `sks-review` are
                                        knowledge-base skills: lean SKILL.md
                                        routing index, one topic file per
                                        surface under `references/`), the
                                        local code loop, the GitHub
                                        code-review loop (21)
skills/security/<name>/SKILL.md         audit surfaces; `sks-audit` is a
                                        knowledge-base skill indexing each
                                        surface as a `references/<surface>.md`
                                        topic file (1)
skills/productivity/<name>/SKILL.md     information about work: planning, board
                                        loops, reporting, context, docs, gists,
                                        morning brief (7)
skills/autonomous-ai-agents/<name>/     agent orchestration and substrate
                                        (10)
                                        (45 skills total)
<skill>/evals/               evals.json + per-topic <topic>.json prompts +
                             objective assertions; verification and eval
                             staging are documented procedures (sks-review
                             references/toolchain.md), no shipped runners
<skill>/scripts/             surface tools where a surface needs one (the
                             sks-audit sweep scripts)
         /references/*.md     load-conditioned notes: org conventions,
                              deep-dives, knowledge-base topic files
docs/                      canonical agent-facing knowledge: agent-workflow.md
                           (skill map by concern, kanban board substrate) +
                           authoring-practices.md
profiles/<name>/           one Hermes profile distribution per directory
modules/                   Nix flake modules (flake/home/nixos) for the devenv
skills.json                catalog manifest (name, description, path per skill)
package.json               npm mirror of the manifest (agents.skills)
pyproject.toml             Python dev stack manifest (ruff for catalog scripts)
README.md                  installation + full catalog table
AGENTS.md                  repo conventions (VCS, commits, protection)
.github/workflows/         CI (Integration, Nix, Release)
```

## Skill Directories

Every skill is a directory holding a `SKILL.md` following the
[Agent Skills](https://agentskills.io/specification) spec. The frontmatter carries
`name` equal to the directory, `description` as an imperative `Use when …`
of at most 200 chars, `version`, `author`, `license: Apache-2.0`, `platforms`,
`metadata.hermes.tags`, and `metadata.hermes.related_skills`. The body follows the
fixed section order `When to Use / Procedure / Pitfalls / Verification /
See also`.

The catalog splits into five Hermes-mirrored categories, each named for what
its skills operate on:

- `skills/devops/` — operates a running system: release cut, patch backport,
  milestone train, repo bootstrap, landing, maintenance.
- `skills/software-development/` — operates on code: the authoring family
  (`sks-edit` is a knowledge-base skill: lean `SKILL.md` routing index, one
  topic file per surface under `references/` — ts, nix, text, github-text,
  skill, sops-secrets, kubernetes-manifests — each topic's detail files
  flattened to `references/<topic>-<name>.md`, per-topic evals under the
  skill-root `evals/`), `sks-learn` distilling an external source into a
  new skill with anatomy, registration, and evals linked back to
  `sks-edit`, the local code loop
  (dev, review, commit, jj stack surgery), and the GitHub code-review loop
  (issue, PR, comment, discussion, triage and its notification sweep).
  `sks-review` is a knowledge-base skill routing the PR and issue review
  passes plus the nixpkgs, nixos-modules, and skills surfaces through
  `references/<topic>.md` topic files under
  `skills/software-development/sks-review/`. Testing is a documented
  procedure, not shipped scripts: `references/toolchain.md` in `sks-review`
  carries topic verification, contrastive grading, and staged fixture evals.
- `skills/security/` — the audit family: `sks-audit` is a knowledge-base
  skill whose Surfaces table indexes one `references/<surface>.md` topic
  file per audit surface, detail files flattened to
  `references/<surface>-<name>.md`, per-surface evals under `evals/`, and
  the sweep scripts under `scripts/`.
- `skills/productivity/` — operates on information about work: planning,
  board loops, reporting (`sks-report` owns both the end-of-loop status
  block and the durable analytical artifact), context, docs, gists, and the
  session morning brief (`sks-bonjour`).
- `skills/autonomous-ai-agents/` — agent orchestration and substrate
  (fan-out, swarm, curation, identity switching, sandbox).

Org specifics never live in the body: they sit in per-skill
`references/<org>.md` files such as
`skills/software-development/sks-commit/references/shikanime.md`
and `.../cloud-pi-native.md`, and load only when working in that org.
`references/` also holds org-neutral deep-dives pulled out of bodies —
long recipes and recovery tables — each behind an explicit load condition.
Read the file only when its condition fires.

## Profiles

`profiles/<name>/` carries one Hermes profile distribution per directory: a
`distribution.yaml` with name, version, description, and author, and a
`SOUL.md` persona. Current profiles are `coder`, `designer`, and `reviewer`.
Profiles ship no `config.yaml` and no `cron/` directory: settings are declared
by the host module, and scheduled prompts are not carried per profile. Install
with `hermes profile install --name <name> --force profiles/<name>`. Credential
values are blanked in-repo and filled after install.

## Canonical docs

`docs/` is canonical for agent-facing knowledge: `docs/agent-workflow.md` maps
the catalog skills by concern with their load conditions and carries the
kanban board substrate — issue as contract, card as live state, PR as
artifact, card metadata as evidence, with graceful fallback to the issue/todo
ledger when the harness has no board — and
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
  `skills.json` plus `package.json` `agents.skills`. All 45 entries are
  consistent across the four surfaces.

## Dev Environment

`flake.nix` combines flake-parts, devenv, devlib, git-hooks, and treefmt-nix. It exposes
`nix develop`. The shell carries the git hooks, `nix fmt`, and the rumdl
markdown linter used as local gates.
