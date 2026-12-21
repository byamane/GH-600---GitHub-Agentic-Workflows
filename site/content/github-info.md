# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Latest GitHub Updates

### Highlights from Git 2.98

Source: [GitHub Blog, December 21, 2026](https://github.blog/open-source/git/highlights-from-git-2-98/)

Git 2.98 adds a `transfer.connectivityCheck` setting that can speed up fetches and pushes in large repositories.

- Opt in with `git config transfer.connectivityCheck auto`. The default is still the full check.
- Auto mode uses the faster incremental check for up to 1,000 incoming commits.

### GitHub Apps now trust Actions workflows as credentials

Source: [GitHub Changelog, December 18, 2026](https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/)

GitHub Apps now support workload federation for Actions in public preview. A workflow can exchange its OIDC token for a short-lived installation token, reducing the need to store and rotate the app's private key.

- Create a workload federation policy on the app. Each policy trusts one workflow file, in one repository, on one branch.
- Use `actions/create-github-app-token` v3.5.0 or later. Pass the app's client ID, omit `private-key`, and grant `id-token: write`.

### Code scanning webhook for completed SARIF uploads

Source: [GitHub Changelog, December 21, 2026](https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/)

The `code_scanning_analysis` webhook now sends a `completed` event when GitHub finishes processing a SARIF upload, whether it succeeded or failed.

- Wait for this event instead of polling the API or reacting to alerts before the upload finishes.
- Public preview on GitHub.com. Subscribe to `code_scanning_analysis` to get started.

### Copilot models deprecated on December 18, 2026

Source: [GitHub Changelog, December 18, 2026](https://blog.github.com/changelog/2026-12-18-github-copilot-models-deprecated-on-december-18-2026/)

Kimi K3 and MAI-Code-1.1-Flash are now deprecated across all Copilot experiences.

- Update workflows and integrations. The suggested alternatives are Kimi K3.1 Pro and MAI Code 2 Flash.
- Copilot Business and Enterprise admins may need to enable the alternatives in model policies.

### AI Scan adds alerts for weak and classical cryptography

Source: [GitHub Changelog, December 18, 2026](https://blog.github.com/changelog/2026-12-18-ai-scan-support-for-cryptographic-strength-and-pqc-migration-alerts-public-previ/)

AI Scan in code scanning can now flag weak cryptography and classical cryptography that may need review before a post-quantum migration.

- Treat alerts as a starting point, not a complete cryptographic inventory or compliance check.
- Public preview on GitHub.com. Each scan uses Code Security AI credits and GitHub Actions minutes.

### List GitHub Code Quality findings with the GitHub MCP server

Source: [GitHub Changelog, December 17, 2026](https://blog.github.com/changelog/2026-12-17-list-github-code-quality-findings-with-the-github-mcp-server/)

The GitHub MCP server adds a `list_code_quality_findings` tool, so AI agents can list and triage open or dismissed findings without you looking up finding numbers first.

- Enable the `code_quality` toolset in your MCP server configuration.
- Requires GitHub Code Quality on the repository. Available on GitHub Team and GitHub Enterprise Cloud.

## Awesome Copilot workflow ideas

### Weekly Comment Sync

Source: [Awesome Copilot workflows, added April 15, 2026](https://github.com/github/awesome-copilot/tree/main/workflows)

A weekly workflow that finds stale code comments and README snippets, makes text-only updates to match current behavior, and opens one draft pull request when changes are needed.

- Useful for repositories where docs drift after refactors. Review the draft pull request like any other change.

### Relevance Check

Source: [Awesome Copilot workflows, updated February 26, 2026](https://github.com/github/awesome-copilot/tree/main/workflows)

A `/relevance-check` slash command for maintainers. It checks whether an issue or pull request is still relevant and posts one comment with a verdict: still relevant, likely outdated, or needs discussion.

- Run it before closing old issues to check whether they were already fixed or superseded.

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.
