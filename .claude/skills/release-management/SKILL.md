---
name: release-management
description: Creates a release branch for this Umbraco.Automate satellite - bumps the Directory.Packages.props Automate package ranges and version.json to a stable release version for the chosen Umbraco CMS major line. Use when preparing a new release.
allowed-tools: Bash, Read, Edit, AskUserQuestion
---

# Release Manager (satellite)

Prepares a release branch for this repo. This is a **light** version of the core Umbraco.Automate
`release-management` skill — this repo has a single product, no changelog, and no release manifest,
so there is no version-bump analysis, cascade, or manifest generation to do.

## Branch model

- `main` = the **v19** line
- `support/18.x` = the **v18** line
- `support/17.x` = the **v17** line

Releases are cut as `release/YYYY.MM.N` branches. `N` is a single counter shared across **all** lines
in a given month (e.g. `release/2026.07.1` for v19, `release/2026.07.2` for v18 in the same month) —
not a separate counter per line.

## Workflow

1. **Ask which line to release** using AskUserQuestion:
   - v19 (from `main`)
   - v18 (from `support/18.x`)
   - v17 (from `support/17.x`)

2. **Fetch latest state:**
   ```bash
   git fetch origin --tags
   ```

3. **Determine the next release number for the current month.** Release branches are deleted after
   merge-back (see `/post-release-cleanup`), so there is no live `release/*` branch or date-based tag
   to list. Instead scan merge commit messages on all lines for this month's releases. The
   `for-each-ref` lists only the line branches that exist, so a missing one (such as
   `origin/support/18.x` before it's cut) doesn't break the scan:
   ```bash
   git log $(git for-each-ref --format='%(refname:short)' refs/remotes/origin/main \
       refs/remotes/origin/support/18.x refs/remotes/origin/support/17.x) \
     --merges --oneline --grep="Merge release/$(date +%Y.%m)\." -E
   ```
   Find the highest `N` used this month across all lines and use `N+1`. If none this month, `N=1`.

4. **Confirm the branch name** with the user (default: computed name, e.g. `release/2026.07.3`).

5. **Create and check out the release branch** from the correct base. If the line's base branch is
   missing on origin (for example `origin/support/18.x` before it is cut), stop and ask the user: don't
   create it.
   ```bash
   git checkout -b release/<name> origin/main            # v19
   git checkout -b release/<name> origin/support/18.x    # v18
   git checkout -b release/<name> origin/support/17.x    # v17
   ```

6. **Bump `Directory.Packages.props`:** every `PackageVersion` for `Umbraco.Automate`, `.Core`, or
   `.Testing` → range `[X.0.0, X.999.999)` where `X` is the target line's major version (19, 18 or 17).
   NuGet resolves a range to its floor, so this is what pulls the stable `X.0.0` package rather than a
   prerelease. Floating `X.0.0-*` does NOT work here — it resolves to the highest *prerelease*, never
   the stable release. Leave product-dependency ranges (e.g. `Umbraco.Commerce.Cms.Startup`) untouched
   — those are managed separately.

7. **Set `version.json` `"version"`** to the version this release ships. After each release,
   `/post-release-cleanup` patch-bumps the line, so the line usually holds it already. For example,
   `support/18.x` at `18.0.1` releases `18.0.1`. Keep that version, with two exceptions:
   - A stable release drops any pre-release suffix (`20.0.0-rc2` → `20.0.0`). A pre-release keeps its
     suffix (see "Pre-release path" below).
   - If the user asks for a minor release, raise the minor version (`18.0.1` → `18.1.0`).

   Never set it back to `X.0.0` once `X.0.0` has shipped: that republishes a version NuGet already
   has. In either case, check the version isn't on NuGet.org first. Match the quoted version exactly,
   because `"19.0.0-rc1"` contains `19.0.0`:
   ```bash
   curl -fsS https://api.nuget.org/v3-flatcontainer/umbraco.commerce.automate/index.json \
     | grep -F '"<version>"'
   ```
   If it prints a line, the version is already published: stop and ask the user. If `curl` itself
   fails (no network, NuGet.org down), stop and ask too: empty output then doesn't mean "not published".

8. **Show the diff and commit:**
   ```bash
   git add Directory.Packages.props version.json
   git commit -m "build(deps): Release v<X> against Umbraco.Automate <X>.0.0"
   ```
   Steps 6 and 7 usually change nothing, because the line already holds the release values. That's
   true for every patch release, and for `main` at 19.0.0 after the upgrade PR merges. Then the
   commit fails with "nothing to commit", so commit with
   `git commit --allow-empty -m "<message above>"` instead. Without it the release branch has no commit of
   its own, `/post-release-cleanup`'s merge says "Already up to date", and there is no merge commit to tag
   or for step 3's monthly counter scan.

9. **Report next steps:**
   ```
   ✓ Created release branch: release/2026.07.3
   ✓ Set Directory.Packages.props + version.json to 19.0.0 (unchanged: empty commit)

   Next steps:
   - Push: git push -u origin release/2026.07.3
   - CI (azure-pipelines.yml, the shared Umbraco.Build template) runs on push: Build, SBOM and Test,
     then Prerelease pushes the package to MyGet, then Release waits for manual approval and pushes
     it to NuGet.org
   - Approve "Wait for manual approval" in the run's Release stage to push to NuGet.org
   - Once both publish stages are green, run /post-release-cleanup to merge back, tag, and create the GitHub Release
   ```

## Pre-release path (history)

v19 shipped one release candidate, `19.0.0-rc1`, cut from `v19/dev`. Once CMS 19, Automate 19 and
Commerce 19 were all stable, `v19/dev` moved straight to `19.0.0` with no further `-rcN`. That path is
closed: v19 is now stable on `main`, and `v19/dev` is retired. If a future major needs release candidates, take the same shape from a long-lived work branch:

- A pre-release goes to MyGet and NuGet.org through the normal `release/*` pipeline path, labelled
  `-rcN`. NuGet.org lists it as a pre-release, so `dotnet add package` skips it without `--prerelease`.
- The Automate range floor is the Automate pre-release the build targets (e.g. `[20.0.0-rc1, 20.999.999)`).
  It must be listed on nuget.org, not just MyGet.
- `version.json` keeps its pre-release suffix and must not already be published (a `release/*` build packs
  exactly that version). Move to stable only when CMS, Automate and Commerce are all stable on nuget.org,
  with the Automate floors, the Commerce floor and `version.json` changing together in one commit.
- Leave product entries (here `Umbraco.Commerce.Cms.Startup`) alone. At GA its floor moves to a stable
  version by hand: a stable package can't depend on a pre-release (NU5104).
- `nuget.config` lists nuget.org only. If a needed pre-release isn't there, stop and ask: don't add a feed
  to the shipped repo without a decision.

## Notes

- Always run from repository root.
- Do not add changelog generation, release manifests, or dependency cascade logic — none of that
  exists in this repo, and adding it is out of scope for this skill.
- If `Directory.Packages.props` has no matching `Umbraco.Automate*` entries for some reason, stop and
  ask the user rather than guessing.
