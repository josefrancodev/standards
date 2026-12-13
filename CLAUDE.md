# Standards

This repository documents existing published standards across different domains. It contains only Markdown, so there is nothing to build or test.

## Structure

- `docs/README.md`: index of all standards, by domain.
- `docs/<domain>/<standard>/README.md`: one folder per standard.
- `.claude/skills/<skill-name>/SKILL.md`: one folder per skill.

## Adding or updating a standard

Use the `add-standard` skill to add a standard. It has the openness checks, the page template and the diagram rules. Follow the same template and rules when updating a page.

- Keep `docs/README.md` in step with the folders under `docs/`, in alphabetical order.
- Check versions, licences and links on the publisher's site, because what you remember may be out of date.
- Describe standards in your own words. Never copy their text, tables or schemas.
- If the page template or rules change, update the skill, then check that `CONTRIBUTING.md` still agrees with it.

## Writing style

- Write plain, short sentences for a reader who is new to the standard.
- Use British spelling in prose (`organisation`, `licence` as a noun). The `License` label and heading keep the American spelling.
- Use sentence case for headings.
- Run the `humanizer` skill on new or rewritten prose.

## Commits

Use semantic commit messages ([Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)).
