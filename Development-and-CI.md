## Local verification

```sh
python scripts/test.py
```

Python is needed for this maintainer runner; normal deployment needs Docker only.
The runner builds production/test stages and reuses the single `compose.yml` with
an isolated `omnix-verification` project and a unique host directory beneath
`.local/verification/run-*/data`. The runner forces `OMNIX_DATA_DIR` to that path;
it never mounts the production data directory. Test fixtures drop tables and flush Redis, so do not bypass
the runner or point them at a real installation. The temporary bind directories are removed only after the test containers stop.
The runner uses a narrowly mounted cleanup container for files owned by PostgreSQL.
The runtime image excludes tests,
pytest, pip and ensurepip.

CI jobs verify:

- Compose structure and Python syntax.
- Application contracts against fresh isolated infrastructure.
- Fresh production startup, migrations and HTTP security boundaries.
- AMD64 and ARM64 base-image availability and build compatibility.
- Container vulnerability findings, blocking CRITICAL and fixable HIGH issues.

The security workflow retains HIGH/CRITICAL reports. CRITICAL findings and HIGH
findings with an available fix block publishing; unfixed HIGH findings remain visible
in the report. The job logs identify each blocking package and fixed version. A green scan is scoped to its database and scan
time and is not a claim that no vulnerability exists. Inspect the current CI reports for vulnerability counts and affected packages;
results change as images and scanner databases are updated. Application dependency audits and a container OS scan cover
different things.

## GHCR publishing

After verification succeeds on `main` or a `v*` tag, the reusable publish workflow
builds amd64/arm64 images and pushes to `ghcr.io/bizbazboz/omnix` using the workflow's
`GITHUB_TOKEN` with `packages: write`. No personal registry token belongs in the
repository. The workflow emits `latest` for main, version tags and SHA tags, plus
provenance/SBOM metadata. It does not restart your Docker host automatically.

The first publication must finish before image-based installation can pull that
tag. Package visibility and read access follow GitHub package permissions; a private
repository does not imply that anonymous pulls are available.

## Pull requests and protected main

Use a short-lived branch and pull request for changes. Required checks are
`configuration`, `tests`, `production`, `platforms` and `security / image`, with the branch
up to date before merge. Conversations must be resolved. Main should disallow
force pushes and deletion and require linear history. Squash merging keeps the
history focused. Review approvals can remain optional for a sole-maintainer repo;
add a mandatory reviewer when another maintainer is available.

If GitHub blocks these settings on the current private-repository plan, the policy
is a target until configured on GitHub, not an enforced control. Check the actual
repository settings before relying on branch protection.

## Companion builds

The Companion workflow verifies the app and builds native Android and iOS simulator outputs. PR/branch runs upload Actions artifacts. Successful main runs publish a preview GitHub release; `mobile-v*` tags publish production companion releases. Android production requires the protected signing secrets `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` and `ANDROID_CERT_SHA256`. Keep the same private identity for upgrades. Never commit it. `ANDROID_CERT_SHA256` is checked against the resulting APK.

Firebase configuration is **not** a build input: upload the private sender key and public Android configuration through the server's Integrations screen. The generic app initializes Firebase from its authenticated server at runtime. Keep the public Android association fingerprints aligned with production signing; see [Companion](Companion). Preview builds use a separate package and do not claim production web links.

UI verification covers desktop/mobile route layouts and synthetic interactions without writing to a real workspace. Run `npm --prefix web run test:ui`, `npm --prefix app run lint`, `npm --prefix app run check` and `npm --prefix app test` alongside the isolated Docker suite. Physical push and OS domain verification still require a configured device and reachable production host.

## Dependency updates

Dependabot continues to open update PRs on its configured schedules. All dependency PRs require manual review and merging, including patch/minor groups. The Dependabot auto-merge workflow has been disabled and removed, and queued automatic bot merges were cancelled. Normal required checks and branch protection remain in force. Review compatibility and security reports before approving upgrades; automated dependency PR creation does not imply an update is safe to merge.
