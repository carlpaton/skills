# Where SDLC documents live

The loop's documents live under `docs/sdlc/`, in `intent/`, `spec/`, `tasks/`, `verification/`, `releases/` and `incidents/`. Create a folder when the first file is written to it. Git branch names such as `spec/<issue#>-<slug>` are not paths and have no `docs/sdlc/` prefix.

## Projects that use the old root folders

Earlier versions of these skills wrote those folders to the repo root. Before looking for or writing a document, check whether the root has any of them holding SDLC files (named `<issue#>-<slug>.md`, or `<date>-<slug>.md` for incidents). A folder with other content, such as a test suite in `spec/`, is not one of these: leave it alone.

If there are old SDLC files, tell the user and offer to move all of them in one PR of their own: `git mv` each file into the matching folder under `docs/sdlc/`, then update references to the old paths, including `source:` and `intent:` front matter, links, `CLAUDE.md` and workflow path filters. Do not move anything without their agreement, and merge the move before continuing. If they decline, keep reading and writing the root folders for this project, so its documents are never split between two places.
