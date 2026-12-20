---
name: update-github-info
description: Updates Mona's GitHub information page from recent GitHub Blog and Changelog sources.
intent: Keep Mona's GitHub information page current with recent, practical updates for developers.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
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

Read `notes/mona-notes.md`, then fetch https://github.blog/latest/ and https://github.blog/changelog/ using the configured web-fetch tool.

Update `site/content/github-info.md` with a short, practical summary of noteworthy recent GitHub developments relevant to Mona's editorial angle. Follow Mona's notes: keep summaries concise, help developers learn GitHub faster, cite the GitHub Blog or Changelog source for each sourced change, and avoid unsupported claims.

Preserve useful existing content unless it is outdated or contradicted by the fetched sources. Make only the changes needed for `site/content/github-info.md`, and do not edit `main` directly.

Use the configured `create-pull-request` safe output to open a pull request for Mona to review. If the sources do not provide enough reliable or relevant new information to make a meaningful update, make no file changes and call `noop` with a brief reason instead of opening a pull request.
