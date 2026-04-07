# Reusable Automated Release

A reusable GitHub Actions workflow that automatically creates a versioned GitHub release whenever a pull request is merged, deriving the semver bump type from the PR title.

## Purpose

This workflow removes the manual step of deciding what version to release. When a pull request is merged, the workflow:

1. Reads the PR title to determine the version bump type
2. Computes the next semantic version from the latest stable tag
3. Creates a git tag and GitHub release at the merge commit
4. Uses the PR body as the release notes

It supports both stable releases and release candidates, correctly incrementing RC numbers when successive release candidates are created for the same target version.

## Inputs

| Input | Required | Type | Description |
|---|---|---|---|
| `pr_number` | Yes | `number` | Pull request number that triggered the workflow |
| `pr_merged` | Yes | `boolean` | Whether the PR was merged (the job is skipped if `false`) |

## Outputs

| Output | Description |
|---|---|
| `new_tag` | The newly created tag version (e.g. `v1.2.3` or `v1.2.3-rc.1`) |

## Permissions

The calling workflow must grant these permissions:

| Permission | Reason |
|---|---|
| `contents: write` | Create the tag and release |
| `pull-requests: read` | Read the PR title and body |

## PR title format

The PR title determines the version bump. Titles must begin with one of the following prefixes (followed by a colon and a space):

| Prefix | Meaning |
|---|---|
| `patch:` | Backwards-compatible bug fix |
| `minor:` | Backwards-compatible new feature |
| `major:` | Breaking change |
| `rc-patch:` | Release candidate for a patch bump |
| `rc-minor:` | Release candidate for a minor bump |
| `rc-major:` | Release candidate for a major bump |

The [reusable-check-pull-request-title](https://github.com/ac-on-ac/reusable-check-pull-request-title) workflow can be used to enforce this format on every PR before merge.

## Calling this workflow

Add a workflow file to your repository that triggers on `pull_request` close events:

```yaml
name: Automated Release

on:
  pull_request:
    types:
      - closed

permissions:
  contents: write
  pull-requests: read

jobs:
  release:
    uses: ac-on-ac/reusable-automated-release/.github/workflows/auto-release.yml@v1.0.0
    with:
      pr_number: ${{ github.event.pull_request.number }}
      pr_merged: ${{ github.event.pull_request.merged }}
```

The workflow automatically skips execution when the PR is closed without merging (`pr_merged: false`).

## Versioning behaviour

The new version is computed from the latest **stable** (non-RC) tag. RC tags are excluded from the bump base so that version numbers always advance from a known stable point.

### Stable releases

| Last stable tag | PR title prefix | Result |
|---|---|---|
| `v1.2.3` | `patch:` | `v1.2.4` |
| `v1.2.3` | `minor:` | `v1.3.0` |
| `v1.2.3` | `major:` | `v2.0.0` |

### Release candidates

RC numbers are determined by scanning existing tags for the target base version and incrementing the highest existing RC number. Switching to a different bump level resets the RC counter to `rc.1`.

| Last stable tag | Latest tag | PR title prefix | Result |
|---|---|---|---|
| `v1.2.3` | `v1.2.3` | `rc-patch:` | `v1.2.4-rc.1` |
| `v1.2.3` | `v1.2.4-rc.1` | `rc-patch:` | `v1.2.4-rc.2` |
| `v1.2.3` | `v1.2.4-rc.2` | `rc-patch:` | `v1.2.4-rc.3` |
| `v1.2.3` | `v1.2.4-rc.3` | `rc-minor:` | `v1.3.0-rc.1` ← base changed, resets |

RC releases are marked as pre-releases on GitHub.

### No prior tags

If the repository has no tags yet, the workflow starts from `v0.0.0` and applies the selected bump, producing `v0.0.1` for `patch`, `v0.1.0` for `minor`, and so on.

## Release notes

The PR body is used as the release notes for the GitHub release. If the PR body is empty, the release is created with no body text. Editing the release notes afterwards is supported — subsequent RC merges will update the existing release for that tag.

## Releases

This repository uses the [reusable-manual-release](https://github.com/ac-on-ac/reusable-manual-release) workflow to create releases. Releases are triggered manually from the **Actions** tab.
