# starci183/mc

The StarCi build of mc (the MinIO client), published as a public multi-arch (linux/amd64, linux/arm64) image at `ghcr.io/starci183/mc`.

`Dockerfile.starci` is the recipe; its header says what it adds to the pinned upstream image. The StarCi harness
(`images/redis/Dockerfile` and `images/sources.json` of https://github.com/starci183/starci-harness) records the commit of this
repository each published image was built from, the build arguments and the published reference with its digest.

Publish: run the `image` workflow (Actions, *Run workflow*) with the image tag, `<upstream version>-starci.<n>`.
