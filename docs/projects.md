# Project register and roadmap

[PlainApps handbook](../README.md) · Observed 27 December 2026

## Android applications

These build settings can differ from published releases. Check the app’s release history before assigning a version or update code.

| App | Main language | Minimum Android (API) | Target API | Compile API | Version name | Code |
| --- | --- | --- | ---: | ---: | --- | ---: |
| PComics | Java | 8.0 (26) | 36 | 36 | `1.9.0` | 15 |
| PAudioBooks | Kotlin | 8.0 (26) | 37 | 37 | `0.2.0` | 3 |
| PPodcast | Java | 10 (29) | 36 | 37 | `1.0.1` | 5 |
| PMusic | Kotlin | 9 (28) | 36 | 37 | `0.1.0` | 1 |
| PRSS | Kotlin | 8.0 (26) | 36 | 37.2 | `0.1.0-dev` | 1 |

### Where to check

Check the app module’s Gradle file and any variant overrides. PComics and PPodcast read versions from the root `gradle.properties`.

| App | Repository | Current application ID | Further reading in that project |
| --- | --- | --- | --- |
| PComics | [ComicReader](https://github.com/jnesew/ComicReader) | `io.github.jnesew.comicviewer` | `PRIVACY.md`, `docs/RELEASING.md` |
| PAudioBooks | [PAudioBooks](https://github.com/jnesew/PAudioBooks) | `io.github.jnesew.paudiobooks` | `docs/SECURITY_AND_PERMISSIONS.md`, `docs/RELEASING.md` |
| PPodcast | [PlainPodDroid](https://github.com/jnesew/PlainPodDroid) | `io.github.jnesew.plainpoddroid` | `docs/THREAT_MODEL.md`, `docs/VERSIONING.md` |
| PMusic | Unreleased | `io.github.jnesew.pmusic` | — |
| PRSS | Unreleased | `io.github.jnesew.prss` | — |

Use `io.github.jnesew.<app>` for new apps. Keep the application ID stable after release, even if the display name changes.

## Access by app

PComics requests no Android permissions. PAudioBooks and PMusic use playback services for local audio. PAudioBooks also uses a wake lock for screen-off playback. All three work without internet access.

PPodcast can stream or download episodes. Its Offline mode blocks app network traffic. PRSS can read saved articles offline while keeping scheduled feed refresh available.

## Differences worth reviewing

- **Android support.** PMusic’s API 28 minimum reflects codec support. Document PPodcast’s constraints before changing its minimum. Test API 37 behavior in each app targeting 36 before raising the target.
- **Previews.** PAudioBooks uses plain version numbers. PPodcast also supports [numbered candidates](releases.md#choose-a-distribution-path).

## Kotlin direction

PComics and PPodcast may move to Kotlin. Neither migration is scheduled. Continue Java maintenance in the meantime.

1. Record the current build, dependencies, permissions and upgrade tests. PRSS’s migration notes give an example.
2. Convert a small, tested feature such as page or queue ordering. Keep UI, storage and dependency changes separate.
3. Test an in-place upgrade. Check library access, bookmarks and page positions in PComics. Check subscriptions, credentials, offline playback, progress, the queue and scheduled work in PPodcast.
4. Compare the maintenance cost before continuing. Keep each step reversible.
