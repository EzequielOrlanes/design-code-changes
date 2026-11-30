---
name: design-code-changes
description: Writes a GitHub pull request or GitLab merge request description with a business rule diagram, a diagram of what changed, and a short table of the tests whose behavior changed, with their names. Use when the user asks to create, write or update a PR or MR description, or to open a pull request or merge request.
argument-hint: "[PR/MR number or base branch]"
---

# Pull request / merge request description

Optional argument: `$ARGUMENTS` (the number of an existing PR or MR, such as `12`, `#12` or `!12`, or the name of the base branch).

Below, "PR" means a GitHub pull request or a GitLab merge request.

## 1. Detect the platform and collect the changes

Check the host in `git remote get-url origin`:

- `github.com` or a GitHub Enterprise host: use the GitHub CLI (`gh`).
- `gitlab.com` or a self-managed GitLab host: use the GitLab CLI (`glab`).
- If the host does not make it clear, check which of `gh auth status` and `glab auth status` knows it. If it is still unclear, ask the user.

With a PR number:

| | Details | Diff |
|---|---|---|
| GitHub | `gh pr view <n> --json title,body,baseRefName,headRefName` | `gh pr diff <n>` |
| GitLab | `glab mr view <n> --output json` (`title`, `description`, `target_branch`, `source_branch`) | `glab mr diff <n> --raw` |

Without a number:

- The base is the argument or the default branch of the repository. Use `git log <base>..HEAD --oneline` and `git diff <base>...HEAD`.
- Check whether the current branch already has a PR (`gh pr view` or `glab mr view`). If it does, update it, and use its target branch as the base unless the argument says otherwise.

In every case:

- If there are uncommitted changes, warn that they are not part of the description.
- If there is no Git repository or no difference from the base, say so and stop. Do not invent content.
- If the platform CLI is missing or not authenticated, say so. You can still describe the current branch from the local Git history.

## 2. Understand the business rules

- Read the changed code in full, not only the diff lines, and follow the calls down to where the rule is implemented.
- Find where the project documents its rules (spec, README, `docs/`, decision records, `CLAUDE.md`) and compare the code with the relevant parts.
- **The diagram describes what the code does.** If the code differs from the documentation, report it under "Watch out".
- Include only the rules affected by this PR, not the whole system.
- If the PR touches no business rule (build, style, configuration), write that there is no business rule change and omit the first diagram.

## 3. Draw the diagrams (Mermaid)

**Business rule:** `flowchart TD` for decisions or `stateDiagram-v2` for states. Use the language of the business domain, with no class or function names. Show conditions, limits and error cases.

**What changed:** `flowchart LR` with the touched components, grouped in `subgraph` blocks by the modules or layers the repository actually has, with the real connections between them. Mark them with:

```
classDef added fill:#d4f7d4,stroke:#2e7d32,color:#000
classDef changed fill:#fff3c4,stroke:#b58900,color:#000
classDef removed fill:#fbd5d5,stroke:#c62828,color:#000
```

Unchanged components appear only when needed to understand a connection, with no class. Do not include test files.

So that Mermaid renders correctly: quote every label (`A["Is the cart empty?"]`), use simple ASCII ids and never use `end` as an id. Keep each diagram to about 15 nodes at most; group nodes if it gets larger.

## 4. Tests

- List only the tests in the diff that change the verified behavior: new, removed, or with a different scenario or expected result.
- Ignore mechanical adjustments, such as signature changes, renames, imports, formatting, mocks or fixtures that do not change what the test guarantees. When in doubt, read the test before and after.
- Mark removed tests as removed. If there are only mechanical adjustments, say that no test behavior changed.
- One row per test class or main test suite (or per file, if there is neither).
- In each row, the exact names of those tests as written in the code, separated by commas.
- One short sentence per row summarizing the rules the group guarantees.
- If the PR has no tests, say so.
- Do not claim that tests pass unless you ran them in this session.

## 5. Format

Write the description in the language the user asks for. Otherwise follow the repository: its previous PRs, commit messages and documentation. If that is unclear, use English. Translate the headings and the legend to the same language, and keep test names and code identifiers unchanged.

````markdown
## Summary
<1 to 3 sentences: what changes and why>

## Business rule
```mermaid
...
```

## What changed
```mermaid
...
```
🟩 added · 🟨 changed · 🟥 removed

## Tests
| Suite | Tests | What it guarantees |
|---|---|---|
| `Suite` | `testName`, `otherTestName` | ... |

## Watch out
<differences from the documentation or risks; omit the section if there are none>
````

If the repository has a template (GitHub: `pull_request_template.md` in `.github/`, `docs/` or the root; GitLab: `.gitlab/merge_request_templates/`), keep its sections and checklists and fit this content into it. If there are several, ask which one to use.

## 6. Deliver

1. Show the description to the user and ask whether it can be published.
2. Only after confirmation, save the text to a temporary UTF-8 file outside the project and publish it:

   | | Update an existing PR | Create a new one |
   |---|---|---|
   | GitHub | `gh pr edit <n> --body-file <file>` | `gh pr create --base <base> --title "<title>" --body-file <file>` |
   | GitLab | `glab mr update <n> --description-file <file>` | `glab mr create --target-branch <base> --title "<title>" --description-file <file> --push=false --yes` |

3. If the PR already has a description, preserve what was written by hand (task links, checklists) and show what will be replaced.
4. Do not commit or push unless the user asks. If the branch is not on the remote yet, ask before pushing it.
5. If `glab` rejects `--description-file`, it is outdated: ask the user to update it.
6. If publishing is not possible (another platform, or no CLI), hand the description to the user to paste.
