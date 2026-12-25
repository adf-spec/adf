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
    008-text-no-version/   # no version line, and text above the first section: version is null, and the text must be warned about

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
- A parser fixture without an `unread.json` expects an empty list: it fails if the implementation reports any line because it belongs to no section. Other warnings do not count.
- Fixtures are the authoritative interpretation of the spec. Where prose and fixtures disagree, the fixture is correct and the prose has a bug — file an issue.
- New fixtures require a `spec` reference in `meta.json` (e.g. `"spec": "§3.4"`).

## Running against the reference implementation

The reference implementation is [Charter](https://github.com/Stackbilt-dev/charter). Its [test suite](https://github.com/Stackbilt-dev/charter/blob/main/packages/adf/src/__tests__/spec-conformance.test.ts) runs a copy of these fixtures. Results for the library `@stackbilt/adf` on Charter's main branch (c745f89, December 2026; not in a release yet):

| Level | Result |
|---|---|
| Parser | 8 of 8, with `parseSpecAst` and `findUnreadLines` |
| Resolver | 5 of 5, with `parseAdf`, `parseManifest` and `resolveModules` |
| Compiler | 2 of 2 with `compileAdf`. The command `charter adf compile` passes 0 of 2, since it adds a block of its own under the title ([#3](https://github.com/adf-spec/adf/issues/3)) |

`008-text-no-version` is newer than that commit and was run by hand.

**Parser fixtures** — `parseSpecAst` returns the AST in the shape of `schema.json`. `findUnreadLines` returns the lines to compare with `unread.json`; the ones to compare have the kind `dropped`.

**Resolver fixtures** — `parseManifest` takes the result of `parseAdf`, and `resolveModules` takes the result of `parseManifest` and the keywords.

**Compiler fixtures** — `compileAdf` takes the path of the fixture's `.ai` directory and a function that reads a file. To see what the CLI writes, invoke from the fixture's `tree/` directory so module index paths render cwd-relative:
```bash
cd conformance/compiler/001-defaults-only/tree
charter adf compile --target agents --ai-dir .ai > /tmp/actual.md
diff /tmp/actual.md ../expected.AGENTS.md
```

## Writing a conformance runner for a new implementation

**Parser:** For each `parser/NNN-*/` fixture, parse `input.adf`, serialize to JSON, deep-equal against `expected.json`. Then compare `unread.json` with the 1-based numbers of the non-blank lines that your implementation reports because they belong to no section. A fixture without an `unread.json` means an empty list, so reporting any line of it for that reason fails the fixture too.

**Resolver:** For each `resolver/NNN-*/` fixture, load `manifest.adf` + `keywords.json`, run resolution (§3), compare ordered module list against `expected.json`.

**Compiler:** For each `compiler/NNN-*/` fixture, set cwd to `tree/`, compile with `--target agents --ai-dir .ai`, compare byte-exact against `expected.AGENTS.md`.
