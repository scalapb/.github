# .github
Community health files

## sbt-dependencies

Use `scalapb/.github/sbt-dependencies@<commit SHA>` after checkout and before
running sbt on a GitHub-hosted runner. Set the optional `scope` input when
matrix jobs resolve different dependency sets. Jobs sharing a key reuse the
first successful writer's downloads. Only default-branch jobs save caches.

The action adds Google's Maven Central mirror alongside Central without
overriding build resolvers. It respects an existing `~/.sbt/repositories`
file and `COURSIER_REPOSITORIES`. It caches sbt boot files and downloaded Ivy
and Coursier artifacts, excluding local publications and sbt configuration.
