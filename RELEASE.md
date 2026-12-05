# Release checklist

The package version in `pyproject.toml` and signed release tag must agree.
Python 3.11+ is required; the supported CI matrix is Python 3.11-3.15.

Version 1.0.0 was published on 2026-12-05 from
`ed257abdc1b4226ec85e2506ebace3d32795dba5`. Its approvals, CI, signed tag,
public artifact hashes, independent clean installs and Docker verification
are recorded in [PR #126](https://github.com/ibLeDy/timezone-converter/pull/126).
Use the checklist below for the next candidate; do not republish 1.0.0.

## Validate the candidate

1. Refresh the candidate branch from current main with a normal merge; preserve
   all commits. Review its version and changelog scope. PR #119 is deferred
   feature work for 1.1; issue #85 is separate post-1.0 visual polish.
2. Install `.[dev]`, build and Twine in an isolated feature-worktree environment.
   Confirm installed metadata matches the candidate version and requires
   Python 3.11 or newer.
3. Run all pre-commit hooks and coverage-backed tests (100% statements/branches).
4. Run tox sequentially for Python 3.11-3.15. Parallel environments share the
   coverage data file. Require fresh Linux/macOS/Windows CI on all five versions.
5. Build wheel and sdist, run `twine check`, then install each independently
   outside the checkout. Exercise both console scripts and both module forms.
6. Build and smoke test Docker for amd64 and arm64; require both native CI jobs.
   Verify the image's actual interpreter version and local-zone behavior with
   `--local` and `TZ`. Application flags go after the image name, as shown in
   [the Docker usage examples](README.md#docker). Use writable temporary output
   if running the full coverage suite as the non-root image user.
7. Exercise spring/fall DST (23/25 rows), repeated/skipped hours, JSON/error
   routing, fuzzy suggestions, and narrow/wide Rich layouts. Invalid markup,
   conversion overflow, and nonexistent local dates must fail cleanly, with no
   traceback or partial JSON; comparison-only flags without a zone must exit 2.

## Require every CI check

`docs/tasks/1.0.0-required-checks.json` records the established strict 18-check
policy: Python 3.11-3.15 on Linux/macOS/Windows (15), native Docker amd64/arm64
(2), and pre-commit.ci (1). Actions checks use app 15368 and pre-commit.ci
uses app 68672. Verify those identities and exact names against the final PR;
query commit statuses as well as check runs so pre-commit.ci is included.

The policy was applied during 1.0.0 preparation. A routine release verifies
it; it does not reapply or alter repository protection. Any later protection
change needs its own reviewed diff and explicit approval. Preserve strict mode,
signatures, review requirements, force-push/deletion controls and administrator
settings.

1. Wait for all eighteen candidate checks to pass on its exact final head.
2. Mark the completed PR ready, then use a normal merge commit after maintainer
   approval. Require the full 17-job integration matrix, including both native
   Docker jobs, on the resulting main commit before publication.

## Verify publishing access and release approval

> [!WARNING]
> 🟠 WARNING — Secret names and historical deployments do not establish current
> publishing access. Verify both services without uploading a test release.

1. Confirm the authenticated PyPI trusted publisher: owner `ibLeDy`, repository
   `timezone-converter`, workflow `deployment.yml`, environment `release`.
   OIDC publishing does not use `PYPI_API_TOKEN`.
2. Confirm Docker Hub publishing access for `bledy/timezone-converter` and the
   token used by GitHub's `DOCKERHUB_TOKEN`. A different local login or public
   image pull does not verify that stored token's write permission.
3. Read the live `release` environment settings and verify the approved
   policy recorded in `docs/tasks/1.0.0-release-environment.json`: `ibLeDy`
   reviews deployments, with self-review allowed for this solo-maintainer
   repository. Administrators retain the existing bypass option; use the normal
   owner review for both jobs. Preserve branch policy and secrets.
4. Verify the candidate version is absent from PyPI, Docker Hub and GitHub
   releases/tags. Date its changelog section for the actual Europe/Madrid
   publication day in a reviewed commit and rerun the final checks. If that day
   changes, refresh the date and obtain approval for the resulting new SHA.
5. Obtain explicit publication approval identifying the final main SHA and its
   signed tag: `v` followed by the package version.

## Publish the approved release

> [!CAUTION]
> 🔴 DANGER — Publishing a GitHub Release starts Docker/PyPI publication.
> PyPI permanently consumes the version number, and Docker's `latest` and
> minor-version tags move. Obtain explicit approval immediately before this
> operation; there is no complete rollback.

1. Create a signed version tag at the approved main SHA, verify it, and push it.
   Check the remote tag's peeled commit equals the approved SHA.
2. Publish the GitHub Release from that tag using its changelog section.
3. Watch `deployment.yml`: tag/version validation and tests run first; Docker
   builds and smoke-tests amd64 before pushing amd64/arm64; PyPI builds and
   uploads wheel/sdist only after Docker succeeds.
4. The owner approves each deployment after checking its exact tag and commit.
   Docker and PyPI each use the `release` environment, so review is required
   twice: open the workflow, select **Review deployments**, select **release**,
   then **Approve and deploy**. The second review appears after Docker succeeds.
5. Verify the GitHub Release commit and signed tag. Download the public PyPI
   wheel and sdist, compare SHA-256 hashes with PyPI metadata and the publishing
   job, run `twine check`, and install each independently outside the checkout.
   Check version/Python-floor metadata, entrypoints, DST and error behavior.
6. Verify Docker version, minor-version and `latest` tags resolve to the expected
   multiarchitecture digest, with amd64/arm64 manifests and the approved source
   revision label. Smoke-test the published images. If a local image store
   cannot keep both architectures under one index digest, test each child
   manifest digest separately.
7. Review `docs/dockerhub.md` against the published commands and update the
   Docker Hub overview from that file when its usage or release changes. Keep
   the README examples and package description consistent for the next build.
8. Record publication and verification in PR history. Remove temporary install
   environments, retire the completed preparation worktree/branch, and confirm
   primary main is clean and synchronized. Keep unmerged follow-up work intact.

If a job fails, identify the last successful publication before retrying.
Never blindly retry a successful PyPI upload. A yank, tag replacement, or
corrective release requires a separate explicit decision.

## ⚠️ Attention and behavior changes

> [!CAUTION]
> 🔴 DANGER — Each future publication requires explicit approval for its exact
> final SHA/tag; merging a preparation PR does not approve publication.
> PyPI versions cannot be fully rolled back and Docker rolling tags move.

> [!WARNING]
> 🟠 WARNING — Publishing access and release-review settings must be verified
> before tagging. Administrators retain the existing review-bypass option;
> use both normal owner reviews. Keep future changelogs Unreleased until prep.

> [!IMPORTANT]
> 🔵 BEHAVIOR CHANGE — Version 1.0.0 requires Python 3.11+; CI tests 3.11-3.15.
> See CHANGELOG.md for the released CLI validation and error-routing changes.
