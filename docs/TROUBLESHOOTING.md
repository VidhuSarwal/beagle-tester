# Beagle-Tester Troubleshooting Guide

This guide helps diagnose and fix common issues when running beagle-tester.

## Table of Contents
- [Quick Diagnostics](#quick-diagnostics)
- [Common Issues](#common-issues)
  - [Red Box Appears Immediately](#red-box-appears-immediately)
  - [Network Test Fails](#network-test-fails)
  - [Scanner Not Recognized](#scanner-not-recognized)
  - [HDMI Display Issues](#hdmi-display-issues)
  - [Test Hangs or Freezes](#test-hangs-or-freezes)
  - [EEPROM Write Fails](#eeprom-write-fails)
- [Board-Specific Issues](#board-specific-issues)
- [Advanced Debugging](#advanced-debugging)
- [Getting Help](#getting-help)

---

## Quick Diagnostics

Before diving into specific issues, run these commands to gather basic system information:
```bash
# Check beagle-tester installation
which beagle-tester
beagle-tester --version

# Check system info
uname -a
cat /etc/debian_version

# Check hardware detection
lsusb                    # USB devices
ip addr                  # Network interfaces
dmesg | tail -30         # Recent kernel messages

# Check available storage
df -h

# Check memory
free -h
```

**Save diagnostic output:**
```bash
# Create a diagnostic report
{
    echo "=== System Info ==="
    uname -a
    echo ""
    echo "=== USB Devices ==="
    lsusb
    echo ""
    echo "=== Network ==="
    ip addr
    echo ""
    echo "=== Recent Logs ==="
    dmesg | tail -50
} > ~/beagle-tester-diagnostics.txt
```

---

## Common Issues

### ❌ Red Box Appears Immediately

**Symptom:** Red failure box shows on screen right after scanning barcode; test doesn't progress.

**Likely Causes:**
1. EEPROM write protection jumper not connected
2. Invalid barcode format (not exactly 16 characters)
3. Board type mismatch (barcode doesn't match actual board)

**Solutions:**

#### Check Write Protection Jumper

**For BeagleBone Black:**
- Connect jumper wire between **TP4** and any **GND** pin
- TP4 location: Near the Ethernet connector
- Verify with multimeter (should read 0 ohms resistance)
```bash
# Power off the board
# Connect jumper: TP4 ↔ GND
# Power on and retry test
```

**For BeagleBone Black Wireless:**
- Connect **TP1** to **GND**
- TP1 location: Near the WiFi antenna

**For BeagleBone Blue:**
- Connect **WP** to **GND**
- WP location: On the servo header section

#### Verify EEPROM Access
```bash
# Check EEPROM device exists
ls -l /sys/bus/i2c/devices/0-0050/eeprom

# Expected output: Should show file with read/write permissions
# -rw-r--r-- 1 root root 256 ...

# Try reading EEPROM
sudo hexdump -C /sys/bus/i2c/devices/0-0050/eeprom | head

# If permission denied, jumper may not be connected
```

#### Validate Barcode Format

**Requirements:**
- Must be exactly **16 characters**
- First 4 characters must match your board type

**Valid board type codes:**
- `00C0` - BeagleBone Black
- `EIA0` - BeagleBone Black Industrial  
- `BWA5` - BeagleBone Black Wireless
- `BLA2` - BeagleBone Blue
- `PC00` - PocketBeagle GamePup Cape
- `PC01` - PocketBeagle TechLab Cape

**Example valid barcodes:**
```
00C01903SBB00042  ✓ (BeagleBone Black)
BWA52105BBGW1337  ✓ (BBB Wireless)
BLA22003EL010256  ✓ (BeagleBone Blue)

00C0190SBB00042   ✗ (Only 15 characters)
XYZ01903SBB00042  ✗ (Invalid board type)
```

---

### ❌ Network Test Fails

**Symptom:** Test hangs or fails during network connectivity check.

#### For Ethernet (BeagleBone Black, BeagleBoard-xM)

**Diagnostic Commands:**
```bash
# Check if Ethernet interface exists
ip link show eth0

# Check if interface is UP
ip addr show eth0

# Look for IP address
ip addr show eth0 | grep "inet "

# Check DHCP lease
cat /var/lib/dhcp/dhclient.eth0.leases

# Get default gateway
ip route | grep default

# Test router connectivity
ping -c 3 $(ip route | grep default | awk '{print $3}')
```

**Solution Checklist:**
- [ ] Verify Ethernet cable is **securely connected** at both ends
- [ ] Check router **DHCP server is enabled**
- [ ] Confirm router **gateway responds to ping**
- [ ] Try **different Ethernet port** on router
- [ ] Test cable with another device (rule out bad cable)
- [ ] Check for **LED activity** on Ethernet port (link/activity lights)
- [ ] Reboot router if needed

**Force interface up:**
```bash
# If interface is down
sudo ip link set eth0 up

# Request DHCP lease manually
sudo dhclient eth0

# Verify IP assigned
ip addr show eth0
```

**Try static IP (for testing):**
```bash
# Assign static IP temporarily
sudo ip addr add 192.168.1.100/24 dev eth0
sudo ip link set eth0 up
sudo ip route add default via 192.168.1.1

# Test connectivity
ping -c 3 192.168.1.1
```

#### For WiFi (BeagleBone Black Wireless, BeagleBone Blue)

**Diagnostic Commands:**
```bash
# Check WiFi interface
ip link show wlan0

# Scan for access points
sudo iwlist wlan0 scan | grep -E "ESSID|Signal"

# Check current connection
iw wlan0 link

# Check WiFi driver loaded
lsmod | grep wl
```

**Expected Access Point:**
- **SSID:** `BeagleBone-XXXX` (where XXXX is last 4 digits of MAC)
- **Password:** `BeagleBone`
- **Security:** WPA2-PSK

**Manual Connection:**
```bash
# Connect to WiFi AP
sudo nmcli device wifi connect "BeagleBone-XXXX" password "BeagleBone"

# Check connection status
nmcli connection show

# Check IP address
ip addr show wlan0

# Test connectivity
ping -c 3 192.168.8.1  # Default gateway for BeagleBone AP
```

**Restart WiFi Interface:**
```bash
# If WiFi not working
sudo ip link set wlan0 down
sleep 2
sudo ip link set wlan0 up

# Or restart NetworkManager
sudo systemctl restart NetworkManager
```

---

### ❌ Scanner Not Recognized

**Symptom:** Scanning barcode does nothing; no input is detected.

**Diagnostic Commands:**
```bash
# List all USB devices
lsusb

# Look for supported scanners
lsusb | grep -E "05f9:2204|067e:0801"
# 05f9:2204 = Datalogic QuickScan L
# 067e:0801 = Intermec SG20

# Check for HID input devices
ls /dev/input/by-id/ | grep -i -E "barcode|scanner"

# List all input event devices
ls -l /dev/input/event*

# Check USB enumeration in kernel log
dmesg | grep -i usb | tail -20
dmesg | grep -i hid | tail -10
```

**Solutions:**

#### 1. Verify Scanner Model

**Officially Supported:**
- **Datalogic QuickScan L** - VID:`05f9` PID:`2204`
- **Intermec SG20** - VID:`067e` PID:`0801`

Check your scanner's VID/PID in `lsusb` output.

#### 2. Test Scanner Manually
```bash
# Scanner acts as USB keyboard
# Open a text editor and scan a barcode
# You should see the barcode text appear

# OR use evtest to see raw events
sudo apt-get install evtest
sudo evtest

# Select the scanner device from the list
# Scan a barcode - you should see key press events
```

#### 3. Check USB Port Connection

**Correct Ports:**
- **BeagleBone Black:** Use **USB HOST** port (the one next to Ethernet)
- **BeagleBone Blue:** Use any **USB HOST** port
- **BeagleBoard-xM:** Use any USB host port

**DO NOT USE:**
- USB **Client** port (the one used to connect to PC)
```bash
# After connecting scanner, check kernel messages
dmesg | tail

# Should see something like:
# usb 1-1: new full-speed USB device number X using musb-hdrc
# input: Datalogic ADC, Inc. QuickScan QD2300 as /devices/...
# hid-generic: USB HID v1.10 Keyboard [Datalogic...]
```

#### 4. Check Permissions
```bash
# Current user should be in 'input' group
groups $USER | grep input

# If not in input group, add user
sudo usermod -a -G input $USER

# Log out and back in for group change to take effect
```

#### 5. Check USB Power
```bash
# Some scanners need more power
# Check USB power output
for device in /sys/bus/usb/devices/*/power/; do
    echo "$device: $(cat ${device}current_now 2>/dev/null || echo 'N/A')"
done

# If using USB hub, ensure it's POWERED hub
```

#### 6. Try Different Scanner
```bash
# If available, test with known-good scanner
# to rule out hardware failure
```

---

### ❌ HDMI Display Issues

**Symptom:** TV shows "No Signal", blank screen, or distorted image.

**Hardware Checklist:**
- [ ] Using **microHDMI** cable (NOT standard HDMI)
- [ ] Cable is **firmly seated** on both ends
- [ ] TV input set to **correct HDMI port**
- [ ] TV supports **1280x720** resolution (720p)
- [ ] TV is **powered on** and not in standby

**Diagnostic Commands:**
```bash
# Check if framebuffer device exists
ls -l /dev/fb0

# Check framebuffer mode
fbset

# Expected output should show 1280x720 or similar

# Test display with random pattern
sudo cat /dev/urandom > /dev/fb0
# You should see colorful noise on screen
# Press Ctrl+C after 2-3 seconds to stop

# Clear screen
sudo dd if=/dev/zero of=/dev/fb0
```

**Solutions:**

#### 1. Force HDMI Output in Boot Config
```bash
# Edit boot configuration
sudo nano /boot/uEnv.txt

# Find or add this line (uncomment if commented):
cmdline=coherent_pool=1M net.ifnames=0 lpj=1990656 rng_core.default_quality=100 quiet video=HDMI-A-1:1280x720@60

# Save and exit (Ctrl+X, Y, Enter)

# Reboot
sudo reboot
```

#### 2. Check HDMI Device Tree Overlay
```bash
# List loaded device tree overlays
ls /sys/kernel/config/device-tree/overlays/

# Check if HDMI overlay is loaded
ls /sys/kernel/config/device-tree/overlays/ | grep -i hdmi

# If not loaded, manually load it
sudo sh -c "echo 'BB-HDMI-TDA998x-00A0' > /sys/kernel/config/device-tree/overlays/HDMI/path"
```

#### 3. Check Video Output in Kernel Log
```bash
# Look for HDMI-related messages
dmesg | grep -i hdmi
dmesg | grep -i tda998x
dmesg | grep -i display

# Look for errors
dmesg | grep -i "failed\|error" | grep -i hdmi
```

#### 4. Try Different Display Settings
```bash
# Some TVs don't support 720p well
# Try forcing 1080p in /boot/uEnv.txt:
video=HDMI-A-1:1920x1080@60

# Or try 1024x768:
video=HDMI-A-1:1024x768@60
```

#### 5. Test with Different Hardware

- Try **different microHDMI cable**
- Try **different TV or monitor**
- Some **4K TVs have compatibility issues** with 720p - try 1080p monitor

#### 6. Disable Cape Universal (If Enabled)
```bash
# Edit /boot/uEnv.txt
sudo nano /boot/uEnv.txt

# Find this line:
enable_uboot_cape_universal=1

# Change to:
#enable_uboot_cape_universal=1

# Or ensure this is present:
disable_uboot_overlay_video=1

# Reboot
sudo reboot
```

---

### ❌ Test Hangs or Freezes

**Symptom:** Blue LEDs stop blinking, screen freezes, test doesn't complete.

**Quick Diagnosis:**
```bash
# Check if system is responsive
ping <beaglebone-ip>

# Try SSH if network is up
ssh debian@<beaglebone-ip>

# If you can SSH, check what's running
top
ps aux | grep beagle-tester
```

**Common Hang Points:**

#### 1. Network Test Timeout (120 seconds)
- Check Ethernet/WiFi connection
- See [Network Test Fails](#network-test-fails) section

#### 2. USB Enumeration Hang
- Try different USB port for scanner
- Disconnect and reconnect scanner
- Check `dmesg` for USB errors

#### 3. EEPROM Write Hang
- Verify write protection jumper connected
- Check I2C bus is responsive:
```bash
sudo i2cdetect -y -r 0
# Should show device at 0x50
```

**Force Restart:**
```bash
# If SSH accessible
sudo reboot

# If not accessible:
# Hold power button for 8-10 seconds
# OR remove and reconnect power
```

**Check System Resources:**
```bash
# CPU usage (if SSH works)
top
# Press 'q' to quit

# Memory
free -h

# Disk space (full disk can cause hangs)
df -h

# Temperature (overheating causes throttling)
cat /sys/class/thermal/thermal_zone0/temp
# Divide result by 1000 for °C
# Normal: < 60°C, Warning: > 75°C
```

**Review Logs After Reboot:**
```bash
# Check previous boot logs
sudo journalctl -b -1 | grep beagle-tester

# Check for kernel panics
sudo journalctl -b -1 | grep -i "panic\|oops\|segfault"

# Check system log
tail -50 /var/log/syslog
```

---

### ❌ EEPROM Write Fails

**Symptom:** Error message about EEPROM write, or serial number not programmed.

**Diagnostic Commands:**
```bash
# Check EEPROM device exists
ls -l /sys/bus/i2c/devices/0-0050/eeprom

# Expected: -rw-r--r-- (writable)

# Try to read EEPROM
sudo hexdump -C /sys/bus/i2c/devices/0-0050/eeprom | head

# Check I2C bus for EEPROM chip
sudo i2cdetect -y -r 0
# Should show 'UU' or device at address 0x50

# Check I2C bus errors
dmesg | grep i2c
```

**Solutions:**

#### 1. Verify Write Protection Disabled

**Critical:** Write protection jumper MUST be connected!

- **BeagleBone Black:** TP4 to GND
- **BeagleBone Black Wireless:** TP1 to GND  
- **BeagleBone Blue:** WP to GND
```bash
# Verify jumper with multimeter
# Should read 0 ohms between jumper points
```

#### 2. Check Permissions
```bash
# User should be in i2c group
groups $USER | grep i2c

# If not, add to group
sudo usermod -a -G i2c $USER

# Log out and back in

# Check EEPROM file permissions
ls -l /sys/bus/i2c/devices/0-0050/eeprom
```

#### 3. Test EEPROM Manually

**⚠️ WARNING: This writes to EEPROM - only for testing!**
```bash
# Backup current EEPROM contents first
sudo dd if=/sys/bus/i2c/devices/0-0050/eeprom of=~/eeprom_backup.bin

# Write test data to end of EEPROM (safe area)
echo -n "TEST" | sudo dd of=/sys/bus/i2c/devices/0-0050/eeprom bs=1 seek=244 conv=notrunc

# Read back
sudo hexdump -C /sys/bus/i2c/devices/0-0050/eeprom | grep TEST

# If successful, EEPROM write works
# Restore backup:
sudo dd if=~/eeprom_backup.bin of=/sys/bus/i2c/devices/0-0050/eeprom
```

#### 4. Check I2C Bus Health
```bash
# Install i2c-tools if not present
sudo apt-get install i2c-tools

# Scan I2C bus 0
sudo i2cdetect -y 0

# Expected output should show device at 0x50:
#      0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
# 00:          -- -- -- -- -- -- -- -- -- -- -- -- -- 
# 10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
# 20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
# 30: -- -- -- -- UU -- -- -- -- -- -- -- -- -- -- -- 
# 40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
# 50: UU -- -- -- UU UU UU UU -- -- -- -- -- -- -- -- 
# 60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 
# 70: -- -- -- -- -- -- -- --

# Check for I2C errors in kernel log
dmesg | grep -i i2c | grep -i error
```

#### 5. Hardware Issues

If all software checks pass but EEPROM write still fails:

- **EEPROM chip may be damaged** - manufacturing defect
- **I2C bus issue** - board hardware problem
- **Test with known-good board** to rule out software issues

**Contact support with:**
- Board serial number (if readable)
- Output of `sudo i2cdetect -y 0`
- Any error messages from `dmesg`

---

## Board-Specific Issues

### BeagleBone Black

**Issue: Boot takes longer than 2 minutes**
```bash
# Check boot time
systemd-analyze

# Check slow services
systemd-analyze blame

# Disable unnecessary services
sudo systemctl disable <slow-service>
```

**Issue: USB client not enumerating on host**
```bash
# Check USB gadget driver
lsmod | grep g_ether

# Manually load USB gadget
sudo modprobe g_ether

# Check host sees device
# On host machine: lsusb | grep "Linux Foundation"
```

### BeagleBone Black Wireless

**Issue: WiFi AP not starting**
```bash
# Check hostapd service
sudo systemctl status hostapd

# Check configuration
cat /etc/hostapd/hostapd.conf

# Restart AP
sudo systemctl restart hostapd
sudo systemctl restart dnsmasq
```

**Issue: Can't find BeagleBone-XXXX network**
```bash
# Check WiFi interface is up
ip link show wlan0

# Check hostapd is running
ps aux | grep hostapd

# Check for errors
sudo journalctl -u hostapd -n 50
```

### BeagleBone Blue

**Issue: LEDs not lighting up**
```bash
# Check robotics cape service
sudo systemctl status rc_battery_monitor

# Test LEDs manually
cd /sys/class/leds/
echo 1 > green/brightness
echo 1 > red/brightness
```

**Issue: Test never starts (no LED activity)**
- Verify using **12V power supply** (not 5V!)
- Check battery if using battery power
- Try different power adapter

### BeagleBoard-xM

**Issue: Need all 3 USB flash drives**
- Test requires **exactly 3 USB drives** connected
- Must be USB 2.0 High-Speed capable
- Check with `lsusb -t` to verify speed
```bash
# List USB devices with speed
lsusb -t

# Should show: "480M" for USB 2.0 devices
```

---

## Advanced Debugging

### Enable Verbose Logging
```bash
# Run beagle-tester with maximum verbosity
sudo beagle-tester --verbose --debug 2>&1 | tee /tmp/beagle-test-debug.log

# Monitor log in real-time (separate terminal)
tail -f /tmp/beagle-test-debug.log
```

### Check Test Results File
```bash
# View latest test results (if JSON format)
cat /tmp/results.json | python3 -m json.tool

# Or with jq (prettier)
cat /tmp/results.json | jq '.'

# Find all result files
find /tmp -name "results*.json" -ls
```

### Memory Leak Detection
```bash
# Install valgrind
sudo apt-get install valgrind

# Run beagle-tester under valgrind
sudo valgrind --leak-check=full --show-leak-kinds=all \
    --track-origins=yes --verbose \
    --log-file=/tmp/valgrind-out.txt \
    beagle-tester

# Review results
less /tmp/valgrind-out.txt
```

### Performance Profiling
```bash
# Install perf tools
sudo apt-get install linux-perf

# Profile beagle-tester
sudo perf record -g beagle-tester

# View results
sudo perf report
```

### Network Packet Capture
```bash
# Install tcpdump
sudo apt-get install tcpdump

# Capture network traffic during test
sudo tcpdump -i eth0 -w /tmp/network-capture.pcap

# Analyze with Wireshark on PC
```

### System Call Tracing
```bash
# Install strace
sudo apt-get install strace

# Trace system calls
sudo strace -o /tmp/strace.log beagle-tester

# Review file operations
grep "open\|read\|write" /tmp/strace.log
```

### Core Dump Analysis

If beagle-tester crashes:
```bash
# Enable core dumps
ulimit -c unlimited

# Run test
sudo beagle-tester

# If crash occurs, core file created
# Analyze with gdb
gdb beagle-tester core

# In gdb:
(gdb) backtrace
(gdb) info registers
(gdb) quit
```

### Reset to Factory State
```bash
# Clear all test artifacts
sudo rm -f /tmp/results*.json
sudo rm -f /tmp/beagle-test*.log
sudo rm -f /tmp/beagle_tester.conf

# Reinstall beagle-tester
cd /opt/source/beagle-tester
git fetch origin
git reset --hard origin/main
make clean
make && sudo make install

# Verify installation
which beagle-tester
beagle-tester --version
```

---

## Getting Help

If you've tried everything and still have issues:

### 1. Gather Debug Information

**Create a comprehensive debug report:**
```bash
#!/bin/bash
# Save as: ~/create-debug-report.sh

REPORT="beagle-tester-debug-$(date +%Y%m%d-%H%M%S).txt"

{
    echo "======================================"
    echo "Beagle-Tester Debug Report"
    echo "Generated: $(date)"
    echo "======================================"
    echo ""
    
    echo "=== System Information ==="
    uname -a
    cat /etc/debian_version
    echo ""
    
    echo "=== Hardware ==="
    cat /proc/cpuinfo | grep -E "model name|Hardware|Revision"
    echo ""
    
    echo "=== Beagle-Tester ==="
    which beagle-tester
    beagle-tester --version 2>&1
    echo ""
    
    echo "=== USB Devices ==="
    lsusb
    lsusb -t
    echo ""
    
    echo "=== Network Interfaces ==="
    ip addr
    ip route
    echo ""
    
    echo "=== I2C Devices ==="
    sudo i2cdetect -y 0 2>&1
    echo ""
    
    echo "=== EEPROM ==="
    ls -l /sys/bus/i2c/devices/0-0050/eeprom 2>&1
    sudo hexdump -C /sys/bus/i2c/devices/0-0050/eeprom 2>&1 | head -5
    echo ""
    
    echo "=== Framebuffer ==="
    ls -l /dev/fb0 2>&1
    fbset 2>&1
    echo ""
    
    echo "=== Recent Kernel Messages ==="
    dmesg | tail -100
    echo ""
    
    echo "=== Test Results ==="
    cat /tmp/results.json 2>&1
    echo ""
    
    echo "=== Disk Space ==="
    df -h
    echo ""
    
    echo "=== Memory ==="
    free -h
    echo ""
    
    echo "=== Running Processes ==="
    ps aux | grep -E "beagle|test"
    echo ""
    
    echo "=== Recent Logs ==="
    sudo journalctl -n 100 --no-pager
    
} > ~/$REPORT

echo "Debug report saved to: ~/$REPORT"
echo "Please attach this file when asking for help."
```

**Run the script:**
```bash
chmod +x ~/create-debug-report.sh
~/create-debug-report.sh
```

### 2. Community Support Channels

#### BeagleBoard Forum
- **URL:** https://forum.beagleboard.org
- **Best for:** Detailed technical questions, hardware issues
- **Category:** Hardware or Software (depending on issue)
- **Tips:**
  - Search first - your issue may already be solved
  - Include board model in post title
  - Attach debug report
  - Be specific about what you've tried

#### Discord
- **URL:** https://discord.gg/beagleboard
- **Channels:**
  - `#support` - Quick questions
  - `#hardware` - Hardware-specific issues
  - `#software` - Software/driver issues
- **Best for:** Real-time help, quick questions
- **Tips:**
  - Don't cross-post to multiple channels
  - Be patient - volunteers answer when available
  - Share code/logs using pastebin

#### GitHub Issues
- **URL:** https://github.com/beagleboard/beagle-tester/issues
- **Best for:** Bug reports, feature requests
- **Tips:**
  - Check existing issues first
  - Use issue template if provided
  - Include reproduction steps
  - Attach debug report

### 3. What to Include When Asking for Help

**Essential Information:**
- [ ] **Board model** (BeagleBone Black, Blue, etc.)
- [ ] **Beagle-tester version** (`beagle-tester --version`)
- [ ] **Barcode scanned** (if applicable)
- [ ] **Error message** (exact text or screenshot)
- [ ] **What you've already tried** (be specific)
- [ ] **Debug report** (from script above)

**Helpful Extras:**
- [ ] Photos of hardware setup (especially cable connections)
- [ ] Video showing the issue (for LED patterns, display issues)
- [ ] Output of diagnostic commands
- [ ] Timeline (when did it start failing?)

**Example Good Forum Post:**
```
Title: BeagleBone Black - Red box immediately after scan

Board: BeagleBone Black (Rev C)
Beagle-tester: v1.2.3
Barcode: 00C01903SBB00042

Problem:
Red failure box appears immediately after scanning barcode.
Test doesn't progress to HDMI animation.

What I've tried:
1. Verified TP4 connected to GND with multimeter (0 ohms)
2. Checked barcode format (16 chars, starts with 00C0)
3. Can read EEPROM: sudo hexdump shows data
4. USB scanner works (can scan into text editor)

Output of i2cdetect:
[paste output]

Debug report attached.

Any ideas what else to check?
```

### 4. Commercial Support

For manufacturing/production support:
- **BeagleBoard.org:** Contact via website
- **Manufacturers:** Seeed, GHI, Embest (depending on your board)

---

## Contributing Improvements

Found a solution not covered here? **Please contribute!**

### How to Add Your Solution:

1. **Fork the repository:**
```bash
   git clone https://github.com/YOUR_USERNAME/beagle-tester
   cd beagle-tester
   git checkout -b docs/troubleshooting-update
```

2. **Edit this file:**
   - Add your issue to the appropriate section
   - Include diagnostic commands
   - Provide step-by-step solution
   - Test your solution on hardware if possible

3. **Submit pull request:**
```bash
   git add docs/TROUBLESHOOTING.md
   git commit -m "docs: add solution for [your issue]"
   git push origin docs/troubleshooting-update
```

**Your contribution helps the entire BeagleBoard community!** 🚀

---

## Document Info

- **Last Updated:** January 2026
- **Maintainer:** BeagleBoard Community
- **License:** Same as beagle-tester project
- **Feedback:** Open an issue or PR on GitHub

---

**Need more help?** Don't hesitate to ask on the [forum](https://forum.beagleboard.org) or [Discord](https://discord.gg/beagleboard). The BeagleBoard community is here to help! 🎯