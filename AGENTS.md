# GitHub Actions

Custom actions for reuse in GitHub Actions CI/CD pipelines. Each subdirectory at
the repo root is one standalone, independently versioned action, referenced by
consumers as `kieranpotts/actions/<name>@<ref>`.

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Tech stack

- **GitHub Actions** in the form of `action.yaml` metadata files.

- Composite actions include a mix of **Bash** and **JavaScript** scripting.
  There is one **Docker**-based action that wraps **Python**.

- The **pre-commit** framework is used for commit-message validation.

## Project structure

- Top-level directories capture one action per directory. Each has its own
  `action.yaml` and `README.md` documenting its inputs/outputs/usage.

- There is one workflow per action in `.github/workflows/`, used for
  dogfooding.

## Tools

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- MUST keep each action self-contained in its own directory, with its own
  `action.yaml` and `README.md`. Consumers reference actions by path
  (`kieranpotts/actions/<name>@<ref>`), so an action's files MUST NOT
  depend on files outside its own directory.

- MUST commit `node_modules/` for JavaScript actions, because GitHub Actions
  runs `index.js` directly with no install step, so dependencies must already
  be present in the repo.

- MUST follow the commit message format enforced by `.pre-commit-config.yaml`.

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as-and-when required for the task at hand.

- [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
- [**TS-32: Bash**](https://kieranpotts.com/standards/032/AGENTS.md)
- [**TS-35: Python**](https://kieranpotts.com/standards/035/AGENTS.md)
- [**TS-36: ECMAScript (JavaScript/TypeScript)**](https://kieranpotts.com/standards/036/AGENTS.md)
- [**TS-58: Docker**](https://kieranpotts.com/standards/058/AGENTS.md)
- [**TS-60: GitHub Actions**](https://kieranpotts.com/standards/060/AGENTS.md)
