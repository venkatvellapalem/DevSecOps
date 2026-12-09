# Secure DevOps Pipeline

A reusable GitHub Actions security workflow for containerized Python applications. The project builds an image, runs five security scanners, and publishes the approved artifact to GitHub Container Registry after the required jobs pass.

[Dashboard](https://venkatvellapalem.github.io/DevSecOps/) | [Architecture](ARCHITECTURE.md) | [Adoption guide](docs/USE-IT-ON-YOUR-REPO.md) | [Actions](https://github.com/venkatvellapalem/DevSecOps/actions)

## Security checks

| Check | Tool | Scope |
| --- | --- | --- |
| Dockerfile linting | Hadolint | Container build configuration |
| Static analysis | Bandit | Python source |
| Dependency auditing | pip-audit | Python dependencies |
| Secret scanning | Gitleaks | Committed credentials |
| Image scanning | Trivy | Packages in the built image |

The build and scanner jobs run in the reusable workflow. Publication depends on the caller's `gates` job and is restricted to pushes on `main`. Review [the workflow](.github/workflows/security-gates.yml) for thresholds and current configuration.

## Adopt the workflow

Follow the [repository adoption guide](docs/USE-IT-ON-YOUR-REPO.md). The [`bin/devsecops`](bin/devsecops) helper generates a caller workflow, while [`bin/devsecops-scan`](bin/devsecops-scan) provides local scanning support.

The SAST and dependency checks target Python. Projects in other languages need suitable replacements for those checks.

## Recorded evidence

The [`evidence/`](evidence/) directory includes scanner logs and screenshots from staged pipeline runs. The recorded sequence shows dependency fixes passing one check while base-image findings continue to block publication. A separate secret-scanning example records a blocked release.

These are historical project artifacts. Check Actions for current execution status.

## Run an approved image

Use a Docker host and follow the [deployment guide](deploy/README.md). From the repository root:

```bash
./deploy/update.sh <git-sha>
```

The script resolves the selected tag to a digest and records deployment state. To restore the previous recorded digest:

```bash
./deploy/update.sh --rollback
```

Use a commit from a successful pipeline run. Digest pinning identifies the exact image; it does not establish that an image is free of vulnerabilities. No specific cloud provider is required.

## Repository guide

| Path | Purpose |
| --- | --- |
| `.github/workflows/` | Reusable gates and publication workflow |
| `app/` | Sample Flask service and container definition |
| `bin/` | Adoption and local scanning helpers |
| `deploy/` | Pull-based deployment and rollback |
| `infra/` | Host preparation and optional cloud helpers |
| `evidence/` | Recorded scanner output and screenshots |
| `docs/` | Dashboard, architecture, and implementation notes |
| `deliverables/` | Presentation and teaching materials |

## Further reading

- [Architecture handoff](docs/ARCHITECTURE_HANDOFF.md)
- [Demo guide and glossary](docs/HANDOFF.md)
- [Security gate write-up](docs/WRITEUP.md)
- [Teaching materials](deliverables/README.md)

Built as Project 15 of the BCSSL Cybersecurity Lab Series.
