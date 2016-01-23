This document details the release process adopted by Kong to deliver frequent and stable releases. It is effective starting after the 0.6.0 release.

## Summary

- [Branching model](#branching-model)
- [Release roles](#release-roles)
- [Creating releases](#creating-releases)
- [Shipping the release](#shipping-the-release)

## Branching model

The chosen branching model is [git-flow](http://danielkummer.github.io/git-flow-cheatsheet/).

#### Permanent branches
- `master` is the latest, stable branch.
- `develop` contains completed features yet to be released in the release following the current `release/x.y` version.

#### Temporary branches 
- `release/x.y` is the next, upcoming release, its tip is the current release-candidate for version `x.y`. Every new release branch is based on `develop`, and eventually be merged into `master` and `develop` once released as stable.

#### Feature/bugfix branches
- `feature/xxx` branches are branched of `develop` and contain 1 specific feature. They are to be merged in `develop` once they are set for the next release.
- Bug fixes are to be applied on the tip of the topic that introduced it. It could be `master`, in which case, the fix is to be created in a `hotfix/xxx` branch and applied to `master`, `develop` and the current `release/x.y` branch. If it is not introduced in `master`, the fix is to be created in a `fix/xxx` branch and applied to `develop`.

### Release roles

The role of "release manager" is given to a member of the Kong team for each release, on a rotating basis. The release manager is responsible for the release process detailed below, and globally ensuring each release cycle ends with the appropriate release(s). Note: this does not discharge anyone from providing complete feature branches and bugfixes, including updated release notes and other auxilary materials.

Current members rotating for the role of release manager:

- Thibault Charbonnier - [@thibaultCha](https://github.com/thibaultCha)
- Marco Palladino - [@thefosk](https://github.com/thefosk)
- Thijs Schreijer - [@Tieske](https://gist.github.com/Tieske)

Aside from the role of release manager, the role of "packager" is currently attributed to [@thefosk](https://github.com/thefosk) (only). The packager is responsible for building the distribution packages for each platform and uploading them to the GitHub releases.

### Creating releases

A release cycle consists of **two weeks** of development, followed by the release of a "release-candidate" version (referred to as "RCx") on the **Wednesday** of that week, lead by the current release manager. Along with a new RC, each cycle might also end with the promotion of the previous RC as the current stable version (or "latest").

The process goes as follow:

- RC is stable and can be promoted. [See tasks](#)
  - Promote the latest RC.
  - Create a new RC base from the new features of that cycle.
- RC is not stable. [See tasks]
  - Do not promote the latest RC.
  - Create a new RC with the appropriate bug fixes.

Hence, every two weeks, a release-candidate will always be proposed for testing to the public. The content of this RC varies depending on wether the previous RC was stable or not. If it was, then this RC is entirely new and contains new features. If it was not, this RC will contain the appropriate bug fixes. Principle; once an RC is created, functionality for that release is frozen, only bugfixes will be applied.

The release manager is responsible to get the release **to be completed by Wednesday morning**, so the packages can be built and uploaded in time. Its work is considered done when the appropriate tags have been created on the repo: one for the RC and eventually one for the new stable release.

An exception to the bi-weekly cycle is a hotfix that can be released at any given time.

#### When the release-candidate is stable

If during the last two weeks, the latest release-candidate was not subject to any bug, the latest RC (branch `release/x.y`) is promoted to being stable.

Tasks:
- Merge the current RC branch (`release/x.y`) into both `master` and `develop`, and then delete it.
- Ensuring that all tests are passing on `master`.
- Making sure the Changelog is up-to-date.
- A new release tag (`x.y.z`) is to be created on `master`.
- Create a new `release/x.y+1` branch from `develop`, exposing the new features for public testing in the RC for this week.
- Tagging the release `x.y-rc1` as this week's new RC (ideally PGP-signed).

#### When the release-candidate is not stable

If the latest RC was subject to bugs, it is **not** to be promoted to stable. The same `release/x.y` branch will be tagged to create this week's RC (`x.y-rcN+1`), including the appropriate bug fixes, but with no new functionalities.

Tasks:
- Making sure the appropriate bug fixes are merged into the current RC branch (`release/x.y`).
- Ensuring that all tests are passing on that branch.
- Making sure the Changelog is up-to-date.
- A new release tag (`x.y-rcN+1`) is to be created on `release/x.y` (ideally PGP-signed).

#### Releasing a hotfix

When a bug affecting `master` is discovered, a hotfix patch can be applied and released at any given time.

Tasks:
- The patch should be created in a `hotfix/xxx` branch based from `master` and contain the appropriate regression tests.
- Ensure that all the tests are passing.
- Merge the patch to `master`, `release/x.y`. Then merge `release/x.y` into `develop`.
- A new release tag (`x.y.z+1`) is to be created on `master`.

The release needs to be available as soon as possible.

### Shipping the release

If the appropriate tags are created in time by the release manager, the distribution packages can be created on Wednesday morning.

As of now, the work of the release manager ends here and the packager (currently, [@thefosk](https://github.com/thefosk)) is responsible for building the distribution packages from the given tags in the repository. Once the packages are built, the packager creates the GitHub release (as a pre-release for an RC), copy the Changelog and upload the packages.
