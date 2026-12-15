# Releasing Heyo Code Audit

Heyo Code Audit is versioned with [Changesets](https://github.com/changesets/changesets)
and released only by GitHub Actions.

## Normal release flow

Merge = release: there is no version pull request and no approval step.

1. For each consumer-visible change, run `bun run changeset`, choose the
   smallest correct SemVer bump, and commit the generated file with the change.
2. Merge the pull request into `main` (or turn on auto-merge when opening it).
3. The **Release** workflow verifies `main` with the full CI. The `heyo-release`
   app then runs `bun run version-packages`, commits the version and changelog
   straight to `main`, creates the immutable `vX.Y.Z` tag and GitHub Release,
   and moves the stable major tag such as `v1` for stable releases.

A merge without changesets only runs the verification. If tagging fails after
the version commit landed, start **Release** by hand on `main` (Actions →
Release → Run workflow); it tags and releases the current version if it is
missing.

The workflow acts as the organization's `heyo-release` GitHub App: install it
on the repository, add it to the bypass list of the `main` ruleset, and set the
`HEYO_RELEASE_CLIENT_ID` variable and `HEYO_RELEASE_PRIVATE_KEY` secret (both
also as Dependabot secrets for `dependabot-automerge.yml`). If tags are
protected, allow the app to create immutable version tags and move stable major
tags.

## First GitHub Marketplace publication

GitHub Marketplace publication is a one-time manual step. Before merging the
pull request whose changeset starts this publication, create an Actions variable
named `HEYO_RELEASE_DRAFT` with the value `true` in **Settings → Secrets and
variables → Actions → Variables**. The release workflow creates a draft GitHub
Release while still creating the immutable tag.

Open that draft in **Releases**, select **Publish this Action to the GitHub
Marketplace**, choose the **Code quality** and **Security** categories, and
publish the release. Delete `HEYO_RELEASE_DRAFT` after publishing so later
releases are published automatically.

The release tag must point at a commit containing the committed
`dist/action.js`, [`action.yml`](action.yml), `README.md`, and the
[MIT License](LICENSE). Do not publish a Marketplace release from an unreviewed
commit or a mutable tag.
