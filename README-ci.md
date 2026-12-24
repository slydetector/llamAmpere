# llamAmpere (fork) — `ci` branch: automated image builds

This `ci` branch (the default branch) holds the automation that builds
Ivy Bridge-compatible llamAmpere Docker images for this fork. Upstream's
docker workflow is manual-only, so new releases often never reach GHCR
(v0.9.0.3–v0.9.1.1, v0.9.2–v0.9.3 were never published by upstream). This
pipeline fills the gap for the one variant the server runs.

## How it works

`.github/workflows/release-pipeline.yml` runs daily (06:17 UTC) and manually:

1. **detect** — lists upstream `v*` release tags, keeps those at or above
   `FLOOR` (`v0.9.2`) that are not yet on `ghcr.io/slydetector/llamampere`,
   and emits a build matrix.
2. **build** (per tag) — shallow-clones the tag from upstream, builds the
   unmodified `.devops/llamampere-cuda.Dockerfile` with
   `CPU_BASELINE=ivybridge`, and pushes
   `ghcr.io/slydetector/llamampere:server-cuda12-<tag>-ivybridge`.
   The newest upstream release also gets `server-cuda12-latest-ivybridge`.

"Already built" is defined purely by GHCR tag existence — no state files. A
failed build is retried on the next scheduled run. Builds use a registry
build cache (`buildcache-ivybridge`) so only changed layers rebuild.

## Manual operations

- Force-build a specific tag: Actions → release-pipeline → Run workflow →
  `tag` (e.g. `v0.9.3`).
- Dry run (build + `ldd` smoke test, no push): Run workflow → `dry_run`.
- Change what counts as "new": edit `FLOOR` in the workflow.

## First run

The first scheduled run backfills every release at or above `FLOOR` that is
missing from GHCR (v0.9.2 → latest), one job per tag, in parallel. Each build
takes ~1.5–2.5 h.

## Known constraints

- **GHCR visibility**: the package is private by default. After the first
  successful push, set it to public (repo → Packages → llamampere → Package
  settings → Change visibility) so the server can pull without credentials.
- **Runner disk**: the workflow frees ~20 GB before building; the CUDA devel
  image + build tree fits in the standard 14 GB free space only after that
  cleanup (same as upstream's workflow).
