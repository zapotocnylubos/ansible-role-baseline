# Changelog

## 1.0.4 (2026-12-18)

- Docs: the VPN examples use the headscale role's `tailscale0`, with the order of steps to narrow SSH to it.

## 1.0.3 (2026-12-18)

- Docs: one wording for the size of a setup, from one server to a fleet.

## 1.0.2 (2026-12-18)

- Docs: Docker upgrades and daemon settings with the docker role.

## 1.0.1 (2026-12-18)

- Docs: the monitoring role's InteractiveLogin alert, and the ports to declare for the pangolin role.

## 1.0.0 (2026-12-18)

- Named admins with exactly their SSH keys and sudo; removed admins locked out; root and a cloud image's user
  cannot log in.
- sshd with keys only, reachable from the sources you name, refused on port 22 from anywhere.
- A default-deny inbound firewall in its own nftables table that also filters ports Docker publishes, applied with
  an automatic rollback when Ansible cannot connect through it.
- Unattended security updates without reboots; needrestart restarts services, Docker and containerd wait.
- UTC, time sync, a persistent journal capped at 1 GB, and a metric of each user's last interactive SSH login.
- Molecule tests on Debian 12 and 13 over real SSH: bootstrap as root and as a cloud image's user, refused logins,
  firewall sources, Docker's published ports, a reboot, rollbacks, drift checks and an SSH port move.
