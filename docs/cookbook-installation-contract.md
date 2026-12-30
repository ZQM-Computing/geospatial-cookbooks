# Cookbook installation and environment contract

Applies to every repository in docs/repository-manifest.json and every future ZQM Computing cookbook.

## Objective

A new user must be able to move from a clean, supported machine to a verified runnable example without guessing which software, system libraries, runtimes, packages, services, plugins, drivers, or external tools are required.

## Required installation surface in every cookbook

Every cookbook README must contain an Installation section. Link to docs/installation.md when full instructions are substantial. A package-name list or an unqualified pip install command is insufficient.

Document all of the following:

1. Supported OS/distribution and architecture; shell assumptions; native, WSL, container, VM, or remote install expectations; unsupported platforms.
2. Required and optional system packages, language runtimes, package managers, native libraries, databases/services, CLI tools, desktop applications, plugins/extensions, and drivers.
3. Tested version ranges and compatible combinations; lockfiles or pinned versions where feasible; commands to inspect installed versions. Never claim a version was tested without evidence.
4. Copyable clean-checkout install commands separated by platform. Prefer project-local environments over global installs. Provide PowerShell and POSIX variants where both are supported.
5. External-service classification: local, containerized, remote, optional, or managed; configuration, health/readiness checks, ports, network access, volumes, and teardown.
6. Credentials and account scopes, environment variable names, safe local storage, .env.example only, and whether offline examples need no credentials. Never request, print, commit, or embed a real secret.
7. Data/assets: source, version/date, license/terms, attribution, checksum where feasible, expected size, storage path, and synthetic-versus-real status.
8. Verification commands proving the actual engine/runtime and required dependency imports or versions work, followed by one meaningful example and expected output/invariant.
9. Troubleshooting for native libraries, PATH, services/ports, GPU/drivers, platform-specific failures, and safe diagnostics.
10. Cleanup and upgrades: remove only project-local environments, containers, and generated files; preserve user data by default; explain rebuild and compatibility changes.

## Installation automation

Provide the smallest maintainable automation for the actual stack:

- Python: pyproject.toml or requirements files, optional extras, venv bootstrap and verification.
- Node.js: package.json, lockfile, Node/package-manager version contract, deterministic install.
- Go/Rust/.NET/Java: native manifests, lock/build files, and toolchain checks.
- Containerized services: Compose or equivalent, pinned image versions/digests where practical, health checks, named volumes, explicit ports, and teardown.
- Databases/extensions: initialization/migration scripts and version checks; never silently modify an existing database.
- Desktop GIS/native stacks: OS-specific QGIS, GDAL/OGR, PROJ, GEOS, PDAL, GRASS, SAGA, WhiteboxTools and provider/plugin dependencies; explain binary compatibility and package-channel constraints.
- Cloud/hosted tools: CLI install and local validation only. Deployment, paid resources, account mutation, DNS, secrets, and production provisioning require separate explicit authorization.

Do not create a generic installer that guesses the host, installs everything, elevates privileges automatically, or changes global PATH/configuration. Scripts must be idempotent, fail clearly, quote paths, validate OS/architecture, preserve user data, and require explicit confirmation for privileged/destructive actions. No automatic privilege elevation.

## Standard task names

Expose install, verify, test, example, and clean commands where meaningful. State why a task is not applicable rather than creating a fake target.

## Required installation status

Each repository must state one status:

- Reproducible local install — clean-checkout install and verification implemented and tested on stated platform.
- Containerized local install — container setup and health checks implemented and tested.
- External service required — a separately provisioned service is necessary; local boundary and prerequisites documented.
- Manual vendor install required — vendor/OS-specific steps and verification documented.
- Documentation only / no install — index/reference repository; explain why no installable runtime exists.
- Not yet reproducible — prerequisites or automation incomplete; list blockers and do not imply runnable status.

Status includes exact tested commit, date, OS/architecture, versions, and validation evidence. Static CI, syntax checks, a green badge, or a script existing are not proof of successful installation.

## Safety and supply chain

- Pin direct dependencies and lock transitive dependencies where ecosystem tooling supports it; document update cadence.
- Prefer official vendor/package-manager channels; document package source and signing/checksum verification where available.
- Never pipe remote scripts directly to a privileged shell; avoid floating latest image tags.
- Do not add unreviewed package repositories or disable TLS/signature checks.
- Separate required, optional, development, test, and deployment dependencies.
- Document software, plugin, model, driver, dataset, and container licensing/redistribution constraints.
- Keep installation offline-capable when practical and explicitly identify unavoidable network access.
- Installation must not create accounts, incur paid usage, deploy services, open public listeners, alter DNS, rotate secrets, or mutate production data.
- State exact administrator/root commands and their effects; users run them intentionally.

## Audit record

For each manifest repository record exact repository/default branch/commit; runtime classification; required/optional dependencies; installation docs and automation; verification; safety behavior; installation status; and unresolved gaps. Missing artifacts are not presumed absent: inspect manifests and scripts before recommending packages or installers.