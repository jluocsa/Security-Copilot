# Contributing to Microsoft Security Copilot

Thanks for your interest in contributing to the Microsoft Security Copilot
community repository. This guide collects everything you need to ship your
first contribution — sample prompts, promptbooks, plugins, logic apps,
monitoring queries, customer guides, or workshops.

The high-level walkthrough already lives in the [README](README.md). This
file is the canonical, scannable reference that GitHub surfaces in the
"New issue" / "New pull request" sidebar and the community-profile
health check.

## Contributor License Agreement

Most contributions require you to agree to a Contributor License Agreement
(CLA) declaring that you have the right to grant us the rights to use your
contribution. Details: https://cla.opensource.microsoft.com.

When you submit a pull request, the CLA bot automatically determines whether
you need to provide a CLA and decorates the PR appropriately (status check,
comment). You only need to do this once across all Microsoft CLA-using repos.

## Code of Conduct

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/).
For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/)
or contact opencode@microsoft.com with any additional questions or comments.

## What you can contribute

| Folder | What goes here |
|---|---|
| [Sample Prompts/](Sample%20Prompts/) | Single-prompt examples grouped by product (Defender, Entra, Intune, Purview, etc.). |
| [Promptbook samples/](Promptbook%20samples/) | Multi-prompt investigation flows for repeatable security tasks. |
| [Plugins/Community Based Plugins/](Plugins/Community%20Based%20Plugins/) | KQL, API, and GPT plugins authored by the community. |
| [Logic Apps/](Logic%20Apps/) | Sample Logic Apps workflows that integrate Security Copilot with Sentinel, Jira, email, and more. |
| [Monitoring/](Monitoring/) | KQL queries, workbooks, and ingestion pipelines for monitoring Security Copilot itself. |
| [Customer Guides/](Customer%20Guides/) | Long-form how-to documentation for customer-facing scenarios. |
| [Technical Workshops/](Technical%20Workshops/) | Structured, multi-step workshops (custom plugins, automation, knowledge base, etc.). |

## Contribution flow

### 1. Fork and clone

1. Sign in to GitHub and fork
   [Azure/Security-Copilot](https://github.com/Azure/Security-Copilot) into
   your own account.
2. Clone your fork:

   ```bash
   git clone https://github.com/<your-username>/Security-Copilot.git
   cd Security-Copilot
   ```

3. Add the upstream remote so you can sync future changes:

   ```bash
   git remote add upstream https://github.com/Azure/Security-Copilot.git
   git remote -v
   ```

### 2. Create a branch

Always work on a topic branch — never directly on `main`. Use a short,
descriptive name:

```bash
git fetch upstream
git checkout main
git reset --hard upstream/main
git checkout -b docs/add-defender-promptbook
```

### 3. Make and validate your change

- Keep changes **focused and atomic** — one logical change per PR.
- Place files in the most specific subfolder that already exists.
- Add or update the local `README.md` / `Readme.md` if you create a new
  subfolder, so the section stays self-documenting.
- For prompts and promptbooks, follow the structure of the existing
  examples in the same folder (front-matter, prerequisites, prompt body,
  expected output).
- For plugins, validate your YAML / OpenAPI spec parses cleanly and the
  declared skills match the implementation.
- For Logic Apps, export the workflow with placeholder connection
  parameters and include a short `readme.md` describing prerequisites and
  setup.

### 4. Commit and push

Use [Conventional Commits](https://www.conventionalcommits.org/)-style
prefixes so the history stays scannable:

```bash
git add .
git commit -m "docs(promptbooks): add Suspicious OAuth Consent investigation"
git push -u origin docs/add-defender-promptbook
```

### 5. Open the pull request

Either use the GitHub UI link printed by `git push`, or the
[`gh`](https://cli.github.com) CLI:

```bash
gh pr create --base main --head <your-username>:docs/add-defender-promptbook \
  --title "docs(promptbooks): add Suspicious OAuth Consent investigation" \
  --body  "Adds a promptbook covering …"
```

PR description should answer:

- **What** you changed (one or two lines).
- **Why** it's useful (linked customer scenario, blog post, or issue).
- **How** you validated it (manual prompt run, screenshot of result, etc.).

### 6. Address review feedback

A maintainer will review the PR. Once changes are requested:

- Push follow-up commits to the same branch — do not force-push unless
  asked.
- Reply to inline comments either inline or via the PR conversation,
  referencing the commit SHA that addressed the feedback.
- Once all conversations are resolved and checks pass, a maintainer will
  merge.

## Style and naming conventions

- **File names**: prefer `lower-kebab-case.md` for new files; preserve the
  existing casing of folder names that already ship.
- **Folder names**: descriptive, no spaces if you can avoid them; if the
  surrounding section already uses spaces, match the local convention.
- **Markdown**: use ATX headings (`#`, `##`), fenced code blocks with a
  language tag, and reference-style links for anything reused more than
  once.
- **Images**: place under [`Images/`](Images/) in the appropriate
  subfolder; reference them with relative paths from your markdown file
  so renders survive repository moves and renames.
- **Secrets**: never commit tokens, connection strings, tenant IDs, or
  customer-specific data. Sanitize Logic Apps exports before committing.

## Reporting issues

Use the [Issues](https://github.com/Azure/Security-Copilot/issues) tab to
report bugs in sample content, request new examples, or flag broken links.
Please include:

- The product surface affected (Defender, Entra, Sentinel, …).
- A link to the specific file or section.
- Expected vs. actual behavior.

For security vulnerabilities, follow the disclosure process in
[SECURITY.md](SECURITY.md) — do not file a public issue.
