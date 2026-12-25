# Documentation Versioning

This document explains how the LEADR documentation is versioned and deployed.

## Overview

The documentation is a single living site. Only the current docs are published, at:

- https://docs.leadr.gg/latest/ (all pages)
- https://docs.leadr.gg/ (redirects to `/latest/`)

Older versions are not kept online. The site documents several components that are released
on their own schedules (the LEADR OSS API, the Unity and Godot SDKs, and the LEADR app), so a
single site-wide version number cannot describe them all. Each page documents the latest
release of its component. Anyone running an older release should refer to that release's tag
in the component's GitHub repository.

## How Deployment Works

Deployments are triggered by pushes to `main` and use [mike](https://github.com/jimporter/mike)
to publish to the `gh-pages` branch.

1. The workflow reads `docs/api/.api-version` (written by the `leadr-oss` release PR, e.g.
   `v1.2.3`) and converts it to major.minor (`v1.2`).
2. The docs are built and deployed as that version with the `latest` alias:
   `mike deploy v1.2 latest --update-aliases`.
3. Every other deployed version is deleted with `mike delete`.
4. `latest` is set as the default, so the site root redirects to it.
5. The files in `pages-root/` (`robots.txt`, `404.html`) are copied to the root of `gh-pages`.
6. `gh-pages` is pushed once.

The version directory (e.g. `/v1.2/`) still exists on the site because `/latest/` is an alias
for it, but it is an implementation detail: always link to `/latest/`.

## SEO

- `canonical_version: latest` in `mkdocs.yml` makes every page's canonical URL, and the
  generated `sitemap.xml`, use `https://docs.leadr.gg/latest/`. These URLs stay stable across
  releases.
- `pages-root/robots.txt` points crawlers at `https://docs.leadr.gg/latest/sitemap.xml`.
- `pages-root/404.html` sends visitors who follow links to deleted versions
  (`/v0.9/guides/install/`) or unversioned paths (`/sdks/unity`) to the same page under
  `/latest/`.

## Upstream Releases

When a new API version is released in `leadr-oss`:

1. The release workflow generates API documentation and opens a PR in `leadr-docs` with the
   updated `docs/api/` files and `.api-version`.
2. Review and merge the PR to `main`.
3. The deploy workflow publishes the new docs and removes the previous version.

SDK and app documentation lives in `docs/sdks/` and `docs/guides/` and is published with
whatever is on `main` at the next deploy.

## Manual Deployment

Any push to `main` redeploys the current version. The workflow can also be run manually from
the Actions tab ("Build & publish docs" → "Run workflow").

## Troubleshooting

### Deployment Skipped

If the workflow logs "No .api-version file found - skipping deployment", the file
`docs/api/.api-version` is missing. It must be committed at that exact path.

### Wrong Version Deployed

Check the version extraction logic:

```bash
cat docs/api/.api-version | tr -d '[:space:]' | sed -E 's/^v?([0-9]+\.[0-9]+).*/v\1/'
```

This should output the major.minor version (e.g., `v1.2`).

### Inspecting What Is Deployed

```bash
git fetch origin gh-pages:gh-pages
uv run mike list
```

## References

- [Mike Documentation](https://github.com/jimporter/mike)
- [MkDocs Documentation](https://www.mkdocs.org/)
