# design-code-changes

A [Claude Code](https://claude.com/claude-code) skill that writes GitHub pull request and GitLab merge request descriptions with:

- a **business rule diagram**, based on what the code does;
- a **diagram of what changed**, with added, changed and removed components;
- a short **test table** listing only the tests whose behavior changed, by name;
- a **Watch out** section for risks and differences between code and documentation.

The diagrams use Mermaid, which GitHub and GitLab render inside the description. The description follows the language of the repository.

## Requirements

- Claude Code
- Git
- The CLI of your platform, authenticated, to read and publish:
  - GitHub: [GitHub CLI](https://cli.github.com/) (`gh auth login`)
  - GitLab, including self-managed: [GitLab CLI](https://docs.gitlab.com/cli/) (`glab auth login`)

The platform is detected from the `origin` remote.

## Install

Clone this repository into your personal skills folder, so the skill is available in every project:

```bash
git clone https://github.com/EzequielOrlanes/design-code-changes.git ~/.claude/skills/design-code-changes
```

To update it later:

```bash
git -C ~/.claude/skills/design-code-changes pull
```

## Usage

| Command | Effect |
|---|---|
| `/design-code-changes` | Describes the current branch against the default branch |
| `/design-code-changes develop` | Uses `develop` as the base branch |
| `/design-code-changes 12` | Describes pull request #12 or merge request !12 |

The skill shows the description and asks for confirmation before creating or editing a pull request or merge request.
