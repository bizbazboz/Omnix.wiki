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
- Container vulnerability findings, with a critical-severity publishing gate.

The security workflow retains HIGH/CRITICAL reports. HIGH findings are reported;
CRITICAL findings fail the gate. A green scan is scoped to its database and scan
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
