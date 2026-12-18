# AggioCad

Instructions for any AI model or coding agent working in this repository (Claude
Code, Codex, Cursor, Copilot, Gemini...). There is no `CLAUDE.md`: Claude Code
reads this file too.

This repository is the public home of AggioCad for its **users**: the README
(`README.md` in English, `README.fr.md` in French), the licence, the pictures of
the README (`images`) and the releases (the setup and What's New), published by
`.github/workflows/release.yml` of
[AggioCad.bundle](https://github.com/Aggio-Labs/AggioCad.bundle). It holds no
code.

- The code, the docs and the conventions are in **AggioCad.bundle**: read its
  `AGENTS.md` and its conventions (`Conventions/README.md`) before any change,
  here too. A change to AggioCad itself is made there.
- The README speaks to users only: what AggioCad does, how to install it and get
  started, in plain words. Programmers are sent to AggioCad.bundle, whose README
  is theirs.
- `README.md` and `README.fr.md` are changed together, and say the same thing.
- Every file follows the conventions of Aggio Labs
  (<https://github.com/Aggio-Labs/.github/tree/main/conventions>): Git, Files
  and Markdown. Their settings are exact copies of those of `Aggio-Labs/.github`:
  `.editorconfig`, `.gitattributes` (this repository adds nothing below their
  line `# --- This repository ---`) and `.markdownlint.jsonc`. Check with
  `npx markdownlint-cli2@latest "**/*.md"`; the *Markdown* workflow calls the
  shared one on each push.
- The product is named AggioCad; DynALisp is only the name of one of its
  modules.
- The pictures of `images` are copies of those of AggioCad.bundle (the banner
  from `Contents/Resources/Icons`), never edited here: copy them again when they
  change there.
- Branches and commits follow the Git convention of Aggio Labs: a branch made
  from `main` (`docs/<name>`...), files staged by path, never a force push.
  Merging into `main` and publishing a release are the owner's call.
