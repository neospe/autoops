# Operations

## Deploying

Rebuild one service on all hosts that run it:

```bash
make SERVICE="whoami" deploy
```

`deploy` builds the new image on all hosts in parallel, without the build cache. Then it swaps the containers one
host at a time: it removes the old container, starts the new one and waits until it runs, and is healthy if it
has a health check, before going on to the next host. If a new container doesn't come up within a minute, the
deploy stops there.

A service on several hosts stays reachable during the deploy. On a single host it is gone for a second or two.
Rolling deploys on one host (start the new container, drain, remove the old one) would need bridge networking,
which doesn't fit host network mode.

`deploy` only rebuilds: it doesn't copy new Dockerfiles or assets. It assumes the Dockerfiles fetch their updates
themselves, e.g. from version control or object storage. To change the Dockerfiles or compose files, run
`make services` again.

## Updating hosts

```bash
make GROUP="db*" care
```

upgrades the APT packages, here on the hosts and groups matching `db*`. `care.py` is the place for your own
maintenance routines, e.g. backups.

## Rotating secrets

Background: [Rotating every secret in a small cluster](https://neospe.github.io/notes/rotating-cluster-secrets/).

**Redis password:** run `services` and `services-up` with a new `REDIS_PWD`. Redis, Traefik and traefik-kop
restart with it. The routes stay in Redis meanwhile, so each bastion is without Traefik for about a second.

**Garage RPC secret:**

```bash
make rotate KEY=garage-rpc
```

writes a new `assets/garage-rpc-secret` and restarts Garage on all nodes in the same step. Nodes with different
secrets can't talk to each other, so don't use `GROUP` here.

**S3 key:**

```bash
make rotate KEY=s3 FIRST_IP=203.0.113.10
```

creates a key `autoops-<date>` with the same access to the `autoops` bucket and prints it once. Hand it to your
services (e.g. as `<< GARAGE_KEY >>` and `<< GARAGE_SECRET >>`, then `services` and `services-up`), then delete
the old key:

```bash
make rotate KEY=s3 FIRST_IP=203.0.113.10 RETIRE=<old key id>
```

**wesher cluster key:**

```bash
make rebuild-overlay FIRST_IP=203.0.113.10
```

stops wesher and removes its state on all nodes, then builds a new overlay with a new key. Overlay IPs come from
the hostnames and stay the same, so nothing else needs reconfiguring, but everything on the overlay is cut off for
about 40 seconds. This is also the way out when the overlay gets into a bad state.

## Logs

Service logs are in `/containers/log` on each host, e.g. Traefik's access log on the bastions. Read them with
[lnav](https://lnav.org/) over SSH. There are no metrics or alerting.

## Backups

Garage replicates data across zones, but replication isn't a backup: deletions replicate too. Keep an offsite
copy, e.g. with rsync or an S3 client syncing the bucket elsewhere.
