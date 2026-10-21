<!-- owner: Automata | zone: technical | purpose: How a change lands in shikanime-labs/skills: PR gates end to end -->
# Process

How a skill change lands in
[shikanime-labs/skills](https://github.com/shikanime-labs/skills). Gates below
are enforced by branch protection, CI, or repo convention — each cites its
source in the tree.

## 1. Isolate

Work in a fresh [jj](https://jj-vcs.github.io/) workspace per unit
(`sks-delegate`), pinned to `main@origin`; never author in a dirty checkout.
`jj git fetch` before starting — stale clones produce empty-diff PRs.

## 2. Content gates (convention: `AGENTS.md`, `sks-skill-authoring`)

- Frontmatter complete and `name` equals the directory.
- Description: imperative `Use when …`, ≤200 characters.
- Body section order: `When to Use / Procedure / Pitfalls / Verification /
  See also` (`## Pitfalls`, never `## Gotchas`).
- `evals/evals.json` updated in the same commit; assertions must survive the
  final body edit.
- Registered in all three surfaces: `README.md` table, `skills.json`,
  `package.json` `agents.skills`.
- Markdown wrapped at 80 columns (MD013/MD032 are the common CI failures).

## 3. Commit (convention: `AGENTS.md`, `sks-commit`)

Plain-text capitalized title, no conventional-commit prefix; labeled body
lines (`Design:`, `Related:`, `Issue: #N`); `Signed-off-by:` footer (signed
commits required); `Co-authored-by: Automata <automata@shikanime.studio>`
trailer. Run `nix fmt` before committing.

## 4. CI (enforced: `.github/workflows/`)

[Integration](https://github.com/shikanime-labs/skills/blob/main/.github/workflows/integration.yaml)
fires on PRs to `main` and `gh/*/*/base` (non-draft) and calls
[nix.yaml](https://github.com/shikanime-labs/skills/blob/main/.github/workflows/nix.yaml):
Nix checks across a matrix with Cachix push. Locally the same gates run as
`nix develop -c nix fmt` (treefmt incl. rumdl) and the evals assertions.

## 5. Review (enforced: `CODEOWNERS` = `@shikanime-labs/core` on `*`)

One approving review required; review per `sks-pr-review` (YAGNI, root-cause,
conventions). Fastlane exception: `sks-fastlane` merges trivial hotfixes
without human review once CI is green.

## 6. Land (enforced: branch protection)

`gh pr merge --squash` after review and green checks; linear history, no
merge commits. PR↔issue linkage is Development metadata
(`addCloseIssueReferences`), never a closing keyword in the body; the linked
issue closes deliberately after the ledger is verified.

## Not visible in the tree

Rulesets beyond what `AGENTS.md` states (approvals, signed commits,
squash-merge) are org settings, not repo files — treat `AGENTS.md` "Protect
`main`" as the source of truth and verify live settings before relying on a
bypass.
