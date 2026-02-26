---
on:
  workflow_dispatch:
  schedule:
    - cron: "0 9 * * 1"
description: Review documentation for inconsistencies with source code and create an issue with specific fixes
permissions:
  contents: read
  issues: read
  pull-requests: read
tools:
  github:
    toolsets: [default]
  bash: true
safe-outputs:
  create-issue:
    title-prefix: "[docs] "
    labels: [documentation, automated]
    assignees: [copilot]
    close-older-issues: true

---

# Documentation Consistency Check

Review all markdown files under the `documentation/` folder for inconsistencies
with the actual source code and other documentation in this repository.

## Analysis

Go through each file in the `documentation/` folder and check for:

1. **Incorrect code examples**: snippets that reference APIs, classes, methods, or
   options that no longer exist or have changed signature in the source code under `sdk/`.
2. **Outdated instructions**: build commands, test commands, or setup steps that
   no longer match the current tooling (e.g. referencing `npm` instead of `pnpm`,
   missing `turbo` flags, wrong script names in `package.json`).
3. **Broken internal links**: references to files, folders, or other docs that have
   been moved or deleted.
4. **Contradictions between documents**: two or more docs giving conflicting guidance
   on the same topic (e.g. different Node.js version requirements, different
   instructions for the same task).
5. **Stale references**: mentions of deprecated packages, old repository paths, or
   removed features.

## Process

1. Read every markdown file in `documentation/`.
2. For each claim or instruction, verify it against the current source code and
   repository structure using bash and the GitHub tools.
3. Collect all inconsistencies found.
4. Create an issue describing every inconsistency with enough detail for someone
   to fix it without further investigation. For each inconsistency include:
   - The **file path** and **line number(s)** where the problem is.
   - A **quoted snippet** of the current (incorrect) text.
   - The **exact replacement text** or specific correction needed.
   - A brief **explanation** of why the current text is wrong (e.g. which API
     changed, which command is now different).
5. If no inconsistencies are found, do not create an issue.
