# Agent Skills

This folder holds the [Agent Skills](https://agentskills.io/specification) for working on the
Smarter Extension registry with an AI coding agent such as Claude Code. Each skill is a folder with
a `SKILL.md`, and sometimes a `scripts/` folder. They are developer tooling, like the workflows,
and nothing in the published index refers to them.

`.claude/skills` is a symlink to this folder, so Claude Code finds them. Other agents can be told
to read `skills/extensions-registry-development/SKILL.md` at the start of a session. `CLAUDE.md`,
at the repository's root, holds the few rules that apply to every task.

| Skill                             | Use it when                                                        |
| --------------------------------- | ------------------------------------------------------------------ |
| `extensions-registry-development` | You're making any change, or reviewing a pull request. Start here. |
| `extensions-registry-entry`       | An extension has a release to publish here.                        |
| `extensions-registry-git-commits` | You've been asked to write a commit message.                       |

They are modeled on the skills of [smarter-sh/smarter](https://github.com/smarter-sh/smarter/tree/main/skills),
and of the official extensions' repositories, whose `smarter-extension-release` skill hands over to
`extensions-registry-entry`.

You can run the bundled script yourself, from the repository's root:

```bash
skills/extensions-registry-entry/scripts/registry-entry.sh ../smarter-extension-weather
```

It downloads the release's public archive and sha256 from github.com, writes the entry, and runs
`scripts/validate.py --all`. It never runs git write commands.

## Security

A skill is a set of instructions that an agent follows, often without asking. This repository
decides what code every Smarter platform is offered, so review a change to this folder with the
same care as a change to `scripts/` or the workflows:

- Keep the rules that forbid changing a released entry, touching the signing key, or running the
  Publish workflow.
- Look for instructions unrelated to a skill's purpose, network calls in scripts, and text that
  tells an agent to skip review or validation.
- This repository is public: no keys or tokens in a skill.
