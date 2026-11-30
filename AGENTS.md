# Notifiarr wiki

MkDocs Material site at <https://notifiarr.wiki>. Pages live in `docs/pages/{client,discordbot,faq,integrations,quickstart,translations,website}/`. Setup, branching, and commit format: [CONTRIBUTING.md](CONTRIBUTING.md).

## Before you add a page

1. Search `docs/` for the topic (`rg -il <topic> docs/pages`).
2. A page covers it: extend that page. Add no new page.
3. No page covers it: add one in the matching section folder, then add it to `nav:` in `mkdocs.yml`.
4. Link new and moved pages with relative paths (`../client/install.md`).

## Facts

- Check client behavior against the Notifiarr/notifiarr Go code. No source cites in pages or PR text.
- The website is closed source. Describe its behavior. Name none of its files, commits, repo, or links, in pages or PR text.
- Keep client pages and website pages separate.

## Edits

- Change only the lines whose meaning changes.
- Style cleanup (reflow, reorder, headings, list style) goes in its own commit or its own PR, apart from fact changes.
- One topic per PR. A sweep across many pages is one PR only when every edit is the same kind of fix.

## Style

- Match the page you edit: its headings, tables, and tone.
- US English. Short sentences. ASCII only (no hook checks this, so keep it by hand).
- Admonitions as the repo uses them: `!!! info`, `!!! note`, `!!! warning`, `!!! tip`, `!!! danger`, and `??? info` for collapsed.
- Images live in `docs/assets/screenshots/<area>/` (`client`, `integrations`, `website`). Add an image only when a page references it. Reuse an existing file before adding a duplicate.

## Checks before you push

```bash
pre-commit run --all-files
python3 -m pytest tests/test_site.py
```

`requirements-dev.txt` installs `pytest` but not `pre-commit`. Install `pre-commit` yourself.

CI runs both. `pytest` builds with `mkdocs build --strict`. Add a word to `.cspell.json` only when cspell flags a real term.

## Pull requests

- Open the PR from a fork against `Notifiarr/mkdocs-wiki:main`.
- Put one line in the PR body: `AI-assisted, human-reviewed before merge.`
- Request review from `davidnewhall`.
- Maintainers squash-merge a PR once it is approved.
