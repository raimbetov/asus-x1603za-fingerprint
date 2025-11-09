# ELAN Fingerprint Sensor Support for ASUS Vivobook X1603ZA

## Overview

This document describes how to enable fingerprint sensor support for the **ASUS Vivobook X1603ZA** laptop running Ubuntu 24.04 (and derivatives). The laptop has an **ELAN eFSA80SC** fingerprint sensor integrated into the touchpad, which is not detected by default.

**Date:** November 3, 2025  
**Hardware:** ASUS Vivobook_ASUSLaptop X1603ZA_X1603ZA  
**Sensor:** ELAN7001 (ACPI) / 04F3:3212 (HID) - eFSA80SC

---

## Problem

The ASUS Vivobook X1603ZA has a fingerprint sensor that:
- Works perfectly in Windows
- Is **not detected** in Linux by default
- Shows up as `spi-ELAN7001:00` on the SPI bus
- Has HID device `04F3:3212`

Running `fprintd-list` shows: **"No devices available"**

---

## Root Cause

Ubuntu's libfprint (version 1.94.7) includes the `elanspi` driver for ELAN SPI-based fingerprint sensors, but the specific device ID combination `ELAN7001 + 04F3:3212` is **not in the supported devices list**.

The elanspi driver in `libfprint/drivers/elanspi.h` has a table of supported device IDs, and our combination is missing.

---

## Solution

Add the device ID `0x3212` to the elanspi driver's supported devices table.

### The Change

**File:** `libfprint/drivers/elanspi.h`  
**Line:** ~352 (in the `elanspi_id_table` array)

**Add this line:**
```c
{.udev_types = ELANSPI_UDEV_TYPES, .spi_acpi_id = "ELAN7001", .hid_id = {.vid = ELANSPI_TP_VID, .pid = 0x3212}, .driver_data = ELANSPI_180_ROTATE},
```

**Location:** Add it just before the terminating `{.udev_types = 0}` entry.

See `add-device-0x3212.patch` for the exact patch.

---

## Installation Methods

### Method 1: Install Pre-built Patched Packages (Quickest)

The patched `.deb` packages are included in this directory:

1. Install the patched packages:
   ```bash
   sudo dpkg -i libfprint-2-2_1.94.7+tod1-0ubuntu4_amd64.deb \
                libfprint-2-tod1_1.94.7+tod1-0ubuntu4_amd64.deb
   ```

2. Restart fprintd:
   ```bash
   systemctl restart fprintd
   ```

3. Verify detection:
   ```bash
   fprintd-list $USER
   ```

   Should show: `ElanTech Embedded Fingerprint Sensor`

4. Enroll fingerprint:
   ```bash
   fprintd-enroll $USER
   ```

**Important:** These packages will be replaced if you run `apt upgrade`. To preserve them:
- Save the `.deb` files somewhere safe
- After system updates, reinstall if needed
- Or mark packages on hold: `sudo apt-mark hold libfprint-2-2 libfprint-2-tod1`

---

### Method 2: Build from Source

If you need to rebuild (e.g., after Ubuntu updates libfprint):

1. Enable source repositories:
   ```bash
   echo "deb-src http://archive.ubuntu.com/ubuntu/ noble main restricted universe" | \
     sudo tee -a /etc/apt/sources.list
   sudo apt update
   ```

2. Download and extract source:
   ```bash
   cd /tmp
   apt source libfprint-2-2
   cd libfprint-1.94.7+tod1
   ```

3. Apply the patch:
   ```bash
   patch -p0 < /path/to/add-device-0x3212.patch
   ```
   
   Or manually edit `libfprint/drivers/elanspi.h` and add the device line.

4. Install build dependencies:
   ```bash
   sudo apt build-dep -y libfprint-2-2
   ```

5. Build the package:
   ```bash
   dpkg-buildpackage -b -uc -us
   ```

6. Install the built packages:
   ```bash
   cd /tmp
   sudo dpkg -i libfprint-2-2_*.deb libfprint-2-tod1_*.deb
   ```

7. Restart and test:
   ```bash
   systemctl restart fprintd
   fprintd-list $USER
   ```

---

## Testing Results

### ✅ What Works

- **Hardware detection:** Sensor is detected and shows up in fprintd
- **Enrollment:** Fingerprints can be enrolled successfully
- **Sensor communication:** The prototype driver confirms hardware is fully functional
- **System integration:** Sensor appears in system settings

### ⚠️ Known Limitations

**Fingerprint matching is unreliable.** The sensor is very small (80x80 pixels), and libfprint's matching algorithm struggles with such small images. This is a known limitation documented in the elanspi driver.

**Symptoms:**
- Enrollment works perfectly (7/7 stages pass)
- Verification often returns "verify-no-match"
- Authentication may work sometimes but not consistently

**Why this happens:**
From the libfprint documentation: *"The algorithm which libfprint uses to match fingerprints doesn't like small images."*

