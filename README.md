# RH294 Ansible Lab — AlmaLinux 9

A local Vagrant-based lab environment for RH294/EX294 exam preparation. Provisions one Ansible control node and five managed nodes on a private VirtualBox network using AlmaLinux 9.

---

## Lab Topology

```
Private Network: 192.168.56.0/24

┌─────────────────────────────────┐
│  control  — 192.168.56.10       │
│  2 vCPU · 2048 MB RAM           │
│  ansible-core · podman ·        │
│  ansible-navigator (creator-ee) │
└───────────────┬─────────────────┘
                │ SSH (key-based)
    ┌───────────┼───────────┐
    │           │           │
 node1       node2 …     node5
192.168.56.21 .22 …      .25
1 vCPU · 1500 MB RAM each
```

| Host    | IP Address      | Role            |
|---------|-----------------|-----------------|
| control | 192.168.56.10   | Control node    |
| node1   | 192.168.56.21   | Managed node    |
| node2   | 192.168.56.22   | Managed node    |
| node3   | 192.168.56.23   | Managed node    |
| node4   | 192.168.56.24   | Managed node    |
| node5   | 192.168.56.25   | Managed node    |

---

## Prerequisites

- [Vagrant](https://www.vagrantup.com/) ≥ 2.3
- [VirtualBox](https://www.virtualbox.org/) ≥ 7.0
- The `almalinux/9` Vagrant box (downloaded automatically on first run)
- At least **10 GB free RAM** to run all six VMs simultaneously

---

## Quick Start

```bash
# Clone this repository
git clone <repo-url>
cd <repo-directory>

# Start all VMs (first run will download the AlmaLinux 9 box)
vagrant up

# Start only the control node
vagrant up control

# Start a specific managed node
vagrant up node1

# SSH into the control node
vagrant ssh control

# Destroy all VMs when done
vagrant destroy -f
```

---

## What Gets Provisioned

### Control Node (`control`)

| Component | Details |
|-----------|---------|
| Packages | `git`, `vim`, `python3`, `podman`, `ansible-core` |
| User | `ansible` (password: `ansible`, passwordless sudo) |
| SSH key | 4096-bit RSA key generated at `/home/ansible/.ssh/id_rsa` |
| Lab directory | `/home/ansible/ansible-lab/inventory.ini` |
| Navigator config | `/home/ansible/ansible-navigator.yml` |
| EE image | `quay.io/ansible/creator-ee:latest` (pulled via Podman) |

### Managed Nodes (`node1`–`node5`)

| Component | Details |
|-----------|---------|
| Packages | `python3` |
| User | `ansible` (password: `ansible`, passwordless sudo) |
| SSH | Password authentication enabled for initial key distribution |

---

## Post-Provision Steps

After `vagrant up` completes, distribute the control node's SSH public key to all managed nodes so Ansible can connect without a password prompt.

```bash
# SSH into the control node
vagrant ssh control

# Switch to the ansible user
su - ansible

# Copy the SSH key to each managed node (password: ansible)
for node in node1 node2 node3 node4 node5; do
  ssh-copy-id ansible@$node
done

# Verify connectivity
ansible all -i /home/ansible/ansible-lab/inventory.ini -m ping
```

---

## ansible-navigator Configuration

The control node is pre-configured with `ansible-navigator` pointing to the `creator-ee` execution environment:

```yaml
# /home/ansible/ansible-navigator.yml
ansible-navigator:
  execution-environment:
    enabled: true
    container-engine: podman
    image: quay.io/ansible/creator-ee:latest
    pull:
      policy: missing
  inventory:
    entries:
      - /home/ansible/ansible-lab/inventory.ini
```

Run playbooks using:

```bash
ansible-navigator run <playbook>.yml
```

---

## Resource Summary

| VM      | vCPUs | RAM     |
|---------|-------|---------|
| control | 2     | 2048 MB |
| node1–5 | 1 ea. | 1500 MB ea. |
| **Total** | **7** | **~9.5 GB** |

---

## Running on Limited Hardware

Most consumer laptops top out at **2 cores / 4 threads and 8 GB RAM**. Running all six VMs at full spec will either fail or make the host unusable. Use one of the scaled-down profiles below depending on what your machine can spare.

### Recommended Profiles

| Profile | VMs Running | Control RAM | Node RAM | Total RAM | Use Case |
|---------|-------------|-------------|----------|-----------|----------|
| **Full lab** | control + node1–5 | 2048 MB | 1500 MB | ~9.5 GB | 16 GB+ host |
| **Lean lab** | control + node1–3 | 1536 MB | 768 MB | ~3.8 GB | 8 GB host ✓ |
| **Minimal** | control + node1–2 | 1024 MB | 512 MB | ~2 GB | 8 GB host, tight |

### Lean Lab Configuration (8 GB Host)

Edit the top of your `Vagrantfile` to reduce the node count and memory:

```ruby
MANAGED_NODES  = %w[node1 node2 node3]   # was node1–node5

CONTROL_RAM_MB = 1536                    # was 2048
NODE_RAM_MB    = 768                     # was 1500
CONTROL_CPUS   = 2
NODE_CPUS      = 1
```

Then bring up only what you need:

```bash
# Bring up control + three nodes
vagrant up control node1 node2 node3

# Or bring them up one at a time to stagger RAM load
vagrant up control
vagrant up node1
```

### General Tips for Low-RAM Hosts

- **Only boot the VMs you're actively using.** Halt idle nodes with `vagrant halt node4 node5`.
- **Disable the EE image pull** on first provision if RAM is tight — comment out the `podman pull` line in the Vagrantfile and pull it manually once the lab is stable.
- **Close your browser and other heavy apps** before running `vagrant up` — VirtualBox claims memory at VM start and won't release it until the VM halts.
- **Use `vagrant suspend` instead of `vagrant halt`** if you plan to resume quickly; it saves VM state to disk without deallocating memory until you resume.

---

## Installing ansible-core and ansible-navigator Manually

The Vagrantfile handles this automatically during provisioning, but if you need to install or reinstall on the control node manually, use the appropriate path for your subscription status.

### With a Red Hat Subscription (RHEL 9)

Red Hat provides `ansible-core` through the official AppStream repository. `ansible-navigator` requires either a full AAP (Ansible Automation Platform) subscription channel or pip.

**You do not need a paid subscription for this lab.** A free [Red Hat Developer Account](https://developers.redhat.com/) gives you a no-cost RHEL developer subscription, which includes the AppStream and BaseOS repos needed to install `ansible-core`.

```bash
# Register with your Red Hat account (developer or paid)
sudo subscription-manager register --username <your-rhn-username> --auto-attach

# Enable the required repos
sudo subscription-manager repos \
  --enable=rhel-9-for-x86_64-baseos-rpms \
  --enable=rhel-9-for-x86_64-appstream-rpms

# Install ansible-core from AppStream
sudo dnf install -y ansible-core

# Verify
ansible --version
```

For `ansible-navigator` with a full AAP subscription:

```bash
# Enable the AAP repo (requires paid AAP subscription — not included in the developer tier)
sudo subscription-manager repos --enable=ansible-automation-platform-2.4-for-rhel-9-x86_64-rpms

sudo dnf install -y ansible-navigator
```

If you have a developer subscription (or `ansible-core` only), install `ansible-navigator` via pip instead — see the no-subscription section below.

---

### Without a Red Hat Subscription (AlmaLinux 9 / RHEL clone)

This is the default path used by this lab. AlmaLinux 9 mirrors the RHEL AppStream repo, so `ansible-core` installs identically.

```bash
# Install ansible-core from AppStream (no subscription required)
sudo dnf install -y ansible-core

# Verify
ansible --version
```

Install `ansible-navigator` via pip (no AAP subscription needed):

```bash
# Install pip if not already present
sudo dnf install -y python3-pip

# Install ansible-navigator (use python3 -m pip to ensure the correct interpreter is used)
python3 -m pip install ansible-navigator --user

# Add ~/.local/bin to PATH if not already there
echo 'export PATH=$HOME/.local/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Verify
ansible-navigator --version
```

Pull the execution environment image manually if it wasn't pulled during provisioning:

```bash
podman pull quay.io/ansible/creator-ee:latest
```

---

## Alternative Box Options

This lab uses `almalinux/9` by default. Any RHEL 9-compatible box is a valid drop-in replacement — they all share the same package ecosystem, `dnf`, and `systemd` behaviour that the EX294 exam tests against.

| Box | Vagrant Box Name | Notes |
|-----|-----------------|-------|
| **AlmaLinux 9** *(default)* | `almalinux/9` | Community RHEL clone, actively maintained, exam-accurate |
| **Rocky Linux 9** | `rockylinux/9` | Another RHEL clone, interchangeable with AlmaLinux for this lab |
| **CentOS Stream 9** | `centos/stream9` | Upstream of RHEL; slightly ahead of RHEL — minor package differences possible |
| **Oracle Linux 9** | `oraclelinux/9` | Oracle's RHEL clone; includes UEK kernel by default (cosmetic difference for this lab) |
| **RHEL 9** | `generic/rhel9` | Requires a Red Hat Developer account and valid subscription on the guest |

To switch boxes, change the `config.vm.box` line at the top of the Vagrantfile:

```ruby
# Default
config.vm.box = "almalinux/9"

# Rocky Linux 9 alternative
config.vm.box = "rockylinux/9"
```

> **Note:** All four free alternatives (AlmaLinux, Rocky, CentOS Stream, Oracle Linux) are functionally identical for RH294/EX294 purposes. AlmaLinux 9 and Rocky Linux 9 are the closest 1:1 RHEL clones and are the most commonly recommended for exam prep.

---

## Why Use the Vagrantfile Instead of Installing Manually

Manual installation is useful when you're working on an existing machine or a cloud VM, but for exam prep the Vagrantfile approach is strongly recommended.

| | Vagrantfile | Manual Install |
|---|---|---|
| **Reproducibility** | Identical environment every time — destroy and rebuild in one command | Drift accumulates; hard to reset cleanly |
| **Isolation** | Fully isolated VMs — nothing touches your host OS | Risk of version conflicts with host packages |
| **Multi-node practice** | Spins up a realistic control + managed node topology automatically | Requires manual setup of each node separately |
| **Exam accuracy** | Nodes boot fresh with no pre-existing configuration — mirrors exam conditions | Easy to accidentally carry over configs that mask mistakes |
| **Recovery** | `vagrant destroy -f && vagrant up` returns you to a known-good state in minutes | Mistakes can leave the system in an unknown state; recovery is manual |
| **Consistency across machines** | Share the Vagrantfile with teammates — everyone works in the same environment | "Works on my machine" problems are common |

The short version: the Vagrantfile is a repeatable, disposable lab. If you break something while practising — which is the point — you can wipe it and start over without touching your host machine.

---

## Notes

- Shared folders are disabled (`synced_folder` set to `false`) to keep the environment clean.
- The `ansible` user's password is intentionally set to `ansible` for lab convenience — do not use these credentials in any production environment.
- If the `creator-ee` image pull fails during provisioning, it is non-fatal; you can pull it manually later with `podman pull quay.io/ansible/creator-ee:latest`.
