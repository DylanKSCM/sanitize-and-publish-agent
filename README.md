# Sanitize-and-Publish Agent

**A Claude Code subagent that turns internal company projects into clean, demo-ready public GitHub repos. It scrubs every trace of company, partner and personal data, swaps in synthetic sample data, and won't push or go public without the owner's explicit yes.**

<!-- TODO(author): time-saved line from Dylan -->


---

## The problem

The tools people build at work are often their best evidence of skill: forecasting pipelines, ordering automations, dashboards, AI agents. They're also full of things that can never leave the building. That includes store numbers, customer and employee names, vendor accounts, prices, internal paths, partner-platform names, and email addresses buried in code comments. Scrubbing by hand is slow and easy to get wrong. One leftover name in a docstring, or a screenshot that shows a file path, is enough to cause a leak. And once a repo has been public, copies can't be taken back.

## What it does

- **Works on a copy, never the original.** It stages the project outside any synced drive and runs git only there.
- **Classifies every file** as keep, sanitize or exclude, with a reason. Backups, logs, state files, raw exports and email files never get in.
- **Replaces sensitive data with synthetic values** and records every swap in a real → synthetic table for the owner to review.
- **Makes the partner platform impossible to identify.** It renames platform report names, error text, column names and status codes, changing the parser and the demo together so the logic still works.
- **Moves business rules into config** with example values. That hides the real numbers and reads as better engineering.
- **Uses role labels instead of names**, for example "DM-North" rather than an invented person.
- **Makes it runnable.** Seeded synthetic data plus `python demo/run_demo.py` runs end to end with no access to company systems.
- **Writes a README for hiring managers**: the problem, what it does, the architecture, a demo and the results, with ranges instead of real figures.
- **Leak-scans twice:** once on the staged copy, and again on the full pushed history from a fresh clone, including the text inside screenshots.
- **Has two approval gates.** Nothing is pushed until the owner says yes, and a repo goes public only after a clean full-history scan and a separate yes for that one repo.

## Architecture

```
owner names a project
        |
        v
1 inventory ......... keep / sanitize / exclude, with reasons
2 stage + scrub ..... copy outside synced drives, group by task, swap data,
                      make platform names generic, rules -> config, names -> roles
3 leak scan ......... names, emails, phones, serials, IDs, paths, keys, image text
4 demo + README ..... synthetic data, runnable demo, hiring-manager README
5 REVIEW PACKAGE .... file table, replacement table, scan results  --> owner
        |  owner: "yes, push"
        v
6 private repo ...... git init, 1 commit, gh repo create --private
7 history scan ...... fresh clone, git log --all -p
        |  owner: "yes, make <this repo> public"
        v
8 public
```

## Tech stack

- Claude Code **subagent** (a single Markdown file with frontmatter)
- GitHub CLI (`gh`) for repo creation, using the owner's own sign-in
- git, grep / ripgrep, and Python for the demo and the scans

## How to use it

1. Copy [`agents/repo-publisher.md`](agents/repo-publisher.md) to `~/.claude/agents/` so every project can use it (user scope), or to `<project>/.claude/agents/` for one project only.
2. Edit the five configuration lines at the top of `<context>`: OWNER, GITHUB_ACCOUNT, STAGING_ROOT, COMPANY_TERMS and CREDIT_LINE.
3. Sign in to the GitHub CLI yourself: `gh auth login --web`.
4. In Claude Code: *"Use the repo-publisher agent on `<project folder>`."*
5. Review the package it returns. Say yes to push. Later, say yes to make it public.

See [`examples/review-package-example.md`](examples/review-package-example.md) for what the review package looks like.

## Design choices

- **The approval gates are in the prompt itself.** A subagent can't pause to wait for an answer, so it ends its run with a review package and acts only when it's called again with a yes.
- **Change both sides together.** Renaming a platform's error text breaks the parser unless the demo's simulated responses change too.
- **"0 hits" isn't the definition of done.** A rename can pass the scan and still break the code, so the demo has to run from a fresh clone too.
- **A yes for one repo never covers another.** Each repo gets its own scan and its own approval to go public.

## Results

Used to publish a multi-repo portfolio of production retail-operations automations. Across the first projects:
- every staged copy and every pushed history scanned clean,
- every demo ran from a fresh clone,
- the owner reviewed each replacement table before any push.

## Repository layout

```
agents/repo-publisher.md               the subagent (copy this)
examples/review-package-example.md     a synthetic review package
```

---

*Built by Dylan Krpan in a production retail environment; all data here is synthetic.*
