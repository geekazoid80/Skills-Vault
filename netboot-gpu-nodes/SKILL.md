---
name: netboot-gpu-nodes
description: "Use when PXE netbooting PCs (PXE-E53, iPXE, autoexec.ipxe not found, diskless), when a GPU in an older board fails with \"BAR0 is 0M\" or \"can't assign; no space\" and there is no Above 4G Decoding option (DSDT override, pci=realloc, pci=nocrs), when a Dell OptiPlex 9020 restarts after poweroff or will not wake on LAN, or when reading or setting Dell BIOS options from Linux (cctk). Not for hypervisor guests or PXE installers of desktop Windows."
metadata:
  version: 1.1.0
---

# Netbooted GPU nodes on older PCs

> **Skill marker**: when applying this skill, begin your reply with `[skill: netboot-gpu-nodes]` on its own line.

## Overview

Lessons from bringing up five Dell OptiPlex 9020 SFF (Haswell) as netbooted GPU nodes, December 2026. Each item says
how far it was proven. An estate's own addresses, per-host files and state belong in its runbook, not here.

## PXE

- A boot server that hands files to UEFI and iPXE only answers a legacy-mode client with **PXE-E53**. Set the PC to
  UEFI (Secure Boot was off here; on was not tried).
- iPXE's `autoexec.ipxe not found`, with an ipxe.org help link, is harmless.
- Size the DHCP range to the hosts plus spare. With an exact-size range, one stale lease (a test VM) leaves the last
  PC with "no address available".
- A shared read-only image with a RAM overlay works for identical PCs. Anything installed at run time is lost at
  restart.
- Check the hardware clock. These PCs came up at about the BIOS build date; serve NTP on the boot network.

## Changing a shared image

**Never edit a tree that hosts are running from.** An edit under a live NFS root broke SSH on all five PCs until a
power-button restart. Use two copies:

1. Copy the live tree to a new name and change the copy only.
2. Export it beside the old one (`/etc/exports`, then `exportfs -ra`).
3. Back up the iPXE script, then point `nfsroot=` at the copy.
4. Restart one host. Before the next, check a new boot id, the new `nfsroot=` in `/proc/cmdline`, no failed units and
   the service answering. Allow for slow first loads.
5. To go back, restore the iPXE script and restart those hosts. Keep the old tree until the new one has proved itself.

After a teardown of the NFS server, watch the log rate: `nfsdcld` kept running and looped on
`pipe read failed: Broken pipe` (70 million lines). A drop-in with `PartOf=nfs-server.service` stopped it.

## Large-BAR GPU, no Above 4G option

**Symptom:** the driver reports `BAR0 is 0M`; dmesg shows `BAR 1 [size ...] can't assign; no space`. The firmware's
host bridge declares only a window below 4 GB (seen with an NVIDIA A2, 16 GB BAR).

| Tried | Result on the 9020 |
|---|---|
| Newer BIOS, legacy option ROMs off, `pci=realloc` alone | No change |
| `pci=nocrs` | **Do not use.** Broke the onboard e1000e NIC ("unable to allocate memory for the transmit descriptor ring"), fatal on a netbooted host |
| DSDT override adding a 64-bit window, plus `pci=realloc` | Works (two PCs, survives restart, ran models under load) |

The fix:

1. Dump the PC's own DSDT and disassemble it (`iasl -d`).
2. Add a 64-bit **prefetchable** `QWordMemory` window to `\_SB.PCI0._CRS`, starting at the top of upper usable DRAM
   (TOUUD). Method and code: <https://github.com/nusub/tesla-p40-no-above-4g> (`docs/writeup-en.md`).
3. Raise the OEM Revision in `DefinitionBlock`, or the kernel ignores the override. It needs
   `CONFIG_ACPI_TABLE_UPGRADE` ([kernel docs](https://docs.kernel.org/admin-guide/acpi/initrd_table_override.html)).
4. Put it at `kernel/firmware/acpi/dsdt.aml` in an **uncompressed** `newc` cpio, prepended to the normal initrd.

- A table is **per PC and per BIOS version**. Netboot: build one initrd per host and pick it by MAC. Rebuild them
  after every initrd change, and redo the table after a BIOS update.
- The disassembly may not recompile as it is. With iasl 20250404 we removed no-op `Zero` padding lines and declared
  `MDBG` as a one-argument method.

## Dell OptiPlex 9020 wake-on-LAN

| BIOS Deep Sleep | Behaviour |
|---|---|
| Enabled | NIC loses power when off (no link), so it cannot wake |
| Disabled | The PC restarts by itself seconds after poweroff |

The restart is Haswell USB 3 (xHCI) spurious wake (Launchpad bug 1236420; the upstream quirk is limited to HP).
**Fix:** with Deep Sleep disabled, unbind `xhci_hcd` just before poweroff, for example from a script in
`/usr/lib/systemd/system-shutdown/`.

- Proven by hand on one PC with BIOS WoL `LanWithPxeBoot`: stayed off 150 s, woke on a magic packet.
- Later proven on five PCs: powered off, stayed off, woke from the boot server.
- **Not proven:** WoL `LanOnly`.

Testing rules:

- A wake test is valid only when the PC is confirmed **off** (for a netbooted PC, no DHCP requests) before the magic
  packet is sent. A PC that restarted itself looks like a successful wake.
- `systemctl poweroff` over ssh can return non-zero as the connection closes. Do not read that as failure.

## BIOS from Linux

- Dell Command | Configure (`/opt/dell/dcc/cctk`, with `srvadmin-hapi`) reads and sets BIOS options. The Ubuntu
  package 5.1.0 worked on Debian 13 and the 9020, installed into the RAM overlay.
- It does not flash firmware, and the 9020 gave no ESRT / fwupd route.
- **Did not work:** flashing over the network with WinPE through iPXE `wimboot` plus Dell `Flash64W.exe` (the
  program failed with a side-by-side configuration error, 14001). What worked was F12 "BIOS Flash Update" from a FAT
  partition on the PC's own disk, with a keyboard at each PC.

## Red flags

- About to add `pci=nocrs` to a netbooted host.
- One DSDT table reused across different PCs or BIOS versions.
- Calling wake-on-LAN working without having seen the PC stay off.
- Wiping a node's old disk because it netboots. It may still hold data; ask first.

## Bottom line

UEFI boot; fix a missing large-BAR window with a per-PC DSDT override, never `pci=nocrs`; on the 9020 disable Deep
Sleep and unbind xHCI before poweroff; confirm a PC is off before testing wake.
