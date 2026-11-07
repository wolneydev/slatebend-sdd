# slatebend-sdd

> [!WARNING]
> **Beta — not production-ready.** This plugin is under active development. Commands, templates and document formats can change between versions without a migration path. Read the [disclaimer](#disclaimer) before you install it.

Spec-Driven Development (SDD) plugin for Claude Code. You send a task; the plugin guides you through spec → design → tasks → implementation → review, writes the documents, and tells you the next step after every reply.

## Install

```
/plugin marketplace add wolneydev/slatebend-sdd
/plugin install slate-sdd@slatebend-sdd
```

Run these two lines on each machine where you want the plugin. You do not need to copy files by hand.

## Use

Run one command and answer the questions:

```
/slate-sdd:sdd path/to/task.md
```

The input can be:

- a path to a `task.md` (or any `.md` / `.txt` with requirements);
- a pasted requirement or a one-line idea;
- `continue` (or nothing) to resume the active feature.

You can also talk normally ("nova feature: …", "o que falta?"). The skill starts on its own.

### What the skill does on every reply

1. **Detects the current step** from the files in `docs/` and their `status:` fields. You do not tell it where you are.
2. **Drafts the document itself** from your input, the project docs and the code.
3. **Asks only what it cannot infer**: a maximum of 3–5 questions, each with a suggested answer. Reply `ok` to accept the suggestions.
4. **Ends with a guide block**:

```
📍 Feature: 001-password-reset · Step: Spec (2/6)
✅ Done now: spec drafted with 4 ACs
❓ I need from you: 1. Link expiry time? → suggestion: 30 min
➡️ Next: reply "ok" to approve the spec and I'll write the design
```

### The flow

| Step | Output | Gate |
| --- | --- | --- |
| **Setup** | `docs/PRODUCT.md`, `PRINCIPLES.md`, `ARCHITECTURE.md`, `GLOSSARY.md`, `MEMORY.md`, `CLAUDE.md` — pre-filled from the repo | Runs once per project |
| **Triage** | `docs/specs/NNN-name/` | Small fix → `tasks.md` only · feature → full flow · open choice → adds `research.md` |
| **Spec** | `spec.md` — problem, facts & assumptions, acceptance criteria (`AC`), open questions (`Q`) | Your approval; no `blocking` `Q` open |
| **Design** | `design.md` — approach, interfaces, decisions (`D`) | Your approval |
| **Tasks** | `tasks.md` — BLUF, what / why / how, user Q&A, user flow, a checklist of tasks (`T`) with their tests, and a learning memorandum filled after implementation | — |
| **Implement** | Code, one `T` at a time; each `T` is checked only after its test passes | Stops on failure or conflict with `PRINCIPLES.md` |
| **Review** | `review.md` — each `AC` checked, test/lint/build run, findings (`F`) | Your approval |
| **Close** | `MEMORY.md` and `PRODUCT.md` updated, ADRs created | Offers the next task |

### Handoffs between steps

Each document ends with a `handoff:` YAML block for the next step: spec → design → tasks → review → close. The next step reads the block first and must use every item in it. The review ends with a traceability matrix (AC → design → task → test → result), so a requirement cannot get lost between steps. If an approved document changes, the skill sets the affected downstream documents back to draft.

### Writing style

All generated documents follow one style, aimed at the model that reads them next:

- **Clarity & precision (inspired by ASD-STE100):** short sentences, active voice, one term = one meaning, only `must / must not / may`, numbers instead of vague words.
- **First Principles:** each claim is labeled **Fact** (with source), **Assumption** (with a verification method) or **Decision** (with a reason).

The style works in the project's language.

### Other commands

- `/slate-sdd:sdd-init` — set up `docs/` explicitly. `/slate-sdd:sdd` does this automatically when `docs/` is missing.
- `/slate-sdd:sdd-feature <name | task.md | description>` — start new work explicitly.

## Update

```
/plugin update slate-sdd
```

## Repo name vs. plugin name

GitHub repo: `slatebend-sdd`. Plugin identifier (`name` in `plugin.json`): `slate-sdd`. The plugin identifier, not the repo name, sets the `/slate-sdd:...` command prefix.

## Structure

```
.claude-plugin/
  plugin.json          # manifest — name: slate-sdd (sets the /slate-sdd: command prefix)
  marketplace.json     # lets this repo serve as its own marketplace
skills/slate-sdd/
  SKILL.md             # workflow and writing-style instructions for the model
  templates/           # document templates, copied into projects
commands/
  sdd.md               # /slate-sdd:sdd — guided entry point
  sdd-init.md          # /slate-sdd:sdd-init
  sdd-feature.md       # /slate-sdd:sdd-feature
```

## Disclaimer

This project is in **beta** and is provided **"as is", without warranty of any kind**, express or implied, under the [MIT license](LICENSE). Use it at your own risk.

- **The plugin instructs an AI model to create files and to write and run code in your project.** The model can make mistakes. Review every generated document, code change and command before you accept it.
- **Use version control.** Run the plugin in a git repository with a clean working tree, so you can inspect and revert every change.
- **Do not run it unattended on production systems, production data or repositories with secrets.**
- **Expect breaking changes.** While the project is in beta, any release can change commands, templates or document formats.
- The author is not responsible for data loss, broken builds, wrong code or any other damage that results from the use of this plugin.

Bug reports and suggestions are welcome in [Issues](https://github.com/wolneydev/slatebend-sdd/issues).
