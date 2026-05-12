# SpecSkill — AI Spec Interviewer

A skill/command for Claude Code, Codex, OpenCode, and GitHub Copilot CLI that **interviews you to produce exhaustive, implementation-ready software specifications** in the style of RFC documents and the [OpenAI Symphony SPEC.md](https://github.com/openai/symphony/blob/main/SPEC.md).

The skill asks structured questions across 10 interview phases — covering system purpose, domain model, workflows, configuration, error handling, observability, and more — then generates a spec detailed enough to build from without any further clarification.

---

## What It Produces

A numbered Markdown spec document with:

- **RFC 2119 normative language** (`MUST`, `SHOULD`, `MAY`, `OPTIONAL`, etc.)
- **Problem Statement** with context and motivation
- **Goals and Non-Goals** with explicit scope boundaries
- **System Overview** — components, abstraction layers, external dependencies
- **Core Domain Model** — entities with all fields, types, identifiers, and relationships
- **Detailed behavioral algorithms** — step-by-step sequences for every workflow
- **State machines** — states, transitions, and triggers
- **Configuration schema** — all fields with types, defaults, and dynamic-reload semantics
- **Error taxonomy** — named error classes, retry/backoff formulas, recovery behavior
- **Observability** — required logs, metrics, and status surfaces
- **Implementation-defined behaviors** — explicitly documented choice points
- **Open questions** — unresolved decisions flagged for the team

---

## Installation

### Claude Code

Copy `.claude/` into your project root (or into `~/.claude/` for global availability):

```bash
cp -r .claude/ /your/project/.claude/
# or globally:
cp -r .claude/ ~/.claude/
```

**Usage:** Type `/spec` in Claude Code. Optionally pass a brief description:
```
/spec a background job runner that polls GitHub Issues and dispatches coding agents
```

---

### Codex (OpenAI)

Copy `AGENTS.md` into your project root or working directory:

```bash
cp AGENTS.md /your/project/AGENTS.md
```

Codex reads `AGENTS.md` automatically when it exists in the working directory.

**Usage:** Ask Codex to write a spec:
```
write a spec for my new service
```
or
```
spec: a multi-tenant webhook delivery system
```

---

### OpenCode

Copy the instructions file into your project's `.opencode/` directory:

```bash
mkdir -p /your/project/.opencode/instructions
cp .opencode/instructions/spec.md /your/project/.opencode/instructions/spec.md
```

**Usage:** Ask OpenCode:
```
help me spec out a distributed task queue
```

---

### GitHub Copilot CLI

Copy the skill into its own subdirectory under the Copilot skills directory (the file must be named `SKILL.md`):

```bash
mkdir -p ~/.copilot/skills/spec
cp copilot-skill.md ~/.copilot/skills/spec/SKILL.md
```

If Copilot CLI is already running, reload skills with `/skills reload`.

**Usage:** Invoke the skill in your Copilot CLI session:
```
write a spec for my service
```
or use phrases like "create a spec", "spec out", "generate a specification". You can also invoke it explicitly:
```
Use the /spec skill to write a spec for my service
```

---

## How the Interview Works

The skill conducts a **10-phase interview** before writing a single line of spec:

| Phase | Topic | Key Questions |
|-------|-------|--------------|
| 1 | Foundation | Name, purpose, problem, system type, environment |
| 2 | Goals & Non-Goals | Must-haves, explicit exclusions, hard constraints |
| 3 | Users & Trust | Roles, permissions, auth model, compliance |
| 4 | Domain Model | Entities, fields, identifiers, relationships |
| 5 | Workflows | Step-by-step sequences, state machines, concurrency |
| 6 | Integrations | External systems, APIs exposed, protocols, extension points |
| 7 | Configuration | Schema, defaults, secret handling, dynamic reload |
| 8 | Error Handling | Failure modes, retry/backoff, recovery after restart |
| 9 | Observability | Logs, metrics, status surface |
| 10 | Edge Cases | Tricky behaviors, implementation-defined choices, open questions |

After all phases, the skill presents a **completeness checklist** and waits for your confirmation before generating the spec.

---

## File Structure

```
SpecSkill/
├── README.md                          # This file
├── spec-interviewer-prompt.md         # Full core prompt (reference / embed in custom tools)
├── copilot-skill.md                   # GitHub Copilot CLI skill
├── AGENTS.md                          # Codex / OpenAI Codex agent instructions
├── .claude/
│   └── commands/
│       └── spec.md                    # Claude Code /spec slash command
└── .opencode/
    └── instructions/
        └── spec.md                    # OpenCode instructions
```

---

## Example Output Structure

```markdown
# Payment Gateway Specification

Status: Draft v1 (language-agnostic)
Purpose: Define a service that routes payment transactions to provider adapters with retry, idempotency, and observability.

## Normative Language
...

## 1. Problem Statement
...

## 2. Goals and Non-Goals
### 2.1 Goals
- The gateway MUST route transactions to the correct provider adapter based on payment method.
- The gateway MUST guarantee at-least-once delivery with idempotency keys.
...

## 3. System Overview
### 3.1 Main Components
1. `Router` — selects the target provider adapter from transaction metadata.
2. `Adapter Registry` — maps provider identifiers to adapter implementations.
...

## 4. Core Domain Model
### 4.1 Entities
#### 4.1.1 Transaction
Fields:
- `id` (string) — UUID v4. Globally unique.
- `idempotency_key` (string) — Client-supplied deduplication key. Max 255 chars.
...
```

---

## Tips for Best Results

- **Start with a sentence.** Even a vague description helps the interviewer ask better first questions.
- **Answer thoroughly.** The more detail you provide, the fewer follow-up questions you'll get.
- **Say "skip" or "not applicable"** for questions that don't apply to your system — the skill will mark them as out-of-scope.
- **Use "implementation-defined"** when a behavior should be left to the implementor.
- **Review the completeness checklist carefully.** Missing items here mean gaps in the spec.

---

## Inspiration

Spec style modeled after [OpenAI Symphony SPEC.md](https://github.com/openai/symphony/blob/main/SPEC.md) and [IETF RFC format](https://www.ietf.org/rfc/rfc2119.txt).
