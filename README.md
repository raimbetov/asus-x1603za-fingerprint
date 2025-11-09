# ELAN Fingerprint Sensor Fix for ASUS Vivobook X1603ZA

![Hardware](https://img.shields.io/badge/Hardware-ASUS%20Vivobook%20X1603ZA-blue)
![Sensor](https://img.shields.io/badge/Sensor-ELAN%20eFSA80SC-green)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-orange)
![Status](https://img.shields.io/badge/Status-Working-success)

Enable the ELAN fingerprint sensor (04F3:3212) on ASUS Vivobook X1603ZA running Linux.

---

## 🎯 Quick Start

**For ASUS Vivobook X1603ZA owners:**

```bash
# 1. Install patched packages
sudo dpkg -i libfprint-2-2_*.deb libfprint-2-tod1_*.deb

# 2. Restart service
systemctl restart fprintd

# 3. Verify detection
fprintd-list $USER

# 4. Enroll fingerprint
fprintd-enroll $USER
```

**Expected:** Sensor is detected and enrollment works. ✅  
**Note:** Matching reliability varies (small sensor limitation). ⚠️

---

## 📋 Problem

ASUS Vivobook X1603ZA has a fingerprint sensor that:
- ✅ Works perfectly in Windows
- ❌ Not detected in Linux by default
- 🔍 Shows as `spi-ELAN7001:00` on SPI bus
- 🔍 HID device `04F3:3212`

Running `fprintd-list` shows: **"No devices available"**

---

## 💡 Solution

The `elanspi` driver exists in libfprint 1.94.7, but device ID `0x3212` is missing from the supported list.

**Fix:** Add one line to the driver's device table.

---

## 📦 What's Included

| File | Purpose |
|------|---------|
| **libfprint-2-2_*.deb** | Patched libfprint library (265 KB) |
| **libfprint-2-tod1_*.deb** | Patched TOD drivers (63 KB) |
| **add-device-0x3212.patch** | Source code patch |
| **QUICK-START.md** | Fast installation guide |
| **DETAILED-GUIDE.md** | Complete documentation |
| **UPSTREAM-SUBMISSION.md** | How to submit to libfprint |
| **system-info.txt** | Hardware specifications |

---

## 🖥️ Hardware Details

| Component | Value |
|-----------|-------|
| **Laptop** | ASUS Vivobook X1603ZA |
| **CPU** | Intel Core i3-1220P (12th Gen) |
| **ACPI ID** | ELAN7001 |
| **HID ID** | 04F3:3212 |
| **Sensor** | eFSA80SC (80x80 pixels) |
| **Connection** | SPI bus |

---

## ✅ Testing Results

### What Works
- ✅ Hardware detection
- ✅ Sensor initialization
- ✅ Fingerprint enrollment (7/7 stages)
- ✅ System integration (appears in settings)

### Known Limitations
- ⚠️ **Matching is unreliable** - Due to very small sensor size (80x80)
- ⚠️ Verification may fail frequently
- ⚠️ This is a known libfprint limitation with small sensors

---

## 🚀 Installation

### Method 1: Prebuilt Packages (Recommended)

Download the `.deb` files and install:

```bash
sudo dpkg -i libfprint-2-2_1.94.7+tod1-0ubuntu4_amd64.deb \
             libfprint-2-tod1_1.94.7+tod1-0ubuntu4_amd64.deb
systemctl restart fprintd
fprintd-list $USER
```

### Method 2: Build from Source

```bash
# Enable source repos
echo "deb-src http://archive.ubuntu.com/ubuntu/ noble main" | sudo tee -a /etc/apt/sources.list
sudo apt update

# Download source
cd /tmp
apt source libfprint-2-2

# Apply patch
cd libfprint-1.94.7+tod1
patch -p0 < /path/to/add-device-0x3212.patch

# Build
sudo apt build-dep -y libfprint-2-2
dpkg-buildpackage -b -uc -us

# Install
cd /tmp
sudo dpkg -i libfprint-2-2_*.deb libfprint-2-tod1_*.deb
```

See **DETAILED-GUIDE.md** for complete instructions.

---

## 🧪 Testing

After installation:

```bash
# Enroll fingerprint
fprintd-enroll $USER

# Test verification
fprintd-verify $USER
```

**Tip:** Swipe slowly and consistently for best results.

---

## 🔧 Troubleshooting

| Problem | Solution |
|---------|----------|
| "No devices available" | `systemctl restart fprintd` |
| fprintd fails to start | Remove `/usr/local/lib/*fprint*`, reinstall packages |
| Verification always fails | Expected with 80x80 sensor. Try different finger. |
| Package overwrit after update | `sudo apt-mark hold libfprint-2-2 libfprint-2-tod1` |

See **DETAILED-GUIDE.md** for more troubleshooting.

---

## 🌍 Contributing Upstream

**Help get this into official libfprint!**

This fix should be submitted to:
- **libfprint GitLab:** https://gitlab.freedesktop.org/libfprint/libfprint
- **Ubuntu Launchpad:** https://bugs.launchpad.net/ubuntu/+source/libfprint

See **UPSTREAM-SUBMISSION.md** for detailed instructions.

---

## 📄 Technical Details

**The Patch:**

```c
// Add to libfprint/drivers/elanspi.h in elanspi_id_table array:
{.udev_types = ELANSPI_UDEV_TYPES, 
 .spi_acpi_id = "ELAN7001", 
 .hid_id = {.vid = ELANSPI_TP_VID, .pid = 0x3212}, 
 .driver_data = ELANSPI_180_ROTATE},
```

**Sensor Information:**
- Model: eFSA80SC (Vendor ID: 0x0e)
- Size: 80x80 pixels
- Requires: `spidev.bufsiz=16642` kernel parameter
- Rotation: 180°

---

## 📚 Documentation

- **QUICK-START.md** - Installation in 5 minutes
- **DETAILED-GUIDE.md** - Complete technical documentation
- **UPSTREAM-SUBMISSION.md** - Contributing to open source
- **GITHUB-UPLOAD.md** - How to share this fix

---

## 🤝 Community

### Success Stories

If this works for you, please:
- ⭐ Star this repository
- 📝 Share your experience in Discussions
- 🐛 Report issues if you find problems
- 🔀 Submit improvements via Pull Requests

### Share This Fix

Help other Vivobook owners find this solution:
- Reddit: r/linuxhardware, r/Ubuntu, r/ASUS
- Forums: Ubuntu Forums, ASUS Linux
- Link in bug reports and forum posts

---

## 📜 License

- Documentation: CC0 / Public Domain
- Patch: LGPL 2.1+ (same as libfprint)
- Packages: Built from Ubuntu source (LGPL 2.1+)

---

## 🙏 Credits

- **libfprint developers** - For the elanspi driver
- **Matthew Mirvish** - For reverse-engineering ELAN SPI sensors  
- **Ubuntu/Canonical** - For libfprint packaging

---

## ⚠️ Disclaimer

This is an unofficial community fix. Use at your own risk.  
Tested on Ubuntu 24.04. Your mileage may vary on other distributions.

---

## 📞 Support

- **Issues:** Use GitHub Issues for problems
- **Discussions:** For questions and community support
- **Upstream:** Report to libfprint/fprintd for driver bugs

---

**Last Updated:** November 3, 2025  
**libfprint Version:** 1.94.7+tod1  
**Compatible:** Ubuntu 24.04, Kubuntu 24.04, Linux Mint 22 (Ubuntu-based)
