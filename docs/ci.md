# CI and release triggers

CI runs for pushes to `main` and pull requests targeting `main` only when a
changed path matches an application input. The `changes` job then selects the
affected checks; unrelated test runners are skipped.

| Changed inputs | Checks |
| --- | --- |
| `src/**`, `public/**`, `index.html` | Frontend tests, TypeScript check, Vite build |
| npm manifests/lockfiles, `.npmrc`, Node version files | Frontend |
| TypeScript, Vite, Vitest, Tailwind, PostCSS configuration; root `.env*` files | Frontend |
| `src-tauri/**`, including Rust tests, Parquet fixtures, capabilities, configuration and icons | Backend tests on Windows and macOS |
| Root Cargo configuration/manifests/lockfile and Rust toolchain/format configuration | Backend |
| `.github/workflows/ci.yml` | Both |
| Markdown/MDX, `docs/**`, `README.md`, `LICENSE`, `.gitignore`, `.github/CODEOWNERS`, agent/planning files | None |
| `app-icon.svg`, `components.json`, `scripts/build-installer.ps1`, `.github/workflows/release.yml` | None in test CI; these are authoring or separate release inputs |

Markdown and MDX are excluded even inside source directories. If the application
starts importing these formats, update both the event paths and job filters.
Other source assets and test fixtures remain included regardless of extension.
Mixed changes run the union of the affected checks. Added, modified, deleted,
and renamed paths participate in change detection.

The backend tests use Tauri's development configuration and do not embed the
frontend build, so frontend changes do not require Rust test runners. Frontend
configuration changes run the build as well as tests to validate their effect.

Keep the `push.paths`, `pull_request.paths`, and `changes` filters in
`.github/workflows/ci.yml` synchronized when adding new build inputs. The action
compares the full push with its previous tip on `main`; for PRs it uses the PR
file list, including fork PRs, with read-only permissions.

## Releases

Installer builds remain explicit: a `v*` tag builds Windows and macOS installers
and creates a draft release; a manual run uploads installer artifacts. Ordinary
branch pushes and PRs never start this workflow. Tag pushes do not support
GitHub path filtering, so a deliberately pushed version tag still builds even
when its commit only changes documentation. Manual runs also remain available
for rebuilding the same source.

## Dependency security

CI and releases use Node.js 24.24.0 from `.node-version`, `npm ci`, and locked
Cargo dependencies. The Windows installer script also installs the lockfile
on every build and passes `--locked` to Cargo. The refreshed npm lockfile passes clean installation on
macOS ARM and dependency-resolution dry runs for Windows x64 and macOS Intel;
the platform runners remain the final check for native optional dependencies.

`.github/workflows/security.yml` checks both lockfiles on relevant PRs, pushes
to `main`, manual runs, and daily at 00:00 UTC. It verifies the SHA-256 of the
pinned OSV-Scanner binary, downloads the complete public npm and crates.io
advisory databases, and matches locally. Dependency inventories are not uploaded
to npm audit or the OSV query API. New findings or expired exceptions fail CI.

To run the same check with OSV-Scanner 2.7.0:

```sh
osv-scanner scan source --offline --download-offline-databases \
  --config osv-scanner.toml \
  --lockfile package-lock.json --lockfile src-tauri/Cargo.lock
```

The explicit config applies five advisory-specific exceptions to both lockfile
directories until 2027-01-24. No npm packages are excluded. Other advisories
on the same crates still fail the scan.

- Tauri's Linux GTK backend pulls in glib (`RUSTSEC-2024-0429`) and
  proc-macro-error (`RUSTSEC-2024-0370`). Both are absent from the Windows and
  macOS release graphs. Recheck before adding a Linux build.
- The app ships with chrono (`RUSTSEC-2026-0543`), chrono-tz (`RUSTSEC-2026-0555`)
  and humantime (`RUSTSEC-2026-0542`). These crates are unmaintained and have
  no patched versions. Arrow and DataFusion use chrono and chrono-tz for timestamps
  and time zones. Vendored object_store uses chrono for timestamps and humantime
  for durations. Review upstream replacements on dependency updates and before
  expiry. Run `cargo tree --locked --features custom-protocol -i <crate>` from
  `src-tauri` to check which consumers still require each crate.

The lockfile now includes patched zstd 0.13.6 and zstd-safe 7.4.2 alongside
zstd 0.14.3 and zstd-safe 8.2.0. All 13 Zstd exceptions have been removed.
Backend CI still rejects `experimental`, `seekable`, `legacy`, `zstdmt` and
`zdict_builder` in the Windows and macOS release graphs.

The XML and redirect fixes include a temporary `object_store` backport; provenance and the
removal condition are in [vendor/README.md](../src-tauri/vendor/README.md).
DataFusion 55 / Parquet 59 remove the obsolete Thrift and paste dependencies.
Keep dependency updates and these exceptions under review as advisories change.

## GitHub filtering limits

GitHub evaluates event path filters using at most 300 changed files. A matching
file beyond that list may not trigger CI; pushes exceeding 1,000 commits or
diff-generation timeouts run the workflow regardless of paths. The job filters
still select the affected checks after the workflow starts.

A workflow skipped by path filters cannot satisfy a required status check.
Before making these checks mandatory in branch protection or rulesets, replace
PR event filtering with an always-running lightweight gate that reports success
for irrelevant changes and requires every selected test job to pass.

References: [GitHub workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onpushpull_requestpull_request_targetpathspaths-ignore),
[paths-filter](https://github.com/dorny/paths-filter).
