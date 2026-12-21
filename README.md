# Ansible role: baseline

[![CI](https://github.com/zapotocnylubos/ansible-role-baseline/actions/workflows/ci.yml/badge.svg)](https://github.com/zapotocnylubos/ansible-role-baseline/actions/workflows/ci.yml)

The setup every Debian server gets before anything runs on it. It covers who can log in, what the internet can
reach, how updates arrive, and how a hand-made login gets noticed. From one server to a fleet.

## What you get

- **Named admins, exactly their keys.** Each person gets their own user, sudo without a password, and exactly the
  SSH keys listed for them. A key added by hand on the server does not survive the next apply. Removing someone
  from the list takes away their keys and sudo, locks the account and ends their sessions. Root cannot log in, and
  neither can a cloud image's default user.
- **SSH with keys only**, reachable only from where you say: a VPN interface, your networks, or on a port other
  than 22. The role refuses to leave port 22 open to the whole internet.
- **Default-deny inbound firewall that covers Docker too.** Docker publishes container ports past an ordinary host
  firewall, so a stray `5432:5432` would put a database on the internet. This role filters that path too, with the
  same list of declared ports.
  - It has its own nftables table and never touches Docker's rules (or a VPN's).
  - It cannot lock you out. New rules applied over SSH roll themselves back after 90 seconds unless Ansible can
    connect again through them.
- **Security updates installed unattended, never a surprise reboot.** Services running replaced code restart on
  their own. Docker and the kernel wait for a planned window, because restarting either one stops every container.
- **Everything else a host needs:** UTC, time sync, a journal that survives reboots and is capped at 1 GB.
- **Interactive logins are reported**: the time of each user's last shell login, in a metric for
  [`zapotocnylubos.monitoring`](https://github.com/zapotocnylubos/ansible-role-monitoring). Ansible runs,
  `scp` and remote commands do not count.
- Five variables. Safe to run again. A run in check mode reports no change on a host nobody touched, and a change
  on one somebody did, down to a stopped firewall or an sshd still running an old configuration: a scheduled
  `--check` finds drift.

The role leaves out the monitoring agent (that is the monitoring role), installing Docker, and the VPN (that is
[`zapotocnylubos.headscale`](https://github.com/zapotocnylubos/ansible-role-headscale), whose interface is `tailscale0`).

## Requirements

- Debian 12 or 13.
- No other firewall (ufw, firewalld) active.
- `python3-apt` on the host for check mode. Debian's cloud images have it.

## Install

```yaml
# requirements.yml
roles:
  - name: zapotocnylubos.baseline
    src: git+https://github.com/zapotocnylubos/ansible-role-baseline.git
    version: v1.0.5
```

The role needs no collection.

## Quick start

```yaml
# group_vars/all.yml
baseline_admins:
  - name: alice
    keys:
      - ssh-ed25519 AAAA... alice@laptop
  - name: bob
    keys:
      - ssh-ed25519 AAAA... bob@desktop
baseline_ssh_from:
  - tailscale0       # your VPN's interface, or networks: 192.168.1.0/24
ansible_user: alice  # every run after the first
```

```yaml
# host_vars/web.yml: what this host serves
baseline_firewall_open:
  - port: 443
  - port: 80
```

```yaml
# playbook.yml
- name: Baseline
  hosts: all
  become: true
  roles:
    - zapotocnylubos.baseline
```

**The first run** on a new machine connects as whoever the provider set up, so run
`ansible-playbook playbook.yml -e ansible_user=root` (or `debian`). That run creates the admins and turns root
login off. It ends by telling you to connect as an admin from then on, which `ansible_user: alice` does. The first
run as an admin also removes root's keys and the sudo rule cloud-init gave the image's user, which the first run
still needed itself.

Firewall rules are tested before they are kept: over SSH, new rules are applied, Ansible connects again, and only
then are they confirmed. If the new connection fails, the run fails, saying what to check, and the host puts its
previous rules back after 90 seconds, on disk too (or goes back to no firewall, after a first apply). That covers a
wrong address in `baseline_ssh_from`, a VPN that is not up yet, or a typo. On a large inventory, keep each batch small
enough to get back to a host within those 90 seconds; a run that does not says so and fails. sshd's own settings are
checked with `sshd -t` before they are used.

## Options

| Variable                 | Default  | What it does                                                                        |
| ------------------------ | -------- | ----------------------------------------------------------------------------------- |
| `baseline_admins`        | required | People: `name` and `keys`. A user each, sudo without a password, exactly these keys.  |
| `baseline_ssh_port`      | `22`     | The port sshd listens on.                                                           |
| `baseline_ssh_from`      | `[]`     | Who may reach SSH: addresses, networks, interface names. Empty: anywhere.           |
| `baseline_ssh_users`     | `[]`     | Other accounts that log in with SSH, such as a backup store's.                      |
| `baseline_firewall_open` | `[]`     | The ports this host opens: `port` (`443`, `9000-9100`), `proto` (`tcp`), `from`.    |

In a `from` list (and in `baseline_ssh_from`), an IPv4 or IPv6 address or network matches the source, and an
interface name (`tailscale0`, `eth0.100`, `br-*`) matches where traffic comes in, even an interface that appears after boot,
as a VPN's does. Anything else, such as a host name, is refused.

## Recipes

**Docker hosts.** Declare each port a container publishes, the same way as a port of the host:

```yaml
baseline_firewall_open:
  - port: 443          # the proxy
  - port: 51820
    proto: udp         # a WireGuard container
```

A published port missing from the list is dropped, from the internet and from the LAN alike. Containers still reach
each other, including through a published port, over Docker's bridges (`docker0`, `br-*`). Traffic from a container
to the host's own address counts as inbound like any other, so it reaches declared ports only.

**Restrict a port to some sources.**

```yaml
baseline_firewall_open:
  - port: 9100
    from:
      - tailscale0
      - 10.0.0.0/8
```

**Narrow SSH to the VPN** with [`zapotocnylubos.headscale`](https://github.com/zapotocnylubos/ansible-role-headscale): join the network first, switch `ansible_host` to each host's address in it,
then set `baseline_ssh_from: [tailscale0]`. Its README has the steps, and the way in when the network is down.

**Move SSH to another port**, in two runs so that no run cuts its own connection:

```yaml
# 1. sshd moves; the old port stays open for this run, which still connects on it
baseline_ssh_port: 2222
baseline_firewall_open:
  - port: 22
    from:
      - 192.168.1.0/24
```

```yaml
# 2. connect on the new port and close the old one
baseline_ssh_port: 2222
ansible_port: 2222
baseline_firewall_open: []
```

**With the backup role's store**, its clients log in as `backup-store`:

```yaml
# host_vars/backup.yml
baseline_ssh_users:
  - backup-store
```

The store's `backup_store_port` must be `baseline_ssh_port`, and its clients must be allowed by `baseline_ssh_from`.

**With the monitoring role**, apply both. The agent pushes out, so it needs no open port. The center's ingest port
needs one, for the agents' addresses:

```yaml
# host_vars/monitor.yml
baseline_firewall_open:
  - port: 8427
    from:
      - tailscale0
```

**With the pangolin role**, declare the ports it publishes: 80 and 443, 51820/udp and 21820/udp, and any raw
resource ports. Its README lists them.

**Find drift.** Run the playbook with `--check` on a schedule. Any `changed` means someone changed the host by hand.

## What it reports

| Metric                                                | Labels | Meaning                                       |
| ----------------------------------------------------- | ------ | --------------------------------------------- |
| `host_interactive_login_last_timestamp_seconds`       | `user` | When the user last logged in to a shell over SSH |

It is written to `/var/lib/monitoring/textfile/baseline-logins.prom` once a minute, for the monitoring agent's
textfile collector. The monitoring role (v1.1.0 and later) raises InteractiveLogin from it, an info alert, for 15
minutes after each login. The agent already reports pending reboots, held packages, waiting upgrades and services
running replaced code (that last one needs needrestart, which this role installs).

## Good to know

- **Docker's own upgrades** wait for you, whether they come from Debian (`docker.io`) or Docker's repository. With
  [`zapotocnylubos.docker`](https://github.com/zapotocnylubos/ansible-role-docker), raise its pins and apply in a window, with the stacks stopped. A new kernel waits for a planned
  reboot.
- **Container logs** are capped per service in each compose file (`logging.options.max-size`). Docker's daemon
  settings are the docker role's, which also caps logs for containers that set none.
- **Debian's `nftables.service`** is not used: stopping it flushes every table, Docker's too. The firewall is
  `baseline-firewall.service`, and stopping it removes only its own table.
- **Firewall log:** dropped inbound connections are logged to the kernel log as `baseline-drop:`, at most about one
  per second. Accepted connections are not logged; web traffic is the proxy's to log.
- **IPv6 in Docker's routed mode** (a network with `gateway_mode_ipv6=routed`, no address translation) reaches
  containers without passing the published-port check; Docker's own rules decide there.
- **Bridges with a custom name** (Docker's `com.docker.network.bridge.name`) are not recognised as Docker's.
  Containers on them reach a published port of another network only if it is declared.
- **A cloud image's user** (such as `debian`) keeps its account and home, but it cannot log in with SSH, and the
  sudo rule cloud-init gave it is removed.
- **Interactive logins** are read from sshd's log, which the role sets to `VERBOSE`. That level also records which
  key each login used.
- **After an InteractiveLogin alert**, see who it was, from where and with which key:
  `sudo journalctl -t sshd -t sshd-session --since -1h --grep 'Accepted publickey|session: shell'`. The key's
  `SHA256:` fingerprint is the one `ssh-keygen -lf` prints for its public key. For a login nobody accounts for, take
  the key out of `baseline_admins` and apply; taking the person out also ends their sessions.
- **The way in when the network is down** is your provider's or hypervisor's console. The admins have no password,
  so set a root password there, kept in your vault, if the console asks for one.

## Development

```sh
bin/setup                   # the pinned tools in .venv, and the collections
.venv/bin/yamllint .
.venv/bin/ansible-lint
.venv/bin/molecule test     # Debian 12 and 13 containers on Docker
```

Molecule boots Debian 12 and 13 containers with systemd, then reaches them over real SSH through an "operator"
container, the way an admin would. The first run connects as root on one host and as the cloud image's user on the
other, as a provider leaves them; later runs connect as an admin. Check mode runs on the fresh hosts and on the
converged ones. The tests cover:
- the host's settings: time zone, journald, sshd, security updates only with their timers running, Docker's packages
  left to you, needrestart set to restart services on its own but not Docker or containerd;
- a former admin locked, their open session ended, and the keys and sudo rule a cloud image leaves removed;
- logins that must be refused, passwords included, and the backup store's key still reaching its command;
- ports declared and not, from the operator and from a "stranger";
- ports published by Docker, from outside and from a container, also after a firewall reload and a Docker restart;
- dropped connections in the kernel log;
- the login report, written by its timer before and after a login to a shell, again each minute, and after a reboot;
  and the command above that finds the login in sshd's log;
- a reboot;
- the rollback of rules that lock Ansible out, on a first apply and on a later one, and the run's message saying what
  to check;
- drift checks, clean and with the firewall stopped by hand;
- an SSH port move;
- at the end, sshd, the firewall and the login report still running, none of them restarted or failed.

To run it on rootless Podman, which cannot run Docker inside, use
`CONTAINER_CLI=podman HELPER_CONNECTION=containers.podman.podman MOLECULE_NO_DOCKER=1`. CI runs the full set on every
push.

## License

MIT
