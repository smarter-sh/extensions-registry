---
name: extensions-registry-entry
description: Use when a Smarter Extension release must be published to this registry (smarter-sh/extensions-registry), e.g. "I just pushed a fix to smarter-extension-weather, update the registry", "publish calculator 0.2.1", "which releases aren't in the registry yet?", or when adding a new extension or publisher. Covers how the extension's own release produces the archive and sha256, the entry file extensions/<slug>/<version>.yaml, the bundled script that writes and validates it from the release's public assets, finding unpublished releases, the commit to hand over, and what happens after the merge.
---

# Publishing an extension release to the registry

Platforms find extensions, and updates to the ones they have installed, through the signed
`index.json` this repository publishes. Releasing an extension doesn't change the index. A release
reaches platforms only when its **entry** is merged to `main` here.

The official extensions' checkouts are siblings: `../smarter-extension-<slug>`.

## 1. Check the extension's release exists

Each official extension releases itself with semantic-release on every push to its `main`: `feat`
releases a minor version, `fix` and `perf` a patch, other types nothing. A release tags
`v<version>` and attaches `<slug>-<version>.zip` and `<slug>-<version>.zip.sha256` to the GitHub
release (the extension's `smarter-extension-release` skill has the details).

```bash
git -C ../smarter-extension-<slug> ls-remote --tags --refs origin 'v*' | sed 's|.*refs/tags/v||' | sort -V | tail -3
```

If the expected tag isn't there, the commits released nothing or the workflow failed. Say which,
and don't write an entry.

To list every official release that has no entry yet:

```bash
for r in ../smarter-extension-*; do
  [ -f "$r/pyproject.toml" ] || continue   # e.g. smarter-extension-cookiecutter
  slug=$(python3 -c 'import sys,tomllib;print(tomllib.load(open(sys.argv[1],"rb"))["tool"]["smarter"]["slug"])' "$r/pyproject.toml")
  for v in $(git -C "$r" ls-remote --tags --refs origin 'v*' | sed 's|.*refs/tags/v||'); do
    [ -e "extensions/$slug/$v.yaml" ] || echo "unpublished: $slug $v"
  done
done
```

## 2. Write the entry

```bash
skills/extensions-registry-entry/scripts/registry-entry.sh ../smarter-extension-weather          # newest v* tag
skills/extensions-registry-entry/scripts/registry-entry.sh ../smarter-extension-weather 0.2.1    # a given version
```

The script reads the slug from the extension's `[tool.smarter]` and the repository URL from its
`origin`, downloads the release's archive, checks it against the attached `.sha256`, and writes:

```yaml
slug: weather
version: 0.2.1
publisher: smarter-sh
archive_url: https://github.com/smarter-sh/smarter-extension-weather/releases/download/v0.2.1/weather-0.2.1.zip
sha256: <the archive's hex sha256>
```

Then it runs `scripts/validate.py --all`, which downloads and checks every entry's archive: the
sha256, that it's a zip, and that its `pyproject.toml` has the entry's slug and version. If that
fails, it removes the new entry. It needs PyYAML (`pip install -r requirements.txt`). It uses only
public download URLs, so it doesn't need `gh`. Set `PUBLISHER` for a publisher other than
`smarter-sh`.

It refuses to overwrite an entry. **A released version is never changed or deleted** (the pull
request check enforces it). To fix one, release another.

## 3. Hand over the git commands

Never run them (see `extensions-registry-git-commits`). Print the commands for the user:

```bash
git add extensions/<slug>/<version>.yaml
git commit --author="Claude <noreply@anthropic.com>" -m "feat: publish <slug> <version>" -m "<what the release changes, from its CHANGELOG>" -m "Co-authored-by: Lawrence McDaniel <lpm0073@gmail.com>"
git push
```

Several releases go in one commit (`feat: publish weather and calculator 0.2.0`). The README asks
contributors for a pull request, which runs `validate.yml`. The Smarter team's own entries have gone
straight to `main`. Mention both, and let the user choose.

## 4. After the merge

`publish.yml` validates every entry, builds `index.json` with `scripts/build_index.py`, signs it
with the `REGISTRY_SIGNING_KEY` secret, and deploys it to GitHub Pages. Platforms cache the index
for an hour, and a daily Celery beat task in Smarter records which installed extensions have
updates, so administrators are offered the update within a day.

## Other changes

- **A new extension** needs only its first entry. Its slug then belongs to that publisher
  (`check_slug_ownership`).
- **A new publisher** adds itself to `publishers.yaml` with `badge: community`, in the same pull
  request as its first entry. Only the Smarter team changes badges, keys, `scripts/`, `schema/` and
  workflows (`.github/CODEOWNERS`).
- **A new official extension** that platforms install by default also goes in the official slugs in
  Smarter's `smarter/smarter/apps/llmtool/const.py`: a separate change in `../smarter`.
