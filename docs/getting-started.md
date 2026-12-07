# Getting Started & Deployment Guide

This guide covers prerequisites, local building, and deployment of `alist-freebsd` on FreeBSD systems.

---

## 1. Prerequisites

To build `alist-freebsd` from source on a Linux build machine:
- **Go** (version 1.21 or higher recommended)
- **Clang** with FreeBSD cross-compilation target support
- **FreeBSD Sysroot** (automatically handled by CI or setup scripts)
- **Utilities**: `git`, `wget`, `bash`, `gawk`

---

## 2. Local Building

1. Clone the repository:
   ```bash
   git clone https://github.com/LoveDoLove/alist-freebsd.git
   cd alist-freebsd
   ```

2. Ensure you have the FreeBSD sysroot unpacked at `/opt/freebsd` (or adjust `build.sh` accordingly):
   ```bash
   wget -q https://download.freebsd.org/releases/amd64/15.1-RELEASE/base.txz
   sudo mkdir -p /opt/freebsd
   sudo tar -xf ./base.txz -C /opt/freebsd
   ```

3. Run the build script:
   ```bash
   bash build.sh
   ```

4. The resulting compiled `alist` binary will be located inside the `alist/` directory.

---

## 3. Deploying on FreeBSD

1. **Transfer Binary**: Copy the compiled `alist` binary to your FreeBSD server (e.g., via `scp` or `sftp`).
2. **Permissions**: Make the binary executable:
   ```bash
   chmod +x alist
   ```
3. **Run / Test**:
   ```bash
   ./alist server
   ```
4. **Service Configuration (rc.d / systemd equivalent)**:
   For production use on FreeBSD, create an `rc.d` service script in `/usr/local/etc/rc.d/alist`:
   ```sh
   #!/bin/sh
   # PROVIDE: alist
   # REQUIRE: NETWORKING
   # KEYWORD: shutdown

   . /etc/rc.subr

   name="alist"
   rcvar="alist_enable"

   load_rc_config $name

   : ${alist_enable:="NO"}
   : ${alist_dir:="/usr/local/alist"}
   : ${alist_user:="root"}

   command="/usr/sbin/daemon"
   command_args="-c -f ${alist_dir}/alist server --data ${alist_dir}/data"

   run_rc_command "$1"
   ```
   Enable and start the service:
   ```bash
   sysrc alist_enable="YES"
   service alist start
   ```
