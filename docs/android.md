# Android support and access

[PlainApps handbook](../README.md) · Proposed standards · [Current app settings](projects.md)

## Platform support

Design for phones, larger screens, landscape and resizable windows. Core features should work without Google Play services. Decide TV, car and watch support per app.

| Setting | Family default | When to revisit |
| --- | --- | --- |
| `minSdk` | Start new projects at **Android 8.0 (API 26)** if the core task works reliably. Keep each existing app's minimum. | Identify the failing feature, affected devices, fallback cost and evidence before changing it. Dropping support is a major release. |
| `targetSdk` | Aim for the latest stable behavior the app has verified. Review each stable platform release and the requirements of any distribution channel in use. | Check behavior changes, especially file access, background work, media controls, window layout and navigation. Record any delay and what would clear it. |
| `compileSdk` | Use a stable SDK supported by the toolchain. Guard newer calls and provide fallbacks down to the app's minimum. | Review when tooling, dependencies or a feature need new APIs. Give target changes their own review. |

Report tested devices and Android versions separately. The target SDK sets runtime behavior. It says nothing about the highest version tested. See Android's [build settings](https://developer.android.com/build) and [API level table](https://developer.android.com/guide/topics/manifest/uses-sdk-element).

## Access by task

What must the app read or change, for how long, and what should still work if access is refused?

| Task | Start with | Recovery or limit |
| --- | --- | --- |
| Open one file or import subscriptions | System file picker with read access | Cancel returns to the previous screen without changes. |
| Maintain a library | Remember read access to a folder the user picked | Rescan only selected locations. On lost access, retain progress and offer to reconnect. Release unused grants when no library entry needs them. |
| Export a backup | Let the user choose the destination | Explain what is included and whether private links are present. Keep the source files untouched. |
| Continue listening with the screen off | Playback service tied to active listening | Test pausing, stopping and interruptions. Justify wake locks independently for each player. |
| Refresh subscriptions | Manual refresh and a user-controllable schedule | Respect network preferences. Avoid repeated retries. Preserve saved content when refresh fails. |

Use the [Storage Access Framework](https://developer.android.com/training/data-storage/shared/documents-files) for user-selected documents and folders. One folder grant can cover every chapter of a book without scanning the device.

## Network boundaries

**Local files.** Keep internet access out of local readers and players, including dependencies. Use embedded artwork, nearby files or a placeholder. A document provider or separate updater may make its own connections.

**Feeds and streams.** Explain which action contacts which service, including third-party lookups such as resolving an Apple Podcasts link. Let users control scheduled refreshes and downloads. Keep saved articles and downloaded episodes available when a request fails.

**Offline mode.** If the app offers this switch, stop all app requests, including background work. If the next item requires streaming, explain why playback stopped. An app that only caches articles should describe what remains readable offline.

Avoid shared accounts, advertising SDKs, analytics and automatic crash uploads. Keep private feed credentials scoped to their source and out of logs, screenshots and routine exports.

## Reviewing an access change

Record the task, narrower option considered, reason it falls short, scope and lifetime, and behavior on denial or revocation. A short paragraph in the app's existing privacy or design notes is enough.

Check the [merged release manifest](https://developer.android.com/build/manage-manifests) and packaged app after dependency or manifest changes. Compare requested permissions, exported components and background triggers with the previous build. Investigate additions even when Android shows no prompt. Update the app's permission checks and user-facing explanation together.
