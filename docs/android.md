# Android support and access

[PlainApps handbook](../README.md) · Proposed standards · [Current app settings](projects.md)

## Platform support

Design for Android phones and usable layouts on larger screens, in landscape and in resizable windows. Keep core tasks available on Android-based systems without Google Play services. Treat dedicated TV, car and watch experiences as individual product decisions. Document which surfaces have actually been tested.

| Setting | Family default | When to revisit |
| --- | --- | --- |
| `minSdk` | Start new projects at **Android 8.0 (API 26)** if the core task works reliably. Keep each existing app's minimum. | Identify the failing feature, affected devices, fallback cost and evidence before changing it. Dropping support is a major release. |
| `targetSdk` | Aim for the latest stable behavior the app has verified. Review each stable platform release and the requirements of any distribution channel in use. | Check behavior changes, especially file access, background work, media controls, window layout and navigation. Record any delay and what would clear it. |
| `compileSdk` | Use a stable SDK supported by the toolchain. Guard newer calls and provide fallbacks down to the app's minimum. | Review when tooling, dependencies or a feature need new APIs. Give target changes their own review. |

The minimum sets the install floor. The target selects platform behavior. The compile level controls which APIs the build can use. Report the **versions tested** separately. A target of 36 alone says nothing about a test run on 37 or a maximum supported version. See Android's [build settings](https://developer.android.com/build) and [API level table](https://developer.android.com/guide/topics/manifest/uses-sdk-element).

## Access by task

Start with the user's action and work outward. What must the app read or change, for how long, and what should still work if access is refused?

| Task | Start with | Recovery or limit |
| --- | --- | --- |
| Open one file or import subscriptions | System file picker with read access | Cancel returns to the previous screen without changes. |
| Maintain a library | Remember read access to a folder the user picked | Rescan only selected locations. On lost access, retain progress and offer to reconnect. Release unused grants when no library entry needs them. |
| Export a backup | Let the user choose the destination | Explain what is included and whether private links are present. Keep the source files untouched. |
| Continue listening with the screen off | Playback service tied to active listening | Test pausing, stopping and interruptions. Justify wake locks independently for each player. |
| Refresh subscriptions | Manual refresh and a user-controllable schedule | Respect network preferences. Avoid repeated retries. Preserve saved content when refresh fails. |

Use the [Storage Access Framework](https://developer.android.com/training/data-storage/shared/documents-files) for user-selected documents and folders. A folder grant can be the right size for a multi-file book. Avoid device-wide scanning when the user has already told us where the books are.

## Network boundaries

**Local only** means the app can do its job without initiating network requests. Keep internet access out of these apps, including libraries that would add it. A separately installed updater or a document provider can have its own network behavior. Describe the boundary accurately.

- **PComics** keeps its zero-requested-permissions design. Use the chosen documents and local metadata.
- **PAudioBooks** plays local books. Its playback service and screen-off wake lock have specific jobs. A missing cover gets a local fallback.
- **PMusic** scans chosen folders and uses embedded or local art. Test playback before adopting any other player's permissions.

**Connected when needed** allows data transfers that serve a requested feature, including scheduled work. Show what triggers connections, which services receive them and how to stop background activity.

- **PPodcast** needs feeds, artwork, chapters, streams and downloads. Resolving an Apple Podcasts link can contact Apple. Offline mode must stop background requests too. When the next episode is unavailable offline, explain why playback stopped.
- **PRSS** refreshes configured sources and can fetch thumbnails for source views. Keep cached articles readable when refresh fails. Preserve saved items through routine cleanup. Distinguish offline reading from a switch that blocks all traffic.

Avoid family accounts, advertising SDKs, analytics and automatic crash uploads. A private feed may need its own credentials. Keep them scoped to that source and out of logs, screenshots and routine exports. Make optional network features easy to identify and disable.

## Reviewing an access change

Record the task, narrower option considered, reason it falls short, scope and lifetime, and behavior on denial or revocation. A short paragraph in the app's existing privacy or design notes is enough.

Check the [merged release manifest](https://developer.android.com/build/manage-manifests) and packaged app after dependency or manifest changes. Compare requested permissions, exported components and background triggers with the previous build. Investigate additions even when Android shows no prompt. Update the app's permission checks and user-facing explanation together.
