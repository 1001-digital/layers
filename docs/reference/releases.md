# Releases

The repository uses Changesets for versioning and npm publishing.

## Create a Changeset

Run this when a code change should publish a new package version:

```bash
pnpm changeset
```

Choose the affected package or packages, select the semver bump, and write a concise release summary.

Docs-only changes normally do not need a changeset because `/docs` is private and not published.

## Version Packages

When changesets are merged to `master`, the release workflow opens or updates a version PR. That PR:

- bumps package versions
- updates package changelogs
- removes consumed changeset files

## Publish

Merging the version PR publishes the new versions from `master`. The publish job uses
[npm trusted publishing](https://docs.npmjs.com/trusted-publishers/) with GitHub OIDC.
It needs no npm token. Only this job can request an identity token, and the GitHub
`npm` environment accepts deployments only from `master`.

For each new package, set its `repository.url` to `git+https://github.com/1001-digital/layers.git`
and its `repository.directory` to the package path. After the first manual publish,
register the publisher with a maintainer account that has two-factor authentication enabled.

```bash
npm trust github "@1001-digital/<package>" --repo 1001-digital/layers --file release.yml --env npm --allow-publish
```

Publish the next version through the workflow within 48 hours of registration to
activate the connection. Check the provenance link on npm for the release commit.
If the workflow file or environment changes, update the trusted publisher on each package.

## Local Release Maintenance

The root package includes helper scripts:

```bash
pnpm changeset
pnpm version-packages
pnpm changelog
```

Use `pnpm version-packages` only when intentionally preparing package version changes.
