# Endurain distributed

Unofficial container builds of [Endurain] with the distributed dependencies for
Redis and S3. The workflow builds for Linux amd64 from the upstream release tag,
using Endurain's Dockerfile and lockfile with `PYTHON_EXTRAS=distributed`.

## Image

Use `ghcr.io/aliktb/endurain:vX.Y.Z-distributed`, replacing `vX.Y.Z` with the
upstream version you want to deploy.

## Publishing

[GitHub Actions] checks the latest stable Endurain release every Friday at
19:23 Europe/London. You can also run **Publish Endurain distributed image**
manually from the Actions tab.

If the matching GHCR tag exists, the workflow skips the build. It checks only
the latest stable release, so intermediate releases may be skipped.

[Endurain]: https://github.com/endurain-project/endurain
[GitHub Actions]: .github/workflows/publish-endurain.yaml
