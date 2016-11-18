This page explains how to release a new version of the Tableau Server Client.  It describes how to take the development branch and turn it into a new release on PyPI.

## 1. Update the version

In the development branch, edit the `setup.py` file and increment the version number. For example, you might change the version number from `0.2` to `0.3`.

## 2. Write release notes

The release notes entry that you create should be a concise summary of all important changes in the release.

1. Edit the `CHANGELOG.md` file and create an entry for the new release.
1. Review the issues tagged with the new release milestone and include them in the new entry with the corresponding issue numbers.
1. Review the commit history of the development branch and include notable changes and new features in the new entry.

## 3. Commit changes to the development branch

Commit your changes to the `setup.py` file and the `CHANGELOG.md` file to the development branch as a single commit. Alternatively, make your changes in a branch and submit a PR to the development branch.

## 4. Create a PR from development to master

After you push your changes to the development branch (or after your changes are merged in from a PR), submit a PR from the development branch to the master branch.

When you submit your PR, you must confirm the following things:

* Confirm that there are no merge conflicts.
* Confirm that the Travis continuous integration job runs and that all tests pass.

## 5. Wait for review and approval

Provide enough time for others to review the list of changes and to provide feedback. If necessary, fix issues from the feedback and amend the PR.

## 6. Merge the PR

**Important: Merge the PR without squashing the commits.** 

This keeps the history in-tact rather than showing a single commit for each release.

## 6. Create a new release

1. On the main repository page, click **releases** in the menu below the repository description.
1. Click **Draft a new release**.
1. Copy and paste the information you added to the `CHANGELOG.md` into the Release Notes.
1. Set the release tag to `v[version number]` (e.g. `v0.3`).
1. Set the title of the release to `v[version number] ([release month] [release year])` (e.g. `v0.3 (January 2017)`).

## 7. Publish to PyPI

In the master branch, run the `publish.sh` script to publish the new release to PyPI. Note that the publish script requires `twine`. You can install twine with the following command:

```
pip install twine
```

**Note:** The publish process has only been tested on OSX. The process might work Linux as well, but will not work on Windows.

## 8. Set the version for the next release

In the development branch, edit the `setup.py` file and increment the version number for the next release. 

For example, if you just finished creating a `0.3` release, you would set the version to `0.4.dev0`. Remember to commit and push your changes to the development branch.
