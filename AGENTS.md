# Working on PlainApps Meta

- Read [the handbook](README.md) first. Keep implementation work in the relevant app repository.
- Write concise, direct guidance for a single-maintainer project. Organize shared examples by task. Keep app inventories in the project register.
- For UI design, feature implementation and review, explicitly [check for duplicate feedback](docs/development.md#avoid-duplicate-feedback). Identify what already communicates the result before adding a message. Preserve accessible state, useful recovery actions and errors.
- For version updates and release preparation, apply the [release writing guide](docs/releases.md#writing-release-notes-and-changelogs). Check each audience’s summary against the full release, keep walkthroughs in user help and verify version references across affected files.
- Separate current observations, proposed defaults and adopted decisions. Preserve each app's purpose and existing support commitments when suggesting changes.
- When refreshing [the project register](docs/projects.md), inspect the app module, version properties, main manifest and relevant app docs. Record the review date. Link only to verified public repositories of released apps. Keep unreleased apps unlinked and omit local checkout names and private revisions. Distinguish source values from published versions and source permissions from packaged permissions.
- Keep shared decisions in one place. Link to the relevant guide instead of copying entire app runbooks. Use portable paths and omit private fixtures, credentials and signing details.
- For documentation changes, check Markdown links, table consistency and claims against the sources used. Report unavailable evidence explicitly. Android builds are unnecessary for handbook-only edits.
