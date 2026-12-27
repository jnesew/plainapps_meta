# PlainApps

**Android development handbook · Draft 0.1 · 27 December 2026**

PlainApps is a collection of small Android apps for reading and listening. Each app has a specific job. This handbook covers the decisions they have in common.

## Principles

- **Design around the task.** A music player needs a prominent next-track button. In an audiobook player, a short skip is often more useful. The two can share playback code and still have different controls.
- **Ask for the least access that works well.** Use a file picker to open one document. For a library, remember a folder the user chooses so they can add files without picking each one.
- **Keep local features offline.** Local files should work from the first launch in airplane mode. Connect when a feature needs it, such as refreshing a feed or streaming an episode. Keep saved content available offline.
- **Protect the user's collection.** Removing a folder from a library should leave its files alone. Preserve progress, playlists, subscriptions and saved items across upgrades.

## Guides

- [Android support and access](docs/android.md) covers SDK levels, permissions and networking.
- [Development](docs/development.md) covers UI design, [duplicate feedback](docs/development.md#avoid-duplicate-feedback), dependencies and testing.
- [Versioning and releases](docs/releases.md) covers update codes, previews and [release notes](docs/releases.md#writing-release-notes-and-changelogs).
- [Project register](docs/projects.md) lists the apps, their repositories, current settings and planned changes.

The guides propose defaults. Follow each app's own requirements and document any exceptions there.

[Contributing](CONTRIBUTING.md) · [The Unlicense](LICENSE) applies to this handbook. Each app has its own license.
