# Fedora Fortress v45.0

Self-healing workstation hardening, network stealth, DNS filtering, bidirectional CAKE QoS, and automated BTRFS snapshot recovery for Fedora Linux.

## Key Capabilities
* **Safe Execution & Rollback:** Supports `DRY_RUN=true` preview mode, `flock` concurrency protection, `DNF5` offline transaction awareness, and pre-run `BTRFS` snapshots.
* **Network & DNS:** Routes DNS locally through `AdGuard Home`, enforces `nftables` LAN stealth and VoIP `DSCP EF` tagging, and pairs with `Zapret` and `Windscribe` workflows.
* **Call Quality & Speed:** Configures `TCP BBR`, kernel buffer tuning, and bidirectional `CAKE` smart queueing (`ifb0` + `tc`).
* **Host & App Isolation:** Hardens kernel sysctl parameters, `SELinux`, `USBGuard`, `AIDE` / `rkhunter` checks, rootless containers, `Distrobox`, and `Wayland` Flatpak overrides.

## Safe Preview
Always inspect behavior before applying changes on a system:

```bash
sudo DRY_RUN=true ./fortress



⚠️ Disclaimer
This protocol enforces strict kernel, firewall, USB port, and network policies tailored for single-user Fedora workstations. Review the modules and test in a non-production environment or ensure BTRFS snapshots are active before running.
EOF

cat << 'EOF' > ~/fortress-github/LICENSE
MIT License

Copyright (c) 2026 Fedora Fortress Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
EOF
