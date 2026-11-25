---
title: Driver Compatibility
aliases:
  - Wireless Driver Compatibility
  - Aircrack-ng Adapter Support
tags:
  - wireless
  - aircrack-ng
  - drivers
  - hardware
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Driver Compatibility

> [!info]+ Key idea
>
> Aircrack-ng depends on wireless drivers that expose monitor mode and, for some tests, frame injection. Chipset and driver support varies widely, so verifying capabilities with `iw` before a lab exercise prevents most failures.

## 1. Fundamentals

A wireless adapter does not expose raw 802.11 frames by default. Normal managed mode presents a network interface to the operating system and hides 802.11 details inside the driver. Monitor mode, described in [[Monitor-Mode]], exposes raw frames including management and control frames, which is what [[Airodump-ng]] needs.

Compatibility depends on three layers:

1. **Hardware**: the chipset must support monitor mode and, where required, injection.
2. **Driver**: the Linux driver must expose those capabilities through `cfg80211` and `mac80211`.
3. **Userspace tools**: the installed Aircrack-ng version must work with the kernel interfaces.

A failure at any layer blocks the workflow. The check sequence starts with hardware and driver, because no tool option can add a missing capability.

> [!warning]+ Authorized lab only
>
> Use only an adapter you own. Changing mode or injecting frames on an interface connected to a network you do not control may disrupt service and may be unlawful.

## 2. Identifying hardware and driver

```bash
# List USB devices, useful for USB adapters
lsusb

# List PCI devices
lspci -nn

# Show the driver bound to an interface
ethtool -i wlan0

# Show interface and PHY details
iw dev
iw phy phy0 info
```

Expected output from `ethtool -i` includes `driver` and `version`. The PHY information from `iw phy` includes supported bands, interface modes, and capabilities. Look for `monitor` in the supported interface modes section.

Additional checks:

```bash
# Kernel messages for driver loading
dmesg | grep -i -E 'wlan|firmware|ath|rtl|iwl'

# Loaded modules
lsmod | grep -i -E 'ath|rtl|iwl|mac80211'
```

Missing firmware often appears as `Direct firmware load failed` in `dmesg`. Install the distribution's firmware package, for example `linux-firmware` on Debian-based systems, then reload the module or reboot.

## 3. Capability verification

The definitive test is attempting monitor mode and checking the result, as described in [[Monitor-Mode-Problems]]:

```bash
sudo ip link set wlan0 down
sudo iw dev wlan0 set type monitor
sudo ip link set wlan0 up
iw dev wlan0 info
```

If the last command shows `type monitor`, the driver supports the required mode. If it returns `Operation not supported`, the driver or hardware does not expose monitor mode.

For injection, the suite provides a test:

```bash
# Confirm card is in monitor mode first, then test injection
sudo aireplay-ng --test wlan0
```

A positive result reports that injection works. A failure can mean the driver lacks injection support, the regulatory domain blocks the chosen channel, or the adapter is not actually in monitor mode. Always run this against your own lab environment and only on channels permitted in your region.

## 4. Chipset families and practical notes

Common families encountered in labs include Atheros (`ath9k`, `ath10k`), Realtek (`rtl8812au`, `rtl8188eus`), Intel (`iwlwifi`), and MediaTek (`mt76`). General observations:

- Atheros `ath9k` adapters are widely used in teaching labs because monitor and injection support is mature.
- Some Realtek chipsets require out-of-tree drivers whose quality varies; kernel mainline support has improved but is not universal.
- Intel adapters often support monitor mode but may have limited injection support depending on firmware and kernel version.
- Newer Wi-Fi 6 and 6E chipsets may have incomplete support in older kernels.

Treat this as orientation, not a compatibility guarantee. Verify the exact adapter with the commands above and consult the Aircrack-ng hardware compatibility pages for the installed version.

## 5. Virtual machines and USB passthrough

USB adapters passed through to a virtual machine generally work better than virtualised wireless interfaces. AVMware or VirtualBox virtual NIC usually does not support monitor mode because it presents an Ethernet-like interface to the guest.

Checklist for a lab VM:

1. Connect a physical USB wireless adapter dedicated to the lab.
2. Pass the USB device through to the VM before booting if the hypervisor requires it.
3. Confirm the device appears with `lsusb` inside the guest.
4. Confirm the driver loaded with `dmesg` and `lsmod`.
5. Verify monitor mode with `iw dev`.

If the host claims the device, the guest will not see it even if it appears in the hypervisor's device list. Disconnect it from the host where possible.

## 6. Regulatory domain and channel support

The regulatory domain, described in [[2.4-GHz-Linux]] and [[5-GHz-Linux]], determines which channels and transmit powers are permitted. A mismatch can make an adapter appear broken when it is simply following the rules.

```bash
sudo iw reg get
sudo iw reg set US    # example only; use your country code
```

Setting a regulatory domain affects permitted channels globally on the system. Use the correct code for your location and follow local regulations. In a teaching lab, choose channels in the common 2.4 GHz range and keep transmit power low.

## 7. Troubleshooting table

| Symptom | Likely cause | Correction |
|---|---|---|
| Adapter not listed by `iw dev` | Driver missing or USB passthrough failed | Check `lsusb`, `dmesg`, hypervisor settings |
| `Operation not supported` on mode change | Driver lacks monitor support | Use a compatible adapter |
| Firmware load failure in `dmesg` | Missing firmware package | Install distro firmware package and reload |
| Monitor mode drops after a few seconds | Network manager overriding the interface | Stop or configure the manager in the lab |
| Injection test fails | No injection support or wrong channel | Verify driver and channel; see [[Monitor-Mode-Problems]] |
| Works on 2.4 GHz but not 5 GHz | Driver or regulatory limitation | Check `iw phy` bands and regulatory domain |

## 8. Defensive viewpoint

Understanding adapter compatibility helps defenders too. Wireless monitoring used for defence requires the same capabilities. A security operations team deploying sensors should validate chipsets, drivers, and firmware before procurement, and should maintain a tested hardware list. An attacker's need for a compatible adapter is also a limitation: not every device can perform monitor-mode capture, which reduces the threat from opportunistic observers.

## 9. Summary

Driver compatibility is a prerequisite for Aircrack-ng work. Identify the chipset and driver, confirm monitor mode with `iw`, test injection only in an owned lab, and account for virtualisation and regulatory constraints. When in doubt, verify capabilities directly rather than relying on model names or forum reports.

## Knowledge check

1. Which commands identify the chipset and bound driver?
2. How do you verify monitor mode programmatically?
3. Why do virtualised wireless NICs usually fail for capture work?

## Related notes

- [[Monitor-Mode]]
- [[Monitor-Mode-Problems]]
- [[Wireless-Interface-Inspection]]
- [[Airmon-ng]]
- [[Troubleshooting-Aircrack]]
- [[Capture-Quality]]

## References

- [Linux kernel cfg80211 documentation](https://www.kernel.org/doc/html/latest/networking/cfg80211.html) — Linux Kernel Organization, current. Accessed 2026-11-25.
- [Aircrack-ng: Compatible Cards](https://www.aircrack-ng.org/doku.php?id=compatible_cards) — Aircrack-ng project, current. Accessed 2026-11-25.
- [`iw(8)` man page](https://man7.org/linux/man-pages/man8/iw.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [`ethtool(8)` man page](https://man7.org/linux/man-pages/man8/ethtool.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Kali Linux Wireless documentation](https://www.kali.org/docs/wireless/) — Offensive Security, current. Accessed 2026-11-25.
