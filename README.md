# LEADR Documentation

Centralized documentation repository for [LEADR](https://leadr.gg) - the cross-platform leaderboard backend for indie game developers.

**Live documentation**: https://docs.leadr.gg

## Overview

This repository aggregates documentation from multiple upstream repositories (API and SDKs) and publishes versioned documentation using MkDocs Material and Mike. Upstream repositories contribute documentation bundles via automated pull requests from CI/CD pipelines.

**Important**: All upstream documentation bundles must be provided as Markdown files (.md). The build process uses MkDocs to convert these to static HTML.

## Documentation Structure

```
docs/
├── guides/                        # Curated onboarding guides
├── reference/                     # Curated key reference docs
├── api/                           # Mostly generated API documentation
│   ├── .api-version               # Docs version trigger file (e.g., "v1.2.3")
│   ├── openapi.json               # OpenAPI specification
│   ├── http-api/                  # HTTP API guides
│   └── reference/                 # Generated API reference
├── sdks/                          # SDK documentation
│   ├── sdk-versions.json          # SDK-API compatibility matrix
│   └── {engine}/                  # Per-language SDK docs
│       ├── sdk.meta.json          # SDK metadata (version, commit, generator)
│       ├── {version}/             # Versioned SDK documentation
│       │   ├── index.md
│       │   ├── *.md               # Documentation pages
│       │   └── assets/            # Images, diagrams, etc.
│       └── latest -> {version}    # Symlink to latest version
└── *.md                           # General documentation pages
```

## Configuration

The `mkdocs.yml` file is the central configuration point for the entire documentation site. It controls:
- Site metadata (name, URL, description)
- Navigation structure and page ordering
- Theme configuration (Material theme with custom overrides)
- Plugins (search, autorefs, section-index, mike)
- Markdown extensions (admonition, code highlighting, tabbed content)
- Build output directory (`site-md`)

Any changes to site structure, navigation, or features should be made in this file.

## Versioning

The documentation is a single living site: only the current docs are published, under `/latest/`. The site covers components that are released separately (the LEADR OSS API, the Unity and Godot SDKs, and the LEADR app), and each page documents the latest release of its component.

## How It Works

### Automated Documentation Updates

1. **Upstream Release**: When an API version is released, CI generates documentation and creates a PR to this repository
2. **PR Contents**:
   - Updated documentation files
   - `.api-version` file
3. **Review & Merge**: Review the PR and merge to `main`
4. **Automatic Deployment**: GitHub Actions deploys with Mike to GitHub Pages

### Deployment Process

On every push to `main`, the `deploy.yml` workflow:
1. Extracts the version from `.api-version` (e.g., `v1.2.3`) and converts it to major.minor (e.g., `v1.2`)
2. Deploys using Mike: `mike deploy v1.2 latest --update-aliases`
3. Deletes every other deployed version
4. Sets `latest` as the default version
5. Copies `pages-root/` (`robots.txt`, `404.html`) to the root of `gh-pages`
6. Pushes the `gh-pages` branch

Documentation is available at:
- `https://docs.leadr.gg/latest/` - All pages (canonical URLs)
- `https://docs.leadr.gg/` - Redirects to latest

## Local Development

### Prerequisites
- Python 3.11+
- [uv](https://github.com/astral-sh/uv) package manager

### Setup & Usage

```bash
# Install dependencies (uv handles this automatically)
uv sync

# Serve docs locally with hot-reload
uv run mkdocs serve

# Build static site (output to site-md/)
uv run mkdocs build

# List deployed versions
uv run mike list
```

## Manual Deployment

Any push to `main` redeploys the docs. The deployment workflow can also be triggered manually from the Actions tab.

## Documentation

- [VERSIONING.md](VERSIONING.md) - Detailed versioning and deployment guide

![Umami pixel](https://cloud.umami.is/p/qE29SYTi9 "Umami pixel")
