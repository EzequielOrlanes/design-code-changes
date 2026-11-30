# design-mr-skill

A [Claude Code](https://claude.com/claude-code) skill that writes pull request descriptions with:

- a **business rule diagram**, based on what the code does;
- a **diagram of what changed**, with added, changed and removed components;
- a short **test table** listing only the tests whose behavior changed, by name;
- a **Watch out** section for risks and differences between code and documentation.

The diagrams use Mermaid, which GitHub renders inside the PR description. The description follows the language of the repository.

## Requirements

- Claude Code
- Git
- [GitHub CLI](https://cli.github.com/) (`gh`), authenticated, to read and publish pull requests

## Install

Clone this repository into your personal skills folder, so the skill is available in every project:

```bash
git clone https://github.com/EzequielOrlanes/design-mr-skill.git ~/.claude/skills/design-mr-skill
```

To update it later:

```bash
git -C ~/.claude/skills/design-mr-skill pull
```

## Usage

| Command | Effect |
|---|---|
| `/design-mr-skill` | Describes the current branch against the default branch |
| `/design-mr-skill develop` | Uses `develop` as the base branch |
| `/design-mr-skill 12` | Describes pull request #12 |

The skill shows the description and asks for confirmation before creating or editing a pull request.
