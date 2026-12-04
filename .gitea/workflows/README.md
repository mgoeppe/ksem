# Gitea Actions

Gitea reads this folder instead of `.github/workflows` as soon as it exists. `ci.yaml` runs the checks
(gofmt, vet, golangci-lint, race tests, cross-compile) on the home runners. The GitHub workflows stay for
GitHub: release-please and release binaries, Docker images, codecov, macOS/Windows tests.
