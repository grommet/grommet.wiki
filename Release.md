This wiki page is documenting the Grommet release process:

## Pre-requisites:
1. Make sure you have github write permissions on the grommet repo.
1. Make sure you have NPM permissions to officially publish the release on NPM.
1. Know the semantic versioning rules to determine whether the release is a major/minor/hotfix releases.
1. Make sure you are familiar will all the background content avaliable on this recording <link>
1. Go over all recent commits from the previous release, summerize notes from each commit that is releavnt to the production release.
1. Write side names of all the contributors that had contributed to the release.

## Let's get started:
1. Open your local clone of grommet - make sure it is all cleaned-up without any local changes on your master branch.
1. `git pull` - make sure you are up to date with master branch.
1. Deploy storybook locally to make sure things are compiling/working as expected - without any warnings and errors.
1. In `package.json` update the version following the [Semantic Versioning](https://semver.org/) conventions.
1. Add and commit direct to master with message Updated vX.Y.Z (i.e., Updated v2.17.0) - this is the only time we directly commit to the master branch (EVER 😉).
1. `git push` the commit of package.json - to play it safe, continue to the next step after circleci finiahes without any errors/warnings.
1. Create github tag `git tag vX.Y.Z` - One have to include the “v” on the tag, so cicrcleci/github will register it properly.
1. Check that the push to master has passed in [CircleCI](https://app.circleci.com/pipelines/github/grommet/grommet). If yes, push tag using git push origin vX.Y.Z.
1. `yarn build` to create the production files.
1. `npm run pack` to create the license files (there should be 2 files created, a .json and .tgz files)

## On Github:
Create the release https://github.com/grommet/grommet/releases) Paste release notes
Drag in license files
Hit publish
Update Change Log by pasting the release notes in (https://github.com/grommet/grommet/wiki/Change-Log)
In grommet-site repo:
git pull
remove yarn.lock and upgrade so that docs are up to date
git commit and git push
Confirm the release was successful:
Confirm latest version is displayed on NPM (https://www.npmjs.com/package/grommet)
Confirm latest version is available on CodeSandbox (https://codesandbox.io/s/m7mml8l0zj) (change version manually in package.json if it doesn’t show up in the dropdown)
Finally, post an announcement in #announcements on Grommet Slack.
