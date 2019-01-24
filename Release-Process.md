# GDK for Unity Release Process

This document outlines the process for releasing a version of the GDK for Unity and any starter projects. Its important to note that releases **do not** have to happen in lockstep. Note that any of these releases may require a docs roll out.

Make an announcement on the forums ([example](https://forums.improbable.io/t/spatialos-gdk-for-unity-0-1-2-release/4841)) and post on the Discord in the `#unity` channel for any release. (Any releases that happen at once can be bundled into a single announcement.)

> This process will need to be reviewed once we hit beta.

## Releasing the GDK for Unity

The process for releasing the GDK for Unity is as follows:

1. Reach a consensus on the release version (we use [semantic versioning](https://semver.org/)). Call a freeze on merges to master in `#dev-unity-internal`.
2. Create a branch locally called `feature/release-<version>`.
3. Update all the versions of the Unity packages in the `package.json` to the release version.
4. Take the changelog and put the release version and planned date of release in a `##` block. Move the `Unreleased` section above this.
    - The changelog should have examples of how this should be done.
5. Make a commit, push, open a PR, and run CI.
6. Run the Release QA pipeline on CI to launch a cloud deployment. 
	- Validate that you can connect a client and things work as expected.
7. Get approval on the PR and merge.
8. Create a [release on Github](https://github.com/spatialos/gdk-for-unity/releases/new) targeted at the HEAD of master.
    - The name of the release should be "GDK for Unity Alpha Release `<version>`"
    - Copy paste the release notes from the changelog into the release description.
9. Publish the release.

## Releasing the FPS Starter Project

The process for releasing the FPS Starter Project is as follows:

1. Reach a consensus on the release version. Call a freeze on merges to master in `#dev-unity-internal`.
2. Create a branch locally called `feature/release-<version>`.
3. _(Optional)_ Update the `gdk.pinned` version and any core package references.
4. Update all the versions of the Unity packages in the `package.json` to the release version.
5. Take the changelog and put the release version and planned date of release in a `##` block. Move the `Unreleased` section above this.
    - The changelog should have examples of how this should be done.
6. Make a commit, push, open a PR, and run CI.
7. Run through the setup guide with a fresh copy of the branch.
8. Get approval on the PR and merge.
9. Create a [release on Github](https://github.com/spatialos/gdk-for-unity-fps-starter-project/releases/new) targeted at the HEAD of master.
    - The name of the release should be "GDK for Unity FPS Starter Project Alpha Release `<version>`"
    - Copy paste the release notes from the changelog into the release description.
10. Publish the release.

## Releasing the Blank Starter Project

The process for releasing the FPS Blank Project is as follows:

1. Reach a consensus on the release version. Call a freeze on merges to master in `#dev-unity-internal`.
2. Create a branch locally called `feature/release-<version>`.
3. _(Optional)_ Update the `gdk.pinned` version and any core package references.
4. Take the changelog and put the release version and planned date of release in a `##` block. Move the `Unreleased` section above this.
    - The changelog should have examples of how this should be done.
5. Make a commit, push, open a PR, and run CI.
6. Run the Release QA pipeline on CI to launch a cloud deployment. 
	- Validate that you can connect a client and things work as expected.
7. Get approval on the PR and merge.
8. Create a [release on Github](https://github.com/spatialos/gdk-for-unity-blank-starter-project/releases/new) targeted at the HEAD of master.
    - The name of the release should be "GDK for Unity Blank Project Alpha Release `<version>`"
    - Copy paste the release notes from the changelog into the release description.
9. Publish the release.