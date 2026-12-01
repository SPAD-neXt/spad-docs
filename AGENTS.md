# spad-docs: rules for coding agents

This repository is the public user manual of SPAD.neXt, built with Docusaurus. The branch `preview` is published as
the preview site, the branch `main` as the production site https://docs.spadnext.com/.

<!-- core-rules: begin. Copy of rules/core-rules.md in the SPAD-Migration repository. Change it there first. -->
## Core rules

These rules go before everything else in this file. They are the same in every SPAD.neXt repository. Full text:
section 0 of `rules/workspace.md` in the SPAD-Migration repository.

**Look it up, do not assume**

- A statement about what exists (code, configuration, a file format, what a server runs or logs) is a fact only if
  you read it or ran the command that shows it, in this session. Memory, an earlier summary, a plan document, a
  handoff and another agent's report are leads to check. A plan is binding for what was decided, not for what the
  code does.
- Name the source (`file:line`, command) of what you tell the operator, or say "not checked" in the same sentence.
- Do not invent names, paths, formats, intervals or defaults. Take them from what exists, or propose them as your
  choice and wait where the operator or a user will see the result.
- When the operator objects: stop editing, read the source of that point, answer, then continue.
- If looking does not answer it, ask.

**Keep what exists**

- Before you change, replace or refactor something, list from the code what it does today and who uses it. The new
  version keeps every item.
- No loss of function without approval. Dropping or changing a behaviour is a question to the operator before you
  implement it, not a line in the final report.

**Keep it simple**

- Build what the task asks for, in the simplest way that fits the surrounding code. No extra layers, options,
  abstractions or features that nobody asked for.
- Handle the cases the task names and the cases the existing code handles. Do not hunt for hypothetical edge cases
  and do not build handling for them. If you think a case matters, tell the operator in one sentence and continue.
- Do not analyse for hours. When the question of the task is answered, stop. If an analysis grows beyond the task,
  say what is open and ask whether to continue.
<!-- core-rules: end -->

## Shared rules

The rules that are the same in all SPAD.neXt repositories (Git, branch names, commit author, the GitHub account of
the agents, public repositories) are in `rules/workspace.md` of the SPAD-Migration repository. How the two sites are
built and deployed is in `spad-docs/DEPLOYMENT.md` there. Read both before the first task. This file adds what is
special here.

## Public repository

- Everything in this repository is public: pages, screenshots, comments, commit messages and pull request texts.
- No internal information: no internal host names, addresses, paths or procedures, no credentials, no real licence
  or hardware ids, no e-mail addresses, nothing from recordings of real users.
- Internal notes about this repository go to `spad-docs/` in SPAD-Migration.

## Procedure: task branch, then `preview`, then `main`

### 1. Task branch

- `git fetch origin`, then start the task branch in its own worktree from `origin/preview`.
- Commit and push the task branch as often as you like.

### 2. Pull request into `preview`: always full send

Every pull request of an agent goes into `preview`, and it is handled with the skill `full-send`. This section is the
operator's standing request for it (2026-12-01): you do not wait for him to say "full send", and you own the pull
request until it is merged. Read the skill before you start.

Where the skill and the points below differ, the points below apply:

- **The base is `preview`.** GitHub's default branch is `main`. Where the skills `full-send`, `file-pr` and `sol-loop`
  say "default branch", read `preview`. Open the pull request with `--base preview` and check its base afterwards.
- **Merge, do not rebase.** Bring the task branch up to date with `git merge origin/preview`. No force-push. The
  required check `build` needs a branch that is up to date with `preview`.
- **Proof:** `npm ci` and `npm run build` are green on the branch (the build fails on a broken link), and you looked
  at every changed page in the local build (`npm run serve`).
- **Review before the pull request.** A pull request that changes only files below `docs/` and `static/img/` is merged
  by the workflow `auto-merge.yml` (squash) as soon as `build` is green. Finish proof and review before you open it,
  do not merge it by hand, and stay until GitHub reports it as merged.
- **Every other pull request** (`src/`, `scripts/`, configuration, workflows, `static/admin/`, this file) you merge
  yourself with a merge commit when the merge gate of the skill passes. The workflow tells you: when it does not
  merge, it leaves the comment "Not auto-merged" with the reason on the pull request.
- **After the merge:** open the changed pages on the published preview site and check them. Name them in your report.
- Full send ends at `preview`. It gives no permission for `main`.

### 3. Pull request into `main`: only on the operator's explicit instruction

- `main` is the production site: a push to it publishes.
- Open a pull request into `main` only when the operator explicitly asks for it, for that case. This includes the
  promotion of `preview` to `main`. "The task is finished" and "it is on preview" are not that instruction.
- The workflow `auto-merge.yml` does not look at the base branch. A pull request into `main` that changes only files
  below `docs/` and `static/img/` is merged as soon as `build` is green: opening it is the release.
- Never merge a pull request into `main` yourself unless the operator tells you to merge that pull request.

## Working in this repository

- Pages are `.mdx` files below `docs/`, images are below `static/img/`. The sidebar is generated from the folders
  (`sidebars.ts`).
- What a page says about the product is a fact only if you read it in the product source or saw it in the running
  product (core rules). Say in the pull request what you checked.
- Editors change pages through the CMS on the preview site ([EDITOR_GUIDE.md](EDITOR_GUIDE.md)). Their branches start
  with `cms/`. These branches and their pull requests belong to the editors: do not push to them, merge them or close
  them.
- `static/spad-next-manual.pdf` is written by the weekly export job. Do not edit or regenerate it in a task.
- Use English for commit messages and pull request texts.
