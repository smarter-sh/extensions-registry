---
name: extensions-registry-git-commits
description: Use whenever the user asks you to "write a git commit" (or a commit message, or the git add) in the Smarter Extension registry repository (smarter-sh/extensions-registry). Covers the never-execute rule, authorship, the multiple -m command format, the conventional-commit types used here (feat for publishing releases), the 72-character header, and the body.
---

# Registry Git Commits

## The rule: write, never execute

"Write a git commit", in any wording or tone, means **output the command as text**. Never execute
`git commit`, `git add`, `git reset`, `git restore --staged`, `git push`, `git tag`, `git stash`
or any other git command that writes. Read-only commands (`git status`, `git diff`, `git log`) are
fine. Don't volunteer commit messages.

## Authorship

You are the author. Lawrence McDaniel is the co-author, as in the smarter repository:

- `--author="Claude <noreply@anthropic.com>"`
- The last `-m` is `Co-authored-by: Lawrence McDaniel <lpm0073@gmail.com>`.

## Command format

Exactly one `git commit` command in one code block, one `-m` per paragraph:

```console
git commit --author="Claude <noreply@anthropic.com>" \
  -m "feat: publish weather 0.2.2 and calculator 0.2.1" \
  -m "weather 0.2.2 caches a forecast for an hour (cache_ttl 3600), so the same location and unit are answered without calling Google Maps or Open-Meteo again. calculator 0.2.1 caches its results for an hour." \
  -m "Both entries were written from the releases' public assets, and validate.py --all passes." \
  -m "Co-authored-by: Lawrence McDaniel <lpm0073@gmail.com>"
```

- When the user asks for the `git add` too, write it as a separate block with explicit paths.
- Avoid backticks, `$` and `!` inside the double quotes (zsh history expansion aborts the command).
- Never write a CI skip instruction anywhere in the message (`[skip ci]` and its variants): GitHub
  would run no workflow for the push, so the index would not be published.

## Types

There is no semantic-release here, so the type only describes the change:

- `feat: publish <slug> <version>`: new entries. Several releases in one commit:
  `feat: publish weather and calculator 0.2.0`, or `feat: publish weather 0.2.2 and calculator 0.2.1`.
- `feat: add <publisher> as a publisher`: a new publisher (usually with its first entry, in which
  case the publish subject is enough).
- `fix`: a defect in `scripts/`. `ci`: workflows. `docs`: the README or `skills/`. `chore`:
  housekeeping. `build`: `requirements.txt`.

Header: 72 characters or fewer, imperative, lower case, no trailing period. Measure it:
`printf %s "<header>" | wc -c`.

## Body

For a publish: one line per release on what it changes for administrators and LLMs, taken from the
extension's `CHANGELOG.md` and commit bodies, and a closing line on what was verified
(`validate.py --all`). For other changes: the problem first, then a bullet per change with its
reason, then how it was tested.

Start your reply with a one-line `Written for:` audience note.
