# Project register and roadmap

[PlainApps handbook](../README.md) · Observed 27 December 2026

## Android applications

This snapshot records the default build settings reviewed on the date above. Version names and codes identify source configurations. They can differ from the latest public releases. Check each app's release history before choosing a version or update code.

| App | Main language | Minimum Android (API) | Target API | Compile API | Version name | Code |
| --- | --- | --- | ---: | ---: | --- | ---: |
| PComics | Java | 8.0 (26) | 36 | 36 | `1.9.0` | 15 |
| PAudioBooks | Kotlin | 8.0 (26) | 37 | 37 | `0.2.0` | 3 |
| PPodcast | Java | 10 (29) | 36 | 37 | `1.0.1` | 5 |
| PMusic | Kotlin | 9 (28) | 36 | 37 | `0.1` | 1 |
| PRSS | Kotlin | 8.0 (26) | 36 | 37.2 | `0.1.0-dev` | 1 |

### Where to check

Each project defines its Android settings in the app module's Gradle build file. PComics and PPodcast read version values from the root `gradle.properties`. Check variant overrides before comparing test builds.

| App | Repository | Default application ID | Further reading in that project |
| --- | --- | --- | --- |
| PComics | [ComicReader](https://github.com/jnesew/ComicReader) | `io.github.jnesew.comicviewer` | `PRIVACY.md`, `docs/RELEASING.md` |
| PAudioBooks | [PAudioBooks](https://github.com/jnesew/PAudioBooks) | `io.github.jnesew.paudiobooks` | `docs/SECURITY_AND_PERMISSIONS.md`, `docs/RELEASING.md` |
| PPodcast | [PlainPodDroid](https://github.com/jnesew/PlainPodDroid) | `io.github.jnesew.plainpoddroid` | `docs/THREAT_MODEL.md`, `docs/VERSIONING.md` |
| PMusic | Unreleased | `org.pmusic.local` | — |
| PRSS | Unreleased | `io.github.jnesew.rss` | — |

Keep existing IDs even where branding has changed. Refresh this snapshot when reviewing family policy or when an app changes its support, identity or access model. Release histories belong in the individual projects.

## Differences worth reviewing

| Decision | Proposed next step |
| --- | --- |
| How far back should Android support go? | Start new apps at API 26 when practical. Keep existing floors. PMusic's design cites codec support. Document PPodcast's constraints before considering a change. |
| When should target SDKs converge? | Review API 37 behavior in the four apps targeting 36. Move each after its own checks pass. PRSS already distinguishes testing on 37 from targeting it. |
| Should every preview have a suffix? | Keep both established paths. PAudioBooks uses plain numbers for previews. PPodcast also supports numbered candidates. Use the [release guide](releases.md) to choose. |
| What needs documenting first? | PMusic has design and verification notes. Add a user-facing README and settle its three-part version before public distribution. Keep PRSS's development label until release preparation. |

## Kotlin direction

Kotlin is the recommended starting language for new Android projects. PComics and PPodcast are candidates for a gradual transition if the maintenance benefits justify the work. Neither migration is scheduled. Continue ordinary Java maintenance under each project's existing rules.

1. **Establish a baseline.** Agree on a separate migration scope in that repository. Record the build, dependencies, permissions, upgrade behavior and representative test results. PRSS's migration notes provide a worked example.
2. **Try one small conversion.** Choose isolated logic with tests, such as comic page ordering or podcast queue ordering. Compare results and review the build implications before converting more.
3. **Preserve behavior through upgrades.** For PComics, reopen an existing library with grants, bookmarks and page positions intact. For PPodcast, replay a downloaded episode offline and check subscriptions, queue, credentials, progress and scheduled work.
4. **Decide whether to continue.** Keep changes reviewable and reversible. Separate UI redesign, storage migration and dependency replacement from language conversion. Pause if the pilot adds more maintenance than it removes.
