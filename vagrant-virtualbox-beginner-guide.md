# Beginner's Guide: Setting Up the RH294 Ansible Lab on Windows

> **Who this guide is for:** Complete beginners. No prior knowledge of Linux, virtual machines, or Ansible is assumed. Every step is explained in plain English.

---

## Table of Contents

1. [What Are We Actually Doing?](#1-what-are-we-actually-doing)
2. [Install VirtualBox on Windows](#2-install-virtualbox-on-windows)
3. [Install Vagrant on Windows](#3-install-vagrant-on-windows)
4. [Create Your Project Folder and Place the Vagrantfile](#4-create-your-project-folder-and-place-the-vagrantfile)
5. [Start the Lab Environment](#5-start-the-lab-environment)
6. [Connect to the Control Node](#6-connect-to-the-control-node)
7. [Verify All Nodes Are Reachable](#7-verify-all-nodes-are-reachable)
8. [Verify ansible-navigator Works](#8-verify-ansible-navigator-works)
9. [Run an Ansible Ad-Hoc Command](#9-run-an-ansible-ad-hoc-command)
10. [Run a Simple Ansible Playbook](#10-run-a-simple-ansible-playbook)
11. [Stopping and Destroying the Lab](#11-stopping-and-destroying-the-lab)
12. [Quick Command Reference](#12-quick-command-reference)
13. [Troubleshooting](#13-troubleshooting)

---

## 1. What Are We Actually Doing?

### The Big Picture

Think of this lab as a mini data centre running entirely on your laptop. Instead of buying five physical servers, we create five **virtual machines** (VMs) — computers that exist only as software inside your real computer.

Here is what will be running when the lab is fully started:

```
Your Windows PC
└── VirtualBox (the engine that runs virtual machines)
    ├── control  (192.168.56.10) — this is where you run Ansible
    ├── node1    (192.168.56.11) — managed node
    ├── node2    (192.168.56.12) — managed node
    ├── node3    (192.168.56.13) — managed node
    └── node4    (192.168.56.14) — managed node
```

### Key Terms

| Term | Plain-English Meaning |
|---|---|
| **Virtual Machine (VM)** | A fake computer running inside your real computer |
| **VirtualBox** | The software that creates and runs VMs (like an engine) |
| **Vagrant** | A tool that automates creating and configuring VMs from a recipe file |
| **Vagrantfile** | The recipe file that tells Vagrant exactly what VMs to build |
| **Control Node** | The VM where you run Ansible commands |
| **Managed Node** | A VM that Ansible controls and configures |
| **SSH** | A secure way to log in to a Linux machine from the command line |
| **Ansible** | Software that automates tasks across many Linux servers at once |

---

## 2. Install VirtualBox on Windows

VirtualBox is free software made by Oracle. It lets your PC run virtual machines.

### Step 2.1 — Download VirtualBox

1. Open your web browser and go to: **https://www.virtualbox.org/wiki/Downloads**
2. Under **"VirtualBox platform packages"**, click **"Windows hosts"**
3. A file ending in `.exe` will download (example: `VirtualBox-7.x.x-Win.exe`)

### Step 2.2 — Install VirtualBox

1. Open your **Downloads** folder and double-click the `.exe` file you just downloaded
2. A security prompt may appear asking *"Do you want to allow this app to make changes to your device?"* — click **Yes**
3. The VirtualBox Setup Wizard opens. Click **Next** on the welcome screen
4. On the **Custom Setup** screen, leave all options at their defaults and click **Next**
5. A warning will appear saying *"Warning: Network Interfaces"* — this means your internet will briefly disconnect during install. Click **Yes** to continue
6. Click **Install**
7. Windows may ask for permission again — click **Yes**
8. When the install finishes, click **Finish**

> **How to verify it worked:** Press the Windows key, type `VirtualBox`, and open it. You should see the VirtualBox Manager window with an empty list of machines.

### Step 2.3 — Install the VirtualBox Extension Pack (Recommended)

1. On the same download page (**https://www.virtualbox.org/wiki/Downloads**), find **"VirtualBox Extension Pack"**
2. Click **"All supported platforms"** to download it
3. Double-click the downloaded `.vbox-extpack` file — VirtualBox will open and ask if you want to install it
4. Click **Install**, scroll to the bottom of the licence, click **I Agree**

---

## 3. Install Vagrant on Windows

Vagrant is a tool by HashiCorp that automates creating virtual machines. It talks to VirtualBox on your behalf.

### Step 3.1 — Download Vagrant

1. Go to: **https://developer.hashicorp.com/vagrant/downloads**
2. Under **Windows**, click **AMD64** to download the installer (a file ending in `.msi`)

### Step 3.2 — Install Vagrant

1. Open your Downloads folder and double-click the `.msi` file
2. Click **Next** on the welcome screen
3. Accept the licence agreement and click **Next**
4. Leave the install location at default and click **Install**
5. Click **Yes** if Windows asks for permission
6. When installation completes, click **Finish**
7. **Restart your computer** — this is required so Windows registers Vagrant in its PATH (explained below)

> **What is PATH?** PATH is a list of folders that Windows searches when you type a command. Restarting ensures the folder containing `vagrant.exe` is added to PATH so you can type `vagrant` from any folder.

### Step 3.3 — Verify Vagrant Is Installed

1. Press **Windows + R**, type `cmd`, and press **Enter** — this opens the Command Prompt
2. Type the following and press **Enter**:

```
vagrant --version
```

You should see something like:

```
Vagrant 2.x.x
```

If you see that, Vagrant is correctly installed.

---

## 4. Create Your Project Folder and Place the Vagrantfile

The Vagrantfile is the blueprint that tells Vagrant what machines to build. It must live in a dedicated folder on your computer.

### Step 4.1 — Create a Project Folder

You can put this folder anywhere. A simple location is your Desktop or Documents folder.

**Using File Explorer:**

1. Open File Explorer (Windows + E)
2. Navigate to a location you prefer (e.g., `C:\Users\YourName\Documents`)
3. Right-click in an empty area → **New** → **Folder**
4. Name the folder: `rh294-lab`

**Or using Command Prompt:**

```
mkdir C:\Users\%USERNAME%\Documents\rh294-lab
```

### Step 4.2 — Place the Vagrantfile in the Folder

1. Copy the `Vagrantfile` from the repository (or your source) into the `rh294-lab` folder you just created
2. Make sure the file is named exactly `Vagrantfile` — no `.txt` extension, no other suffix

> **Important:** Windows sometimes hides file extensions. To check, open the file in Notepad — if Notepad's title bar shows `Vagrantfile.txt`, rename it and remove the `.txt`.

Your folder should look like this:

```
rh294-lab/
└── Vagrantfile
```

### Step 4.3 — Open a Terminal in Your Project Folder

All Vagrant commands must be run from **inside the project folder** (`rh294-lab`).

1. Open File Explorer and navigate to the `rh294-lab` folder
2. Click in the address bar at the top (it currently shows the path)
3. Type `cmd` and press **Enter** — this opens a Command Prompt already inside that folder

You should see a prompt that ends with your folder name:

```
C:\Users\YourName\Documents\rh294-lab>
```

> Alternatively, you can open a Command Prompt anywhere and then navigate with `cd`:
> ```
> cd C:\Users\YourName\Documents\rh294-lab
> ```

---

## 5. Start the Lab Environment

### Step 5.1 — Run `vagrant up`

From inside the `rh294-lab` folder, type:

```
vagrant up
```

Press **Enter**.

**What this command does:**

`vagrant up` reads the `Vagrantfile` and builds all the virtual machines defined in it. It will:

- Download the AlmaLinux 9 base image from the internet (only once — subsequent runs reuse the cached copy)
- Create five virtual machines inside VirtualBox
- Configure IP addresses, hostnames, and SSH keys for each machine
- Install and configure Ansible on the control node

**What you will see:**

Vagrant prints progress messages for each machine, like:

```
Bringing machine 'control' up with 'virtualbox' provider...
==> control: Importing base box 'almalinux/9'...
==> control: Booting VM...
==> control: Running provisioner: shell...
```

> **This will take 10–20 minutes the first time** because it downloads the base image. Subsequent runs take 2–3 minutes.

When it finishes with no red error messages, all five VMs are running.

**How to verify VirtualBox shows your machines:**

Open VirtualBox Manager — you should now see five machines listed (control, node1, node2, node3, node4) all showing a green **Running** indicator.

---

## 6. Connect to the Control Node

### Step 6.1 — Run `vagrant ssh`

To log in to the control node (the machine where you will run all Ansible commands):

```
vagrant ssh control
```

**What this command does:**

`vagrant ssh` opens a secure shell (SSH) connection from your Windows PC into the specified VM. It automatically uses the SSH key that Vagrant set up during `vagrant up` — you do not need a password.

**What you will see:**

Your terminal prompt will change from your Windows prompt to a Linux prompt:

```
[vagrant@control ~]$
```

You are now inside the control node. Commands you type here run on the Linux VM, not on your Windows PC.

> **To leave the VM and return to Windows at any time:** type `exit` and press Enter.

---

## 7. Verify All Nodes Are Reachable

Once logged in to the control node, verify that it can communicate with all four managed nodes.

### Step 7.1 — Check the Inventory File

The inventory file tells Ansible which machines exist. View it with:

```bash
cat /etc/ansible/hosts
```

Or if the lab uses a local inventory:

```bash
cat ~/inventory
```

You should see entries for node1 through node4.

### Step 7.2 — Ping All Managed Nodes with Ansible

Run this command to test connectivity to every node at once:

```bash
ansible all -i ~/inventory -m ping
```

**What this command does, broken down:**

| Part | Meaning |
|---|---|
| `ansible` | Run the Ansible command-line tool |
| `all` | Target all hosts in the inventory |
| `-i ~/inventory` | Use the inventory file located at `~/inventory` |
| `-m ping` | Use the `ping` module (tests SSH + Python connectivity, not a network ping) |

**Expected output:**

```
node1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
node2 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
node3 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
node4 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

All four nodes showing `SUCCESS` and `"ping": "pong"` confirms the control node can reach every managed node over SSH.

> If any node shows `UNREACHABLE`, see the [Troubleshooting](#13-troubleshooting) section.

---

## 8. Verify `ansible-navigator` Works

`ansible-navigator` is a more powerful interface to Ansible that uses **execution environments** — containers that package Ansible with all its dependencies.

### Step 8.1 — Check ansible-navigator Is Installed

```bash
ansible-navigator --version
```

Expected output (version numbers may differ):

```
ansible-navigator 3.x.x
```

### Step 8.2 — Verify the Execution Environment Image

```bash
ansible-navigator images
```

**What this command does:**

Lists all execution environment (EE) container images available on the control node. You should see the RHEL 9 / EE-supported image listed in the output.

### Step 8.3 — Run a Simple Navigator Command

```bash
ansible-navigator run --mode stdout -i ~/inventory site.yml
```

Or to enter the interactive TUI (text user interface):

```bash
ansible-navigator
```

Press `0` to enter the Welcome screen, `:q` to quit.

**What the flags mean:**

| Flag | Meaning |
|---|---|
| `run` | Execute a playbook |
| `--mode stdout` | Print output directly to the terminal instead of the interactive TUI |
| `-i ~/inventory` | Path to the inventory file |

---

## 9. Run an Ansible Ad-Hoc Command

An **ad-hoc command** is a single one-liner Ansible command — useful for quick checks without writing a full playbook.

### Step 9.1 — Check Free Disk Space on All Nodes

```bash
ansible all -i ~/inventory -m command -a "df -h"
```

**Breakdown:**

| Part | Meaning |
|---|---|
| `ansible` | The Ansible CLI tool |
| `all` | Run on all hosts in the inventory |
| `-i ~/inventory` | Path to the inventory file |
| `-m command` | Use the `command` module (runs a shell command on remote hosts) |
| `-a "df -h"` | The argument to pass to the module — in this case, the `df -h` command, which shows disk usage in a human-readable format |

### Step 9.2 — Check Uptime on All Nodes

```bash
ansible all -i ~/inventory -m command -a "uptime"
```

### Step 9.3 — Install a Package on node1 Only

```bash
ansible node1 -i ~/inventory -m dnf -a "name=vim state=present" --become
```

**Breakdown of new parts:**

| Part | Meaning |
|---|---|
| `node1` | Only run on node1 (not all nodes) |
| `-m dnf` | Use the `dnf` module (manages packages on RHEL/AlmaLinux) |
| `-a "name=vim state=present"` | Install the package named `vim` if it's not already installed |
| `--become` | Run with elevated (root) privileges — required for installing packages |

---

## 10. Run a Simple Ansible Playbook

A **playbook** is a YAML file that describes a series of tasks for Ansible to perform. It is more powerful than an ad-hoc command because it can run many tasks in sequence and be re-used.

### Step 10.1 — Create a Simple Playbook

While logged in to the control node, create a file called `hello.yml`:

```bash
nano ~/hello.yml
```

Type or paste the following content exactly:

```yaml
---
- name: My first playbook
  hosts: all
  become: true

  tasks:
    - name: Ensure vim is installed
      ansible.builtin.dnf:
        name: vim
        state: present

    - name: Create a test file
      ansible.builtin.copy:
        content: "Hello from Ansible!\n"
        dest: /tmp/hello.txt
```

Save and exit: press **Ctrl + X**, then **Y**, then **Enter**.

### Step 10.2 — Run the Playbook

```bash
ansible-playbook -i ~/inventory ~/hello.yml
```

**Breakdown:**

| Part | Meaning |
|---|---|
| `ansible-playbook` | The command to run a playbook |
| `-i ~/inventory` | Path to the inventory file |
| `~/hello.yml` | Path to the playbook file you just created |

**Expected output:**

```
PLAY [My first playbook] *******************************************************

TASK [Gathering Facts] *********************************************************
ok: [node1]
ok: [node2]
ok: [node3]
ok: [node4]

TASK [Ensure vim is installed] *************************************************
ok: [node1]
ok: [node2]
ok: [node3]
ok: [node4]

TASK [Create a test file] ******************************************************
changed: [node1]
changed: [node2]
changed: [node3]
changed: [node4]

PLAY RECAP *********************************************************************
node1  : ok=3  changed=1  unreachable=0  failed=0
node2  : ok=3  changed=1  unreachable=0  failed=0
node3  : ok=3  changed=1  unreachable=0  failed=0
node4  : ok=3  changed=1  unreachable=0  failed=0
```

**What the PLAY RECAP means:**

| Status | Meaning |
|---|---|
| `ok` | Task ran and nothing needed to change (already in desired state) |
| `changed` | Task ran and made a change on the remote host |
| `unreachable` | Could not connect to the host |
| `failed` | Task ran but encountered an error |

A successful run has `unreachable=0` and `failed=0` for every host.

### Step 10.3 — Verify the Playbook Worked

Check that the test file was created on node1:

```bash
ansible node1 -i ~/inventory -m command -a "cat /tmp/hello.txt"
```

Expected output:

```
node1 | CHANGED | rc=0 >>
Hello from Ansible!
```

---

## 11. Stopping and Destroying the Lab

### `vagrant halt` — Shut Down the VMs (Keeping Them)

From your **Windows Command Prompt** inside the `rh294-lab` folder (type `exit` first if you are still in the SSH session):

```
vagrant halt
```

**What this does:** Gracefully shuts down all running VMs — like powering off a computer. The VMs still exist on disk and all your work is preserved. Run `vagrant up` again to start them back up.

To shut down a single machine:

```
vagrant halt control
```

### `vagrant destroy` — Delete the VMs Permanently

```
vagrant destroy
```

Vagrant will ask you to confirm for each machine:

```
    control: Are you sure you want to destroy the 'control' VM? [y/N]
```

Type `y` and press Enter for each one.

**What this does:** Completely deletes the virtual machines and all data inside them. The `Vagrantfile` itself is not deleted — you can always run `vagrant up` again to rebuild the entire lab from scratch.

To skip the confirmation prompts:

```
vagrant destroy -f
```

> **When should you use `halt` vs `destroy`?**
> - Use `halt` when you are done for the day and want to resume later
> - Use `destroy` when you want to reset the lab completely to a clean state

---

## 12. Quick Command Reference

### Vagrant Commands (run from inside `rh294-lab` on Windows)

| Command | What It Does |
|---|---|
| `vagrant up` | Build and start all VMs defined in the Vagrantfile |
| `vagrant up control` | Start only the control node |
| `vagrant ssh control` | SSH into the control node |
| `vagrant halt` | Gracefully shut down all VMs |
| `vagrant halt control` | Shut down only the control node |
| `vagrant destroy` | Delete all VMs permanently |
| `vagrant destroy -f` | Delete all VMs without asking for confirmation |
| `vagrant status` | Show the current state of all VMs |
| `vagrant reload` | Restart VMs and re-apply the Vagrantfile configuration |

### Ansible Commands (run from inside the control node)

| Command | What It Does |
|---|---|
| `ansible all -i ~/inventory -m ping` | Test connectivity to all managed nodes |
| `ansible all -i ~/inventory -m command -a "uptime"` | Run `uptime` on all nodes |
| `ansible node1 -i ~/inventory -m dnf -a "name=vim state=present" --become` | Install vim on node1 |
| `ansible-playbook -i ~/inventory playbook.yml` | Run a playbook |
| `ansible-navigator --version` | Check the ansible-navigator version |
| `ansible-navigator images` | List available execution environment images |

---

## 13. Troubleshooting

### Problem: `vagrant up` fails with "VT-x/AMD-V hardware acceleration is not available"

**Cause:** Virtualization is disabled in your computer's BIOS/UEFI.

**Fix:**
1. Restart your computer and enter BIOS setup (usually by pressing F2, F10, F12, or Delete during boot — the key varies by manufacturer)
2. Find the setting called **"Virtualization Technology"**, **"Intel VT-x"**, or **"AMD-V"**
3. Enable it and save

### Problem: `vagrant up` is very slow or seems stuck

**Explanation:** The first run downloads a 600MB+ base image. This is normal. Wait for it to complete. Future runs reuse the cached image.

### Problem: `ansible all -m ping` shows `UNREACHABLE`

**Steps to check:**
1. Verify all VMs are running: type `exit` to leave SSH, then run `vagrant status` on Windows
2. If any VM shows `poweroff`, run `vagrant up` again
3. Log back into the control node with `vagrant ssh control`
4. Try pinging a specific node: `ping 192.168.56.11`

### Problem: Command Prompt says `vagrant` is not recognized

**Cause:** Vagrant was not added to PATH, or the computer was not restarted after install.

**Fix:** Restart your computer and try again.

### Problem: `nano` is not available on the control node

Use `vi` instead:

```bash
vi ~/hello.yml
```

Press `i` to enter insert mode, type your content, then press `Esc`, type `:wq`, and press Enter to save and quit.

---

*End of guide. You now have a fully functional Ansible lab running on your Windows PC.*
