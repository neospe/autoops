# Inventory

The inventory is a [pyinfra inventory](https://docs.pyinfra.com/en/2.x/inventory-data.html): `inventory.py` in
the repository root, a Python file with one list per group of hosts. Start from `examples/inventory.py`:

```python
bastion = [
    ('203.0.113.10', {
        'ssh_user': 'root',
        'ssh_port': 22,
        'ssh_key': '~/.ssh/id_ed25519',
        'hostname': 'bastion',
        'zone': 'dc1',
        'services': ['traefik', 'redis'],
    }),
]

worker = [
    ('203.0.113.20', {
        'ssh_user': 'root',
        'ssh_port': 22,
        'ssh_key': '~/.ssh/id_ed25519',
        'hostname': 'worker',
        'zone': 'dc2',
        'services': ['whoami'],
        'traefik_host': '203.0.113.10',
    }),
]
```

`inventory.py` is in `.gitignore`, so your hosts stay out of the repository.

## Groups

Each group gets one Docker Compose file, `<group>.yml` in your [Dockerfiles folder](services.md#dockerfiles).
Hosts in a group are cattle: they run the same services. If your servers are pets, give each one its own group
and compose file.

## Host attributes

| Attribute | Required | Description |
|---|---|---|
| `hostname` | yes | System hostname, and the node's name on the overlay. Overlay IPs are derived from it. |
| `zone` | yes | Garage replication zone, e.g. a data center. |
| `services` | for `services` | Services to run: subfolders of the Dockerfiles folder. `traefik` makes the host a bastion. |
| `traefik_host` | on workers | The bastion to publish routes to: its inventory name, or a list for several bastions. |
| `ssh_user`, `ssh_port`, `ssh_key` | | pyinfra's connection settings. `ssh_key_password` if the key has one. |
| `behind_nat` | | The node is behind NAT; see below. |
| `public_ip`, `public_dns` | with `behind_nat` | The node's public address, or a name to resolve it from (DynDNS). |

Without `ssh_key`, pyinfra uses your SSH agent and the default keys in `~/.ssh`. The firewall opens `ssh_port`
(default 22) before it is enabled.

Hosts never connect to each other over SSH: everything goes through your machine.

A host with neither `traefik` in its services nor a `traefik_host` stops `make services` with a notice.

## Nodes behind NAT

A node with `behind_nat: True` can join the mesh from a LAN, e.g. a home server, and the bastion makes its
services reachable, much like Tailscale:

```python
('192.168.1.10', {..., 'behind_nat': True, 'public_ip': '198.51.100.5'})   # or 'public_dns': 'home.example.org'
```

- It needs `public_ip` (or `public_dns`) and SSH port forwarding to the node.
- Any node can be behind NAT, including the first node.
- It needs `wesher --advertise-addr`, which upstream wesher doesn't have. Build
  [neospe/wesher](https://github.com/neospe/wesher) yourself and replace `assets/<arch>/wesher`.
