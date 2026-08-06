# DevOpsDays release please reusable workflow

## About

This repository workflow provides a Release Please reusable workflow to use in your project.

This workflow will automatically create releases for your project, based on [Conventional Commit Messages](https://www.conventionalcommits.org/en/v1.0.0/) and [Semantic Versioning (SemVer)](https://semver.org/). For example, a commit with a prefix `feat:` would trigger, according to [SemVer](https://semver.org/), a minor release. And a prefix `fix:` would trigger a patch release.

This workflow is based on [googleapis/release-please-action](https://github.com/googleapis/release-please-action).

## Contacts

- Owner: EBCONT Conference
- Maintainer: EBCONT operations GmbH

## Usage

Use the workflow in your project by creating a `.github/workflows/release-please.yml` file and call the workflow from there, as given in the example below.

If your project requires customized release settings or you have a mono-repository with multiple packages and want to release them separately (or, the opposite, create a combined release for multiple packages),
you can use the manifest-driven configuration, that uses configuration files. On how to setup the manifest-driven configuration, see [here](https://github.com/googleapis/release-please/blob/main/docs/manifest-releaser.md).
In all other cases the reusable workflow in the example below should suffice.

### Example
```
on:
  pull_request:
  push:
    branches:
      - main

name: Release please

jobs:
  release-please:
    name: Release Please
    uses: ebcont/ebcont.it-support.reusable-workflow.release-please/.github/workflows/entrypoint.yml@v2
    secrets: inherit
```
