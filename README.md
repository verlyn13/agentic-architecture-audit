# Agentic Architecture Audit

Instructions you give a coding agent so that it checks what a project says about
itself against what is actually in the code. The agent reads; it doesn't change
your source files. Every problem it reports has to come with the file, the line
numbers and the command that found it.

I wrote it for projects like my own, built largely with AI agents. Code like that
can look finished while its documentation, its tests and its safety rules have
quietly stopped matching.

## A real example

[`shelltutor`](https://github.com/jefahnierocks/shelltutor) is a small Unix course I
maintain. Its first audit, in May 2026, turned up seven problems. One was on the
welcome screen: it promised learners more protection than the practice shell gave
them. It said nothing they typed could break anything, but commands typed there run with
the learner's normal access to the computer.

You can read [the one-page summary](https://github.com/jefahnierocks/shelltutor/blob/main/audit/2026-05-21/SUMMARY.md)
or [all seven findings](https://github.com/jefahnierocks/shelltutor/blob/main/audit/2026-05-21/10-findings.md).

## How it works

There are two passes, on purpose. An agent asked to explore and judge at the same
time tends to confirm what it already expects.

1. **Profile.** [`profile-directive.md`](profile-directive.md) has the agent write
   down what the project claims to be: its tools, its parts, its rules.
2. **Audit.** [`audit-spec.md`](audit-spec.md) has it test those claims in eleven
   phases. They cover how the code is divided, what each agent is allowed to do,
   where data is kept, and whether anything would catch a regression.

The result is a dated folder of findings, ranked by how much they matter, with
suggested automatic checks so the same problem doesn't come back.

## Try it

1. Copy this repository into or beside the project you want to check.
2. Ask your coding agent to follow `profile-directive.md`, then read what it wrote.
3. Start the audit with [`companions/kickoff-prompt.md`](companions/kickoff-prompt.md).
4. Read `audit/<date>/SUMMARY.md` first.

The [plain-language explainer](companions/explainer.md) covers what to expect.

## Status and limits

- **Current release:** package 1.5.0, June 2026. The [changelog](CHANGELOG.md) records what
  changed and why.
- **Tested on:** my own projects. I don't have results from anyone else's yet.
- **Not yet tried against:** the [July 2026 revision](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
  of the Model Context Protocol, which changed a lot. The audit asks the agent to look
  up the current version of each standard before it starts, but I haven't run it on a
  project that uses the new one.
- **What it can't do:** an agent carries out the audit, so it can miss things or be
  wrong. The citations are there so you can check.

## Repository layout

| File | Role |
| --- | --- |
| [`profile-directive.md`](profile-directive.md) | **Authority** — Project Profile Discovery Directive v1.6. Run first. |
| [`audit-spec.md`](audit-spec.md) | **Authority** — Agentic Architecture Audit Specification v3.5. Run second. |
| [`AGENTS.md`](AGENTS.md) | Canonical, cross-agent instructions for working in this repo (`CLAUDE.md` imports it). |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to contribute: the quality gate, change workflow, and release/provenance discipline. |
| [`SECURITY.md`](SECURITY.md) | Security scope and private vulnerability reporting. |
| [`companions/explainer.md`](companions/explainer.md) | Plain-language explanation of what the audit does. |
| [`companions/kickoff-prompt.md`](companions/kickoff-prompt.md) | Copy/paste prompt for the audit agent. |
| [`MANIFEST.md`](MANIFEST.md) | Drift control: authority versions and companion targets. |
| [`CHANGELOG.md`](CHANGELOG.md) | Package history and authority-text lineage. |
| [`DECISIONS.md`](DECISIONS.md) | Standing decision ledger (durable `D-NNN` ids): queued proposals, rejections, open questions. ADRs in [`adr/`](adr/0001-agent-operability-as-theme.md) carry the full rationale. |
| [`CITATION.cff`](CITATION.cff) | How to cite this methodology. |
| [`LICENSE`](LICENSE) | Apache-2.0. |
| [`examples/`](examples/README.md) | A real, public run of this audit. |
| [`scripts/check_drift.py`](scripts/check_drift.py) | Drift linter (self-audit 2026-06-07/FF-004; self-test 2026-06-08/FF-001): companion/version consistency + link resolution, enforced in CI. |
| [`.agents/skills/`](.agents/skills/run-agentic-audit/SKILL.md) | Portable cross-agent skill: run the audit (a thin wrapper that defers to the kickoff prompt). |

The root holds exactly what has authority. `companions/` makes the authority/derived
distinction physical — a core idea of the package itself.

## Versions

Authority versions are declared inside each text and tracked in `MANIFEST.md`.
Releases are tagged. If a companion document conflicts with an authority text, the
authority text wins.

Apache-2.0.
