# XREFS0 / MASA — VM Manager

![Version](https://img.shields.io/badge/version-v1.0-6f42c1?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Linux-1f6feb?style=flat-square)
![QEMU](https://img.shields.io/badge/QEMU-KVM-f97316?style=flat-square)
![Cloud--Init](https://img.shields.io/badge/Cloud--Init-ready-2ea043?style=flat-square)
![Shell](https://img.shields.io/badge/shell-Bash-4eaa25?style=flat-square&logo=gnubash&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-3fb950?style=flat-square)

> **Professional Virtual Machine Control Center** powered by QEMU, KVM, Cloud-Init on Linux.
> Create, start, stop, edit and resize virtual machines from one clean Bash menu.

An interactive Bash-based virtual machine manager for Linux. It creates and manages
QEMU/KVM VMs with Cloud-Init auto-provisioning, virtio networking, SSH port-forwarding,
disk resizing, and both GUI and headless modes.

---

## ![Features](https://img.shields.io/badge/FEATURES-6f42c1?style=for-the-badge)

- **Unified console** — manage every VM from a single interactive menu.
- **Create VMs** — provision from official Cloud images with Cloud-Init auto-config.
- **Start / Stop** — graceful shutdown, with forced termination as fallback.
- **VM information** — OS, hostname, user, password, ports, resources and file paths.
- **Edit configuration** — hostname, username, password, SSH port, GUI mode,
  port forwards, RAM, CPUs and disk size.
- **Delete VMs** — with a confirmation prompt.
- **Disk resizing** — safe resize with a warning before shrinking.
- **Performance metrics** — live CPU, memory and disk usage of a running VM.
- **Port forwarding** — SSH plus any additional `host:guest` port mappings.
- **Display modes** — graphical (GTK) or fully headless (`-nographic`).
- **virtio devices** — storage, networking, balloon and RNG for better performance.

---

## ![Supported Operating Systems](https://img.shields.io/badge/SUPPORTED_OPERATING_SYSTEMS-6f42c1?style=for-the-badge)

| Operating System | Codename |
|------------------|----------|
| Ubuntu 22.04 | Jammy |
| Ubuntu 24.04 | Noble |
| Debian 11 | Bullseye |
| Debian 12 | Bookworm |
| Fedora 40 | — |
| CentOS Stream 9 | — |
| AlmaLinux 9 | — |
| Rocky Linux 9 | — |

> The list lives in the `OS_OPTIONS` array at the bottom of `vm-manager.sh` — easy to extend.

---

## ![Requirements](https://img.shields.io/badge/REQUIREMENTS-6f42c1?style=for-the-badge)

- A Linux host with **KVM** enabled (`/dev/kvm`).
- The following commands available in `PATH`:

| Command | Package |
|---------|---------|
| `qemu-system-x86_64` | `qemu-system-x86` |
| `qemu-img` | `qemu-utils` |
| `cloud-localds` | `cloud-image-utils` |
| `wget` | `wget` |
| `openssl` | `openssl` |
| `ss` | `iproute2` |

### Install dependencies

```bash
# Ubuntu / Debian
sudo apt update
sudo apt install -y qemu-system-x86 qemu-utils cloud-image-utils wget openssl iproute2

# Fedora / RHEL family
sudo dnf install -y qemu-kvm qemu-img genisoimage wget openssl iproute
```

Optional (for GUI mode): a desktop session with GTK/QEMU display support.

---

## ![Installation](https://img.shields.io/badge/INSTALLATION-6f42c1?style=for-the-badge)

```bash
git clone https://github.com/<your-username>/qemu-vm-manager.git
cd qemu-vm-manager
chmod +x vm-manager.sh
./vm-manager.sh
```

---

## ![Usage](https://img.shields.io/badge/USAGE-6f42c1?style=for-the-badge)

Run the script and pick from the menu:

```bash
./vm-manager.sh
```

Main menu:

```
1) Create a new VM
2) Start a VM
3) Stop a VM
4) Show VM info
5) Edit VM configuration
6) Delete a VM
7) Resize VM disk
8) Show VM performance
0) Exit
```

VM configuration files and disk images are stored in `~/vms` by default.
Override the location with an environment variable:

```bash
VM_DIR=/data/vms ./vm-manager.sh
```

### Connecting to a running VM

Each VM prints its connection details on start:

```bash
ssh -p 2222 ubuntu@localhost
```

---

## ![How It Works](https://img.shields.io/badge/HOW_IT_WORKS-6f42c1?style=for-the-badge)

1. You select an OS from the built-in list (Cloud image URL, codename, defaults).
2. The script downloads the Cloud image and resizes the disk with `qemu-img`.
3. Cloud-Init `user-data` / `meta-data` are generated and packed into a seed ISO
   with `cloud-localds` (hostname, user, password, sudo, SSH).
4. The VM boots with QEMU/KVM using **virtio** drives and networking, user-mode
   networking with SSH/port forwarding, plus balloon and RNG devices.
5. A `<vm>.conf` file stores every setting so the VM can be managed later.

---

## ![Project Structure](https://img.shields.io/badge/PROJECT_STRUCTURE-6f42c1?style=for-the-badge)

```
.
├── vm-manager.sh   # the manager script
└── README.md       # this file
```

Each VM produces the following inside `$VM_DIR` (default `~/vms`):

```
<name>.conf          # saved VM configuration
<name>.img           # qcow2 disk image
<name>-seed.iso      # Cloud-Init seed image
```

---

## ![Security Notes](https://img.shields.io/badge/SECURITY_NOTES-6f42c1?style=for-the-badge)

- Passwords are hashed with `openssl passwd -6` for Cloud-Init user config.
- `chpasswd` is used to set the root/user password — change it after first login.
- Consider using SSH keys instead of passwords in production.

---

## ![Contributing](https://img.shields.io/badge/CONTRIBUTING-6f42c1?style=for-the-badge)

Issues and pull requests are welcome. Please keep the Bash style consistent with the
existing code and test changes before submitting.

---

## ![License](https://img.shields.io/badge/LICENSE-6f42c1?style=for-the-badge)

Released under the **MIT License**. See `LICENSE` for details.

---

## ![Credits](https://img.shields.io/badge/CREDITS-6f42c1?style=for-the-badge)

**Developed & Programmed by XREFS0 | MASA**

| Channel | Link |
|---------|------|
| Telegram | <https://t.me/MrMasaOfficial> |
| Telegram Channel | <https://t.me/XREFS0_CHANNEL> |
| Website | <http://xrefs0.com/> |
| YouTube | <https://www.youtube.com/@XREFS0> |
