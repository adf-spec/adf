# ADF Conformance Suite

Language-agnostic fixtures that pin the normative behavior of the ADF specification. An implementation conforms at a given level when it produces byte-identical expected outputs for every fixture at that level.

Conformance levels are defined in [SPEC.md §5](../SPEC.md#5-conformance-levels).

## Layout

```text
conformance/
  schema.json              # JSON Schema for the canonical AST (parser fixtures validate against this)

  parser/                  # Level: Parser — §1
    001-minimal/
      input.adf            # document under test
      expected.json        # canonical AST per schema.json
      meta.json            # { description, spec } — human context, not part of the test
    002-section-types/     # all four body types: text, list, map, metric
    003-weights/           # load-bearing, advisory, unannotated
    004-no-version/        # missing version line → version: null in AST
    005-emoji-decoration/  # emoji on header, captured but semantically inert
    006-unread-text/       # text above the first section: not in the AST, but must be warned about
      unread.json          # the 1-based lines that belong to no section
    007-no-header/         # no line reads as a header: no sections, and every line of text must be warned about

  resolver/                # Level: Resolver — §2–3
    001-default-only/
      manifest.adf         # manifest under test
      keywords.json        # input task keywords (string array)
      expected.json        # resolved module list (string array, ordered)
      meta.json
    002-exact-trigger/     # keyword exactly matches a trigger
    003-prefix-stem/       # 66% prefix-stem rule (e.g. "validat" matches "validation")
    004-no-match/          # no keyword matches any trigger → only defaults
    005-multi-trigger/     # module with multiple triggers, stops at first match

  compiler/                # Level: Compiler — §4.1–4.2
    001-defaults-only/
      tree/                # fixture source tree
        .ai/
          manifest.adf
          core.adf
          state.adf
      expected.AGENTS.md   # byte-exact compiled output
      meta.json
    002-with-module-index/ # ON_DEMAND modules produce the agents-modules fence (§4.2)
```

## Rules

- Expected outputs are byte-exact. Normalize to `\n` line endings before comparison.
- `meta.json` is informational — it is not read by test runners.
- A parser fixture without an `unread.json` expects an empty list: a warning about a line in it is a failure.
- Fixtures are the authoritative interpretation of the spec. Where prose and fixtures disagree, the fixture is correct and the prose has a bug — file an issue.
- New fixtures require a `spec` reference in `meta.json` (e.g. `"spec": "§3.4"`).

## Running against the reference implementation

The reference implementation is [Charter](https://github.com/Stackbilt-dev/charter). Its test suite does not run these fixtures yet ([charter#550](https://github.com/Stackbilt-dev/charter/issues/550)). Run by hand against its main branch (d083f3e, December 2026):

| Level | Result |
|---|---|
| Parser | 5 of 7, after converting Charter's AST to the shape in `schema.json` (below). `004-no-version` fails: Charter reports a missing version line as `0.1`, not `null`. `005-emoji-decoration` fails: Charter drops the variation selector (U+FE0F) from the emoji |
| Resolver | 5 of 5 |
| Compiler | 0 of 2 with the command below, since the CLI adds a block of its own under the title ([#3](https://github.com/adf-spec/adf/issues/3)). The library function `compileAdf`, without that block, passes both |

Levels build on each other ([SPEC.md §5](../SPEC.md#5-conformance-levels)), so Charter does not fully meet any level yet.

**Parser and resolver fixtures** — call `parseAdf`, `parseManifest` and `resolveModules` from `@stackbilt/adf` as described in the next section. Charter has no converter for the AST yet. For every parser fixture, `findUnreadLines` returns the lines to compare with `unread.json`; the ones to compare have the kind `dropped`. In each section, `decoration` is `emoji` and `content.type` is `type`. `body` is `content.items` for a list, `content.entries` for metrics, and `content.entries` as an object for a map. Text on one line goes in `inline`, with an empty `body`.

**Compiler fixtures** — invoke from the fixture's `tree/` directory so module index paths render cwd-relative:
```bash
cd conformance/compiler/001-defaults-only/tree
charter adf compile --target agents --ai-dir .ai > /tmp/actual.md
diff /tmp/actual.md ../expected.AGENTS.md
```

## Writing a conformance runner for a new implementation

**Parser:** For each `parser/NNN-*/` fixture, parse `input.adf`, serialize to JSON, deep-equal against `expected.json`. Then compare `unread.json` with the 1-based numbers of the non-blank lines that your implementation reports because they belong to no section. A fixture without an `unread.json` means an empty list, so a false warning fails the fixture too.

**Resolver:** For each `resolver/NNN-*/` fixture, load `manifest.adf` + `keywords.json`, run resolution (§3), compare ordered module list against `expected.json`.

**Compiler:** For each `compiler/NNN-*/` fixture, set cwd to `tree/`, compile with `--target agents --ai-dir .ai`, compare byte-exact against `expected.AGENTS.md`.
