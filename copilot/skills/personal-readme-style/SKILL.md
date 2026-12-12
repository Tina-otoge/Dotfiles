---
name: personal-readme-style
description: "Match the author's README writing style by inspecting other repos under the same GitHub org before writing or editing a README in a personal repo."
allowed-tools: Read, Write, Edit, Bash
---
# personal-readme-style

When writing or editing a `README.md` in one of my personal repos, match the
writing style of my other repos under that same GitHub org/owner instead of
using generic LLM README templates.

## Workflow

1. Check the repo's GitHub owner/org from `git remote get-url origin`.
2. Inspect several recent non-fork repos under that same owner/org with `gh`:
   ```bash
   gh repo list <owner> --limit 20 --json name,description,isFork \
     --jq '.[] | select(.isFork == false) | "\(.name)\t\(.description // "")"'
   ```
   Fetch a handful of their READMEs (`gh api repos/<owner>/<repo>/readme --jq .content | base64 -d`),
   skipping empty READMEs and repos explicitly noted as vibecoded or AI-written.
3. Mirror the author's actual voice, structure, and formatting.

## Baseline style (Tina-otoge)

Use these rules alongside the live repo examples (and as the fallback if offline):

- **Direct opener**: 1-2 plain sentences saying what the project does. No
  feature laundry list, no marketing adjectives, no buzzwords.
- **Surgical focus**: include only what a user needs to install, configure, and
  run the project. Keep internal implementation details out of the README unless
  a user actually needs them.
- **Plain, wrapped prose**: short matter-of-fact paragraphs hard-wrapped around
  ~80 columns.
- **Minimal sentence-case headings**: e.g. `## Installing`, `## Usage` or
  `## Running`, `## Configuration`, `## Environment variables`, `## Tests`,
  `## AI use disclosure`, `## License` (only if a license file exists).
- **Consolidated code blocks**: prefer one clean shell block with inline
  `# comments` over numbered checklists with bold headers and many tiny blocks.
- **Plain bullet lists**: use simple bullets like
  ``- `VAR_NAME` (default: ...), short description`` instead of `- **Label:**`
  inline-header lists or unnecessary markdown tables.
- **No LLM tells**: no em dashes (`—`), no decorative emojis in headings, no
  filler phrases, no fabricated facts or sections.
