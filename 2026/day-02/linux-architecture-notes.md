# Day 02 – Linux Architecture, Processes & systemd

## 1. Linux Core Components & Boot Flow
* **Linux:** Open-source, multi-user, high-security OS (Ubuntu, Kali, Fedora) used in DevOps and cloud.
* **ASK Structure (Application – Shell – Kernel):**
  * **Terminal & Shell:** Terminal is the app where the **Bash** shell runs. Commands are written in CLI, and the Shell coordinates with the Kernel.
  * **Kernel:** The heart of Linux (written in **C**) that converts shell commands into binary and manages hardware.
* **Boot Flow:** `BIOS` (firmware) -> `Bootloader` (loads kernel) -> `Kernel` -> **`systemd` (PID 1)**.
* **systemd (PID 1):** First process started by the kernel; manages all background services and processes.
* **Core Rules:** Everything in Linux starts from root (`/`). Everything is a file, directory, or process.

## 2. Processes & Process States
Processes are created by the kernel (`fork()` / `exec()`) with a unique **PID**:
* **Running (`R`):** Actively running on CPU or ready in queue.
* **Sleeping (`S` / `D`):** Waiting for user input, event, or disk/network I/O.
* **Stopped (`T`):** Paused/suspended (e.g., via `Ctrl + Z`).
* **Zombie (`Z`):** Finished execution, waiting for parent process to read exit status.

## 3. 5 Daily Use Linux Commands
1. **`cat /etc/os-release`** – Check OS flavour and version.
2. **`ls` / `cd` / `pwd`** – Navigate directories from `/` and list files.
3. **`ps aux` & `top`** – View running processes, PIDs, and live CPU/RAM usage.
4. **`systemctl status <service>`** – Check, start, or restart `systemd` services.
5. **`head` / `tail` / `vim`** – Inspect top/bottom lines of files and edit them.
