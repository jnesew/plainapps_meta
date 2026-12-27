# Versioning and releases

[PlainApps handbook](../README.md) · Proposed standard based on PComics, PAudioBooks and PPodcast

Each app ships independently. Choose one version per release cycle and track Android update codes separately.

## Choose a visible version

Use `MAJOR.MINOR.PATCH` for stable releases, including during `0.x` development. Choose the largest change in the cycle. Reset the lower components to zero when increasing a higher one.

| Change | Example | From `1.2.3` |
| --- | --- | --- |
| Patch | Fix lost playback position or correct a rendering bug | `1.2.4` |
| Minor | Add per-show speed controls or a new reading layout while preserving existing behavior | `1.3.0` |
| Major | Drop a supported Android version or require users to recreate their library | `2.0.0` |

A data-preserving migration or Kotlin conversion alone can ship as a patch. A required reset needs a separate justification and recovery plan. Documentation and tooling changes can wait for the next release.

Compare local and distributed versions numerically, including previews. Use the higher applicable baseline under the app’s release rules. Reuse the target across branches unless the scope requires a larger bump.

## Choose a distribution path

| Stage | Example name | How to use it |
| --- | --- | --- |
| Local development | `0.1.0-dev` or the assigned cycle name | Follow the project's debug and test conventions. Keep test builds separate from the installed public app where practical. |
| Numbered release candidate | `1.3.0-rc.1` | Use when testers need a visible candidate number. Advance to `-rc.2` for the next candidate. Start again at 1 for a new target. |
| Preview of the final APK | `1.3.0` marked as a prerelease | Use when the exact tested APK may become stable. Keep its bytes, code and tag unchanged on promotion. |
| Stable | `1.3.0` | Publish the accepted artifact and final notes. Use the tag `v1.3.0`. |

Removing an installed version suffix requires a new APK. Changing only the distribution label leaves the APK intact.

## Assign the Android update code

Track a positive integer `versionCode` per application ID. Reserve a code above the highest assigned or distributed code, including previews. Use it for the first distribution. Each changed APK sent to testers or users needs a higher code. Local rebuilds can reuse it.

Two possible paths from code 41 to version `1.3.0` follow.

| Path | First test | Second test | Stable |
| --- | --- | --- | --- |
| Numbered candidates | `1.3.0-rc.1` (42) | `1.3.0-rc.2` (43) | `1.3.0` (44) |
| Same APK promoted | `1.3.0` (42) | Retest identical APK (42) | Promote identical APK (42) |

Keep published tags and artifacts intact. Choose codes independently of version names. See [Android app versioning](https://developer.android.com/studio/publish/versioning).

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

The PComics 1.9 ranges are guidelines. One sentence can cover a single fix or tooling change. Put required actions first. Allow extra space for upgrade steps, Android support changes, data risks and security notices.

### Examples from PComics

- **Series layouts in 1.8.** A release bullet can say “Choose a default layout for a series. Issues with a custom layout keep it.” Explain how to select **Series default** and return to **Follow series** in the user guide.
- **Bulk imports in 1.9.** Readers need to know that the first comic appears immediately and the rest arrive in batches. The 250 ms refresh interval belongs in the changelog. The procedure for comparing intervals belongs in the benchmark guide.

Keep conditions such as “when the app can read the file directly.” Only quote performance gains backed by representative, repeatable measurements.

### Keeping a release in sync

1. **During development**, update the draft and affected guides. Preserve previous entries.
2. **At release preparation**, compare the full cycle with the previous public version. Remove duplicates, placeholders and superseded changes. Check that translations preserve benefits and caveats.
3. **Before publishing**, match the tag and notes to `versionName` and code-keyed listings to `versionCode`. Check the changelog date, README links and updater metadata again after candidate changes.

## Before distribution

- [ ] Verify the actual application ID, signing identity, version name and code against previous releases. Resolve conflicting records before assigning a new code.
- [ ] [Check release documentation](#keeping-a-release-in-sync) against the build. Make sure required upgrade actions and compatibility changes are easy to find.
- [ ] Run the app's release checks and [core workflow tests](development.md). Record the APK tested, Android versions, results and remaining gaps. Verify upgrade retention and review changes in access.
- [ ] Follow the app's own signing and distribution procedure. Keep the approved artifact, checksum and source revision together in the release record. Never include signing secrets.
- [ ] Distinguish prepared, tested and published builds. After publication, verify the downloadable APK matches the accepted one and record the actual release date.
