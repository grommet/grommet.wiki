# Release

This page describes the release process for [Grommet](https://github.com/grommet/grommet). GitHub Actions prepares the release PR, tags the merged release, builds the package, stages it on npm, and creates the GitHub release. Maintainers still review the release, perform QA, merge the PR, and approve the staged package on npm.

## Prerequisites

1. Find a buddy to review the release with you.
2. Ensure you have the GitHub permissions needed to run workflows, review and merge the release PR, and investigate Actions runs. An npm maintainer with permission to approve staged packages must be available.
3. Decide the release scope using Grommet's versioning conventions:
   - **Major:** significantly changed or incompatible public API or behavior.
   - **Minor:** notable, backwards-compatible new functionality.
   - **Patch:** fixes and minor enhancements.
4. Review changes since the previous release, including contributor names, required [grommet-site](https://github.com/grommet/grommet-site) documentation updates, and updates to [grommet-designer](https://github.com/grommet/grommet-designer) for new components or props.

## Prepare and review the release candidate

1. Open [Draft release version PR](https://github.com/grommet/grommet/actions/workflows/package-release-version-pr.yml) in GitHub Actions and select **Run workflow** on `master`.
2. For the first run, leave `reviewed_run_id` empty. Optionally provide `from_tag`; otherwise the workflow uses the latest tag. Leave `to_tag` as `HEAD`, or provide a ref that resolves to the current `master` commit. Run the workflow.
3. After the run succeeds, download its `release-notes-draft` artifact. It contains the release checklist, release notes, announcement draft, and candidate commit SHA. Record the **run ID** from the Actions run URL for the next step.
4. With your release buddy:
   - Review the checklist, notes, announcement, suggested version bump, and included changes. The checklist is a guide, not a guarantee of test coverage.
   - Resolve or explicitly accept missing-test findings. Check documentation and designer updates.
   - Run Storybook (`yarn storybook`) and exercise the affected components in Chrome, Firefox, and Safari. Spot-check bulk changes and resolve issues before releasing.
   - Select the appropriate major, minor, or patch bump. Review contributor names for the announcement.
5. Run **Draft release version PR** again on `master`, setting:
   - `reviewed_run_id` to the successful first run's numeric ID.
   - `checklist_reviewed` to true.
   - `bump_override` to `patch`, `minor`, or `major` (not `review`).

   The workflow requires the reviewed candidate to still be the current `master`. If `master` has advanced, generate and review a new candidate instead.

6. The workflow opens a `release/vX.Y.Z` PR with the version change and generated notes in `CHANGELOG.md`. Review the version, release notes, and PR checks; make any needed wording corrections in the PR before merging. Editing a downloaded artifact does not update the artifact consumed by the workflow.

   For release notes, use past tense, capitalize component names, wrap prop names in backticks, and group multiple changes by component or topic; use General for other changes.

7. Once QA and required checks are complete, have the PR reviewed and merge it into `master`. Do not commit the version directly to `master` or manually create the tag as part of the normal process.

## Automated build and staging

1. Monitor [Tag release on PR merge](https://github.com/grommet/grommet/actions/workflows/release-tag-on-pr-merge.yml). After the release PR merges, it waits for merge-commit CI, creates the `vX.Y.Z` tag, and dispatches the build workflow.
2. Monitor [Build and stage tagged release](https://github.com/grommet/grommet/actions/workflows/package-release-tag-publish.yml). It builds and packs the package, generates the source archive and license report, stages the package on npm using trusted publishing, and creates a GitHub release with notes from `CHANGELOG.md` and the generated assets.
3. Check both workflow runs for success. If a run fails, investigate its logs and determine which steps already completed before retrying; do not assume that a failed run left no tag, staged package, or GitHub release.

**Important:** A GitHub release is created after npm staging, but the npm package is not publicly published until a maintainer approves it.

## Approve and confirm publication

1. An authorized npm maintainer reviews the package in the Grommet package's **Staged Packages** tab on npm and approves it to publish.
2. Confirm the new version is available on [npm](https://www.npmjs.com/package/grommet).
3. Check the [GitHub release](https://github.com/grommet/grommet/releases): verify the version, notes, package tarball, source archive, and license report.
4. Verify the release in [CodeSandbox](https://codesandbox.io/s/m7mml8l0zj), including functionality specific to the release. If the version is not yet in the dropdown, enter it manually in `package.json`; the UI may take time to sync with npm.

## Last steps

1. Update the [CodeSandbox template](https://codesandbox.io/s/m7mml8l0zj) to the new version. Access to the grommetux account is required.
2. Update [grommet-site](https://github.com/grommet/grommet-site) as needed: remove applicable stable notifications, update dependencies to the released version, and verify the site builds and deploys.
3. Post the release announcement in Grommet Slack's `#announcements`, thanking contributors. Also post in `hpe-design-system` and `ccs-ui-dev` without the contributor list. The generated announcement is a draft and should be reviewed before posting.
4. Generate a release SBOM using Revenera and load it into VTN.
5. Close the release issue and file the next month's issue.
6. Review Grommet dependency upgrades for the next release, allowing time to catch regressions.

This workflow describes the **grommet** repository. Do not assume it also applies to `grommet-icons` or `grommet-theme-hpe`; check those repositories' release workflows separately.