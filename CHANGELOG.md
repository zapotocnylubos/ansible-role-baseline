# Changelog

## Unreleased

- Named admins with exactly their SSH keys and sudo; removed admins locked out; root and a cloud image's user
  cannot log in.
- sshd with keys only, reachable from the sources you name, refused on port 22 from anywhere.
- A default-deny inbound firewall in its own nftables table that also filters ports Docker publishes, applied with
  an automatic rollback when Ansible cannot connect through it.
- Unattended security updates without reboots; needrestart restarts services, Docker and containerd wait.
- UTC, time sync, a persistent journal capped at 1 GB, and a metric of each user's last interactive SSH login.
- Molecule tests on Debian 12 and 13 over real SSH: bootstrap as root, refused logins, firewall sources, Docker's
  published ports, a reboot, the rollback, a drift check and an SSH port move.
