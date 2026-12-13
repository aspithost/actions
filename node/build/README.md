# Build Node

Installs dependencies, then builds, lints, tests, audits, and optionally uploads build and coverage artifacts.

## Steps

1. Set up Node.js and key its npm cache with `package-lock.json`
2. Install dependencies with `npm ci` in `install-working-directory`, or in `working-directory` when you leave it empty
3. Run the build command when `build-command` contains a command
4. Run the lint command when `lint-command` contains a command
5. Run the test command when `test-command` contains a command
6. Audit dependencies when `audit-command` contains a command
7. Upload the build artifact when `upload-build` equals `true`
8. Upload the coverage report when `upload-coverage-report` equals `true`

## Inputs

| Name | Description | Required | Default |
| --- | --- | --- | --- |
| `node-version` | Node.js version to use | No | `26` |
| `working-directory` | The working directory to run commands in (for monorepos) | No | `.` |
| `install-working-directory` | Directory to run `npm ci` in; defaults to `working-directory` | No | `''` |
| `cache-dependency-path` | Path to `package-lock.json`, relative to the repository root; keys the npm cache | No | `''` |
| `build-command` | Build command; enter one command per line (skipped if empty) | No | `npm run build` |
| `lint-command` | Lint command; enter one command per line (skipped if empty) | No | `npm run lint` |
| `test-command` | Test command; enter one command per line (skipped if empty) | No | `''` |
| `audit-command` | Dependency audit command; enter one command per line (skipped if empty) | No | `npm audit --audit-level=critical` |
| `upload-build` | Upload the build output as an artifact (`'true'` or `'false'`) | No | `'false'` |
| `build-artifact-retention-days` | Retention period for the build artifact, in days | No | `'1'` |
| `upload-coverage-report` | Upload a coverage report (`'true'` or `'false'`) | No | `'false'` |
| `coverage-report-artifact-retention-days` | Retention period for the coverage artifact, in days | No | `'1'` |

## Outputs

| Name | Description |
| --- | --- |
| `build-artifact-id` | Build artifact upload ID; the action returns an empty string if user does not set `upload-build` to `'true'` |
| `build-artifact-url` | Build artifact upload URL; the action returns an empty string if user does not set `upload-build` to `'true'` |
| `build-artifact-digest` | Build artifact upload digest; the action returns an empty string if user does not set `upload-build` to `'true'` |
| `coverage-report-artifact-id` | Coverage artifact upload ID; the action returns an empty string if user does not set `upload-coverage-report` to `'true'` |
| `coverage-report-artifact-url` | Coverage artifact upload URL; the action returns an empty string if user does not set `upload-coverage-report` to `'true'` |
| `coverage-report-artifact-digest` | Coverage artifact upload digest; the action returns an empty string if user does not set `upload-coverage-report` to `'true'` |

## Usage

```yaml
- uses: actions/checkout@v7

- uses: aspithost/actions/node/build@v4
```

With tests, a build artifact and a coverage report:

```yaml
- uses: aspithost/actions/node/build@v4
  id: build
  with:
    test-command: npm run test:coverage
    upload-build: 'true'
    upload-coverage-report: 'true'
```

In a monorepo, with multiple commands:

```yaml
- uses: aspithost/actions/node/build@v4
  with:
    working-directory: packages/my-app
    build-command: |
      npm run codegen
      npm run build
    test-command: npm test
```

In a workspaces monorepo that keeps tooling at the root, install at the root and run the scripts in the package:

```yaml
- uses: aspithost/actions/node/build@v4
  with:
    install-working-directory: .
    working-directory: packages/my-app
    cache-dependency-path: package-lock.json
```

## Requirements

- Check out the repository before running this action (for example, with `actions/checkout`).
- Keep a `package-lock.json` in `working-directory`. The action runs `npm ci` and keys its npm cache on that file.
- In an npm workspaces monorepo, the lockfile lives at the repository root. Set `cache-dependency-path: package-lock.json`. To install the root dependencies, also set `install-working-directory: .`. A plain `npm ci` inside a workspace directory skips root `devDependencies`.

## Notes

- The action uploads `dist/` from the repository root as the `dist` artifact.
- The action uploads `coverage/` from the repository root as the `coverage` artifact.
- Commands run in `working-directory`, but artifact paths do not use `working-directory`.
- Artifact uploads fail when their fixed path contains no files (`if-no-files-found: error`).
- Set a command input to an empty string to skip its step, for example, `lint-command: ''`.