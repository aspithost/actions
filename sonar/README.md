# SonarQube scan

Runs a SonarQube scan with [SonarSource/sonarqube-scan-action](https://github.com/SonarSource/sonarqube-scan-action). The action downloads an LCOV coverage artifact by ID into `coverage/` before the scan and passes `coverage/lcov.info` to SonarQube.

## Inputs

| Input | Required | Description | Default |
|---|---|---|---|
| `artifact-id` | Yes | ID of the coverage artifact to download. The action skips the download when the value stays empty | — |
| `sonar-token` | Yes | SonarQube authentication token | — |
| `sonar-host-url` | No | SonarQube server URL | `https://sonarcloud.io` |

## Usage

Upload the coverage artifact in an earlier job of the same workflow run, and pass its ID to this action. The [node/build](../node/build/README.md) action exposes that ID as the `coverage-report-artifact-id` output. The artifact must contain `lcov.info` at its root.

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

  sonar:
    needs: build
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      - uses: aspithost/actions/sonar@v3
        with:
          artifact-id: ${{ needs.build.outputs.coverage-report-artifact-id }}
          sonar-token: ${{ secrets.SONAR_TOKEN }}
```

For a self-hosted SonarQube server:

```yaml
- uses: aspithost/actions/sonar@v3
  with:
    artifact-id: ${{ needs.build.outputs.coverage-report-artifact-id }}
    sonar-token: ${{ secrets.SONAR_TOKEN }}
    sonar-host-url: https://sonar.mycompany.com
```

## Notes

- Upload the artifact before this action runs, and use the same workflow run for both jobs.
- The action downloads the artifact to `coverage/` in the workspace root and merges multiple artifacts into that directory. The scan always reads `coverage/lcov.info`.
- Pass an empty `artifact-id` to skip the download. The scan still runs, but SonarQube receives no coverage data.
- A non-empty `artifact-id` that does not resolve to an artifact fails the download step and stops the scan.
- The action does not offer a `working-directory` input. It always runs the scan from the workspace root.
- Add `sonar-project.properties` at the repository root for project settings such as the project key and source paths.
- Check out the repository before running this action. Set `fetch-depth: 0` to give SonarQube full git history for blame and new-code detection.
