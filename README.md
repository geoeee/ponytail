# Right Size

> The smallest complete, correct, and maintainable implementation.

[![Stars](https://img.shields.io/github/stars/geoeee/ponytail?style=flat-square&color=111111&label=stars)](https://github.com/geoeee/ponytail/stargazers)
[![License](https://img.shields.io/badge/license-MIT-111111?style=flat-square)](LICENSE)

Right Size helps AI coding agents avoid over-engineering without turning
minimalism into code golf. It prefers reuse, standard libraries, native platform
features, and small conventional changes—but never at the expense of explicit
requirements, correctness, security, compatibility, accessibility, or required
tests.

This project is a fork of
[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail), evolving
its “lazy senior developer” idea into a more precise rule:

> Optimize total maintenance cost, not line count.

## Migration status

The public project name is now **Right Size**. The current code still uses the
legacy `ponytail` plugin name, commands, environment variables, configuration
paths, and package identifiers so this documentation change does not publish
installation commands that the repository cannot yet satisfy.

| Surface | Current compatibility identifier | Planned direction |
| --- | --- | --- |
| Project name | Right Size | Right Size |
| Repository | `geoeee/ponytail` | Rename separately if desired |
| Plugin and commands | `ponytail` | Migrate to `right-size` with aliases |
| Environment/config | `PONYTAIL_*`, `~/.config/ponytail` | Migrate with backward compatibility |
| Deferred-limit comments | `ponytail:` | Migrate to `right-size:` |

Renaming these runtime identifiers is a code migration, not a README-only
change. Until that migration lands, use the compatibility commands below.

## How Right Size decides

The agent first understands the task and traces the affected flow. It then stops
at the first option that fully satisfies the request:

```text
1. No change needed?        Use the behavior that already exists.
2. Already in the repo?     Reuse the existing helper, type, or pattern.
3. Standard library?        Use it.
4. Native platform?         Prefer the browser, OS, database, or framework feature.
5. Installed dependency?    Reuse it when it is the lower-maintenance choice.
6. Otherwise                Add the smallest complete, conventional implementation.
```

An earlier option wins only when it preserves the requested behavior and
relevant quality constraints. A readable ten-line implementation can be better
sized than a clever one-liner.

### Never optimize away

- explicit product requirements;
- validation at trust boundaries;
- security and authorization controls;
- error handling that prevents corruption or data loss;
- transaction, concurrency, idempotency, and migration requirements;
- public compatibility and accessibility;
- project-required observability and tests.

## Example

For a basic date field with no custom calendar behavior, prefer the platform:

```html
<!-- right-size: the browser already provides the requested behavior -->
<input type="date">
```

If the request explicitly requires a date range, disabled-date previews, custom
rendering, and keyboard behavior beyond the native control, build those
requirements instead of silently reducing the feature.

## Upstream benchmark

The repository includes Ponytail's upstream benchmark harness and historical
results. In the upstream Haiku 4.5 experiment, the skill reduced added LOC by an
average of 54% across twelve feature tasks, with the largest reductions on tasks
where native browser controls replaced custom components. Code that was already
small showed little or no reduction.

Treat those numbers as inherited upstream evidence, not as a new Right Size
benchmark. The experiment used one model, one application repository, four runs
per task, and deterministic safety checks that establish only a limited floor—not
a general “100% safe” guarantee. See
[the full methodology and limitations](benchmarks/results/2026-06-18-agentic.md).

## Install the current compatibility build

The lifecycle hooks require Node.js on `PATH`. Review and trust hooks before
enabling them.

### Claude Code

Run these as separate commands:

```text
/plugin marketplace add geoeee/ponytail
/plugin install ponytail@ponytail
```

### Codex CLI and Codex desktop

```bash
codex plugin marketplace add geoeee/ponytail
codex plugin add ponytail@ponytail
```

Open `/hooks`, inspect and trust the lifecycle hooks, then start a new task.
Restart the desktop app after installation if the plugin does not appear.

### Gemini CLI

```bash
gemini extensions install https://github.com/geoeee/ponytail
```

### Pi agent harness

```bash
pi install git:github.com/geoeee/ponytail
```

### Instruction-only use

Harnesses that read repository instructions can use [`AGENTS.md`](AGENTS.md)
without installing the plugin. Matching rule files for Cursor, Windsurf, Cline,
Copilot, Kiro, and Qoder remain in their existing directories. See
[the portability map](docs/agent-portability.md).

## Current compatibility commands

| Command | Purpose |
| --- | --- |
| `/ponytail [lite \| full \| ultra \| off]` | Report or change the current intensity |
| `/ponytail-review` | Review the current diff for unnecessary complexity |
| `/ponytail-audit` | Audit the repository for unnecessary complexity |
| `/ponytail-debt` | Collect deferred-limit comments into a ledger |
| `/ponytail-gain` | Show the inherited benchmark scoreboard |
| `/ponytail-help` | Show command help |

These names remain unchanged until the runtime migration provides working
`right-size` aliases.

## Development

After changing shared rule text, regenerate/check the platform copies and run
the test suite:

```bash
node scripts/check-rule-copies.js
npm test
```

The OpenClaw skill packages are generated from `skills/`. After changing a
skill, run:

```bash
node scripts/build-openclaw-skills.js
```

## Rebranding roadmap

The README is only the first step. A safe runtime rename should be delivered as
one tested migration:

1. Rename plugin manifests, skills, commands, files, and generated adapters.
2. Add temporary aliases for existing `/ponytail*` commands.
3. Read legacy environment variables and config paths, but write the new names.
4. Migrate state without deleting user configuration.
5. Update tests, benchmarks, uninstall behavior, and every harness adapter.
6. Remove compatibility aliases only in a later breaking release.

## Attribution

Right Size is derived from
[Ponytail](https://github.com/DietrichGebert/ponytail) by Dietrich Gebert. The
upstream repository, benchmark material, and retained implementation remain
available under the MIT License. This fork's changes are also covered by
[MIT](LICENSE).
