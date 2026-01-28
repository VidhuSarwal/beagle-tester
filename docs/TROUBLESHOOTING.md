# Beagle-Tester Troubleshooting Guide

This guide helps diagnose and resolve common issues when running beagle-tester on BeagleBone boards.

## Table of Contents
1. [Quick Diagnostics](#quick-diagnostics)
2. [Common Issues](#common-issues)
3. [Hardware-Specific Issues](#hardware-specific-issues)
4. [Advanced Debugging](#advanced-debugging)
5. [Getting Help](#getting-help)

---

## Quick Diagnostics

### Check System Status

```bash
# Check if system is responsive
ping <beaglebone-ip>

# Try SSH if network is up
ssh debian@<beaglebone-ip>

# If you can SSH, check what's running
top
ps aux | grep beagle-tester
```

### Verify Installation

```bash
# Check if beagle-tester is installed
which beagle-tester

# Confirm source version that was built
git -C /opt/source/beagle-tester describe --always --dirty --tags

# Check binary hash (optional)
sha256sum "$(which beagle-tester)"
```

### Check Test Results

```bash
# View latest test results
cat /tmp/results.json

# Check for version info in results
grep -E '"version"' /tmp/results.json
```

---

## Common Issues

### 1. System Hangs or Becomes Unresponsive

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

#### 1. Network Test Timeout (~10s WiFi / ~2s Ethernet)

**Symptoms:**
- System appears frozen during network testing
- SSH becomes unresponsive
- LEDs stop blinking

**Solutions:**
```bash
# Check WiFi configuration
sudo connmanctl services

# Check WiFi connection status
sudo connmanctl state

# Reconnect to WiFi manually (using ConnMan, as used by bb-connect-ap)
sudo connmanctl enable wifi
sudo connmanctl scan wifi
sudo connmanctl services  # Find your network's service ID
sudo connmanctl connect <service_id>

# On ConnMan-based BeagleBone images (default for this project):
sudo systemctl restart connman

# Note: NetworkManager is NOT used in this project
# If you're using a NetworkManager-based system (non-standard):
# sudo systemctl restart NetworkManager
```

#### 2. EEPROM Write Hang

**Symptoms:**
- Test hangs during board identification write
- Last log shows "Writing board info to EEPROM"

**Solutions:**
```bash
# Locate EEPROM nvmem device (as used by beagle-tester on current kernels)
ls -l /sys/bus/nvmem/devices

# Look for an EEPROM-like entry (e.g. 0-0050, eeprom@0-0050, or similar)
# Example paths on different kernels:
#   /sys/bus/nvmem/devices/<eeprom-device>/nvmem
#   /sys/bus/i2c/devices/i2c-0/0-0050/eeprom/nvmem
#   /sys/bus/i2c/devices/0-0050/eeprom (older kernels)

# Check EEPROM sysfs node permissions
EEPROM_NODE=$(find /sys/bus/i2c/devices -maxdepth 6 -type f \( -name eeprom -o -name nvmem \) -path '*0-0050*' | head -n 1)
echo "EEPROM node: $EEPROM_NODE"
ls -l "$EEPROM_NODE"
```

#### 3. USB Test Interference

**Symptoms:**
- System hangs when USB devices are connected
- Kernel USB errors in dmesg

**Solutions:**
```bash
# Check USB subsystem
lsusb
dmesg | grep -i usb | tail -20

# Remove all USB devices and retry
```

### 2. Test Failures

#### WiFi Tests Fail

**Diagnosis:**
```bash
# Check WiFi hardware
sudo connmanctl technologies
sudo connmanctl scan wifi

# Check WiFi access point
sudo connmanctl services | grep BeagleBone

# Test WiFi manually using ConnMan (as used in bb-connect-ap)
sudo connmanctl enable wifi
sudo connmanctl scan wifi
sudo connmanctl services  # Look for BeagleBone-XXXX
sudo connmanctl connect wifi_*_BeagleBone-XXXX_managed_psk
# Enter password when prompted

# Check connection status
sudo connmanctl state
sudo connmanctl services
```

**Common Causes:**
- WiFi access point not available
- Incorrect credentials in config
- WiFi hardware not enabled
- Driver issues

#### Ethernet Tests Fail

**Diagnosis:**
```bash
# Check Ethernet link
ip link show eth0

# Test local Ethernet
ping -c 4 -w 5 8.8.8.8

# Check routing
ip route show
```

**Common Causes:**
- Cable not connected
- DHCP server not available
- Network configuration issues

#### EEPROM Tests Fail

**Diagnosis:**
```bash
# Discover EEPROM sysfs node (nvmem on newer images)
ls -l /sys/bus/nvmem/devices
# Look for an EEPROM-like entry (e.g. 0-0050, eeprom@0-0050, or similar)

# Try to read EEPROM via nvmem (replace <dev> with the actual device name)
EEPROM_NVMEM=$(find /sys/bus/nvmem/devices -type f -name nvmem 2>/dev/null | head -n 1)
if [ -n "$EEPROM_NVMEM" ]; then
    echo "Using EEPROM device: $EEPROM_NVMEM"
    sudo hexdump -C "$EEPROM_NVMEM" | head
else
    echo "EEPROM nvmem node not found"
fi

# On some older kernels/images, EEPROM may appear as a legacy I2C eeprom node:
if [ -e /sys/bus/i2c/devices/0-0050/eeprom ]; then
    ls -l /sys/bus/i2c/devices/0-0050/eeprom
    sudo hexdump -C /sys/bus/i2c/devices/0-0050/eeprom | head
fi

# Check I2C bus for EEPROM chip
sudo i2cdetect -y -r 0
# Should show 'UU' or a device at address 0x50
```

**Test EEPROM Write Capability:**
```bash
# Locate EEPROM nvmem device (as used by beagle-tester on current kernels)
EEPROM_NVMEM=$(find /sys/bus/nvmem/devices -maxdepth 2 -type f -name nvmem 2>/dev/null | grep -i eeprom | head -n 1)

if [ -z "$EEPROM_NVMEM" ] || [ ! -e "$EEPROM_NVMEM" ]; then
    echo "ERROR: EEPROM nvmem node not found under /sys/bus/nvmem/devices."
    echo "       Make sure the EEPROM driver is loaded and check beagle-tester's EEPROM path."
    exit 1
fi

echo "Using EEPROM device: $EEPROM_NVMEM"

# Backup current EEPROM contents first
sudo dd if="$EEPROM_NVMEM" of=~/eeprom_backup.bin

# Write test data to end of EEPROM (safe area)
echo -n "TEST" | sudo dd of="$EEPROM_NVMEM" bs=1 seek=244 conv=notrunc

# Read back
sudo hexdump -C "$EEPROM_NVMEM" | grep TEST

# If successful, EEPROM write works
# Restore backup:
sudo dd if=~/eeprom_backup.bin of="$EEPROM_NVMEM"
```

**Common Causes:**
- Write protection enabled
- Permissions issues
- I2C bus errors
- EEPROM hardware failure

### 3. Logging Issues

#### No Logs Generated

**Check:**
```bash
# Verify log directory
ls -la /tmp/beagle-test*.log

# Check disk space
df -h /tmp

# Check permissions
ls -ld /tmp
```

#### Incomplete Logs

**Cause:** Test crashed before flushing logs

**Solutions:**
```bash
# Run beagle-tester with output redirection to capture all stdout/stderr
sudo beagle-tester /path/to/config.json 2>&1 | tee /tmp/beagle-test-debug.log

# Monitor log in real-time (separate terminal)
tail -f /tmp/beagle-test-debug.log
```

---

## Hardware-Specific Issues

### BeagleBone Black

**Common Issues:**
- HDMI cape conflicts with some test pins
- Power supply sensitivity

**Solutions:**
```bash
# Disable HDMI if needed
sudo nano /boot/uEnv.txt
# Add: disable_uboot_overlay_video=1

# Reboot
sudo reboot
```

### BeagleBone Blue

**Common Issues:**
- Battery power vs USB power differences
- Built-in sensors interfere with GPIO tests

**Notes:**
- Ensure battery is charged for full testing
- Some GPIO pins shared with onboard peripherals

### BeagleBone AI

**Common Issues:**
- Higher power requirements
- Temperature-related throttling

**Solutions:**
```bash
# Check temperature
cat /sys/class/thermal/thermal_zone*/temp

# Monitor CPU frequency
watch -n 1 cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_cur_freq
```

---

## Advanced Debugging

### 1. Enable Debug Logging

```bash
# Run beagle-tester with output redirection
sudo beagle-tester /path/to/config.json 2>&1 | tee /tmp/beagle-test-debug.log

# Monitor log in real-time (separate terminal)
tail -f /tmp/beagle-test-debug.log
```

### 2. Kernel Messages

```bash
# Watch kernel logs during test
sudo dmesg -w

# Check for errors after test
dmesg | grep -i error
dmesg | grep -i fail
```

### 3. System Resource Monitoring

```bash
# Monitor CPU, memory, I/O
top
htop  # if installed

# Check I/O wait
iostat -x 1

# Memory details
free -h
cat /proc/meminfo
```

### 4. Network Debugging

```bash
# Capture network traffic
sudo tcpdump -i any -w /tmp/network-capture.pcap

# Monitor wireless
sudo iw dev wlan0 station dump  # if using iw tools
# Or using ConnMan (default for this project):
sudo connmanctl services
```

### 5. Generate Debug Report

Use this script to collect comprehensive debug information:

```bash
#!/bin/bash
# debug-report.sh - Collect beagle-tester debug information

REPORT_FILE="/tmp/beagle-debug-report-$(date +%Y%m%d-%H%M%S).txt"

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
    echo "Last recorded Beagle-Tester version (from /tmp/results.json, if available):"
    grep -E '"version"' /tmp/results.json 2>&1 || echo "No version info found in /tmp/results.json"
    echo ""
    echo "Source version (if available):"
    git -C /opt/source/beagle-tester describe --always --dirty --tags 2>&1
    echo ""
    
    echo "=== Network ==="
    ip addr show
    ip route show
    echo ""
    sudo connmanctl state
    sudo connmanctl services
    echo ""
    
    echo "=== Test Results ==="
    if [ -f /tmp/results.json ]; then
        cat /tmp/results.json
    else
        echo "No results.json found"
    fi
    echo ""
    
    echo "=== Recent Logs ==="
    ls -lh /tmp/beagle-test*.log 2>&1
    echo ""
    if ls /tmp/beagle-test*.log 1> /dev/null 2>&1; then
        tail -100 /tmp/beagle-test*.log
    fi
    echo ""
    
    echo "=== EEPROM ==="
    # Try to find EEPROM nvmem device
    if [ -e /sys/bus/i2c/devices/0-0050/eeprom ]; then
        EEPROM_NODE="/sys/bus/i2c/devices/0-0050/eeprom"
    else
        EEPROM_NODE="$(find /sys/bus/nvmem/devices -type f -name nvmem 2>/dev/null | head -n 1)"
    fi
    if [ -n "$EEPROM_NODE" ] && [ -e "$EEPROM_NODE" ]; then
        echo "Using EEPROM node: $EEPROM_NODE"
        ls -l "$EEPROM_NODE" 2>&1
        sudo hexdump -C "$EEPROM_NODE" 2>&1 | head -5
    else
        echo "EEPROM node not found under /sys/bus/i2c/devices/0-0050 or /sys/bus/nvmem/devices"
    fi
    echo ""
    
    echo "=== I2C Devices ==="
    sudo i2cdetect -y -r 0 2>&1
    echo ""
    
    echo "=== USB Devices ==="
    lsusb 2>&1
    echo ""
    
    echo "=== Recent dmesg ==="
    dmesg | tail -100
    echo ""
    
    echo "=== Disk Usage ==="
    df -h
    echo ""
    
    echo "=== Memory ==="
    free -h
    echo ""
    
} > "$REPORT_FILE"

echo "Debug report saved to: $REPORT_FILE"
cat "$REPORT_FILE"
```

### 6. Core Dump Analysis

If beagle-tester crashes:

```bash
# Enable core dumps
ulimit -c unlimited

# Run test
sudo beagle-tester /path/to/config.json

# If crash occurs, analyze core dump
gdb beagle-tester core
# In gdb:
# (gdb) bt          # backtrace
# (gdb) info locals # local variables
# (gdb) quit
```

### 7. Strace for System Call Debugging

```bash
# Trace system calls
sudo strace -f -o /tmp/beagle-strace.log beagle-tester /path/to/config.json

# Analyze trace
less /tmp/beagle-strace.log

# Look for failed system calls
grep -E "= -1|ENOENT|EPERM|EACCES" /tmp/beagle-strace.log
```

---

## Getting Help

### 1. Before Asking for Help

Run the debug report script above and have the following information ready:

**Essential Information Checklist:**
- [ ] **Board model** (BeagleBone Black, Blue, AI, AI-64, etc.)
- [ ] **Beagle-tester build info** (e.g. `git describe --always` in the beagle-tester source tree, or the version string from `/tmp/results.json` after a test run)
- [ ] **OS version** (`cat /etc/debian_version`)
- [ ] **Test configuration** (your config.json)
- [ ] **Test results** (`/tmp/results.json`)
- [ ] **Logs** (any `/tmp/beagle-test*.log` files)
- [ ] **Steps to reproduce** (exact commands run)
- [ ] **Expected vs actual behavior**
- [ ] **Debug report** (from script above)

### 2. Support Channels

#### BeagleBoard Forums
- **URL:** https://forum.beagleboard.org/
- **Best for:** General BeagleBoard questions, hardware issues
- **Tips:**
  - Search existing threads first
  - Post in appropriate category
  - Include board model in title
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
- [ ] **Beagle-tester build info** (e.g. `git describe --always` in the beagle-tester source tree, or the version string from `/tmp/results.json` after a test run)
- [ ] **OS version** (`cat /etc/debian_version`)
- [ ] **Complete error message or log output**
- [ ] **What you were trying to do**
- [ ] **What actually happened**
- [ ] **Steps you've already tried**

**Helpful Additional Information:**
- Debug report from script above
- Relevant portions of /tmp/results.json
- Network configuration
- EEPROM contents (first few lines of hexdump)
- Output of `dmesg | tail -50`

---

## Reset and Reinstall

If all else fails, try a clean reinstall:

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

# Confirm source version that was built
git -C /opt/source/beagle-tester describe --always --dirty --tags

# Optionally record the installed binary hash
sha256sum "$(which beagle-tester)"
```

---

## Additional Resources

- **BeagleBoard Documentation:** https://docs.beagleboard.org/
- **Beagle-tester Repository:** https://github.com/beagleboard/beagle-tester
- **BeagleBoard Forums:** https://forum.beagleboard.org/
- **Linux I2C Documentation:** https://www.kernel.org/doc/Documentation/i2c/
- **ConnMan Documentation:** https://01.org/connman (for WiFi/network troubleshooting)

---

## Appendix: Common Error Messages

### "Failed to open EEPROM"
- Check EEPROM device exists in `/sys/bus/nvmem/devices` or `/sys/bus/i2c/devices`
- Verify permissions allow read/write
- Check I2C bus with `i2cdetect`

### "Network test timeout"
- WiFi timeout: ~10 seconds
- Ethernet timeout: ~2 seconds
- Check network connectivity manually
- Verify config has correct network settings

### "GPIO test failed"
- Some pins may be in use by other peripherals
- Check device tree overlays
- Verify no cape conflicts

### "USB enumeration failed"
- Remove all USB devices and retry
- Check USB power supply
- Review `dmesg` for USB errors

---

*Last Updated: January 2026*
