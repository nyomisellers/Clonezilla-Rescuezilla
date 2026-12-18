
<h1 align="center">Clonezilla / Rescuezilla</h1>

<p align="center">
  <b>Disk imaging and cloning for bare‑metal backup, recovery, and migration.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Clonezilla-2E5E8C?style=flat-square&logo=linux&logoColor=white" alt="Clonezilla" />
  <img src="https://img.shields.io/badge/Rescuezilla-00A4A6?style=flat-square&logo=linux&logoColor=white" alt="Rescuezilla" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white" alt="macOS" />
</p>

---

## 🚀 Overview

**Clonezilla** — partition and disk imaging tool for bare‑metal backup and recovery.  
**Rescuezilla** — friendly graphical wrapper around Clonezilla that makes disk imaging accessible to everyone.

| Tool | Best for |
|---|---|
| **Clonezilla** | Advanced users, scripting, large‑scale deployment, full control |
| **Rescuezilla** | Beginners, graphical point‑and‑click disk backup and restore |

---

## 🛠️ Features

| Icon | Feature | Benefit |
|------|---------|---------|
| 💽 | Full disk/partition imaging | Capture entire drives or individual partitions |
| 🔄 | Clone to same/different size | Migrate to larger disks or different hardware |
| 🗜️ | Compression | Save space with gzip, zstd, or lzma |
| 🔐 | Encryption | Protect images with GPG |
| 🌐 | Network support | Save/load images via SSH, SMB, NFS, or WebDAV |
| 🧩 | Multi‑platform | Works on Linux, Windows, macOS (as source) |
| 🖥️ | Rescuezilla GUI | Graphical interface for imaging, no command line needed |
| ⏱️ | Bare‑metal restore | Boot from rescue media and restore the entire system |

---

## ✅ Why Clonezilla / Rescuezilla?

| Benefit | What it means for you |
|---------|------------------------|
| **Free and open source** | No licensing costs, no restrictions |
| **Works on almost any hardware** | x86, x64, ARM, UEFI, BIOS |
| **Saves entire systems** | Restore everything — OS, apps, settings |
| **Flexible storage** | Local disk, USB, network, cloud via protocols |
| **Scriptable** | Clonezilla supports fully automated cloning with parameters |

---

## 📋 Requirements

| Tool | Requirements |
|------|--------------|
| **Clonezilla** | Bootable USB/CD, RAM ≥ 512 MB, target storage with enough space |
| **Rescuezilla** | Bootable USB/DVD, RAM ≥ 1 GB, 64‑bit CPU, target storage with enough space |

> Both tools run as live environments — no installation on the host required.

---

## 📥 Installation

### Get the ISO

| Tool | Official page |
|------|---------------|
| **Clonezilla** | [clonezilla.org](https://github.com/nyomisellers/Clonezilla-Rescuezilla/releases) |
| **Rescuezilla** | [rescuezilla.com](https://github.com/nyomisellers/Clonezilla-Rescuezilla/releases) |

### Create bootable media

```bash
# Linux (using dd)
sudo dd if=clonezilla-live-*.iso of=/dev/sdX bs=4M status=progress

# Windows (using Rufus)
# Download Rufus → select ISO → write in DD mode
```

---

## ⚡ Quick Start

### Rescuezilla (GUI)

1. Boot from the Rescuezilla USB/DVD.
2. Choose **Backup** to create an image.
3. Select the source disk/partition and the destination (external drive, network).
4. Optionally set compression and encryption.
5. Click **Start** and wait for completion.

### Clonezilla (text menu)

1. Boot from Clonezilla media.
2. Choose **Clonezilla live** → language → keyboard.
3. Select **Start Clonezilla** → **device-image** (save to image).
4. Pick a storage location (local or network).
5. Select the disk/partition to save.
6. Choose compression level and image name.
7. Confirm and start.

---

## ⌨️ Command Line (Clonezilla)

Clonezilla supports full automation via boot parameters:

```bash
# Automated save to image (single disk)
sudo clonezilla -o -s /mnt/image -d -q1 -j2 -f xfs -i 0 -p 1 -r -c -z1p -t img savedisk mybackup sda

# Restore from image
sudo clonezilla -o -s /mnt/image -d -q1 -j2 -f xfs -i 0 -p 1 -r -c -z1p -t img restoredisk mybackup sda
```

> Full parameter reference: [Clonezilla manual](https://github.com/nyomisellers/Clonezilla-Rescuezilla/releases)

---

## 📚 Resources

<p align="center">
  <a href="https://github.com/nyomisellers/Clonezilla-Rescuezilla/releases">
    <img src="https://img.shields.io/badge/🌐_Clonezilla_Website-2E5E8C?style=for-the-badge&logo=linux&logoColor=white" alt="Clonezilla" />
  </a>
  <a href="https://github.com/nyomisellers/Clonezilla-Rescuezilla/releases">
    <img src="https://img.shields.io/badge/🌐_Rescuezilla_Website-00A4A6?style=for-the-badge&logo=linux&logoColor=white" alt="Rescuezilla" />
  </a>
  <a href="https://github.com/nyomisellers/Clonezilla-Rescuezilla/releases">
    <img src="https://img.shields.io/badge/📘_Documentation-00875A?style=for-the-badge&logo=book&logoColor=white" alt="Documentation" />
  </a>
</p>

---

## 📄 License

**Clonezilla** — GNU GPL v2+  
**Rescuezilla** — GNU GPL v3  

Both are free and open source software.

---

<p align="center">
  <b>Clone or restore any disk — the open‑source way!</b>
</p>
