# Supply chain

autoops keeps the software that ends up on the hosts pinned and checked, and avoids third-party package
repositories and registries where it can. Background: [Who can put code on your servers?](https://neospe.github.io/notes/cluster-supply-chain/)

| Software | Source | Pinned by |
|---|---|---|
| wesher, Garage, traefik-kop | release downloads, `make assets` | version in the `Makefile`, SHA-256 in `assets/SHA256SUMS` |
| Docker | `.deb` packages from download.docker.com | version in `modules/docker.py` |
| your services | built on the hosts from your Dockerfiles | your Dockerfiles |
| base packages, CrowdSec | Debian's APT repositories | Debian |

## Binaries

```bash
make assets
```

downloads wesher, Garage and traefik-kop for x86_64 and aarch64 into `assets/x86_64` and `assets/aarch64`, and
checks them against `assets/SHA256SUMS`. A mismatch stops the target. The checksums were pinned on the first
download; Garage publishes none of its own.

To upgrade, change the version in the `Makefile`, download, verify the new binaries yourself and update
`assets/SHA256SUMS`.

## Docker

`docker.py` downloads the Docker packages directly instead of adding Docker's APT repository to every host. It
reads the package listing for the host's Debian release and architecture, takes the pinned versions, caches them
in `assets/<debian codename>/` and uploads them to the hosts. `DOCKER_LATEST=1` takes the newest versions
instead.

## Containers

`services.py` builds every container from local Dockerfiles, so nothing is pulled from Docker Hub as a finished
image. The `FROM` base images still come from a registry; the examples use official images. Point `FROM` at your
own registry or mirror if needed.

## Downloads through a proxy

All downloads on your machine use `curl`, so `ALL_PROXY` works for them, e.g. through Tor:

```bash
ALL_PROXY=socks5h://127.0.0.1:9050 make assets
```

The hosts themselves download from Debian's repositories, and the base images of your Dockerfiles from their
registry. The proxy setting doesn't apply there.
