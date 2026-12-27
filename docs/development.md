# Development guide

[PlainApps handbook](../README.md) · Proposed standards and recommendations

## Design from the task

“Save this song without interrupting the album” gives both a design decision and a test. Keep the heart separate from Play. Tapping it should update Favorites and leave playback, the queue and the file alone.

### Shared standards

- Keep the main action easy to reach. Preserve the user's place when returning from details or settings. Make Back predictable.
- Use familiar Android controls and plain verbs. Distinguish **Remove from library** from **Delete file**. Label the effect of destructive actions and offer undo or confirmation where appropriate.
- Make selected states clear without relying on color. Give icon actions accessible names, support larger text, and provide alternatives to gestures such as dragging a queue item.
- Design the empty, busy, offline, unavailable and error states that apply. Offer a specific recovery action. A missing folder should lead to **Reconnect folder**, while an empty library should offer **Add folder**.
- Keep source media separate from app-managed downloads, cached data and user-created state. Cleanup should have a defined scope. Test that saved work survives it.

**Recommendations.** Follow the system theme by default. Allow task-specific choices such as a sepia article page or a distraction-free comic reader. Reuse familiar terms for the same action. Let each app choose its navigation, density, colors and screen structure.

## Avoid duplicate feedback

**Let the control confirm the action.** If the result is already clear where the user is looking, skip the success toast, snackbar or extra status line. Before adding a message, ask what the user would miss without it.

An earlier PComics version showed a toast whenever the favorite or bookmark icon changed. An outlined or filled icon already shows the result in both directions and stays visible after a toast would disappear.

Use a message to offer **Undo** after removing a row, confirm an off-screen export or explain a failed save. If a bookmark fails to save, restore the previous state.

### Checks for designers and implementers

- **During design**, walk through the action and its reverse. Identify how the user can tell what changed. If the control is unclear, improve its state or label first.
- **During implementation**, check what the control, screen and shared message handlers already do. Keep other views in sync. Expose the control's name and current state to accessibility services. Avoid a manual announcement when the screen reader already reports the change.
- **During review**, toggle the action several times in quick succession. Check that the final state is clear, no stale messages queue up and TalkBack reports each change once. Exercise a failed save separately so removing routine confirmations doesn't hide errors.

## Architecture and dependencies

Prefer a public Android API when it does the job well. Use an established library when it materially improves reliability, compatibility or maintenance. For a new runtime dependency, record its purpose, license, transitive additions, minimum SDK impact and any new access. Pin versions and use the project's dependency verification process.

Prefer Kotlin for new projects. Keep working UI, storage and build choices independent of language migrations.

Share code where behavior and tests match, such as handling audio interruptions. Keep chapter navigation and playlist ordering specific to each player.

## Documentation that stays useful

Keep these answers easy to find. Small projects can combine sections and link to existing material.

| Location | Reader's question |
| --- | --- |
| README | What does the app do, which Android versions can run it, how do I install it and what works offline? |
| Usage or help | How do I add content, recover lost access, export my work and remove things safely? |
| Privacy and permissions | What can the app access, store, transmit or delete? Which actions trigger a connection? |
| Build and test notes | What tools and commands do I need, what has been verified, and which checks need a device? |
| Design or architecture notes | Which decisions protect the core workflow, and what must survive updates? |
| [Release notes and listings](releases.md#what-goes-where) | What will I notice after updating, and do I need to do anything? |
| [Repository changelog](releases.md#what-goes-where) | Which version introduced a feature, fix, migration or developer tool? |

Update the relevant answer with the change. Label planned behavior and outstanding checks clearly. Use shareable sample content in screenshots and tests. Keep private libraries, secrets and machine-specific paths out of published examples.

## Verification

Match the checks to the change. For a documentation edit, verify the links and factual claims. For code, run the app's relevant build, lint and automated tests. Exercise real platform behavior on an emulator or device. Report which kind of test ran and any gaps.

For release review, cover a clean install and an in-place upgrade where a previous build exists. Exercise the core path on the minimum and a recent stable Android version, plus any intermediate version where behavior changes. Check accessibility and larger layouts on changed screens. Use physical devices for hardware-dependent claims such as audio routing.

| Task | Regression check |
| --- | --- |
| Bookmark a page | Toggle the bookmark without a success toast. Change layout and reopen the same page. Check the original file is untouched. |
| Resume listening | Pause mid-chapter and reopen offline. Verify position, speed and bookmarks. |
| Go offline | Queue a download followed by a stream. Enable Offline mode. Check playback, the transition and background traffic. |
| Save a favorite | Mark a track during album playback. Check the next track, restart and verify Favorites. |
| Save an article | Run cleanup, disconnect and reopen the saved article. Verify its text and read state. |

## Documenting a difference

Record the reason, evidence, user impact and when to revisit the decision in the app’s docs. Summarize lasting differences in the [register](projects.md).
