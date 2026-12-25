# ADF Specification

**Version: 0.1 (Draft)**
**Status: extracted from the reference implementation; normative language is aspirational until conformance fixtures pin it.**

The key words MUST, MUST NOT, SHOULD, and MAY are to be interpreted as described in RFC 2119.

---

## 1. Document format

An ADF document is plain UTF-8 text composed of an optional version line followed by sections.

### 1.1 Version line

The first line MAY be a version declaration:

```text
ADF: 0.1
```

Parsers MUST reject versions they do not support and MUST treat a missing version line as the current version.

### 1.2 Sections

A section header is a line of the form:

```text
[emoji] KEY [weight]: [inline value]
```

- `KEY` — required; `[A-Z][A-Z0-9_]*` (e.g. `ROLE`, `CONSTRAINTS`, `DEFAULT_LOAD`).
- `emoji` — optional decoration: one emoji codepoint (Emoji_Presentation or Extended_Pictographic), which may be followed by the variation selector U+FE0F. The AST keeps it as written. Decorations are presentational only; parsers MUST NOT assign them semantic meaning.
- `weight` — optional `[load-bearing]` or `[advisory]` annotation. See §1.4.
- Section bodies are the indented lines following the header, until the next header or a blank line followed by a header.

Parsing MUST be tolerant: documents with missing version lines, inconsistent decoration, or mixed content degrade gracefully rather than erroring.

Tolerant does not mean silent. A non-blank line that is not the version line belongs to no section when it comes before the first section header. It is then not part of the parsed document. This is so with or without a version line. If no line reads as a header, it applies to every such line, and the whole text is lost. One mistyped header is enough to lose a rule this way:

```text
ADF: 0.1

constraints:
  - NEVER deploy on Friday

CONTEXT:
  - Deploys need an approval
```

- Tools MUST NOT drop such lines without a warning that names them. This includes tools that give the document to an agent.
- A parser library meets this rule by making the lines available to its caller. A library MUST be able to give every line.
- The warning is reported separately from output that must be byte-exact (§4.1). A long list MAY be summarized if the warning gives the count. The reference CLI names three lines and then says "and N more".
- A tool that rewrites a document MUST NOT delete such lines unless the user explicitly asks for it.
- Tools SHOULD also warn about a line that looks like a section header but is read as body text of the section above it. What looks like one is up to the tool.

### 1.3 Content types

A section body is classified as exactly one of:

| Type | Form | Example |
|---|---|---|
| `text` | inline value and/or free-form body | `ROLE: Project development context` |
| `list` | every body line is `- item` | `- Pure functions in library packages` |
| `map` | every body line is `KEY: value` | `MAX_TOKENS: 4000` |
| `metric` | every body line is `key: value / ceiling [unit]` | `parser_loc: 214 / 247 [lines]` |

Classification is body-wide: a body where every non-blank line matches the `list` form is a list; otherwise the `metric` form is tried, then `map`, then the body falls back to `text`.

### 1.4 Weights

- **`[load-bearing]`** — binding constraint. Tools MUST surface violations of load-bearing sections (e.g. exceeded metric ceilings) as failures.
- **`[advisory]`** — guidance. Tools MUST NOT fail on advisory content.
- Unannotated sections default to advisory semantics.

### 1.5 Metrics

A metric entry `key: value / ceiling [unit]` declares a measured value against a ceiling. In a `[load-bearing]` section, `value > ceiling` is a violation. Tools that re-measure values (e.g. lines of code per file) MUST treat the document's stored value as a cache and the measured value as authoritative.

---

## 2. The manifest

A module directory contains a `manifest.adf` that routes context. Recognized sections:

```text
ADF: 0.1

ROLE: <one-line purpose of this module tree>

DEFAULT_LOAD:
  - core.adf
  - state.adf

ON_DEMAND:
  - frontend.adf (Triggers on: react, css, component)
  - security.adf (Triggers on: auth, token, secret)

BUDGET:
  MAX_TOKENS: 4000
```

