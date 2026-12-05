# Limits and extending

## Limits

- **One trusted network:** every node reaches every service on every other node over the overlay.
- **Host network mode:** no isolation between containers on a host, and services on one host need distinct
  ports.
- **No real dry run:** the modules run commands on the hosts while pyinfra prepares the deploy, so
  `pyinfra --dry` still changes things.
- **Removing a node is manual:** `garage layout remove`, then stop wesher.
- **Monitoring:** logs in `/containers/log`, read with lnav over SSH; no metrics or alerting.
- **Backups:** replication across zones isn't a backup; keep an offsite copy.
- **Supply chain:** `assets/SHA256SUMS` was pinned on the first download, Docker packages are pinned by version,
  and base images come from a registry. See [Supply chain](supply-chain.md).
- **pyinfra 2:** pyinfra 3 needs Python 3.10 or newer and API changes in every module. pyinfra 2 still runs on
  older system Pythons, such as macOS's 3.9.

## Requirements

- Debian hosts with `apt` and `systemd`, x86_64 or aarch64.
- On your machine: Python 3, `make` and `curl`. `requirements.txt` installs pyinfra 2.

## ARM64

`docker.py` and the binaries in `assets/` cover x86_64 and aarch64, and Debian's CrowdSec bouncer covers both.
The packagecloud fallback for the bouncer is amd64 only.

On aarch64 hosts whose hostname contains `rpi`, Garage uses SQLite instead of LMDB for its metadata.

## Extending

**services.py**

- Inject variables into Dockerfiles and assets as well; compose files already get them.
- Restore Postgres and Redis state. `chown` needs the UID and GID from inside the container.

**deploy.py**

- Clear caches of your web services after a deploy. Traefik's cache is cleared already.

**care.py**

- Add your own backup routines.

### Unprivileged services

**wesher** can run as an unprivileged user: set `User` and `Group` in `assets/wesher.service` and give the binary
the capability it needs:

```bash
setcap cap_net_admin=eip /usr/local/bin/wesher
```

wesher then can't update `/etc/hosts`; sync its state to `/etc/hosts` in a separate task in `care.py` instead.

**Garage:** set `metadata_dir=/var/lib/garage/meta` and `data_dir=/var/lib/garage/data` in `garage.toml`, and in
the `[Service]` section of `garage.service`:

```ini
StateDirectory=garage
DynamicUser=true
ProtectHome=true
NoNewPrivileges=true
LimitNOFILE=42000
```

**Docker:** rootless containers.

## Roadmap

- Generate compose files from snippets and the inventory's service definitions.
- Model the inventory in CUE.
- Log collection, forwarding to a Grafana host.
- Integrated secrets handling.
