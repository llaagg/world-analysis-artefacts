# AGENTS.md

## Purpose

This is the **public, published** companion to the private
**`llaagg/world-analysis`** repository. It mirrors that repo's folder
structure and is served as a website via GitHub Pages.

## Relationship to `world-analysis`

- `world-analysis` (private) is the working repo: scripts, raw/processed
  data, and in-progress analysis.
- This repo (`world-analysis-artefacts`, public) contains only the curated,
  publication-ready output of that work: cited sources and final result
  tables with descriptions.
- Folder names and paths here must match the corresponding folder in
  `world-analysis` so the two repos stay cross-referenceable.
- Never copy scripts, raw data, drafts, or anything not meant for public
  consumption into this repo. Only finished, reviewed extracts belong here.

## Folder structure

```
<country-or-org-name>/
├── sources.md      # list of cited data sources (org, dataset, URL, access date)
├── results/        # final result tables (csv/md) with short descriptions
└── README.md       # summary of findings, linking to sources and result tables
```

- Mirror the folder name used in `world-analysis` exactly.
- Each `README.md` should be a concise, readable summary suitable for a
  general audience browsing the GitHub Pages site — not raw analysis notes.
- Result tables should each have a one- or two-sentence description of what
  they show and how they were derived (high-level, not full methodology).

## Conventions for agents working in this repo

- Only add/update a folder here after the matching analysis in
  `world-analysis` has reached a stable, reviewed conclusion.
- Keep language public-facing: no internal shorthand, no unresolved TODOs.
- Preserve source attribution for every figure/table pulled from
  `world-analysis`.
- This repo should build cleanly as a GitHub Pages site (plain Markdown is
  sufficient; no build step required unless one is explicitly set up).
