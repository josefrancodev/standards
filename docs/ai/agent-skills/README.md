# Agent Skills

A format for teaching an AI agent how to do a particular task. A skill is a folder with a file of instructions, and any scripts and documents that go with them.

- **Documentation:** [Agent Skills specification](https://agentskills.io/specification), with an [overview](https://agentskills.io/home)
- **Publisher:** [Agentic AI Foundation](https://aaif.io/projects), part of the Linux Foundation. Anthropic created the format
- **Version:** none. The specification has no version numbers
- **License:** [Apache 2.0](https://github.com/agentskills/agentskills/blob/main/LICENSE) for the specification, which includes a patent licence from its contributors. The other documentation is under [CC BY 4.0](https://github.com/agentskills/agentskills/blob/main/docs/LICENSE)

## Purpose

An AI model knows a lot in general, but not how your organisation does things. You can explain that in every conversation, or give the agent one long list of instructions that it has to read each time. A skill stores the explanation once. The agent sees a short description of each skill, and reads the rest only when a task calls for it.

## When to use it

Use it for a task that comes back and has a right way to be done, such as writing a monthly report or filling in a certain form. Because a skill is only a folder, you can keep it with your code, review changes to it and share it between tools.

A skill can tell an agent how to use another system, but it doesn't connect the two. [MCP](../mcp/README.md) does that. For facts about a code project that apply to every task, use [AGENTS.md](../agents-md/README.md).

Skills can contain programs that the agent may run. Read a skill from someone else before you install it, as you would with any software.

## Context

The site lists the [products that support the format](https://agentskills.io/clients), which include coding tools and general assistants.

The specification says what is in a skill, but not where skills are kept. The project's [guide for developers](https://agentskills.io/client-implementation/adding-skills-support) describes `.agents/skills/` as a common place that several tools share.

## Data model

A skill is a folder, and the only file it must contain is `SKILL.md`. That file has two parts: a few fields that describe the skill, and the instructions. Everything else in the folder is there to support the instructions.

```mermaid
classDiagram
  class Skill["Skill folder"] {
    folder name
  }
  class SKILLmd["SKILL.md"] {
    name
    description
    license
    compatibility
    metadata
    allowed-tools
    Markdown body
  }
  class scripts["scripts/"] {
    programs to run
  }
  class references["references/"] {
    documents to read
  }
  class assets["assets/"] {
    templates and data
  }

  Skill "1" --> "1" SKILLmd : must contain
  Skill "1" --> "0..1" scripts : may contain
  Skill "1" --> "0..1" references : may contain
  Skill "1" --> "0..1" assets : may contain
```

The fields from `name` to `allowed-tools` have the standard's own names, and so do the files and folders. The other lines are descriptions.

### The description decides when a skill is used

Only two fields are required. `name` identifies the skill, in up to 64 lowercase letters, digits and hyphens. It must be the same as the name of the folder.

`description` says what the skill does and when to use it, in up to 1,024 characters. At first it is all that the agent knows about the skill besides its name, so a vague one means that the skill is never chosen. "Helps with letters" gives the agent little to go on. "Writes reminder letters for overdue library books" does better, and it helps to add the words that people are likely to use when they ask.

### Instructions and supporting files

After the fields comes the body, in ordinary Markdown. It has no fixed structure. Steps, examples and unusual cases are all useful there.

Longer material goes into separate files, which the body mentions by their path. The format suggests three folders:

- `scripts/` has programs that the agent can run, for steps that must be done the same way each time
- `references/` has documents that the agent reads if it needs them
- `assets/` has files to use in the result, such as a template or a logo

Other files and folders are allowed too.

### Loading in three stages

An agent can only keep a limited amount of text in mind, and everything that it reads takes up some of it. Skills are therefore loaded a little at a time:

1. At the start, the agent reads the `name` and `description` of every skill.
2. When a task matches a description, it reads the whole `SKILL.md` of that skill.
3. While it works, it opens the other files as the instructions call for them.

This is why the specification advises keeping `SKILL.md` under 500 lines. An agent can have dozens of skills installed and still start with only a short list of them.

### Optional fields

`license` says on what terms others may use the skill. `compatibility` names what it needs, such as a program or internet access, and most skills can do without it. `metadata` is a free list of names and values, for example for an author or a version number.

`allowed-tools` lists tools that the skill may use without asking each time. It is experimental, and not every agent supports it.

### Example

A library has a skill for reminder letters, in a folder called `overdue-letters`:

```text
overdue-letters/
├── SKILL.md
├── scripts/
│   └── list_overdue.py
└── assets/
    └── letter.md
```

This is its `SKILL.md`:

```markdown
---
name: overdue-letters
description: Writes reminder letters for overdue library books. Use when someone asks about late returns, reminders or overdue loans.
compatibility: Requires Python 3
metadata:
  author: example-library
---

# Overdue letters

1. Run `scripts/list_overdue.py` to get the late loans.
2. Write one letter for each reader, based on `assets/letter.md`.
3. List all of a reader's late books in the same letter.

Don't write to readers whose book is less than three days late.
```

At the start, the agent knows only the name and the description. When a librarian asks it to "chase the late returns", the words match and the agent reads the instructions. It then runs the script and opens the template. The script's own code never has to be read, only what it prints.

### What is left out

The page covers the whole format. The site also has advice on [writing good skills](https://agentskills.io/skill-creation/best-practices), [improving descriptions](https://agentskills.io/skill-creation/optimizing-descriptions) and [testing the results](https://agentskills.io/skill-creation/evaluating-skills). A small tool called [skills-ref](https://github.com/agentskills/agentskills/tree/main/skills-ref) checks the fields of a skill.
