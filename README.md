# Fedora Fortress v45.0

Self-healing workstation hardening, network stealth, DNS filtering, bidirectional CAKE QoS, and automated BTRFS snapshot recovery for Fedora Linux.

## Key Capabilities
- **Safe Execution & Rollback:** Supports `DRY_RUN=true` preview mode, `flock` concurrency protection, `DNF5` offline transaction awareness, and pre-run `BTRFS` snapshots.
- **Network & DNS:** Routes DNS locally through `AdGuard Home`, enforces `nftables` LAN stealth and VoIP `DSCP EF` tagging, and pairs with `Zapret` and `Windscribe` workflows.
- **Call Quality & Speed:** Configures `TCP BBR`, kernel buffer tuning, and bidirectional `CAKE` smart queueing (`ifb0` + `tc`).
- **Host & App Isolation:** Hardens kernel sysctl parameters, `SELinux`, `USBGuard`, `AIDE` / `rkhunter` checks, rootless containers, `Distrobox`, and `Wayland` Flatpak overrides.


## Safe Preview
Always inspect behavior before applying changes on a system:

```bash
sudo DRY_RUN=true ./fortress
```


## Vision
Evolving this software architecture into a low-maintenance, plug-and-play appliance concept for homes, schools, small businesses, and traveling professionals seeking clean, protected connectivity without recurring subscription fees.


## Disclaimer
⚠️ This protocol enforces strict kernel, firewall, USB port, and network policies tailored for single-user Fedora workstations. Review the modules and test in a non-production environment or ensure BTRFS snapshots are active before running.
