# Upstream Submission Guide

## How to Submit This Fix to libfprint

This guide will help you submit the device ID addition to the official libfprint project.

---

## Prerequisites

1. **GitLab account** at freedesktop.org
2. **Git installed** on your system
3. **SSH key** configured with GitLab (optional but recommended)

---

## Step-by-Step Process

### 1. Create GitLab Account

1. Go to: https://gitlab.freedesktop.org/
2. Click "Register" or sign in with existing freedesktop account
3. Set up your profile

### 2. Fork the Repository

1. Visit: https://gitlab.freedesktop.org/libfprint/libfprint
2. Click the **"Fork"** button (top right)
3. Fork to your personal namespace

### 3. Clone Your Fork

```bash
cd ~/projects  # or wherever you keep code
git clone git@gitlab.freedesktop.org:YOUR_USERNAME/libfprint.git
cd libfprint
```

Or with HTTPS:
```bash
git clone https://gitlab.freedesktop.org/YOUR_USERNAME/libfprint.git
cd libfprint
```

### 4. Create a Branch

```bash
git checkout -b add-elan-device-0x3212
```

### 5. Make the Change

Edit `libfprint/drivers/elanspi.h`:

Find the `elanspi_id_table` array (around line 342) and add this line just before `{.udev_types = 0}`:

```c
{.udev_types = ELANSPI_UDEV_TYPES, .spi_acpi_id = "ELAN7001", .hid_id = {.vid = ELANSPI_TP_VID, .pid = 0x3212}, .driver_data = ELANSPI_180_ROTATE},
```

Or apply the patch:
```bash
patch -p0 < /path/to/add-device-0x3212.patch
```

### 6. Test Your Change (Optional)

```bash
meson setup builddir -D drivers=all
ninja -C builddir
sudo ninja -C builddir install
systemctl restart fprintd
fprintd-list $USER
```

### 7. Commit Your Change

```bash
git add libfprint/drivers/elanspi.h
git commit
```

**Commit message template:**

```
elanspi: Add support for ASUS Vivobook X1603ZA (04f3:3212)

Add device ID for ELAN7001/04F3:3212 combination found in ASUS
Vivobook X1603ZA laptop. The sensor is eFSA80SC (80x80 pixels, ID 0xe).

Hardware detection and enrollment work correctly using the existing
elanspi driver. Fingerprint matching has reliability issues due to
the small sensor size (80x80), which is consistent with other small
ELAN sensors already supported in the driver.

Tested on:
- Hardware: ASUS Vivobook X1603ZA (12th Gen Intel i3-1220P)
- OS: Ubuntu 24.04 (Kernel 6.14.0-34-generic)
- libfprint: 1.94.7+tod1

Device details:
- ACPI ID: ELAN7001
- HID: 04F3:3212
- Sensor: eFSA80SC (vendor ID 0x0e)
- Connection: SPI bus
- Orientation: 180° rotation required
```

### 8. Push to Your Fork

```bash
git push origin add-elan-device-0x3212
```

### 9. Create Merge Request

1. Go to your fork on GitLab
2. You should see a banner: **"Create merge request"**
3. Click it, or go to: Merge Requests → New merge request
4. Select:
   - Source: `YOUR_USERNAME/libfprint` → `add-elan-device-0x3212`
   - Target: `libfprint/libfprint` → `master`
5. Fill in the details:

**Title:**
```
elanspi: Add support for ASUS Vivobook X1603ZA (04f3:3212)
```

**Description:**
```
## Summary

Adds support for the ELAN fingerprint sensor in ASUS Vivobook X1603ZA.

## Hardware Details

- **Laptop:** ASUS Vivobook X1603ZA
- **ACPI ID:** ELAN7001
- **HID ID:** 04F3:3212  
- **Sensor:** eFSA80SC (80x80 pixels, vendor ID 0x0e)
- **Connection:** SPI bus (requires spidev.bufsiz=16642)

## Testing

- ✅ Hardware detection works
- ✅ Enrollment successful (7/7 stages)
- ⚠️ Matching unreliable (expected for 80x80 sensor)

Tested on Ubuntu 24.04 with libfprint 1.94.7.

## Changes

Single line addition to `elanspi_id_table` in `libfprint/drivers/elanspi.h`:

```c
{.udev_types = ELANSPI_UDEV_TYPES, .spi_acpi_id = "ELAN7001", 
 .hid_id = {.vid = ELANSPI_TP_VID, .pid = 0x3212}, 
 .driver_data = ELANSPI_180_ROTATE},
```

## Known Issues

Like other small ELAN sensors (eFSA80SA, etc.), matching reliability is limited due to the small image size. This is a known limitation of the matching algorithm with sensors under 96x96 pixels.
```

6. Submit the merge request

---

## What to Expect

1. **Automated tests** will run on your MR
2. **Maintainers** will review (may take days/weeks)
3. They may ask for:
   - More testing details
   - Additional device information
   - Code style adjustments
4. Once approved, your change will be **merged**
5. It will appear in the **next libfprint release**
6. Eventually will flow to **Ubuntu/Fedora/Arch** packages

---

## Alternative: Issue Report

If you don't want to submit code, you can file an issue:

1. Go to: https://gitlab.freedesktop.org/libfprint/libfprint/-/issues
2. Click **"New issue"**
3. Title: "Add support for ELAN sensor 04F3:3212 (ASUS Vivobook X1603ZA)"
4. Describe the hardware and attach the patch
5. Maintainers may create the MR themselves

---

## Ubuntu Bug Report

Also report to Ubuntu so they can include the fix faster:

1. Go to: https://bugs.launchpad.net/ubuntu/+source/libfprint/+filebug
2. **Title:** Add support for ELAN fingerprint sensor 04F3:3212
3. **Description:** (Use template from README.md)
4. **Attach files:**
   - add-device-0x3212.patch
   - system-info.txt
5. Submit

---

## Tips for Success

### Good commit messages
- First line: short summary (< 72 chars)
- Blank line
- Detailed explanation
- Include hardware details
- Mention testing done

### Be responsive
- Check email/GitLab notifications
- Respond to maintainer questions promptly
- Be patient - open source maintainers are volunteers

### Provide evidence
- Hardware detection logs
- Screenshots of working enrollment
- Mention you're willing to test future changes

---

## Questions?

- **libfprint documentation:** https://fprint.freedesktop.org/
- **Contributing guide:** Check CONTRIBUTING.md in the repo
- **IRC:** #fprint on OFTC
- **Mailing list:** libfprint@lists.freedesktop.org

---

## Timeline Expectations

- **Merge to master:** 1-4 weeks
- **Next libfprint release:** 1-6 months
- **Ubuntu includes it:** Next Ubuntu release (6+ months)
- **Backport to stable Ubuntu:** Unlikely without Ubuntu bug report

**Workaround:** Keep using the patched .deb packages until officially released.
