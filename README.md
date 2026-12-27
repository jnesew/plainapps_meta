# PlainApps

**Family handbook · Draft 0.1 · 27 December 2026**

PlainApps makes focused Android apps for people who want to read and listen on their own terms. A reader should open the comic you chose. A player should remember where you stopped. Neither task should require handing over the rest of your library or signing up for a service.

Each app stands on its own. We share decisions that make the apps easier to trust, learn and maintain. We design the experience around what someone came to do.

## What each app gets right first

| App | The task | What deserves the best spot on screen |
| --- | --- | --- |
| **PComics** | Pick up an issue where I stopped | The page, with reading direction, zoom and layout close at hand |
| **PAudioBooks** | Continue a book across many listening sessions | Resume position, chapter navigation, short skips and bookmarks |
| **PPodcast** | Keep up with shows on my own schedule | New episodes, Up next, downloads and per-show playback choices |
| **PMusic** | Put on an album or build a queue | Track order, shuffle, repeat and easy queue changes |
| **PRSS** | Catch up on feeds and save things to read later | A scannable timeline, readable articles and reliable saved items |

Consider the **Next** button. In PMusic, skipping to the next track is routine. In PAudioBooks, accidentally jumping a chapter can lose the thread of a story. Put short skips within easy reach and make chapter changes explicit. The players can share code for handling an audio interruption without sharing a control layout.

## Principles

1. **Design for one job.** Start with the frequent action. Give secondary actions a place where they won't crowd it out. A feature in one app creates no obligation for another.
2. **Ask for the least access that works well.** Opening one comic calls for a file picker. Managing a library can justify remembering a selected folder. Making someone pick every chapter separately would defeat the purpose.
3. **Keep local tasks local.** Reading files and listening to local music or books should work from first launch in airplane mode. A feed reader can refresh feeds and a podcast player can stream episodes. Keep the work they have already saved useful offline.
4. **Respect the user's collection.** Distinguish forgetting a folder, clearing a cache and deleting a file. Preserve progress, playlists, subscriptions and saved items across upgrades. Explain irreversible consequences before acting.
5. **Make the trade-off visible.** If the narrower approach would make a core task unreliable, document the concrete failure, the extra access needed and how users remain in control. Choose the simplest approach that meets the need.

## How to use this draft

The principles describe the direction. **Standards** in the guides are proposed family defaults. **Recommendations** leave room for app-specific choices. The [project register](docs/projects.md) records what exists today and the decisions still open. This draft changes no app's support promise, permissions or release process.

| When you need to… | Start here |
| --- | --- |
| Check an app's Android versions, language or planned changes | [Project register and roadmap](docs/projects.md) |
| Choose SDK levels, justify a permission or scope network activity | [Android support and access](docs/android.md) |
| Review whether an action needs a toast or other confirmation | [Avoid duplicate feedback](docs/development.md#avoid-duplicate-feedback) |
| Design a screen, choose a dependency, document or test a change | [Development guide](docs/development.md) |
| Choose a version, prepare a preview or check an upgrade | [Versioning and releases](docs/releases.md) |
| Decide what belongs in release notes, the changelog or a store listing | [Writing release notes and changelogs](docs/releases.md#writing-release-notes-and-changelogs) |

Keep the reasoning shared here and the implementation details in the app. Follow the app's own instructions when working there. If a family default doesn't fit, record the reason and the condition for revisiting it in the app's existing docs. Summarize lasting differences in the register. A useful difference can stay.

## Contributing

See [how to propose a change](CONTRIBUTING.md) to the shared guidelines. The [project register](docs/projects.md#where-to-check) lists public repositories for released apps.

## License

This handbook is released under [the Unlicense](LICENSE). Each app has its own license.
