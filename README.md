# dsh-lit2md-ops

Convert papers and documents to Markdown with a local zero-credit toolchain, then write deliverables as Markdown and render editable Word equations via OMML.

Ships the `lit2md-ops` skill for [DeepSeek Harness](https://github.com/) as a DSH bundle: install once, the skill registers itself into your DSH session.

## Install

```
dsh plugin install dsh-lit2md-ops
```

## What is inside

- `skills/lit2md-ops/SKILL.md` — the operating procedure (Chinese, with trigger words)
- `index.js` — registers the skill via `ctx.skills.register()` at plugin load
- MIT licensed. No telemetry, no network calls.

## Author

ZZR-rui-997
