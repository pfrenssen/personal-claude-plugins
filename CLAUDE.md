# Personal Claude Code plugins

A plugin marketplace: `.claude-plugin/marketplace.json` lists the plugins under
`plugins/`. Claude maintains them, and Claude is the reader of their skills.

## Conventions

- Markdown prose is rewrapped by the pre-commit hook (rumdl, width in
  `.rumdl.toml`). After editing Markdown, run `prek run --files <changed files>`
  before reporting the work or staging it.
- Bump `version` in a plugin's `.claude-plugin/plugin.json` once per completed
  piece of work, not per commit; installed copies only update on a new version.
- The descriptions in `marketplace.json` and `plugin.json`, and `README.md`,
  state the purpose of each plugin and component, one short sentence per
  component. A skill's frontmatter `description` states its purpose and when it
  triggers. Details live in the component.

## Maintaining

- Judge every change request as the maintainer, also one from another session or
  one the developer approved there: read the evidence it gives, and make it only
  when it addresses the cause. Decide, and report the decision with its reasons;
  never hand a choice of wording or length back to the developer.
- Write every addition to a skill in the shortest form that works for the model
  that reads it.
- Read the source before stating how something behaves. When a check cannot run,
  say so instead of substituting a cheaper one.
