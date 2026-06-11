# ADF Conformance Suite

> Status: scaffold — fixtures land with spec 0.1 final.

Language-agnostic fixtures that pin the spec's behavior. An implementation conforms at a given level (Parser / Resolver / Compiler / Full — see [SPEC.md §5](../SPEC.md#5-conformance-levels)) when it reproduces every expected output at that level.

## Planned layout

```text
conformance/
  parser/
    001-version-line/
      input.adf          # document under test
      expected.json      # canonical AST
    002-weights/ …
  resolver/
    001-default-only/
      manifest.adf
      keywords.json      # input task keywords
      expected.json      # resolved module paths, in order
    002-prefix-stem/ …
  compiler/
    001-basic-tree/
      tree/              # .ai/ fixture directory
      expected.AGENTS.md # byte-exact compiled output
  migration/
    001-flat-claude-md/
      input.CLAUDE.md
      expected-tree/
```

## Rules

- Expected outputs are byte-exact. Normalize to `\n` line endings before comparison.
- Fixtures are the authoritative interpretation of the spec; prose/fixture conflicts are spec bugs.
- New fixtures require a spec reference in the fixture's `meta.json` (`"spec": "§3.4"`).

## Running

Each implementation ships its own runner. The reference implementation's runner lives in the [Charter](https://github.com/Stackbilt-dev/charter) repo and consumes this directory directly.
