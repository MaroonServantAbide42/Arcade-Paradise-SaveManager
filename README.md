# Arcade‑Paradise SaveManager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0369a1?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-e11d48?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-16a34a?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-2563eb?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-b45309?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

Arcade‑Paradise SaveManager is a cross‑platform, command‑line utility that streamlines the backup, restoration, and synchronization of save files for classic arcade games. Designed for hobbyists, preservationists, and developers working with emulator setups, the tool provides a reliable, automated workflow that guarantees data integrity while keeping your archives organized and accessible.

---

## Overview

Arcade‑Paradise SaveManager was born from the need to manage an ever‑growing collection of game states across multiple emulators (MAME, FinalBurn Neo, RetroArch, and more). While many users manually copy and paste files, the process is error‑prone, time‑consuming, and difficult to audit. SaveManager eliminates these pain points by:

- **Centralizing** all save files into a single, version‑controlled directory structure.
- **Automating** backup creation before each emulator session.
- **Synchronizing** state across local and remote repositories (Git, rsync, FTP, SFTP, cloud providers).
- **Ensuring** data consistency with cryptographic checksums and integrity validation.
- **Providing** an intuitive CLI with clear, contextual help.

Whether you’re a veteran preservationist maintaining a museum‑quality archive or a casual emulator user looking to avoid losing progress, SaveManager gives you the tools you need to keep your game states safe and reproducible.

---

## Key Features

- **Universal Emulator Support**
 Detects and handles save files for MAME, FinalBurn Neo, RetroArch, and other popular emulators with minimal configuration.

- **Automated Backup & Restore**
 Creates timestamped backups before launching an emulator and restores the most recent state when requested.

- **Version Control Integration**
 Optional Git hooks allow every backup to be committed automatically, enabling rollback and history tracking.

- **Multi‑Platform Compatibility**
 Works flawlessly on Windows (10/11), macOS (Catalina+), and Linux (Ubuntu/Debian/Fedora).
 Requires Python 3.9+ and a handful of lightweight dependencies.

- **Checksum Validation**
 Calculates SHA‑256 hashes for each backup to detect corruption or accidental modifications.

- **Configurable Synchronization**
 Supports rsync, FTP, SFTP, and cloud storage (AWS S3, Google Cloud Storage, Azure Blob) via a single configuration file.

- **Dry‑Run & Verbose Modes**
 Safely test operations with `--dry-run` and get detailed logs with `--verbose`.

- **Extensible Architecture**
 Plug‑in system lets you add new emulator handlers or storage backends without touching core code.

- **Cross‑Platform GUI (Beta)**
 A lightweight Tkinter interface is available for users who prefer a graphical workflow.

---

## Configuration

SaveManager reads a single YAML configuration file located at `$HOME/.arcadeparadise.yml` (or `C:\Users\<User>\.arcadeparadise.yml` on Windows). The file contains four main sections:

```yaml
# ~/.arcadeparadise.yml

emulators:
 mame:
    executable: /usr/bin/mame
    save_dir: /home/user/mame/saves
 fne:
    executable: /usr/bin/fne
    save_dir: /home/user/fne/saves
 retroarch:
    executable: /usr/bin/retroarch
    config_path: /home/user/.config/retroarch/retroarch.cfg
    save_dir: /home/user/.config/retroarch/utility

storage:
 local:
    path: /home/user/arcade-saves
 remote:
    type: sftp
    host: example.com
    port: 22
    user: username
    key_path: /home/user/.ssh/id_rsa
    remote_path: /home/username/arcade-saves

backup:
 retention_days: 30
 compression: true
 encryption:
    enabled: false
    passphrase: ""

logging:
 level: INFO
 output: /home/user/arcade-saves/logs/manager.log
```

### Section Breakdown

