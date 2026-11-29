# C5 Phase B — Legacy Upstream Monitor Retirement

**Status:** Prepared on 29 November 2026; pending pull request merge.

## What was retired

This branch prepares the repository's legacy upstream-notification monitor for retirement. The following monitor-only assets have been removed from this branch; retirement becomes effective on `main` only after the pull request is merged:

- The scheduled and manually dispatched `VidMax upstream release monitor` GitHub Actions workflow.
- The public `upstream-status.json` snapshot.
- The snapshot generator, validator, and monitor-specific JSON Schema.
- The monitor-only regression tests and repository-local copy of the yt-dlp public signing key.
- The old C5-01 operational guide, which described the now-retired snapshot workflow.

Admin and VidMax Ultra now use their independent live upstream checks for notification/status information. The old daily snapshot is no longer an authoritative input and must not be reintroduced as a fallback.

## Historical scheduled-run evidence

On 29 November 2026, GitHub Actions workflow run #9 completed successfully on `main` with the `Scheduled` event. GitHub reported a runtime of 14 seconds. This confirms that the legacy monitor's native scheduled workflow executed successfully before retirement and closes the previously pending scheduled-run acceptance evidence for C5-01.

The scheduled workflow refreshed `upstream-status.json`, producing main commit `a44d5bec810a2912956c197776d70a332112576d`. This historical evidence is retained for audit purposes; it does not change the approved decision to retire the snapshot system.
## What remains unchanged

This retirement does **not** change the VidMax component-release distribution or publishing system:

- Existing GitHub Releases and their binary assets are untouched.
- `publisher-state/development.json` remains unchanged.
- `engine-feed-state/development.json` remains unchanged.
- All four `feeds/development/{standard,ultra}/{ytdlp,ffmpeg}.json` documents remain unchanged.
- Component signing, release registration, sequence reservation, publisher advisory behaviour, and Standard/Ultra channel controls are outside this retirement patch.

The public yt-dlp key copy removed here belonged only to the retired repository monitor. Desktop authenticity verification and the Publisher's existing independent verification paths are not modified by this repository patch.

## Worker and database boundary

The Cloudflare Worker one-minute `* * * * *` cron is a separate licensing/outbox scheduler. It is not this GitHub Actions monitor and must remain enabled. This repository patch makes no Worker source change, D1 migration, D1 data change, secret change, or deployment.

Historical D1 migrations and records remain preserved. No Production channel is enabled, and no component release is published or reserved by this retirement.

## Expected post-merge behaviour

- The legacy raw `upstream-status.json` URL will return HTTP 404 after the deletion reaches `main`; that is intentional.
- The retired workflow will no longer create scheduled or manual monitor runs. Existing historical GitHub Actions run records are not deleted by removing the workflow file.
- The four component feed URLs and GitHub Release binary download URLs continue to serve their existing roles.

This document is the retained audit record for the C5 Phase B retirement.
