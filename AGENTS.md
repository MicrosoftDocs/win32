# Win32 documentation agent instructions

This file provides context for GitHub Copilot CLI, VS Code Copilot, and the GitHub Copilot cloud agent working in `MicrosoftDocs/win32-pr`.

## What this repo is

This is the **private preview** source for Win32 and COM documentation published under [learn.microsoft.com/windows/win32/](https://learn.microsoft.com/windows/win32/). Changes go through review before publishing.

> [!IMPORTANT]
> This agent workflow is for **conceptual content**: overviews, how-to guides, tutorials, and programming guides. Explaining how to use an API in a programming guide is different from editing its API reference. For requests about API reference signatures, parameters, types, or reference pages, stop and contact John Kennedy at jken@microsoft.com to identify the correct repository and workflow. Don't assume `/windows/win32/api/` pages belong here.

## Directory structure

| Directory or file | Purpose |
| --- | --- |
| `desktop-src/` | Published documentation, organized by technology |
| `desktop-src/toc.yml` | Documentation navigation; propose entries rather than editing it |
| `desktop-src/docfx.json` | Publishing configuration; don't edit |
| `tools/content_index/` | Conceptual content catalog generator and search tools |
| `.github/content-index.jsonl` | Generated catalog; regenerate rather than editing manually |

New and updated conceptual content goes in the appropriate technology directory under `desktop-src/`.

## Requests that start from a learn.microsoft.com URL

Most PM and feature-owner requests give you a published URL, not a file path:

1. If you can fetch the page, read its `original_content_git_url` meta tag. Confirm that the source belongs to this repository or its public mirror, `MicrosoftDocs/win32`.
2. Otherwise, map `/windows/win32/...` to `desktop-src/...` and check that the Markdown file exists. Remove the locale prefix, query string, and fragment before mapping. Don't use this fallback for `/windows/win32/api/` reference pages.
3. Confirm that the source `title` matches the published page title. Old URLs and redirects can differ from current filenames; don't edit redirect configuration to make a guessed match work.
4. If you can't identify the source confidently, stop and report what you searched. Never edit a different topic as a substitute. URLs under `/windows/apps/`, `/windows/ai/`, or driver documentation paths can belong to other repositories.

## Scope rules for change requests

- Change only what the requester describes. Don't rewrite, reorganize, or restyle unrelated content.
- List unrelated problems under **Other issues noticed** in the PR description instead of fixing them in the same PR.
- Preserve existing `author` and `ms.author` metadata. Update `ms.date` for substantive article changes.
- Include the source of truth (spec, SDK header, API reference link, PR, release notes, or "PM confirmation") in the PR description.
- Don't invent API names, signatures, return values, Windows versions, SDK requirements, or security guarantees. Preserve required CLSIDs, IIDs, GUIDs, schema identifiers, and other public platform identifiers; don't replace them with synthetic values.

## When to stop instead of editing

Don't make the change. Explain the blocker in a draft PR or issue comment when:

- The request is for API or language-reference content rather than a conceptual guide
- The change requires editing navigation (`toc.yml`, `TOC.yml`, or `TOC.md`), `docfx.json`, or redirect configuration
- The requested behavior contradicts existing guidance without an authoritative resolution
- You can't verify the requested API behavior, SDK availability, or Windows support from the source of truth
- You can't identify the correct source file

Contact John Kennedy for the appropriate next step rather than bypassing these boundaries.

## Check for existing content before adding a topic

Before you create a conceptual article or add substantial standalone guidance, search the generated content catalog:

```console
python tools/content_index/content_index.py search "describe the proposed topic"
```

Review the closest matches and prefer, in this order:

1. Update an existing canonical article if it serves the same audience and scenario.
2. Add the missing information to an existing article and link to it from related pages.
3. Create a new article only when existing coverage has a materially different audience, technology, version, programming language, or reader goal.

For a new topic, also search the available catalogs from `MicrosoftDocs/windows-dev-docs-pr`, `MicrosoftDocs/windows-driver-docs-pr`, and `MicrosoftDocs/windows-ai-docs-pr`. Pass each downloaded or locally checked-out catalog with an additional `--index` argument as described in `tools/content_index/README.md`.

When you create a topic, include the catalog search terms and the reason existing pages do not meet the reader need in the pull request description. Do not copy explanations or procedures into multiple articles when a link to canonical coverage is sufficient.

New topics need a table of contents entry, but you must not edit navigation files. Propose the TOC file, parent node, entry name, and `href` in the PR description.

After you change conceptual Markdown, regenerate the catalog and commit the result:

```console
python tools/content_index/content_index.py build
```

If Python isn't available, don't edit the index manually. Note that regeneration is needed in the PR description. The **Conceptual content index** check uploads a corrected `generated-content-index` artifact when it detects a stale catalog.

### Repair a stale content index in an existing PR

Update the existing PR branch with the generator's output:

```console
python tools/content_index/content_index.py build
python tools/content_index/content_index.py check
python -m unittest tools.content_index.test_content_index
```

Commit only the regenerated `.github/content-index.jsonl` and intended changes. Don't stage unrelated files or generated `__pycache__` directories. If local regeneration isn't available, download the `generated-content-index` artifact from the failed workflow and commit its corrected catalog. The workflow doesn't push the correction automatically.

Use `python tools/content_index/content_index.py audit` to produce likely duplicate pairs for human review. Similarity is not proof of duplication; account for audience, technology, language, version, and lifecycle differences before consolidating content.

The conceptual catalog intentionally excludes API and language-reference pages. Do not replace required CLSIDs, IIDs, GUIDs, schema identifiers, or other public platform identifiers with synthetic values.

## Branch naming

Create a new branch before making changes. Never commit directly to `main`.

Pattern: `{your-alias}-main/{brief-description}`

Examples:

- `jken-main/fix-com-initialization-guide`
- `pmsmith-main/update-file-management-example`
- `aliasname-main/add-process-monitoring-guidance`

The GitHub Copilot cloud agent can use its default branch naming, such as `copilot/...`.

## Pull request requirements

- **Target branch:** `main`
- **Title:** brief and imperative, such as "Clarify COM initialization requirements"
- **Description:** include affected Learn URLs, what changed and why, the source of truth, relevant Windows/SDK versions, and **Other issues noticed**, if any
- **Technical confirmation:** the requester verifies accuracy on the PR before docs review. Keep unresolved questions or release-sensitive content in a draft PR.
- **Windows TLS stack:** documentation changes, including Schannel documentation, must always be reviewed by a human before publishing. Automated checks and AI reviews do not satisfy this requirement. Keep publication on hold until human review is complete and blocking feedback is resolved.
- **Review:** request John Kennedy (`GrantMeStrength`) as reviewer when GitHub permits it. Don't attempt to send email or assume automatic CODEOWNERS assignment.
- **Review routing:** follow `.github/PULL_REQUEST_TEMPLATE.md`. Its `#sign-off` comment requests review and merge; don't post it unless the requester authorizes that step.
- **Urgent changes:** the requester emails jken@microsoft.com.

Creating a PR doesn't authorize merging or publishing it. Keep a future-release PR in **Draft**, record its hold clearly, and wait for explicit publication authorization. Don't bypass required checks or approving reviews.

## Article metadata and Learn style

For a new conceptual Markdown article, use:

```yaml
---
title: A clear, descriptive title
description: A one-sentence summary of the reader goal
author: GrantMeStrength
ms.author: jken
ms.topic: overview
ms.date: MM/DD/YYYY
---
```

Use today's date and an appropriate `ms.topic`, such as `overview`, `how-to`, `tutorial`, or `article`. Preserve other metadata on existing articles unless the requester specifically asks to change it. Repository instruction files such as `AGENTS.md` aren't published articles.

- Use active voice, present tense, second person, and sentence-case headings.
- Keep tone neutral and instructional; avoid marketing language and unverified guarantees.
- Keep paragraphs short and consolidate trivial procedural steps.
- Give every code block a language tag, such as `cpp`, `c`, `csharp`, `powershell`, or `console`.
- Preserve exact API identifiers, header and library names, error codes, and product names.
- Cite authoritative API reference or SDK sources for sample behavior; don't claim a sample was compiled or tested unless it was.
- Use relative links within the repo, Learn callout syntax, and descriptive image alt text. Don't generate AI images.
- Don't add a manual table of contents at the top of an article.

## Pre-written prompts

Use these prompts with GitHub Copilot on github.com, GitHub Copilot CLI, or VS Code Copilot. Replace the bracketed placeholders.

### Request a doc fix (recommended for PMs and feature owners)

```text
Update a published Win32 conceptual docs topic. Follow the AGENTS.md instructions in this repo.

Topic URL: [learn.microsoft.com/windows/win32/ URL]

What's wrong:
[Describe the problem.]

What it should say:
[The correct information. Exact wording is optional.]

Source of truth:
[Spec, SDK header, API reference link, PR, release notes, or "PM confirmation".]

Applicable versions:
[Windows and SDK versions, if relevant; state unknowns rather than guessing.]

Change only what's described above. Open a pull request targeting main, and list any other issues you notice in the PR description instead of fixing them.
```

### Add missing information

```text
The conceptual page at [URL] is missing information about [topic].

The new section should cover: [reader goal and required information]
Source of truth: [spec, SDK header, API reference link, release notes, or "PM confirmation"]
Applicable Windows and SDK versions: [verified versions, or unknown]

Follow AGENTS.md. Find the correct source, add only the requested guidance, regenerate the conceptual content catalog, and open a PR targeting main. Preserve existing author metadata and update ms.date. Include the affected URL and source of truth in the PR description.
```

### Create a new overview topic

```text
Create a conceptual overview for [Win32 technology or scenario].

Audience and reader goal: [who needs it and what they should achieve]
Key points: [required coverage]
Source of truth: [spec, SDK header, API reference link, release notes, or "PM confirmation"]
Applicable Windows and SDK versions: [verified versions, or unknown]
Related pages: [URLs]
Proposed file: desktop-src/[technology]/[filename].md

Follow AGENTS.md. Search the conceptual catalogs first and prefer updating existing coverage when it meets the reader need. If a new article is justified, explain why in the PR. Use Learn metadata and style, and include a code example only when it helps the reader. Don't invent API behavior or identifiers. Propose navigation entries without editing TOC files, regenerate the catalog, and open a PR targeting main.
```

## Contact

For Win32 conceptual documentation, API reference routing, review, or urgent requests, contact John Kennedy at jken@microsoft.com.
