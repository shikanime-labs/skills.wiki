<!-- owner: Automata | zone: technical | purpose: How a change lands in shikanime-labs/skills: PR gates end to end -->
# Process

How a skill change lands in
[shikanime-labs/skills](https://github.com/shikanime-labs/skills). Gates below
are enforced by branch protection, CI, or repo convention — each cites its
source in the tree.

## Isolate

Work in a fresh [jj](https://jj-vcs.github.io/) workspace per unit driven by `sks-delegate`,
pinned to `main@origin`. Never author in a dirty checkout.
`jj git fetch` before starting — stale clones produce empty-diff PRs.

## Content Gates

- Frontmatter complete and `name` equals the directory.
- Description: imperative `Use when …`, ≤200 characters.
- Body section order: `When to Use / Procedure / Pitfalls / Verification /
  See also`. Use `## Pitfalls`, never `## Gotchas`.
- `evals/evals.json` updated in the same commit; assertions must survive the
  final body edit.
- Registered in all three surfaces: `README.md` table, `skills.json`,
  `package.json` `agents.skills`.
- Markdown wrapped at 80 columns. MD013/MD032 are the common CI failures.

## Commit

Plain-text capitalized title with no conventional-commit prefix. Subject casing
is sentence case per `sks-commit`'s subject-casing rule — no Title Case, no
ALL-CAPS skill shorthands. Use labeled body
lines `Design:`, `Related:`, and `Issue: #N`. Add the `Signed-off-by:` footer
because signed commits are required, plus the `Co-authored-by: Automata <automata@shikanime.studio>`
trailer. Run `nix fmt` before committing.

## CI

[Integration](https://github.com/shikanime-labs/skills/blob/main/.github/workflows/integration.yaml)
fires on non-draft PRs to `main` and `gh/*/*/base` and calls
[nix.yaml](https://github.com/shikanime-labs/skills/blob/main/.github/workflows/nix.yaml):
Nix checks across a matrix with Cachix push. A separate
[Format](https://github.com/shikanime-labs/skills/blob/main/.github/workflows/format.yaml)
workflow runs `uvx rumdl check skills/` on every PR, failing CI on markdown
drift. Locally the same gates run as `nix develop -c nix fmt` under treefmt
including rumdl, and the evals assertions.

## Review

`CODEOWNERS` sets `@shikanime-labs/core` on `*`, so one approving review is required.
Review per `sks-review` covers YAGNI, root-cause, and conventions.
Fastlane exception: `sks-fastlane` merges trivial hotfixes
without human review once CI is green.

## Land

Branch protection enforces this gate. A lone PR lands with
`gh pr merge --squash` after review and green checks. A native stack lands
top-first: run the gates for every PR the merge will land, then
`gh stack merge <top-pr> --yes --squash` — GitHub waterfalls that PR and
every unmerged parent below in one action; never merge links one at a time
from the base. History stays linear with no merge commits. PR↔issue linkage
is Development metadata through `addCloseIssueReferences`, never a closing
keyword in the body. The linked issue closes deliberately after the ledger
is verified.

## Rulesets Outside the Tree

Rulesets beyond what `AGENTS.md` states — approvals, signed commits,
squash-merge — are org settings, not repo files. Treat `AGENTS.md` "Protect
`main`" as the source of truth and verify live settings before relying on a
bypass.
