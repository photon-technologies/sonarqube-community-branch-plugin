# Photon fork: upstream sync and porting

This is Photon's fork of [mc1arke/sonarqube-community-branch-plugin](https://github.com/mc1arke/sonarqube-community-branch-plugin) (LGPL-3.0).
It exists only because upstream has no release yet for the SonarQube Community Build version we run (2026-12-14: upstream's latest release is 26.11.0; its 26.12 support, PR [#1367](https://github.com/mc1arke/sonarqube-community-branch-plugin/pull/1367), is merged on master but unreleased).
Keep the diff from upstream as small as possible, so that switching back is a one-line change.

## What we carry

| Branch | Base | Our changes |
|---|---|---|
| `photon/26.12` | `upstream/master` at `ad7fd4e` (includes #1367 `b123469`, SonarQube 26.12.0.136340, webapp `sqcb-26.12.0`) | No code. Version `26.12.0-photon.N` (`gradle.properties`, `.env`); `.github/workflows/photon-build.yml`; this file |
| `photon/26.10` (previous, kept for rollback) | `upstream/master` at `e59bb80` | Community PR [#1316](https://github.com/mc1arke/sonarqube-community-branch-plugin/pull/1316) (2 commits, SonarQube 26.10 support for the scanner side and the webapp addons); version `26.10.0-photon.N`; `.github/workflows/photon-build.yml`; this file |

`master` in this fork mirrors upstream and is not used for builds. Upstream's `build.yml` is disabled in the fork's Actions settings, not deleted, so rebases stay clean.

## How a release is built

`photon-build.yml` runs on every push to `photon/**`, and on tags matching `*-photon.*`. It:

1. Builds the plugin with `./gradlew clean build`, which runs the unit tests, and checks the jar's manifest (`Premain-Class`, `Plugin-Version`).
2. Checks that the `sonarqube-webapp` submodule is exactly SonarSource's `sqcb-<major.minor.patch>` tag for the SonarQube version in `build.gradle`.
3. Builds the webapp with the addons and zips it as `sonarqube-webapp.zip`.
4. Runs upstream's `integration-test.yml` (since `photon/26.12`): SonarQube with this build, main/branch/PR analyses with their CE tasks, PR decoration against a mock of every ALM, the webapp addons in a browser.
5. On a tag, after all of the above pass, publishes the jar, the zip and `SHA256SUMS` as a GitHub release. The tag must equal `version` in `gradle.properties`.

To cut a release:

```bash
git tag 26.12.0-photon.1 && git push origin 26.12.0-photon.1
```

Deployment (kub-server-config `charts/sonarqube/values.yaml`) references the release URLs, and pins the sha256 from `SHA256SUMS`.

## Rebasing on upstream

```bash
git fetch upstream
git checkout photon/26.12
git rebase upstream/master          # conflicts are usually gradle.properties / .env version lines
./gradlew clean build               # tests must pass
git push --force-with-lease origin photon/26.12
```

Then bump the suffix (`26.12.0-photon.2`), tag, and let CI publish.

When a new SonarQube release needs a port, cut a new `photon/<major.minor>` branch from `upstream/master` and copy over only `photon-build.yml`, this file and the two version lines (`git checkout origin/photon/<previous> -- .github/workflows/photon-build.yml UPSTREAM-SYNC.md`). Don't cherry-pick the previous photon commit: it conflicts on the version lines.

## Porting to the next SonarQube release (27.x and later)

1. **Look for a community PR first.**
   - Search upstream's open PRs and issues for the version.
   - Prefer a PR that updates the webapp submodule and the addons, not just the scanner side.
   - A scanner-only PR builds, but the UI pages fail at runtime: #1306 had this problem for 26.10.
   - Apply it with `git fetch upstream pull/<n>/head:pr-<n>`, then rebase our branch onto it, or cherry-pick.
2. **Doing the port without a PR:**
   - `build.gradle`: set `def sonarqubeVersion` to the new build number.
   - `sonarqube-webapp` submodule:
     ```bash
     git -C sonarqube-webapp fetch --tags
     git -C sonarqube-webapp checkout sqcb-<x.y.z>
     git add sonarqube-webapp
     ```
   - `Dockerfile` / `.env`: update the base image tag.
   - `./gradlew clean build`. Compile errors show the moved SonarQube classes. In 26.10 these were the scanner's `ScannerWsClient` → `ServiceClient`, and the test fixtures `SensorContextTester` / `TestInputFileBuilder`.
   - Build the webapp (`./sonarqube-webapp-addons/setup.sh`, then in `sonarqube-webapp` run `yarn install`, `yarn nx run sq-server:build`). Fix the addons against APIs removed upstream: in 26.10 that was design-system components → Echoes, and the new `entitlements` addon stub.
   - The javaagent patches specific SonarQube classes. If an analysis or a server start logs `NoClassDefFoundError`/`NoSuchMethodError` from `com.github.mc1arke`, the agent needs porting too. That is the expensive case.
3. **Rehearse before live.** Restore a dump of the live DB into a throwaway SonarQube, and check:
   - branch analysis, PR analysis and decoration;
   - `api/qualitygates/project_status?branch=dev`, and with `pullRequest=<n>`, for two real projects;
   - the Branches & Pull Requests UI page.
4. **Time-box.** If the port needs javaagent rework that no community PR covers, stop and stay on the current version. A SonarQube that is a release behind is better than a broken CI gate (every push in every repo depends on it).

## When to switch back to upstream

Switch as soon as upstream publishes a release (a tag plus GitHub release assets) for the SonarQube version we run, or for a newer one we can move to:

1. In kub-server-config `charts/sonarqube/values.yaml`, point the plugin URL, the webapp URL and the `-javaagent` jar name back at `mc1arke/sonarqube-community-branch-plugin/releases/download/<version>/`. Pin the upstream sha256.
2. Rehearse as above. The plugin keys (`communityBranchPlugin`) are the same, so no data migration is needed.
3. Archive this fork's `photon/*` branches. Keep the repository, so old release URLs keep working for rollback.
