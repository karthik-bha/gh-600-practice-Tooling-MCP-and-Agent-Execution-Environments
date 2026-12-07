---
name: update-github-info
description: Keep the GitHub Info page current with practical, source-backed updates from GitHub Blog and Changelog.
intent: Keep Mona's GitHub Info page current with concise, source-backed developer guidance while proposing every change for review.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:title "[update-github-info]"'
permissions:
  contents: read
  pull-requests: read
strict: true
model: gpt-5.6-luna-free-auto
engine:
  id: copilot
  copilot-sdk: true
  model-provider: github
network:
  allowed:
    - defaults
    - copilot
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch:
  github:
    mode: gh-proxy
    toolsets: [repos, pull_requests]
safe-outputs:
  create-pull-request:
    title-prefix: "[update-github-info] "
    base-branch: main
    reviewers: [mona]
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info for Mona

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Use the
`web-fetch` tool to read all three sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Identify recent, developer-relevant updates that materially improve the page and
fit its existing themes. Verify every factual claim against the relevant source
page. Keep the writing concise and practical; include each item's date when
available and a direct source link. Preserve the page's existing purpose and
structure, and change only `site/content/github-info.md`. Do not invent details
or add an item whose relevance or source cannot be verified.

If any required local file or source page is unavailable, do not guess; report
the missing evidence with `report_incomplete`. If there is no useful, verified
update or the page needs no change, call `noop` with a brief reason.

When there is a meaningful change, use the configured `create-pull-request`
safe output to propose it against `main` for Mona (`mona`) to review. Include a
concise summary and the source links in the pull request description. Never push
changes directly to `main` or use direct GitHub write APIs, `gh` write commands,
or other write tools; the pull request safe output is the only write path.
