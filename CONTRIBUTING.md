# Contributing

You can add a standard, or correct a page that is wrong or out of date.

## Before you add a standard

Check the [list of standards](docs/README.md) to see whether it is already there. Then check the publisher's own licence, copyright and patent pages. A standard is accepted if it is:

- free to read, with the full specification public at no cost and without a paid membership
- free to implement, royalty-free and for any purpose, including commercial use

## Add a standard

1. Choose a domain, which is one subject in one lowercase word, such as `music` or `health`. Reuse an existing one if it fits. `meta` is only for standards that are cross-domain by design, such as JSON Schema.
2. Create `docs/<domain>/<standard>/README.md`, with the standard's common short name in kebab-case as the folder name.
3. Write the page using the template in the [add-standard skill](.claude/skills/add-standard/SKILL.md#3-write-the-readme). Use your own words, and don't copy text, tables or schemas from the specification.
4. If the standard has a data model, explain it so that a newcomer can learn the domain from it. Draw the core as a Mermaid class diagram with about 5 to 12 entities, or fewer if the standard is small. Then describe the main groups of entities and add a short example of your own. The skill has [the details](.claude/skills/add-standard/SKILL.md#4-explain-the-data-model).
5. If the standard says which messages pass between the parties and in what order, add a "Message flow" section with a Mermaid sequence diagram. The skill explains [when to add one and how](.claude/skills/add-standard/SKILL.md#5-explain-the-message-flow).
6. Add a row to [docs/README.md](docs/README.md), keeping domains and standards in alphabetical order. If the domain is new, add its heading, a short paragraph that says what it covers and a link in the contents list. Also add it to the domain links in the root [README.md](README.md).

Before you open a pull request, check that every link works and that the diagrams render on GitHub.

### With Claude Code

The repository includes a skill that follows these steps. Open the repository in Claude Code and ask it to add the standard by name, or run `/add-standard <name>`. Review the result before you submit it, especially the licence terms.

## Correct a page

Link to the part of the publisher's documentation that supports the change. If you update a page to a newer version of the standard, check the rest of the page, its diagrams and its example against that version too.

## Commit messages

Use semantic commit messages, as defined by [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
