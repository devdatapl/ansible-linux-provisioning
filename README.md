# ansible-linux-provisioning

Ansible for bringing bare Debian/Ubuntu machines (on-premises VMs, edge hosts, a lab) to a
hardened, monitored baseline and turning them into a **k3s** Kubernetes cluster. Tested with
**Molecule** (converge → idempotence → verify) on Ubuntu 24.04 and Debian 12.

![Output of the checks in ansible-linux-provisioning](docs/images/demo.png)

*Every role runs twice on two systems, then the result is checked. From the CI log, shortened.*

## Roles

| Role | Does | Notable details |
|---|---|---|
| `base` | packages, timezone, admin users, sudo, sysctl, unattended upgrades | locked passwords, `exclusive` authorized keys, sudoers validated with `visudo` |
| `ssh_hardening` | key-only, group-restricted SSH | config validated with `sshd -t` before install, **lockout guard** |
| `firewall` | ufw default deny | SSH allowed *before* the deny policy, extra ports only from trusted networks |
| `node_exporter` | host metrics for Prometheus | pinned release, **checksum from upstream sha256sums**, systemd sandboxing |
| `k3s` | server/agent cluster | pinned binary + checksum (no `curl \| sh`), secrets encryption, audit log, token never in Git |

```mermaid
flowchart LR
    I[inventory<br/>lab / prod] --> S[site.yml]
    S --> A[all hosts:<br/>base · ssh_hardening · firewall · node_exporter]
    S --> K1[k3s_servers<br/>serial: 1]
    K1 -- node-token via slurp --> K2[k3s_agents]
    A -. :9100 .-> P[(Prometheus)]
```

## Usage

```bash
pip install "ansible>=13"
ansible-galaxy collection install -r requirements.yml
ansible-playbook playbooks/site.yml --check --diff     # dry run first
ansible-playbook playbooks/site.yml
```

## Design decisions

**Fail safe before fail closed.** Hardening SSH and enabling a firewall are the two classic ways
to lock yourself out of a fleet. Three safeguards exist: the sshd drop-in is validated with
`sshd -t` before it replaces anything; the role refuses to run unless at least one admin user
with an SSH key is in an allowed group; the firewall allows SSH before setting default deny.

**Pinned binaries with upstream checksums instead of install scripts.** `curl … | sh` installs
whatever the script fetches today, without verification and without idempotence. Here the
version is a variable, `get_url` verifies the checksum published with the release, and a second
run changes nothing. Upgrading is a one-line change in a reviewed pull request.

**Secrets stay out of Git.** The k3s join token is read from the first server at run time
(`slurp`, `no_log`) and written only to the agent's root-only config file. For other secrets
the next step would be Ansible Vault or an external secret store lookup.

**Idempotence is tested, not assumed.** Molecule runs every role twice and fails if the second
run reports changes, then checks the effective state (`sshd -T`, `ufw status`, node_exporter
`/metrics`). The roles were also run against a plain Ubuntu 24.04 container: first run
`changed=9`, second run `changed=0`.

**Containers are not VMs.** Molecule containers share the host kernel, so kernel parameters are
written but not applied there (`base_sysctl_apply: false`); this was found when the sysctl
reload failed in a container. k3s is excluded from Molecule for the same reason and needs a VM
(Vagrant or a cloud VM) for an end-to-end test.

**Why k3s.** For on-premises or edge environments it is a CNCF-conformant Kubernetes in a single
binary with low resource use. Traefik is disabled so ingress follows the same Gateway API
approach as in [`gitops-kubernetes-platform`](https://github.com/devdatapl/gitops-kubernetes-platform). For larger
on-prem estates, RKE2 or OpenShift would be the alternatives (stricter defaults, vendor
support).

## Limitations

- Single k3s server (no embedded-etcd HA). HA needs three servers with `cluster-init`.
- Debian family only; RHEL would need `dnf`/`firewalld` variants of `base` and `firewall`.
- No CIS benchmark coverage report; the hardening covers the most impactful settings only.
