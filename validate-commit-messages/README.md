# Validate commit messages

This action validates the format of commit messages. The action checks all
commits added since the last push. On the first push of a branch, it checks the
commits that are not on any other branch. This needs the full history, so check
out the repository with `fetch-depth: 0`.

Commit message conventions are defined in
[TS-9: Version Control](https://kieranpotts.com/standards/009). Commit messages
are expected to follow this format:

```
<type>: <description>[ - <flag>]

[<body>]

[<footers>]
```

Where `<type>` is one of the following:

**Standard revision types (for code/executable repositories)**:

- `behavior`: User-facing operation change.
- `quality`: Change to a dynamic quality attribute (latency, availability,
  security, etc.), observable outside the system.
- `fix`: Defect resolution (bug, regression, vulnerability, incident).
- `step`: Incremental change toward a larger behavior change or fix (not yet
  user-facing).
- `refactor`: Improvement to internal structure without behavioral change.
- `style`: Presentation-only code changes (whitespace, formatter runs).
- `maintenance`: Required upkeep (dependencies, CI, documentation, security
  patches).
- `chore`: Small, insignificant housekeeping.
- `version`: Version bumps and release-preparation commits.
- `merge`: Merge commits (when not fast-forwarded away).
- `revert`: Reverting a prior commit.

**Extended revision types (for non-executable content repositories)**, usable
in conjunction with the standard set above:

- `create`: New content — new documents, sections, or substantial new material.
- `update`: Edits to existing content.
- `delete`: Removal of outdated or redundant content.

The action also checks that:

- The description contains only lowercase letters, digits, spaces, and common
  punctuation, and does not end with a period.
- The flag, if there is one, is `BREAKING`, `INCOMPAT`, `WIP`, `TEMPORARY`, or
  `EXPERIMENT`, or is listed in the `allow-flags` input.
- The subject line is at most 72 characters.
- A blank line separates the subject from the body.

Trailers are allowed, eg. `Closes: #123`.

`merge` and `revert` messages are exempt from these additional checks.

`validate_commit_message.py` is an exact copy of the hook from
`kieranpotts/pre-commit-hooks` v0.7.0. Do not edit it here. When a new version
of the hook is released, replace the copy.

I've also published a
[pre-commit-hook](https://github.com/kieranpotts/pre-commit-hooks/blob/dev/hooks/validate_commit_message.py),
compatible with the [pre-commit framework](https://pre-commit.com/), that does
the same checks at time of commit.

## Inputs

- `allow-flags`: Additional flags to allow, separated by spaces, eg. `DRAFT`.
  Optional.

## Usage

```yaml
name: Validate commit messages

on:
  push:
    branches:
      - dev

jobs:
  validate-commit-messages:
    name: Validate commit messages on the trunk
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Validate new commit messages
        uses: kieranpotts/actions/validate-commit-messages@latest/dev
```
