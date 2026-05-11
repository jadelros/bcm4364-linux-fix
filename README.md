# bcm4364-linux-fix
# BCM4364 WiFi Fix for Ubuntu/Linux (Apple T2 Macs)

Fix for Broadcom BCM4364 WiFi issues on Ubuntu/Linux using the `brcmfmac` driver and Apple firmware.

---

# Problem

The WiFi adapter is detected but no networks appear.

Common symptoms:

```bash
nmcli device wifi list
```

returns empty output.

Other common errors:

```text
Invalid exchange (-52)
Invalid argument (-22)
Direct firmware load failed
txcap_blob failed
clm_blob failed
brcmf_p2p_set_firmware
p2p-dev-wlp2s0 type 10 failed
```

---

# Affected Hardware

- Broadcom BCM4364/3
- Apple T2 Macs
- iMac19,2
- MacBookPro16,x
- Other Apple Broadcom PCIe devices

Driver:

```text
brcmfmac
```

---

# Diagnose

Check if the adapter exists:

```bash
iw dev
```

Check WiFi devices:

```bash
nmcli device
```

Check firmware/driver logs:

```bash
sudo dmesg | grep brcm
```

or:

```bash
sudo journalctl -k -b | grep -i brcm
```

---

# Root Cause

The Linux kernel loads the Broadcom device partially, but the BCM4364 firmware crashes during scan initialization because:

- missing Apple firmware blobs
- incompatible `txcap_blob`
- broken P2P initialization
- kernel regressions in newer kernels (7.x)

---

# Solution

## 1. Install required packages

```bash
sudo apt update
sudo apt install git git-lfs linux-firmware -y
```

---

## 2. Enable Git LFS

```bash
git lfs install
```

---

## 3. Download Apple firmware

```bash
cd /tmp

GIT_LFS_SKIP_SMUDGE=0 git clone https://github.com/AdityaGarg8/Apple-Firmware.git
```

---

## 4. Copy BCM4364 firmware

```bash
cd /tmp/Apple-Firmware/lib/firmware/brcm/

sudo cp brcmfmac4364* /lib/firmware/brcm/
```

---

## 5. Disable problematic P2P mode

Create:

```bash
echo "options brcmfmac p2pon=0" | sudo tee /etc/modprobe.d/brcmfmac.conf
```

---

## 6. Remove broken txcap blob (if present)

```bash
sudo mv /lib/firmware/brcm/brcmfmac4364b2-pcie.txcap_blob \
/lib/firmware/brcm/brcmfmac4364b2-pcie.txcap_blob.bak
```

---

## 7. Rebuild initramfs

```bash
sudo update-initramfs -u
```

---

## 8. Reboot

```bash
sudo reboot
```

---

# Verify

Check if WiFi networks now appear:

```bash
nmcli device wifi list
```

Expected:

```text
SSID              MODE   CHAN  RATE
MyWiFi            Infra  36    ...
```

---

# Working dmesg Output

Successful firmware load should show:

```text
brcmfmac: brcmf_c_process_txcap_blob: TxCap blob found, loading
```

and no more:

```text
Invalid exchange (-52)
```

---

# Notes

## Kernel Compatibility

This issue is much more common on:

```text
7.x kernels
```

Stable kernels (6.8 LTS) usually work better.

---

# Useful Commands

Restart WiFi stack:

```bash
sudo systemctl stop NetworkManager

sudo ip link set wlp2s0 down

sudo modprobe -r brcmfmac brcmutil cfg80211

sudo modprobe cfg80211
sudo modprobe brcmutil
sudo modprobe brcmfmac

sudo systemctl start NetworkManager
```

---

# Keywords

- BCM4364 Linux
- brcmfmac invalid exchange -52
- Ubuntu Broadcom WiFi fix
- BCM4364 no networks found
- txcap_blob failed
- Apple T2 Linux WiFi
- brcmfmac p2pon=0
- Broadcom BCM4364 Ubuntu

---

# License

MIT
