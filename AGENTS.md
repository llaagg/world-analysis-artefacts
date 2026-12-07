# AGENTS.md

## Purpose

This is the public, published companion to the private
**`llaagg/world-analysis`** repository. It mirrors that repo's folder
structure and is served as a website via GitHub Pages.

**All analysis lives in the working repository:**
<https://github.com/llaagg/world-analysis/>.
**All publication artefacts, including articles and their publication-ready
data, live here:**
<https://github.com/llaagg/world-analysis-artefacts>.

## Relationship to `world-analysis`

- `world-analysis` (private) is the home for analysis, scripts, raw/processed
  working data, and in-progress work.
- This repo (`world-analysis-artefacts`, public) contains the reviewed,
  publication-ready articles and supporting data, including cited sources and
  final result tables with descriptions.
- Folder names and paths here must match the corresponding folder in
  `world-analysis` so the two repos stay cross-referenceable.
- Never copy scripts, raw or intermediate working data, drafts, or anything
  not meant for public consumption into this repo. Only finished, reviewed
  extracts belong here.

## Folder structure

```
<region>/
└── <subject>/
    ├── sources.md  # cited data sources (org, dataset, URL, access date)
    ├── results/    # final result tables (csv/md) with short descriptions
    └── README.md   # summary linking to sources and result tables
```

- Mirror the complete region/subject path used in `world-analysis` exactly.
- Use lowercase, hyphenated region names such as `europe`, `asia`, `africa`,
  `north-america`, `south-america`, `oceania`, or `global` for worldwide or
  cross-regional analyses.
- Keep each publication under its subject folder inside the region folder.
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
