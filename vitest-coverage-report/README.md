# Vitest coverage report

Downloads a Vitest coverage artifact and uploads it as a pull request comment using [davelosert/vitest-coverage-report-action](https://github.com/davelosert/vitest-coverage-report-action).

## Inputs

| Input | Required | Description | Default |
|---|---|---|---|
| `artifact-id` | Yes | ID of the coverage artifact to download | — |

## Usage

Upload the coverage artifact in an earlier job of the same workflow run, and pass its ID to this action. The [node/build](../node/build/README.md) action exposes that ID as the `coverage-report-artifact-id` output.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      coverage-report-artifact-id: ${{ steps.build.outputs.coverage-report-artifact-id }}
    steps:
      - uses: actions/checkout@v7
      - uses: aspithost/actions/node/build@v3
        id: build
        with:
          test-command: npm run test:coverage
          upload-coverage-report: 'true'

  coverage-report:
    needs: build
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request'
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: aspithost/actions/vitest-coverage-report@v3
        with:
          artifact-id: ${{ needs.build.outputs.coverage-report-artifact-id }}
```

## Permissions

- `contents: read` — to download the artifact
- `pull-requests: write` — to comment the coverage report on the pull request

## Notes

- Upload the artifact before this action runs, and use the same workflow run for both jobs.
- The action downloads the artifact to `coverage/` in the workspace root and merges multiple artifacts into that directory.
- An `artifact-id` that does not resolve to an artifact fails the download step.
- This action is intended to run on `pull_request` events only.
- Your Vitest config must have `coverage.reporter` set to `json-summary` (and optionally `json`) for the report to be generated correctly.
