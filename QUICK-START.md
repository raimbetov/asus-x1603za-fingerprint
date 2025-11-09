# Quick Start Guide

## For ASUS Vivobook X1603ZA Users

If you have the same laptop and want to enable the fingerprint sensor:

### 1. Install Patched Packages (5 minutes)

```bash
cd ~/Downloads/fingerprint-sensor-fix

# Install the patched libfprint
sudo dpkg -i libfprint-2-2_1.94.7+tod1-0ubuntu4_amd64.deb \
             libfprint-2-tod1_1.94.7+tod1-0ubuntu4_amd64.deb

# Restart fingerprint service
systemctl restart fprintd

# Verify sensor is detected
fprintd-list $USER
```

**Expected output:**
```
found 1 devices
Device at /net/reactivated/Fprint/Device/0
Using device /net/reactivated/Fprint/Device/0
ElanTech Embedded Fingerprint Sensor (swipe)
```

### 2. Enroll Your Fingerprint

```bash
fprintd-enroll $USER
```

Follow prompts and swipe your finger **slowly** across the sensor 7 times.

### 3. Test Verification

```bash
fprintd-verify $USER
```

Swipe your enrolled finger to test.

⚠️ **Note:** Matching may be unreliable due to small sensor size (80x80 pixels). This is a known limitation.

---

## Prevent Package Updates

To prevent apt from overwriting your patched packages:

```bash
sudo apt-mark hold libfprint-2-2 libfprint-2-tod1
```

To allow updates again:

```bash
sudo apt-mark unhold libfprint-2-2 libfprint-2-tod1
```

---

## Troubleshooting

**"No devices available"**
- Restart: `systemctl restart fprintd`
- Check logs: `journalctl -xeu fprintd`

**"verify-no-match" every time**
- Try enrolling a different finger
- Swipe more slowly and consistently
- This is expected behavior with small sensors

**fprintd fails to start**
- Check version: `dpkg -l | grep libfprint`
- Remove /usr/local libs: `sudo rm -rf /usr/local/lib/*fprint*`
- Reinstall packages

---

## Enable Fingerprint Login

After successful enrollment, enable in system settings:

- **KDE Plasma:** System Settings → Users → Click your user → Fingerprint
- **GNOME:** Settings → Users → Click your user → Fingerprint Login
- **Command line (sudo):** Already works with PAM if fprintd is installed

---

## More Information

See **README.md** for complete documentation, troubleshooting, and upstream submission.
