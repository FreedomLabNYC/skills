---
name: peripheral-firmware-check
description: "Use when asked if a peripheral has a firmware update."
author: Freedom Lab NYC
version: 1.0.1
license: MIT
metadata:
  hermes:
    tags: [hardware, firmware, logitech, peripherals]
    related_skills: []
---

# Peripheral firmware update triage (Linux)

## When to Use

Asked whether a keyboard, mouse, dongle, or other USB/BT peripheral has a firmware update on this Linux host — or when a wireless-device fix implies checking firmware.

Answer "does my <device> have an update?" honestly: identify at USB-ID level first, then apply the vendor coverage table. Never answer from the product name alone — look-alike Logitech receivers have completely different update paths.

## Procedure

1. Identify the hardware from live USB state, not guesses:
   ```
   lsusb
   ls /dev/input/by-id/
   udevadm info -q property -n /dev/input/by-id/<node> | grep -E 'MODEL|PRODUCT'
   ```
   Generic 2.4G dongles (Microdia VID 0c45, Sonix) report strings like `2.4G Dongle` — the real device model is NOT derivable from the USB ID; ask the user.
2. For a definitive local check the tools are usually not installed (Arch/Omarchy):
   `sudo pacman -S --needed fwupd solaar && fwupdmgr refresh && fwupdmgr get-updates && solaar show`
   The agent terminal has no TTY for the sudo password and the user never pastes passwords in chat — hand the user this one-liner and interpret the output they return. Bonus: `fwupdmgr get-updates` also surfaces SSD/UEFI/etc. LVFS updates for the whole machine.
3. Apply the vendor table below; state clearly when Linux cannot flash the device and name the Windows-only tool (the user's Win11 VM with device passthrough can run vendor updaters when it matters).

## Vendor coverage table (verified 2026-11)

| Device class | Linux firmware path | Notes |
|---|---|---|
| Logitech **Unifying** (046d:c52b/c532) + devices behind it | fwupd/LVFS (`logitech_hidpp` plugin) | Only Unifying and Bolt families are on LVFS; Logitech has uploaded just ~8 firmware files there |
| Logitech **Bolt** receivers | fwupd/LVFS | same plugin |
| Logitech **Lightspeed** (e.g. G502 LIGHTSPEED 046d:c08d on receiver c539) | **None** — signed DFU, flashable only via G HUB on Windows/macOS | fwupd maintainers confirmed Lightspeed is unsupported. `solaar show` still reads the firmware version on Linux |
| AJAZZ / Microdia-based boards | Official WebHID driver https://ajazz.driveall.cn (works in Brave/Linux); Windows app at ajazz.net | generic 2.4G dongles: ask the user for the model |

## Pitfalls

- Don't promise or deny an update before the VID:PID is known — the verdict hinges on receiver family (Unifying/Bolt vs Lightspeed), which the marketing name doesn't tell you.
- "No LVFS entry" ≠ "no firmware exists"; it means the update must run in the vendor's Windows/macOS tool. Say it that way.
- A fwupd GitHub issue is a fine citation for "unsupported on Linux", but don't let a stale blog post override live `fwupdmgr get-updates` output from the actual machine.
