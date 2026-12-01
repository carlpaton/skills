# Changelog

Changes to the `sdlc` plugin. Versions follow `version` in `.claude-plugin/plugin.json`.

## 0.2.0

### Changed

- The `intent/`, `spec/`, `tasks/`, `verification/`, `releases/` and `incidents/` folders now live under `docs/sdlc/` instead of the repo root. Branch names are unchanged. For a project with files in the old folders, the skills offer to move them, and keep using the root folders if you decline.

## 0.1.2

### Changed

- `setup`: the .NET profile now names its default layering as Clean Architecture, records layer responsibilities and a "where does new code go?" rule, and asks about alternatives (single project, vertical slices).
- `setup`: decision records now list alternatives considered and trade-offs, and architecture conventions must name the pattern and each part's responsibility.

## 0.1.1

- Earlier release. See the git history.
