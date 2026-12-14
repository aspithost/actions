# Actions

Reusable GitHub Actions workflows and composite actions.

## Usage

Reference any workflow or action with `aspithost/actions/<path>@v4`. The `v4` and `v4.x` tags move with each release, so `@v4` picks up compatible updates.

## Workflows

Call these reusable workflows from a job with `uses:`. Each workflow lives in [.github/workflows](.github/workflows). Its `workflow_call` block lists every input, default and secret.

| Workflow | Description |
| --- | --- |
| [node-ci](#node-ci) | Reviews dependencies, then builds, lints, tests and audits a Node.js package. Optionally scans with Sonar and comments a coverage report. |
| [node-release](#node-release) | Publishes a Node.js package to npm and pushes a `<name>@<version>` git tag when the local version differs from the published version. |
| [node-cicd](#node-cicd) | Runs `node-ci`, then `node-release`. |

### node-ci

The calling workflow selects the events. Jobs:

1. `dependency-review` checks out the repository and reviews dependencies on pull requests when `run-dependency-review` equals `true`.
2. `build-node` checks out the repository and runs [node/build](node/build/README.md) when dependency review succeeds or skips.
3. `sonar-scan` checks out the full history and runs [sonar](sonar/README.md) after a successful build when `run-sonar` equals `true`. Set `upload-coverage-report` to true if you want to use the coverage report in the scan.
4. `vitest-coverage-report` runs [vitest-coverage-report](vitest-coverage-report/README.md) after a successful build when the user sets both `upload-coverage-report` and `upload-vitest-coverage-report` to `true`.

The workflow skips downstream jobs after cancellation. The build requires a `package-lock.json` in `working-directory`, or at the path you set in `cache-dependency-path` (for npm workspaces, use `package-lock.json` at the repository root); it defaults to Node.js 26 and skips tests unless you set `test-command`.

```yaml
jobs:
  ci:
    uses: aspithost/actions/.github/workflows/node-ci.yml@v4
    permissions:
      contents: read
      pull-requests: write
    secrets:
      sonar-token: ${{ secrets.SONAR_TOKEN }}
    with:
      test-command: npm run test:coverage
      upload-coverage-report: true
      upload-vitest-coverage-report: true
      run-sonar: true
```

Required permissions: `contents: read`, `pull-requests: write`.

Pass `sonar-token` when you enable Sonar. The build requires `package-lock.json`; set `install-working-directory` and `cache-dependency-path` for monorepos.

### node-release

Compares the local `package.json` version with the version on npm. When they differ, it downloads the build artifact, publishes the package, and creates and pushes a git tag. When they match, it skips those steps. It supports npm only and publishes through trusted publishing.

```yaml
jobs:
  release:
    uses: aspithost/actions/.github/workflows/node-release.yml@v4
    permissions:
      contents: write
      id-token: write
```

Required permissions: `contents: write`, `id-token: write`.

Set `artifact-name` to the artifact that a previous job uploaded, or to an empty string to skip the download.

### node-cicd

Runs `node-ci`, then `node-release` after CI succeeds. It exposes the shared CI inputs plus the release inputs and defaults `upload-build` to `true`, so the release publishes the exact build that CI tested.

Use `upload-coverage-report` to retain a coverage artifact for Sonar. 

```yaml
jobs:
  cicd:
    uses: aspithost/actions/.github/workflows/node-cicd.yml@v4
    permissions:
      contents: write
      id-token: write
      pull-requests: write
    secrets:
      sonar-token: ${{ secrets.SONAR_TOKEN }}
    with:
      test-command: npm test
```

Required permissions: `contents: write`, `id-token: write`, `pull-requests: write`.

In a monorepo, call the workflow once per package and set `working-directory` and `build-artifact-path` for each.

## Actions

Each action has its own README with inputs, usage and requirements.

| Action | Description |
| --- | --- |
| [git/create-and-push-tag](git/create-and-push-tag/README.md) | Creates and pushes an annotated git tag. |
| [git/create-and-push-rolling-tags](git/create-and-push-rolling-tags/README.md) | Creates and force-pushes major and minor version tags from a semver tag (for example, `v1.2.3` updates `v1` and `v1.2`). |
| [github/dependency-review](github/dependency-review/README.md) | Runs a dependency review on pull requests. |
| [node/build](node/build/README.md) | Installs dependencies, then builds, lints, tests and audits a Node.js project. Optionally uploads the build and coverage artifacts. |
| [node/get-local-package-information](node/get-local-package-information/README.md) | Reads `name` and `version` from a local `package.json`. |
| [npm/get-remote-package-version](npm/get-remote-package-version/README.md) | Fetches the currently published version of a package from the npm registry. |
| [npm/publish](npm/publish/README.md) | Publishes an npm package with `--access public` and `--provenance` through trusted publishing. |
| [sonar](sonar/README.md) | Runs a SonarQube scan. Supports both SonarCloud and self-hosted SonarQube. |
| [vitest-coverage-report](vitest-coverage-report/README.md) | Downloads a Vitest coverage artifact and comments it on a pull request using [davelosert/vitest-coverage-report-action](https://github.com/davelosert/vitest-coverage-report-action). |
