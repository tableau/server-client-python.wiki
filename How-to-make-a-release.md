This page explains how to make a new release of the Tableau Server Client.  It outlines the process and steps needed to take the development branch and turn it into a new release on pypi.

## 1. Update version

In the development branch, edit `setup.py` and change the version number to be the version number you will use for the release (e.g. `0.3`)

## 2. Create release notes

Using the commit history on development and the issues tagged with the milestone, create a release notes entry in the `CHANGELOG.md` file.  Follow the pattern that is already established of explaining the change concisely and linking to the issue number or PR.

## 3. Commit both of those changes to development

Commit them to the development branch as a single commit, or do them in a branch and submit a PR against development.  If you commit directly to development, push your change afterwards.

## 4. Create a PR from development to master

If nothing has changed in master, there should be no merge conflicts.  Wait for the travis jobs to run, verify everything passes.  Get time for others to review the changelog.

## 5. Merge commit the PR

**Important, do not squash the commit** You want to merge the pull request without squashing the commits.  This keeps the history correct rather than showing a single commit per release.  This may not be the default option for merging the PR, so verify that you are doing this correct.

## 6. Go to Releases and create a new release

On the main repo page, click on `releases` and click `Draft New Release`.  Copy and paste the information you added to the `CHANGELOG.md` into the Release Notes.  The release tag should be `v[version number]` (e.g. `v0.3`).  The title of the release should be `v[version number] ([release month] [release year])` (e.g. `v0.3 (January 2017)`).

## 7. From master, run the `publish.sh` script

You'll need to have `twine` installed, so if this is your first time, `pip install twine`.  This has only been tested on OSX, but should work on linux also. One may need to be written for windows if we ever need it.

## 8. In Development, set the version number to the next development version

Back in Development, edit `setup.py` to follow the form `0.4.dev0`, where `4` is the next version that will be released.  Commit that to development and push.
