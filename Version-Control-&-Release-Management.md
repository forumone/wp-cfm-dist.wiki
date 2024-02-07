The `main` branch of the repository represents a stable, released, versioned plugin release. Ongoing development will happen in feature branches branched off the `develop` branch, which is itself branched off `main`. This pattern is commonly referred to as [the Gitflow workflow](https://www.atlassian.com/git/tutorials/comparing-workflows#gitflow-workflow).

## Branching

New features should be branched off `develop` and, once complete, merged back into `develop` via a Pull Request, using a squash merge in order to keep a clean commit history.

### Commits

Commits should be small and independent items of work, containing changes limited to a distinct idea. Distinct commits are essential in keeping features separate, pushing specific features forward, or reversing or rolling back code if necessary.

#### Commit Messages

Commit messages should follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format. This is used to allow for automatic versioning of plugin releases.

### Merges

In order to avoid large merge conflicts, merges should occur early and often. Do not wait until a feature is complete to merge ```develop``` into it. Merging should be done as non-fast-forwards (`--no-ff`) to ensure a record of the merge exists.

## Preparing a Release

When `develop` is at a state where it's ready to form a new release, create a new `release` branch off of `develop`, or merge `develop` into the existing `release` branch. Updates to the `release` branch will trigger a version number bump, changelog updates, and a new build for the release.

### Versioning

We follow the [WordPress Core style of versioning](https://make.wordpress.org/core/handbook/about/release-cycle/version-numbering/) rather than traditional [SemVer](https://semver.org/). This means that a move from version 3.9 to 4.0 is no different from a move from version 3.8 to 3.9. When a **PATCH** version is released it represents a bug fix, or non-code, only change.

## Deploying

To prepare a new GitHub Release open up a Pull Request(PR) from `release` to `main`, have the PR approved and merge the changes into `main`. once the PR has been merged into `main` a GitHub Action will create a new GitHub Release.

When a release is published a GitHub Action will be triggered to build a release version of the plugin and deploy it to the WordPress.org Plugin repository via Subversion.

## Post-Release Finalization

Once the release has been deployed, merge `main` into `develop` so that `develop` includes all of the work that was done in the `release` branch and is aware of the current state of `main`.


***
**Credits**: *Much of these instructions were written using the [10up Version Control Best Practices](https://10up.github.io/Engineering-Best-Practices/version-control/) as a baseline.*