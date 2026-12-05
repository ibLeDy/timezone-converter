Status: In progress

# Docker local timezone and release closeout

## Intent and ownership

Make the Docker README lead with a working `--local` invocation and explain
that Docker options precede the image while application options follow it.
Offer a shell function that saves the local zone once for repeated use.
The published v1.0.0 already supports this; no package behavior change is needed.
The public Docker Hub overview still advertises removed `--single`; maintain
a concise repository-owned overview and synchronize it through the owner UI.

Files: README.md (Docker and local-zone sections), scripts/smoke_test_image.sh,
RELEASE.md, docs/dockerhub.md, and the completed
docs/tasks/1.0.0-readiness.md diary.
PR #119 remains deferred to 1.1 and owns different README feature sections;
its Docker section is unchanged. Issue #85 remains separate visual polish.

Refresh RELEASE.md for future candidates and link the completed v1.0.0
publication evidence in PR #126. Retire the obsolete readiness diary once its
release verification is recorded there. Preserve the settings-policy JSON.

## Validation

Verify the documented invocation and saved-zone function against the published
image; extend both native Docker CI smoke runs to cover explicit `--local`
without TZ and its precedence over conflicting TZ. Verify the corrected
Docker Hub overview and its `--hour` example. Run all configured hooks
and the coverage-backed test suite. Require the existing 18 PR checks.
Public wheel and sdist verification, independent Python 3.11 installs, Docker
platform/tag checks and the signed release SHA are recorded in PR #126.

## Non-goals

No application or dependency change, CLI flag addition, matrix or protection
change, retagging, republishing, credential change, or 1.1 feature integration.
Clean up only the merged preparation worktree; retain this branch for review.

## ⚠️ Attention and behavior changes

No product behavior changes. Publication remains separately approved for each
future exact SHA/tag and both deployment-review gates remain in place.

## Outcome

Implementation is in PR #127. The public wheel and sdist match the publishing
hashes and all approved package sources; each passes a fresh Python 3.11.15
install, metadata, pip check, entrypoints, DST and error probes. PR #126 carries
the complete publication record.

Local validation passes all hooks, 174 tests and 100% statement/branch coverage
on Python 3.13.14. Both published Docker architectures pass the expanded smoke
suite. The exact interactive README command and saved-zone function pass,
including a one-off override and --version. The obsolete Docker Hub --single
example fails with exit 2; its --hour replacement passes on published 1.0.0.
Live Docker Hub synchronization and final-head CI are still pending.
