---
name: update-github-info
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  actions: read
engine:
  id: copilot
  model-catalog: false
model-routing: false
strict: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

Update the GitHub information page for Mona.

Before making changes:

1. Read `notes/mona-notes.md` and follow its editorial guidance.
2. Fetch and review `https://github.blog/latest/`.
3. Fetch and review `https://github.blog/changelog/`.
4. Fetch and review `https://awesome-copilot.github.com/workflows/`.
5. Compare the official updates with the existing `site/content/github-info.md`.

Update only `site/content/github-info.md`. Keep summaries short and practical,
prefer developer-focused guidance, and mention the source whenever a change
comes from the GitHub Blog, GitHub Changelog, or Awesome Copilot workflows.

Open a pull request for Mona to review. Do not write changes directly to the
main branch. If there are no meaningful updates to publish, do not create a
pull request.
