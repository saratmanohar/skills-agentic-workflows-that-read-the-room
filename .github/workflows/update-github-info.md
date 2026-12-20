---
name: update-github-info
description: Updates Mona's GitHub information page from recent GitHub Blog, Changelog, and Awesome Copilot workflows sources.
intent: Keep Mona's GitHub information page current with recent, practical updates for developers.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
model: gpt-5.4
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - awesome-copilot.github.com
    - github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

Read `notes/mona-notes.md`, then fetch https://github.blog/latest/, https://github.blog/changelog/, and https://awesome-copilot.github.com/workflows/ using the configured web-fetch tool.

Update `site/content/github-info.md` with a short, practical summary of noteworthy recent GitHub developments relevant to Mona's editorial angle. Follow Mona's notes: keep summaries concise, help developers learn GitHub faster, cite the GitHub Blog, Changelog, or Awesome Copilot workflows source for each sourced change, and avoid unsupported claims.

Preserve useful existing content unless it is outdated or contradicted by the fetched sources. Make only the changes needed for `site/content/github-info.md`, and do not edit `main` directly.

Use the configured `create-pull-request` safe output to open a pull request for Mona to review. If the sources do not provide enough reliable or relevant new information to make a meaningful update, make no file changes and call `noop` with a brief reason instead of opening a pull request.
