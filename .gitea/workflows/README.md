# Gitea Actions

The workflows in `.github/workflows` are written for GitHub (`ubuntu-latest` runners, shared workflows on github.com).
Gitea reads this folder instead of `.github/workflows` as soon as it exists, so it no longer queues jobs that none of
its runners can take (they ended up as cancelled runs, a red X on the latest commit).

Put Gitea workflows here if this repository should also build on the home runners.
