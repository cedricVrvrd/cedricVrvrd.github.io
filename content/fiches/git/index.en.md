---
title: "Git: 7 cheat sheets"
description: "From first setup to stash and tags: seven A4 Git cheat sheets, to read online or download as PDF."
date: 2026-12-01
draft: false
summary: "Seven one-page sheets to review Git: configuration, the basic cycle, diff and log, branches, rewriting history, undoing, stash and tags. Downloadable PDFs, in English and in French."
categories: ["DevOps"]
tags: ["Git", "Version control", "Cheat sheet"]
---

**Git is best learned by doing, but options are easy to forget.** These seven sheets condense what I learned by working through the commands one by one in hands-on labs: one A4 page per sheet, with examples, pitfalls to avoid and a "Key points" box.

Each sheet groups notions that belong together: **no topic starts on one sheet and ends on another**. When two sheets touch (for example `revert` and `--amend`), a cross-reference links them.

📥 **[Download all 7 sheets as a single PDF](/downloads/fiches/git/cheatsheets-git-complete-en.pdf)** · [Version française](/downloads/fiches/git/fiches-git-complet-fr.pdf)

## The 7 sheets

| # | Sheet | What's inside | PDF |
|---|-------|---------------|-----|
| 1 | Install and configure Git | checking the install, the 3 configuration levels, identity, aliases, comfort settings | [PDF](/downloads/fiches/git/cheatsheet-git-1-en.pdf) |
| 2 | The basic cycle | the 3 zones, `init`, file states, `status`, `add` / `commit`, unstaging, `.gitignore` | [PDF](/downloads/fiches/git/cheatsheet-git-2-en.pdf) |
| 3 | Observe: `git diff` and `git log` | reading a diff, comparisons, log formats and filters, statistics | [PDF](/downloads/fiches/git/cheatsheet-git-3-en.pdf) |
| 4 | Branches | create, switch, merge (fast-forward), `cherry-pick`, delete | [PDF](/downloads/fiches/git/cheatsheet-git-4-en.pdf) |
| 5 | Rewrite local history | `--amend`, `rebase -i` and its keywords, `--root` | [PDF](/downloads/fiches/git/cheatsheet-git-5-en.pdf) |
| 6 | Undo and recover | `revert`, the 3 `reset` modes, `reflog`, time-based reset | [PDF](/downloads/fiches/git/cheatsheet-git-6-en.pdf) |
| 7 | Stash and tags | shelving unfinished work, lightweight and annotated tags | [PDF](/downloads/fiches/git/cheatsheet-git-7-en.pdf) |

## Preview

![Sheet 1: install and configure Git](/downloads/fiches/git/preview-1-en.jpg)

![Sheet 2: the basic cycle](/downloads/fiches/git/preview-2-en.jpg)

![Sheet 3: observe with git diff and git log](/downloads/fiches/git/preview-3-en.jpg)

![Sheet 4: branches](/downloads/fiches/git/preview-4-en.jpg)

![Sheet 5: rewrite local history](/downloads/fiches/git/preview-5-en.jpg)

![Sheet 6: undo and recover](/downloads/fiches/git/preview-6-en.jpg)

![Sheet 7: stash and tags](/downloads/fiches/git/preview-7-en.jpg)

## Getting the most out of them

- **Print them on A4**: each one is designed to fit on a single page.
- **Try the commands in a throwaway repository** (`mktemp -d`, then `git init`) before running them on a real project: especially true for `reset --hard`, `rebase -i` and `stash clear`.
- **Never rewrite commits that were already pushed** to a shared repository: that is the golden rule of sheet 5.

These sheets are personal study notes, not reference documentation. For the full detail, the [official Git documentation](https://git-scm.com/doc) remains the source.
