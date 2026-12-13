# LeadLike SFDC

This repository holds the documentation (GitBook structure) for the **LeadLike** concept: a Salesforce-powered learning platform
with personas, learning paths and flow automation.

## Status
Documentation only. The repository currently contains **no Salesforce metadata** (`force-app/`) and **no GitHub Actions workflow**.
An earlier version of this README listed `force-app/`, `scripts/` and `docs/` folders and a deployment badge; none of these exist here, so they were removed.
An earlier `deploy.yml` workflow was also removed: it was not valid YAML and deployed from a `force-app` folder that does not exist.

## What is here
- `project-overview.md`, `flow-documentation.md`, `leadlike-docs.md`: concept, architecture overview and flow notes
- `getting-started/`: GitBook starter pages
- `SUMMARY.md`, `book.json`: GitBook table of contents and configuration
- `readme.md`: GitBook welcome page (listed in `SUMMARY.md`)

## Note on the two README files
`README.md` (this file) is declared as the GitBook entry point in `book.json`, and `readme.md` is listed separately in `SUMMARY.md`.
Both are kept unchanged in role until the GitBook synchronization is verified; they differ only by letter case, which can collide on case-insensitive file systems (Windows, macOS).
