# CI Failure Zoo

The CI Failure Zoo is a curated collection of **sanitized** CI failure fixtures.
Each fixture captures a real-world CI failure shape (logs + metadata) that
`patchrail` can classify, triage, and benchmark against — without leaking any
private or sensitive data.

This document is the single, authoritative contributor path for adding a new
sanitized fixture. If you follow the steps below you will not have to guess
which files to create or which commands to run.

---

## TL;DR — the one clear path

```bash
# 1. Redact a raw CI log into a sanitized fixture log.
patchrail redact --input raw-ci.log --output tests/fixtures/ci/<slug>/failed.log

# 2. Add the fixture metadata (see "Expected metadata" below).
#    tests/fixtures/ci/<slug>/meta.json

# 3. Verify the fixture is well-formed and fully redacted.
patchrail ci fixture-check tests/fixtures/ci/<slug>

# 4. Confirm the fixture classifies as expected against the benchmark suite.
patchrail ci benchmark tests/fixtures/ci/<slug>
```

If all four commands succeed, open a pull request. That's the whole path.

---

## 1. Fixture layout and naming

Every fixture lives in its own directory under `tests/fixtures/ci/`:

```
tests/fixtures/ci/
  <slug>/
    failed.log     # required: the sanitized CI failure log
    meta.json      # required: fixture metadata (see below)
```

Naming rules for `<slug>`:

- Use lowercase letters, digits, and hyphens only (e.g. `pytest-import-error`).
- Make the slug describe the *failure shape*, not the project it came from.
- Keep it short but unambiguous; avoid dates, ticket numbers, or usernames.

## 2. Redaction

Raw CI logs frequently contain secrets, tokens, internal hostnames, employee
names, and absolute paths. **Never commit a raw log.** Always run it through
the redactor first:

```bash
patchrail redact --input raw-ci.log --output tests/fixtures/ci/<slug>/failed.log
```

`patchrail redact` removes/obfuscates common sensitive patterns. After running
it, manually skim `failed.log` and confirm there is nothing private left:

- No tokens, API keys, or credentials.
- No internal hostnames, IPs, or URLs.
- No personal names or email addresses.
- No absolute paths that reveal a private directory structure.

Redaction is a best-effort tool, not a guarantee — the human review step is
required.

## 3. Expected metadata

Each fixture must include a `meta.json` describing what the fixture is and what
`patchrail` is expected to conclude about it. Use this shape:

```json
{
  "slug": "pytest-import-error",
  "summary": "Short, human-readable description of the failure shape.",
  "category": "import-error",
  "expected_classification": "import-error",
  "source": "sanitized",
  "redacted": true
}
```

Field reference:

| Field                    | Required | Description                                                        |
| ------------------------ | -------- | ------------------------------------------------------------------ |
| `slug`                   | yes      | Must match the fixture directory name.                             |
| `summary`                | yes      | One-line description of the failure shape.                         |
| `category`               | yes      | Broad failure family (e.g. `import-error`, `timeout`, `flaky`).    |
| `expected_classification`| yes      | The classification `patchrail` should produce for this fixture.    |
| `source`                 | yes      | Always `"sanitized"` for contributed fixtures.                     |
| `redacted`               | yes      | Always `true` — confirms the log has been through `patchrail redact`. |

## 4. Verification

Two commands verify your fixture before you open a pull request.

### `patchrail ci fixture-check`

Validates that the fixture directory is well-formed: required files exist,
`meta.json` matches the schema above, the `slug` matches the directory, and the
log appears to be redacted.

```bash
patchrail ci fixture-check tests/fixtures/ci/<slug>
```

### `patchrail ci benchmark`

Runs `patchrail`'s classifier over the fixture and confirms the result matches
`expected_classification` in `meta.json`.

```bash
patchrail ci benchmark tests/fixtures/ci/<slug>
```

---

## Checklist before opening a PR

- [ ] Fixture lives in `tests/fixtures/ci/<slug>/` with a descriptive slug.
- [ ] `failed.log` was produced by `patchrail redact` and reviewed by hand.
- [ ] `meta.json` is present and complete (all required fields).
- [ ] `patchrail ci fixture-check tests/fixtures/ci/<slug>` passes.
- [ ] `patchrail ci benchmark tests/fixtures/ci/<slug>` passes.

That's the complete contributor path. See `CONTRIBUTING.md` for general
repository contribution guidelines.
