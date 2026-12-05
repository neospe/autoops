# Services

Services are containers built on the hosts from your own Dockerfiles and run with Docker Compose:

```bash
make DOCKERFILES_PATH="../dockerfiles" services
make services-up
```

`services` copies the files and configures Traefik, CrowdSec and traefik-kop; `services-up` builds and starts the
containers and then traefik-kop.

## Dockerfiles

`DOCKERFILES_PATH` is a folder with a subfolder per service and a compose file per inventory group:

```
dockerfiles/
├── bastion.yml        # compose file for the hosts in the group bastion
├── worker.yml         # compose file for the hosts in the group worker
├── traefik/
│   └── Dockerfile
├── redis/
│   └── Dockerfile
└── whoami/
    └── Dockerfile
```

A host gets the subfolders of the services in its `services` attribute, in `/containers/build/`, and its group's
compose file as `/containers/build/docker-compose.yml`. `examples/dockerfiles` is a working example with Traefik
and Redis on the bastion and [whoami](https://github.com/traefik/whoami) on the worker.

Containers are built from local Dockerfiles, not pulled from Docker Hub. Their base images still come from a
registry; point `FROM` at your own registry or mirror if needed.

## Variables

Compose files can contain variables in double angle brackets:

| Variable | Filled in with |
|---|---|
| `<< OVERLAY_IP >>` | the host's overlay IP |
| `<< HOSTNAME >>` | the host's `hostname` |
| anything else, e.g. `<< REDIS_PWD >>`, `<< DOMAIN >>`, `<< GARAGE_KEY >>` | the environment variable of the same name |

A variable that isn't set prints a notice. Secrets come from the environment, or from a secrets manager that
fills it.

## Host network

Containers run with `network_mode: host`, and services bind to the overlay IP unless they are meant to be
public. Services on one host need distinct ports. Logs go to `/containers/log`, rotated weekly and kept for four weeks.

## Routing with Traefik

A service is routed by Traefik labels in the compose file, as in `examples/dockerfiles/worker.yml`:

```yaml
whoami:
  build: ./whoami
  container_name: whoami
  network_mode: host
  restart: unless-stopped
  command: --port 8000
  labels:
    - traefik.enable=true
    - kop.merge-lbs=true
    - traefik.http.routers.whoami.rule=Host(`<< DOMAIN >>`)
    - traefik.http.routers.whoami.entrypoints=websecure
    - traefik.http.routers.whoami.tls.certresolver=le
    - traefik.http.services.whoami.loadbalancer.server.port=8000
    - traefik.http.services.whoami.loadbalancer.healthcheck.path=/
    - traefik.http.services.whoami.loadbalancer.healthcheck.interval=2s
    - traefik.http.services.whoami.loadbalancer.healthcheck.timeout=1s
```

traefik-kop on the worker writes the router and the service, with the worker's overlay IP as the backend, into
the Redis of every bastion in `traefik_host`.

**One service on several workers:** with `kop.merge-lbs=true`, traefik-kop adds each worker to the service's
load balancer instead of replacing it.

**Health checks:** give each service a Traefik health check. A worker that stops answering is then out of
rotation within seconds, instead of running requests into timeouts.

traefik-kop runs as one systemd unit per bastion, `traefik-kop@<bastion>`. Its settings, including the Redis
password, are in `/etc/traefik-kop/<bastion>.env`, readable by root only. It needs Redis on each bastion,
reachable over the overlay, and the same `REDIS_PWD` as the bastions when `services` runs.

## TLS

The example bastion gets certificates from Let's Encrypt with the HTTP challenge, for the `Host()` rules of the
published routers, and redirects HTTP to HTTPS. Certificates are stored in `/containers/traefik/acme.json`.

With several bastions, the HTTP challenge fails at random: Let's Encrypt may ask a different bastion than the one
that ordered the certificate. Use the DNS challenge instead, which Traefik supports for most DNS providers:
replace the `httpchallenge` flag with

```
--certificatesresolvers.le.acme.dnschallenge.provider=<provider>
```

and pass the provider's API token in the container's environment (see Traefik's list of providers). Each bastion
then gets its own certificates. Let's Encrypt allows 5 identical certificates per week, enough for a handful of
bastions.

## CrowdSec

On hosts with `traefik`, `services` installs [CrowdSec](https://www.crowdsec.net/), reading Traefik's logs and the SSH log (`/var/log/auth.log`),
and its firewall bouncer:

- Debian's `crowdsec-firewall-bouncer` runs in nftables mode, which also covers host-network containers.
- Otherwise the `crowdsec-firewall-bouncer-iptables` package from packagecloud is installed (amd64 only), and the
  bouncer is added to Docker's `DOCKER-USER` chain.

## Special cases

- **traefik:** a `traefik-dynamic.toml` in the service folder is moved to `/containers/traefik/`.
- **redis:** a `redis.rdb` in the service folder is moved to `/containers/redis/`, to restore state.
- **postgres:** `/containers/postgres/init` is created for init scripts.