| Section | Purpose | Key Options |
|---------|---------|-------------|
| `emulators` | Maps each supported emulator to its executable path and save directory. | `executable`, `save_dir`, `config_path` (optional) |
| `storage` | Defines local and optional remote backup destinations. | `type` (`local`, `rsync`, `ftp`, `sftp`, `s3`, `gcs`, `azure`), connection details |
| `backup` | Controls how backups are stored and maintained. | `retention_days`, `compression` (`true/false`), `encryption` (`enabled`, `passphrase`) |
| `logging` | Sets log verbosity and file location. | `level` (`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`), `output` |

> **Tip** – Use `arcadeparadise configure` to launch an interactive wizard that populates the YAML file automatically.

---

## Usage

SaveManager is intentionally simple to use. All actions are performed via the `arcadeparadise` command with sub‑commands that mirror common workflow steps.

### 1. Install

```bash
# Using pip
pip install --user arcadeparadise-save-manager

# Or via the bundled installer
./install.sh
```

### 2. Initialise Repository

```bash
arcadeparadise init
```

This creates the default configuration file and the root storage directory if it does not exist. It also verifies that the emulator executables are reachable.

### 3. Backup Current State

```bash
arcadeparadise backup --emulator mame
```

- **What it does:**
 1. Detects all `.sav` files in the configured MAME save directory.
 2. Creates a timestamped archive (`mame_20241015_1530.zip`).
 3. Stores the archive in the local storage path.
 4. If a remote destination is configured, pushes the archive via the chosen protocol.

### 4. Restore Most Recent Backup

```bash
arcadeparadise restore --emulator mame
```

- **What it does:**
 1. Locates the latest archive for the requested emulator.
 2. Extracts the contents into the emulator’s save directory.
 3. Overwrites existing files if necessary.

### 5. Launch Emulator with Automatic Backup

```bash
arcadeparadise launch --emulator mame --rom /path/to/your/arcade/rom.zip
```

- **What it does:**
 1. Performs a backup as in step 3.
 2. Starts the emulator with the specified ROM.
 3. After the emulator exits, optionally prompts to create a new backup.

### 6. Synchronise with Remote Storage

```bash
arcadeparadise sync
```

- **What it does:**
 1. Pulls any new archives from the remote destination to the local storage.
 2. Pushes any new local archives to the remote destination.
 3. Resolves conflicts based on timestamps.

### 7. List Backups

```bash
arcadeparadise list --emulator mame
```

Displays a table of all backups with size, creation date, and checksum.

### 8. Verify Integrity

```bash
arcadeparadise verify
```

Runs checksum validation on all stored archives. Reports any mismatches.

### 9. Clean Old Backups

```bash
arcadeparadise prune
```

Removes backups older than the `retention_days` setting. Use `--dry-run` to preview deletions.

---

## Troubleshooting

| Symptom | Likely Cause | Remedy |
|---------|--------------|--------|
| `arcadeparadise: command not found` | Python path not in `$PATH`. | Add `~/.local/bin` (Linux/macOS) or `%APPDATA%\Python\Python39\Scripts` (Windows) to your environment variable. |
| Backup fails with “Permission denied” | Insufficient write rights to storage directory. | Ensure the user running the command owns the directory or run with `sudo` on Linux. |
| Remote sync errors “Connection timed out” | Network firewall blocking port. | Verify firewall rules, check SSH key authentication, or use an alternative protocol. |
| Checksum mismatch after restore | Archive corrupted during transfer. | Re‑run `arcadeparadise verify`, then re‑download the affected archive from remote storage. |
| Emulator does not start after restore | Incorrect path in config or missing ROM file. | Verify the `executable` path and ensure the ROM exists. |
| Log file not created | Logging directory missing. | Create the directory specified in `logging.output` or adjust the path. |

**Common Commands for Diagnosis**

```bash
# Check configuration validity
arcadeparadise check-config

# Show detailed debug log
arcadeparadise --verbose backup --emulator mame

# Inspect stored archives
arcadeparadise inspect /home/user/arcade-saves/mame_20241015_1530.zip
```

---
