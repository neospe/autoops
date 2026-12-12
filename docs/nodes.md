# Nodes

```bash
make FIRST_IP="203.0.113.10" nodes
```

sets up every host in the inventory in five steps, each a pyinfra module in `modules/`. Hosts are prepared in
parallel.

## Base system

`basic.py` upgrades the APT packages, sets the hostname, keeps two weeks of rotated logs and at most 100 MB of
journal, and sets up the firewall (ufw):

| Allowed incoming | For |
|---|---|
| `ssh_port` (default 22) | SSH, opened before the firewall is enabled |
| 80, 443 | HTTP and HTTPS |
| 7946, 51820 | wesher: cluster membership and WireGuard |
| everything on `wgoverlay` | the overlay network is trusted |

Everything else incoming is denied.

## Docker

`docker.py` installs Docker from the `.deb` packages on download.docker.com, without adding Docker's APT
repository. The versions are pinned in the module; the packages are cached in `assets/<debian codename>/` and
uploaded to the hosts. `DOCKER_LATEST=1 make nodes` takes the newest versions instead.

## Overlay network

`wesher.py` installs [wesher](https://github.com/costela/wesher) and builds the WireGuard mesh: the first node
creates the cluster, every other node waits for it and joins with its cluster key. The overlay interface is
`wgoverlay`, and every node reaches every other node on it by hostname.

wesher is skipped on nodes where it already runs, so `make nodes` can be run again, e.g. to add nodes.

## Object storage

`garage.py` installs [Garage](https://garagehq.deuxfleurs.fr/) on every node, bound to its overlay IP:

| Port | Endpoint |
|---|---|
| 3900 | S3 API (region `garage`) |
| 3901 | RPC between Garage nodes |
| 3902 | static website hosting |

Each node joins the first one and is staged in the layout with its `zone`. `garage-layout.py` then applies the
layout on the first node once all nodes are in, and on the first run creates the bucket `autoops` and a key with
read, write and owner access to it. The key is printed once: save it.

`assets/garage.toml` keeps two copies of everything (`replication_factor = 2`), in different zones. The best
setup is at least three nodes in three locations. All nodes get the same capacity; it is a relative weight.
Background: [S3 across data centres with Garage, set up over SSH](https://neospe.github.io/notes/garage-across-zones/).

The RPC secret is generated on the first run and kept in `assets/garage-rpc-secret` (in `.gitignore`).

## Bootstrapping

`FIRST_IP` names the node the cluster is bootstrapped from: an inventory name, or a node's `public_ip`. It is
used only during setup, to connect the other nodes' wesher and Garage to it; afterwards all traffic goes over
overlay IPs, and the first node is a node like any other.

The other nodes wait up to five minutes for wesher and Garage on the first node. A `public_dns` on the first
node is resolved at setup, so its address can change between runs.

## Adding nodes

Add the hosts to the inventory and run `make nodes` again with the same `FIRST_IP`. Running nodes keep their
overlay; the new ones join it and the S3 cluster, and the new layout is applied. Garage restarts on every node
during the run, so S3 is briefly unavailable.

Removing a node is manual: `garage layout remove` for its storage, then stop wesher on it.
