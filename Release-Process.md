This document details the release process adopted by Kong to deliver frequent and stable releases. Kong follows a **one month** development cycle followed by the release of a release-candidate.

## Summary

- [Branching model](#branching-model)
- [Release roles](#release-roles)
- [Development](#development)
- [Creating releases](#creating-releases)
- [Shipping releases](#shipping-releases)

## Branching model

#### Permanent branches
- `master` is the latest, stable branch.
- `next` contains completed features yet to be released in the release following the current `release/x.y` version.

#### Temporary branches 
- `release/x.y` is the next, upcoming release, its tip is the current release-candidate for version `x.y`. Every new release branch is based on `next`, and eventually be merged into `master` and `next` once released as stable.

#### Feature/bugfix branches
- `feature/xxx` branches are branched of `next` and contain 1 specific feature. They are to be merged in `next` once they are set for the next release.
- Bug fixes are to be applied on the tip of the topic that introduced it. It could be `master`, in which case, the fix is to be created in a `hotfix/xxx` branch and applied to `master`, `next` and the current `release/x.y` branch. If it is not introduced in `master`, the fix is to be created in a `fix/xxx` branch and applied to `next`. If the bug affects the current release candidate, it is to be applied on the `release/x.y` branch only.

### Release roles

The role of "release manager" is given to a member of the Kong team for each release, on a rotating basis. The release manager is responsible for the release process detailed below, and globally ensuring each release cycle ends with the appropriate release(s). Note: this does not discharge anyone from providing complete feature branches and bugfixes, including updated release notes and other auxilary materials.

Current members rotating for the role of release manager:

- Thibault Charbonnier - [@thibaultCha](https://github.com/thibaultCha)
- Marco Palladino - [@thefosk](https://github.com/thefosk)
- Thijs Schreijer - [@Tieske](https://gist.github.com/Tieske)

Aside from the role of release manager, the role of "packager" is currently attributed to [@thefosk](https://github.com/thefosk) (only). The packager is responsible for building the distribution packages for each platform and uploading them to the GitHub releases.

### Development

A release cycle consists of **one month** of development, leading to a "release week". During the development, the release manager is responsible for keeping track of the current features being built, and synchronizing the merges.

### Creating releases

On the **Wednesday** of the release week, two scenarios arise:

- Release a new RC (that is, if there isn't already one still being tested)
- Promote the latest RC to "stable" (if considered so by the team)

Wether one or the other happens, it is the release manager's responsibility to accomplish those tasks. Ultimately, both of those tasks end up with the appropriate branches merged in the repository, changelog updates, and a new tag pointing out the new version for the package manager. Ideally, such a tag should be available by Wednesday morning so the package manager can start the process.

#### Create a release candidate

Tasks:
- Create a new RC branch (`release/x.y`) from `next`.
- Ensuring that all tests are passing on that branch.
- Making sure the Changelog is up-to-date.
- Bump the version in the appropriate files (rockspec) to `x.y.0rc1`.
- A new release tag (`x.y.0-rc1`) is to be created on `release/x.y` (ideally PGP-signed).

#### Promote a release candidate as stable

If the team/community agrees on the stability of the latest release-candidate, the said RC (branch `release/x.y`) is promoted to being stable.

Tasks:
- Bump the version in the appropriate files (rockspec) to `x.y.0`.
- Merge the current RC branch (`release/x.y`) into both `master` and `next`, and then delete it.
- Ensuring that all tests are passing on `master`.
- Making sure the Changelog is up-to-date.
- A new release tag (`x.y.0`) is to be created on `master`.

#### Releasing hotfixes

We distinguish two types of hotfixes: those on the current stable version, and those in RCs.

On stable:
- The patch should be created in a `hotfix/xxx` branch based from `master` and contain the appropriate regression tests.
- Ensure that all the tests are passing.
- Merge the patch to `master` and `next`.
- A new release tag (`x.y.z+1`) is to be created on `master`, and a release must be available as soon as possible.

On RCs:
- The patch should be applied in the `release/x.y` branch of the RC, and only therem, even if the bug also affects `next`. The patch should also contain the appropriate regression tests.
- Ensure that all the tests are passing.
- A new release tag (`x.y-rc+1`) is to be created on `release/x.y`.

### Shipping releases

If the appropriate tags are created in time by the release manager, the distribution packages can be created on Wednesday morning.

As of now, the work of the release manager ends here and the packager (currently, [@thefosk](https://github.com/thefosk)) is responsible for building the distribution packages from the given tags in the repository. Once the packages are built, the packager creates the GitHub release (as a pre-release for an RC), copy the Changelog and upload the packages.
