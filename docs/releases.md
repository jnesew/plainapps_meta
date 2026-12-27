# Versioning and releases

[PlainApps handbook](../README.md) · Proposed standard based on PComics, PAudioBooks and PPodcast

Each app ships independently. Pick the visible version for the whole release, keep Android's update code separate and record what actually reached users. The handbook's own draft number has no effect on app versions.

## Choose a visible version

Use `MAJOR.MINOR.PATCH` for stable releases, including during `0.x` development. Choose the largest change in the cycle. Reset the lower components to zero when increasing a higher one.

| Change | Example | From `1.2.3` |
| --- | --- | --- |
| Patch | Fix lost playback position or correct a rendering bug | `1.2.4` |
| Minor | Add per-show speed controls or a new reading layout while preserving existing behavior | `1.3.0` |
| Major | Drop a supported Android version or require users to recreate their library | `2.0.0` |

A data-preserving migration or Kotlin conversion alone can ship as a patch. A required reset needs a separate justification and recovery plan. Documentation and tooling changes can wait for the next release.

Check the app's local and distributed versions, including previews. If this cycle already has a suitable target, reuse it across branches and builds. Otherwise select the next version from the higher applicable baseline according to the app's release guide. Compare components numerically. Revisit the target if the scope grows.

## Choose a distribution path

| Stage | Example name | How to use it |
| --- | --- | --- |
| Local development | `0.1.0-dev` or the assigned cycle name | Follow the project's debug and test conventions. Keep test builds separate from the installed public app where practical. |
| Numbered release candidate | `1.3.0-rc.1` | Use when testers need a visible candidate number. Advance to `-rc.2` for the next candidate. Start again at 1 for a new target. |
| Preview of the final APK | `1.3.0` marked as a prerelease | Use when the exact tested APK may become stable. Keep its bytes, code and tag unchanged on promotion. |
| Stable | `1.3.0` | Publish the accepted artifact and final notes. Use the tag `v1.3.0`. |

A prerelease label describes distribution. A suffix is part of the installed version name. Removing a suffix requires a different APK. Follow the app's established path so update tools and testers know what to expect.

## Assign the Android update code

Use a positive integer `versionCode` per application ID. For each changed APK going to users or testers under that ID, allocate a code above the highest already assigned or distributed code, including previews. Use the cycle's reserved code for its first distribution. Local rebuilds alone need no bump. Never derive the code by joining version components.

For example, assume the highest assigned code is 41 and the next target is `1.3.0`. Choose **one** path.

| Path | First test | Second test | Stable |
| --- | --- | --- | --- |
| Numbered candidates | `1.3.0-rc.1` (42) | `1.3.0-rc.2` (43) | `1.3.0` (44) |
| Same APK promoted | `1.3.0` (42) | Retest identical APK (42) | Promote identical APK (42) |

If the preview changes, assign a new code and follow the project's rules for a fresh version and tag. Keep previously distributed artifacts identifiable. See [Android app versioning](https://developer.android.com/studio/publish/versioning).

## Writing release notes and changelogs

Lead with the most useful change for someone updating from the previous release. Give each bullet one topic. Combine commits that deliver the same outcome, and skip section headings for short updates.

### What goes where

| Destination | What belongs there | Typical length per release |
| --- | --- | --- |
| Public release notes (e.g. GitHub) | What users will notice, who is affected and anything they need to do. Include relevant limitations. | 60–120 words |
| Repository `CHANGELOG.md` | A dated record of notable user changes and technical work worth finding later, including migrations, compatibility, tooling and significant fixes. Group by area when helpful. | 100–180 words |
| Store or updater “What's new” | The most useful highlights in each supported listing language. Preserve conditions that affect the claim. Follow the channel's actual limits. | 250–500 characters per locale |
| User guide or help | Steps, gestures, menu paths, exceptions and examples people will still need after this release. | As needed |
| Technical docs and verification records | Implementation rationale, benchmark methods, test results, signing procedures and diagnostics. Link from the changelog when useful. | As needed |

These ranges come from the PComics 1.9 release guide. Treat them as editing targets. A single fix can take one sentence. If only developer tooling changed, say so plainly. Give upgrade steps, changes to Android support, data risks and security notices the space they need. Put required action near the top, even if a guide explains the details.

### Examples from PComics

- **Series layouts in 1.8.** A release bullet can say “Choose a default layout for a series. Issues with a custom layout keep it.” Explain how to select **Series default** and return to **Follow series** in the user guide.
- **Bulk imports in 1.9.** Readers need to know that the first comic appears immediately and the rest arrive in batches. The 250 ms refresh interval belongs in the changelog. The procedure for comparing intervals belongs in the benchmark guide.

Keep meaningful qualifications such as “when the app can read the file directly.” Use performance figures only when representative, repeatable measurements support them. A refresh interval alone says nothing about how much faster an import finishes.

### Keeping a release in sync

1. **During development**, update the current cycle's draft and any lasting user or technical guidance affected by the change. Keep previous versions' entries intact.
2. **At release preparation**, review the whole cycle against the previous public version. Remove superseded changes, duplicate bullets and placeholders. Write each summary for its audience. Check that localized highlights convey the same benefits and caveats.
3. **Before publishing**, match the notes and tag to `versionName`, the dated changelog entry to the intended release, and code-keyed listing files to `versionCode`. Follow the app's naming conventions and update any version references in README links, store or updater metadata. Recheck the date and code after candidate changes.

## Before distribution

- [ ] Verify the actual application ID, signing identity, version name and code against previous releases. Resolve conflicting records before assigning a new code.
- [ ] [Check release documentation](#keeping-a-release-in-sync) against the build. Make sure required upgrade actions and compatibility changes are easy to find.
- [ ] Run the app's release checks and [core workflow tests](development.md). Record the APK tested, Android versions, results and remaining gaps. Verify upgrade retention and review changes in access.
- [ ] Follow the app's own signing and distribution procedure. Keep the approved artifact, checksum and source revision together in the release record. Never include signing secrets.
- [ ] Distinguish prepared, tested and published builds. After publication, verify the downloadable APK matches the accepted one and record the actual release date.