- `DEFAULT_LOAD` — list of module paths (relative to the manifest's directory) loaded for every task.
- `ON_DEMAND` — list of `path (Triggers on: kw1, kw2, …)` entries loaded only when a trigger matches.
- `BUDGET.MAX_TOKENS` — advisory ceiling on the composed bundle's estimated tokens. Implementations SHOULD report utilization against it; per-module budgets MAY also be declared.

## 3. Resolution algorithm (normative)

Given a manifest and a set of task keywords (derived from the task description and/or touched file paths):

1. Initialize the resolved set with every `DEFAULT_LOAD` module.
2. Lowercase all task keywords.
3. For each `ON_DEMAND` module, for each of its triggers (lowercased): if any keyword matches the trigger, add the module and stop checking that module's remaining triggers.
4. A keyword matches a trigger when they are equal, or when one is a prefix-stem of the other — a prefix whose length is at least 66% of the full string (so `validat` matches `validation`).
5. Module order in the composed bundle follows manifest declaration order: defaults first, then matched on-demand modules.

Resolution MUST be deterministic and MUST NOT require model inference. The same manifest and keywords MUST yield the same module set in every conforming implementation.

## 4. Markdown interoperability

### 4.1 Compiling to flat files

A compiler renders a module tree to a flat vendor file (AGENTS.md, CLAUDE.md, .cursorrules, GEMINI.md):

- Output MUST begin with a generated-file banner identifying the source directory and regeneration command.
- Default modules are rendered in full, in resolution order.
- On-demand modules MUST NOT be inlined. They are listed in a fenced index (§4.2).
- Compilation MUST be deterministic: identical input trees produce byte-identical output.

### 4.2 The module index

The on-demand index is ordinary Markdown fenced by HTML comments for deterministic extraction:

```markdown
<!-- agents-modules -->
## Additional instructions

Read the matching file before working in these areas:

- `.ai/frontend.adf` — UI rules. Triggers: react, css, component
- `.ai/security.adf` — auth/secrets handling. Triggers: auth, token, secret
<!-- /agents-modules -->
```

Tools that understand the fence MAY auto-inject matching modules (per §3). Tools that do not see an ordinary instruction list that current models follow unaided — graceful degradation is a normative design goal, not an accident.

### 4.3 Migrating from flat files

A migrator splits an existing flat config into modules, classifying content by strength (imperative → load-bearing candidates; narrative → advisory) and routing by topic. Migration MUST be lossless: every source rule appears in exactly one module or is explicitly reported as dropped.

## 5. Conformance levels

| Level | Requirements |
|---|---|
| **Parser** | §1 — parses fixture documents to the canonical AST shapes, and reports the lines that belong to no section (§1.2) |
| **Resolver** | Parser + §2–3 — produces the expected module set for fixture manifests/keywords |
| **Compiler** | Resolver + §4.1–4.2 — byte-identical compiled output for fixture trees |
| **Full** | Compiler + §4.3 migration fixtures |

The fixtures in [conformance/](./conformance/) are the authoritative interpretation of this document. Where prose and fixtures disagree, fixtures win and the prose has a bug — file an issue.

---

## Changelog

- **Unreleased** — a normative change to the 0.1 draft. The version stays 0.1.
  - §1.2: a tool must warn about lines that belong to no section, and a rewrite must not delete them unless the user explicitly asks (fixtures `parser/006-unread-text`, `parser/007-no-header` and `parser/008-text-no-version`). No fixture covers the rewrite rule, as there is no conformance level for rewriting yet.
  - §5: the Parser level includes reporting these lines.
  - §1.2: the prose on `emoji` now agrees with fixture `parser/005-emoji-decoration`. The emoji may be followed by U+FE0F.
- **0.1 (draft, 2026-06)** — initial extraction from the Charter reference implementation.
