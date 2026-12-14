# AGENTS.md

A Markdown file in which a software project tells AI coding agents how to work on it. It plays the part of a README, with the agent as its reader.

- **Documentation:** [agents.md](https://agents.md/)
- **Publisher:** [Agentic AI Foundation](https://aaif.io/projects), part of the Linux Foundation
- **Version:** none. The format has no version numbers
- **License:** [MIT](https://github.com/agentsmd/agents.md/blob/main/LICENSE). It has no separate patent terms, and a search found no patent claims against the format

## Purpose

A coding agent arrives in a project knowing nothing about it. It needs to learn how to run the tests, which folders to leave alone and what the team expects of a change. Each tool used to look for this in a file of its own, so teams kept several copies of the same advice. `AGENTS.md` gives every tool one file name to look for.

## When to use it

Use it when people work on your code with coding agents, above all if they use different ones. Write down what a new colleague would have to be told, such as commands, conventions and known traps.

It is advice, and nothing in the format enforces it. Rules that must hold belong in tests, permissions or checks on the server. Don't put passwords or keys in it either, because it is stored with the code. For instructions that matter only to one kind of task, an [agent skill](../agent-skills/README.md) is a better fit, because the agent loads it only when needed.

## Context

The [project's site](https://agents.md/) lists the tools that read the file, such as Codex, Cursor, Jules and GitHub Copilot's coding agent. Some need a setting first, so check the instructions of the one you use.

`README.md` is still the place for what people need to know. `AGENTS.md` holds the details that would clutter it.

## Data model

There is very little to model. The file is ordinary Markdown with no required headings or fields. The format settles only what the file is called, where it goes and which one counts when there are several.

```mermaid
classDiagram
  direction LR
  class Folder {
    path
  }
  class AgentsFile["AGENTS.md"] {
    Markdown text
  }
  class CodeFile["Code file"] {
    path
  }

  Folder "1" --> "0..*" Folder : contains
  Folder "1" --> "0..1" AgentsFile : may hold
  Folder "1" --> "0..*" CodeFile : contains
  AgentsFile "0..1" --> "0..*" CodeFile : guides
```

Apart from `AGENTS.md`, the names in the diagram are our own.

### Which file applies

The first `AGENTS.md` goes in the top folder of the project. A large project can have more of them, for example one in each package. The agent follows the one nearest to the file that it is changing, so a package can have its own rules.

What the user asks for in the conversation comes before any of these files.

The site doesn't say whether an agent should also read the files further up. Tools can differ here, so check yours before you rely on it, or repeat the rules that must always apply.

### Example

A library keeps its catalogue website and its loans service in one project. This is the file in the top folder:

```markdown
# Library catalogue

The website is in `web/` and the loans service is in `loans/`.

## Commands

- Install: `npm ci`
- Test: `npm test`

## Conventions

- Write dates as `YYYY-MM-DD`.
- Never edit `web/generated/`. Run `npm run build:types` instead.
```

The loans service is written in another language, so it has its own file, `loans/AGENTS.md`:

```markdown
# Loans service

- Test: `pytest`
- Use made-up readers in tests, never real ones.
```

An agent that changes `web/search.js` follows the first file and runs `npm test`. One that changes `loans/renewals.py` follows the second, because it is nearer, and runs `pytest`. If the user asks it to skip the tests this time, that request wins.

### What is left out

The [site](https://agents.md/) also suggests sections to write and explains how to move from an older file name. How each tool finds and combines the files is up to the tool.