**Workarounds:**
- Try enrolling multiple fingers - some may work better than others
- Use slow, consistent swipes during enrollment and verification
- Consider it as a backup authentication method alongside password
- Hope for future libfprint improvements for small sensors

---

## Hardware Verification

To verify your hardware matches this fix:

1. **Check ACPI ID:**
   ```bash
   ls -la /sys/bus/spi/devices/ | grep ELAN
   ```
   Should show: `spi-ELAN7001:00`

2. **Check HID Product ID:**
   ```bash
   fwupdmgr get-devices | grep -A 10 ELAN
   ```
   Should show: `HIDRAW\VEN_04F3&DEV_3212`

3. **Check sensor model:**
   ```bash
   sudo /path/to/prototype udev
   ```
   Should report: `eFSA80SC` (sensor ID 0xe, 80x80)

---

## Files Included

```
fingerprint-sensor-fix/
├── README.md                              # This file
├── add-device-0x3212.patch               # Patch file for libfprint
├── system-info.txt                        # Hardware/software details
├── libfprint-2-2_*.deb                   # Patched main library
├── libfprint-2-tod1_*.deb                # Patched TOD drivers
└── UPSTREAM-SUBMISSION.md                # Guide for submitting to upstream
```

---

## Contributing Upstream

This fix should be submitted to the official libfprint project so all users benefit.

### Submit to libfprint (GitLab)

1. **Create account:** https://gitlab.freedesktop.org/
2. **Fork repository:** https://gitlab.freedesktop.org/libfprint/libfprint
3. **Create branch:** `git checkout -b add-elan-device-0x3212`
4. **Apply change:** Add the device line to `libfprint/drivers/elanspi.h`
5. **Commit:**
   ```bash
   git commit -m "elanspi: Add support for ASUS Vivobook X1603ZA (04f3:3212)
   
   Add device ID for ELAN7001/04F3:3212 combination found in ASUS
   Vivobook X1603ZA. Sensor is eFSA80SC (80x80, ID 0xe).
   
   Hardware detection and enrollment work correctly. Matching is
   unreliable due to small sensor size, but this is consistent
   with other small ELAN sensors already supported."
   ```
6. **Push and create Merge Request**

### Report to Ubuntu

File bug report: https://bugs.launchpad.net/ubuntu/+source/libfprint

**Title:** "Add support for ELAN fingerprint sensor 04F3:3212 (ASUS Vivobook X1603ZA)"

**Description:**
```
The ASUS Vivobook X1603ZA laptop has an ELAN eFSA80SC fingerprint sensor
(ACPI: ELAN7001, HID: 04F3:3212) that is not detected by libfprint.

The elanspi driver exists and works with the hardware, but the specific
device ID 0x3212 is missing from the supported devices table.

Fix: Add one line to libfprint/drivers/elanspi.h:
{.udev_types = ELANSPI_UDEV_TYPES, .spi_acpi_id = "ELAN7001", 
 .hid_id = {.vid = ELANSPI_TP_VID, .pid = 0x3212}, 
 .driver_data = ELANSPI_180_ROTATE},

Hardware details:
- Laptop: ASUS Vivobook X1603ZA
- Sensor: eFSA80SC (80x80 pixels)
- Detection works, enrollment works
- Matching is unreliable (known issue with small sensors)

Patch and test packages attached.
```

---

## Additional Resources

- **libfprint project:** https://gitlab.freedesktop.org/libfprint/libfprint
- **fprintd project:** https://gitlab.freedesktop.org/libfprint/fprintd
- **ELAN SPI driver info:** https://github.com/mincrmatt12/elan-spi-fingerprint
- **Ubuntu bug tracker:** https://bugs.launchpad.net/ubuntu/+source/libfprint

---

## Troubleshooting

### Sensor not detected after installing patch

1. Verify packages installed:
   ```bash
   dpkg -l | grep libfprint
   ```

2. Check library is loaded:
   ```bash
   sudo ldconfig
   systemctl restart fprintd
   ```

3. Check for conflicting libraries:
   ```bash
   ls -la /usr/local/lib/*fprint*
   ```
   (Should be empty - remove if found)

### fprintd service fails to start

```bash
systemctl status fprintd
journalctl -xeu fprintd
```

Common issue: Wrong libfprint version installed. Make sure both packages are from the same build.

### Enrollment fails

- Check sensor access permissions
- Verify user is in `plugdev` group: `groups $USER`
- Try with sudo: `sudo fprintd-enroll $USER`

---

## License

This documentation and patch are provided as-is for the benefit of the Linux community.

The libfprint project is licensed under LGPL 2.1+.

---

## Credits

- **libfprint developers** for the elanspi driver
- **Matthew Mirvish** for reverse-engineering ELAN SPI sensors
- **Ubuntu/Canonical** for libfprint packaging

---

## Contact

If you have the same laptop and this fix helps (or doesn't), please share your experience in:
- Ubuntu Forums
- ASUS Linux communities  
- Reddit r/linuxhardware

Help us improve Linux hardware support!
