# core

Working rules for coding agents that apply to every stack: check facts against a source before stating them,
call something done only after it was seen working, ask before actions that leave the machine, plan before
building, and investigate bugs from evidence instead of guesses.

The skills name tools by what they do, not by product. When a documentation index tool such as Context7 is
available they use it, and otherwise they fall back to the vendor's docs or mark a claim as unverified. The
optional [docs-tools](../docs-tools/README.md) plugin installs Context7. The optional [guardrails](../guardrails/README.md) plugin enforces the
attempt cap of `goal-focus` and the ban on skipped checks with hooks.

## Skills

| Skill | Use it when |
|---|---|
| `goal-focus` | starting a multi-step task, an investigation that keeps branching, or writing a reply or report to the owner |
| `agentic-pace` | estimating, phasing or dating work an agent will do, a cut or a postponement is proposed "to save time", or a plan is revised again for a question a short script would answer |
| `glossary` | a request uses a short name or abbreviation from the EU and German software and business world (R2, ptero, AVV, OSS, XRechnung) or a project term: resolve it from `docs/GLOSSARY.md` and the references, never guess, record new terms |
| `know-your-limits` | the session runs on a small or balanced model, or `AGENTS.md` asks for a cautious run: look up instead of recall, small checked steps, shipped checkers decide, hand off judgement calls |
| `agent-delegation` | deciding whether to hand work to subagents, how many, and which model tier each one runs on |
| [`t3-feature-review`](skills/t3-feature-review/SKILL.md) | a user requests a feature review in T3 Code. Offer a choice of models or a solo review. An adviser sees only a short overview, a second model checks the code and the implementing agent tests the claims. |
| `executor-spec` | a task is planned by a strong model and handed to a cheaper or open-weight executor: a self-contained spec with every decision made, protected acceptance tests, a stop-and-ask protocol, a lint, a cold read and a review with a verdict; also when you are that executor |
| `evidence-before-claims` | an answer or a change depends on how a library, framework, API, CLI flag, config key or standard behaves in the installed version |
| `verify-before-done` | you are about to report something as done, fixed or working |
| `safe-actions` | an action has effects outside the working tree: push, deploy, migrate a shared database, send mail or SMS, touch payments, secrets or infrastructure |
| `feature-planning` | a feature needs a plan that an owner approves before code is written |
| `feature-delivery` | an approved plan is being built and has to end with evidence for each done item |
| `bug-investigation` | a defect has to go from report to a failing regression test and a root-cause fix |
| `project-inception` | a project starts or has no docs: product, business and architecture specs before code, a routing table for agents |
| `learning-loop` | you were corrected or hit a non-obvious trap and the lesson has to survive the session |
| `test-strategy` | deciding what to test, how deep, which tests gate a release, and what to do with flaky tests |
| `maintainable-code` | writing or reviewing code for reuse, seams, conventions and the cost of a new abstraction or dependency |
| `agent-toolbelt` | choosing the cheapest tool to answer a question, or briefing a subagent |
| `commit-hygiene` | you write commits, rewrite branch history or write a pull request description, or set up commit checks |
| `project-scaffold` | the approved docs are in place and the app, site or worker they name has to be created: official starter, pinned version, only the approved components |
| `stack-bootstrap` | a repository needs its agent plugins and curated third-party skills set up per project, or its stack changed |
| `performance-gate` | a feature with data or traffic impact is about to be handed over, or someone asks whether it scales |
| `security-assurance` | a feature adds or changes auth, tokens, encryption, keys, signed links or TLS settings, or a text claims a security property: threat model, correct use of each technique, attack tests that must fail |

Claude Code loads a skill when the task matches its description. You can also call one directly, for example
`/core:evidence-before-claims`.

## Install

```text
/plugin marketplace add Rene-Roscher/skills
/plugin install core@rene-roscher-skills
```

## How rules are tagged

Each rule is tagged `[invariant]` (never deviate; it carries a test) or `[default]` (deviate only with an ADR that
names the trade-off). Project choices that are a matter of taste are not rules. They live in the example profile
under `templates/project-overlay/profiles/` at the repository root.

See [CHANGELOG.md](CHANGELOG.md) for changes.
