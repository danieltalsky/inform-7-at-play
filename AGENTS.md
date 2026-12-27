# Working in this repository

## Main branch

`maestra` is this repository's main/default branch. References to "main" mean
`maestra`; do not create or rename a branch to `main`.

## Change workflow

Use feature branches and pull requests targeting `maestra`. Do not push
directly unless explicitly asked. Both verification jobs must pass before
deployment. See `.github/workflows/verify-and-publish.yml`.

## Repository organization

See [CONTRIBUTING.md](CONTRIBUTING.md) for the repository map. Website export,
themes, assets, and deployment belong in `publishing/`; Inform compilation and
transcript generation remain in `prototype/`. Keep their entry points and CI
checks independent. Reader content lives in `book/`; the root README is the
project overview. Source paths under `book/` must not add a `book/` prefix to
published chapter URLs.

## Inform 7 reference

Before answering Inform questions or editing Inform examples, read
[the compact reference](references/inform7/README.md). Read only the additional
file relevant to the task:

- [Language scope](references/inform7/scope.md): independent capability map;
  use for “what is missing?” reviews, without assuming every feature belongs in
  an introductory explanation.
- [Troubleshooting](references/inform7/troubleshooting.md): symptoms, causes,
  fixes, and exact documentation sections.
- [Source map](references/inform7/sources.md): installed official manuals,
  official website, community guides, extensions, and selected game sources.

Use these notes first, then the relevant official section. The installed
documentation and Standard Rules may be read directly; their paths are in the
source map. Check subtle claims against the version actually compiled:
[prototype/toolchain.json](prototype/toolchain.json) currently pins Inform
10.1.2 / Inform 6 6.41. Historical books, forum posts, extensions, and games
are not automatically compatible. Do not upgrade the toolchain to fit an example.

Aaron Reed's local book, if present, has navigation at
`references/aaron-reed/topics.md` and `index.md`. Read targeted pages only.
That directory is gitignored private research material; do not commit or publish
the book or its extraction. Write original explanations and examples.

For executable chapter examples, follow [prototype/README.md](prototype/README.md):
preserve sample IDs, update catalog recipes when needed, compile/play the changed
example, and regenerate affected transcripts rather than inventing output.
Distinguish verified behavior from an untested suggestion. Keep reference updates
compressed, source-linked, and specific to reusable language knowledge.

## Local tools and verification

- Use uv exclusively for Python. Run `uv sync --locked` to set up the root
  `.venv`. Run Python only through `uv run --project . python ...` from
  this root. Put dependency groups before `python`. Use `--group build`
  for the console interpreter and `--group publishing` for the website.
- If uv's default cache is inaccessible, set
  `$env:UV_CACHE_DIR = "$PWD/.uv-cache"` in PowerShell.
- For website changes follow [the publishing guide](publishing/README.md).
  Run `uv run --project . --group publishing python -m unittest publishing.test_builder`
  and `uv run --project . --group publishing python -m publishing.build`.
  Inspect the affected pages in `dist/`.
- For runner changes use
  `uv run --project . python -m unittest discover -s prototype -p test_runner.py`.
  Follow the prototype guide for compilation and transcript checks.
- Use mise for other general-purpose language runtimes. Keep the dedicated
  Inform toolchain and its checksums pinned as described above.
