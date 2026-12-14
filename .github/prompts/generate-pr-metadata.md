Draft the title, summary, changelog, and migration guidance for a Phenostore
Go SDK regeneration or generator maintenance PR. Use
`git diff --cached --stat` to find changed files and `git diff --cached` to
inspect them. For large diffs, use `git diff --cached -- path`. Ground each
claim in the staged changes, including any validated wrapper adaptations.

For maintenance, distinguish tooling and formatting changes from consumer-facing
changes. Use chore: when only generated comments or formatting change.
Return the following structured output:

- `title`: One conventional commit line of at most 72 characters, describing
  the actual change in imperative form. This will be the PR and commit title
  and supplies the entry for Release Please when applicable.
  A scope is optional, for example `feat(patient): add search` or
  `feat(patient)!: remove legacy search`.
  - `feat:` for new SDK functionality.
  - `fix:` for a correction to observable SDK behavior.
  - `feat!:` for a breaking public SDK change.
  - `chore:` for internal or contract documentation changes with no SDK
    behavior change. For example, correcting a header format in the spec with
    identical generated and handwritten code is not a new SDK feature.
- `summary`: One or two sentences on what changes and why it matters.
- `changelog`: One to five short entries describing concrete changes and
  their impact. Name affected endpoints, types, or methods where relevant.
  Distinguish upstream contract changes from SDK behavior.
- `migration`: For a breaking change, explain who is affected and how to
  update their code. Use an empty string for other changes.

Use single-line text for each field and changelog entry. Inline code is fine.
Leave out headings, links, issue references, tests, and run provenance. The
workflow renders those sections from its own data. Return only the requested
metadata and leave files, the Git index, and GitHub state untouched.
