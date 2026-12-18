# Repository Instructions

This repository is a Quarto book project for *Human Neuroimaging with MRI: A Primer*.

## Global rules

- Keep edits minimal, localized, and consistent with the existing book structure.
- Treat this as an early-draft book repository that will evolve quickly; do not assume missing content is accidental.
- Keep the repository limited to Quarto book source, shared notes, and assets used by those notes. Original teaching slide decks and their working assets remain in instructor-managed local directories unless there is a specific reason to version them here.
- Do not invent file paths, filenames, labels, or configuration keys; verify against the repository first.
- Preserve existing conventions for chapter files, resource files, image locations, and cross-reference prefixes.
- Prefer Quarto-native syntax and existing project patterns over custom HTML or ad hoc formatting.
- Be explicit about HTML-versus-PDF behavior when a change is format-specific.
- If a build or render issue appears, ask for the relevant file and the exact error text rather than guessing.
- Keep LaTeX math syntax (`$...$` and `$$...$$`) and Quarto inline code/cross-references (`@fig-*`, `@eq-*`, `@sec-*`) completely intact unless explicitly asked to modify them. Do not convert LaTeX math into raw text or HTML entities.

## Repository layout

- Source chapters live in `chapters/`, named `<part>-<NN>-<topic>.qmd` (prefixes: `inst`, `sig`, `img`, `brain`, `func`, `data`, `vis`, `dmri`, `qmri`, `app`) with zero-padded part dividers `part01-*.qmd` through `part10-*.qmd`.
- Chapter-specific resources live in `chapters/resources/`.
- Image assets used by the book live in `chapters/images/`.
- Shared styles live in `styles/`.
- Utility scripts live in `utility/` and should write generated output to `local/`.
- Published MATLAB tutorial HTML lives in `code/`. The runnable `.m`/`.mlx` source, data, and utility functions live in the separate `teachmri` GitHub repository and are not versioned here — see `.github/skills/matlab-evaluation/SKILL.md` for the publish workflow.
- Quarto configuration lives in `_quarto.yml`.

## Image assets

- Store exported image derivatives used by the notes in `chapters/images/`; do not add slide-source files by default.
- Prefer PNG for diagrams, plots, annotations, and text-heavy slide exports; use SVG only when it remains genuinely vector and renders cleanly; use JPEG mainly for photographs.
- Prefer chapter-based filenames of the form `chNN-topic-description.ext`; reserve `partN-topic-description.ext` for part-level overview or divider images.

## Tooling and workflow expectations

- Use Quarto for rendering and debugging book content.
- Use `rg` instead of `grep` and `fd` instead of `find` when searching the repository from the terminal.
- Keep BibTeX-related edits consistent with the existing `paperpile.bib` and `references.bib` workflow — see `.github/skills/bib-crossref-indexing/SKILL.md` for how these two files divide responsibility and stay in sync with the shared master library used by the other book projects.
- When searching the repository, prefer using `rg` and `fd` commands in read-only terminal passes to inspect context before editing files.

## Skill activation

Use the task-specific skills in `.github/skills/` when the request matches one of these workflows:

- Quarto authoring and chapter formatting
- Interactive figures, WebAssembly (`qMRust`) simulations, Canvas/WebGL explainers (`prf-explainer`), and Manim animations (`interactive-figures`)
- PPTX slide extraction and conversion into Quarto content
- Standalone HTML publishing and upload
- MATLAB tutorial evaluation and publishing (`code/`, `teachmri` repo)
- Bibliography file coordination — adding sources, syncing `paperpile.bib` from the shared master, or diagnosing a broken citation (`bib-crossref-indexing`)
- Backward-pointing chapter cross-references for a review/recap chapter (`crossref-indexing`)
- Git branches, commits, pushing, and pull requests (`git-workflow`)

## Git workflow

**Never push directly to `main`.** All work must be conducted on a feature branch and merged exclusively via a pull request (PR) on GitHub (<https://github.com/wandell/MRI-2026>).

1. **Branch:** Always branch from an up-to-date `main`: `git checkout main && git pull origin main`, then `git checkout -b <branch-name>`.
2. **Commit:** Keep commits localized and descriptive. Do not commit build artifacts (`_book/`, `.quarto/`).
3. **Push:** Push the feature branch to origin: `git push -u origin <branch-name>`.
4. **Open PR:** Create a pull request for review on GitHub using `gh pr create --web` (or `gh pr create --fill` and share the PR URL).
5. **Review & CI:** Allow GitHub Actions (`ci.yml`) to render the book and verify internal links on the PR.
6. **Merge & Cleanup:** Complete the merge on GitHub. Once merged (or before starting a new task while still on a merged feature branch), run `utility/git_post_merge_cleanup.sh` to automatically switch to `main`, pull `origin/main`, and prune merged local branches.
See `.github/skills/git-workflow/SKILL.md` for complete operating procedures.
