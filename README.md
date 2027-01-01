# Shared GitHub Actions workflows

Reusable workflows for ryo246912 repositories:

- `actions-lock.yml`: verifies lockfile integrity and upstream provenance, rejects step-level SHA references and stale workflow records. Runs for all changes, including deleted lockfiles and local action changes. Uses only `contents: read` and the caller's GitHub token.
- `auto-author-assign.yml`: assigns new/reopened issues and pull requests to their authors, preserving existing assignees and the existing bot-PR exclusion.
- `lint-go.yml`: runs golangci-lint and checks `go mod tidy`.
- `release-go-extension.yml`: preserves commit-message version selection and gh-extension-precompile, with `draft-release` and `go-build-options` inputs.

Call workflows at a full commit SHA. Keep event triggers, concurrency and required permissions in each caller. Grant only the permissions required by the called workflow. Do not inherit secrets for these workflows.

Action steps use version tags; `.github/workflows/actions.lock` pins direct and transitive dependencies. After changing action references, run `gh actions-lock` (CLI v0.5.1) and commit its output. Use `gh actions-lock --verify` for the full online check. SHA references at `jobs.<id>.uses` are intentional: reusable workflow calls are not covered by action lockfiles.

The checker runs against the caller checkout. It does not execute caller scripts. It fails on malformed CLI output and does not write fixes in CI. Container image warnings are reported without failing this reference policy. Private cross-repository actions require a separate authentication design and are not supported by the default GitHub token.

This repository's own workflows and lockfile must be updated together. Publish changes before updating caller SHAs. Review release workflow updates carefully because callers grant `contents: write`.
