# Server Prep Checklist
## PhoenixProtocol - GarageLab Infrastructure Baseline

**Server:** ______________________

**Model:** ______________________

**Hostname:** ______________________

**Date:** ______________________

**Prepared By:** Dao Technomancer

---

# Phase 1 - Physical Inspection

- [ ] Verify system powers on cleanly
- [ ] Verify all fans operational
- [ ] Inspect for dust buildup
- [ ] Inspect capacitors for damage
- [ ] Verify CMOS battery condition
- [ ] Verify power supplies operational
- [ ] Verify drive caddies installed
- [ ] Verify all memory recognized
- [ ] Label physical network interfaces

---

# Phase 2 - Firmware

## BIOS

- [ ] Record BIOS version
- [ ] Update BIOS if necessary
- [ ] Configure boot order
- [ ] Enable virtualization extensions
- [ ] Enable VT-d / IOMMU if supported

## Management Controller

- [ ] Verify iLO/IPMI access
- [ ] Record management IP
- [ ] Change default credentials
- [ ] Synchronize time settings

---

# Phase 3 - Storage Validation

## Inventory

```bash
lsblk
```

- [ ] Record all storage devices
- [ ] Record serial numbers

## SMART

```bash
smartctl -a /dev/sdX
```

- [ ] Check SMART status
- [ ] Check reallocated sectors
- [ ] Check pending sectors
- [ ] Check reported errors

## Filesystems

- [ ] Confirm storage layout
- [ ] Confirm mount points
- [ ] Confirm free space

---

# Phase 4 - Operating System

## Updates

- [ ] Configure repositories
- [ ] Disable enterprise repository if unused
- [ ] Enable no-subscription repository
- [ ] apt update
- [ ] apt full-upgrade
- [ ] Reboot
- [ ] Verify update success

## Documentation

```bash
pveversion
```

```bash
uname -a
```

```bash
cat /etc/os-release
```

- [ ] Save outputs

---

# Phase 5 - Network Validation

## Interface Inventory

```bash
ip addr
```

```bash
ip route
```

```bash
ethtool <interface>
```

- [ ] Identify all NICs
- [ ] Confirm link speed
- [ ] Confirm duplex
- [ ] Verify bridge configuration

## Connectivity

- [ ] Gateway reachable
- [ ] DNS operational
- [ ] Internet access verified
- [ ] Management network verified
- [ ] VLANs tested (if applicable)

---

# Phase 6 - Baseline Tooling

## Monitoring

```bash
apt install htop btop lm-sensors smartmontools
```

- [ ] Installed

## Hardware

```bash
apt install pciutils usbutils lshw
```

- [ ] Installed

## Networking

```bash
apt install tcpdump nmap ethtool dnsutils mtr-tiny
```

- [ ] Installed

## Administration

```bash
apt install tmux ncdu jq tree git curl wget
```

- [ ] Installed

---

# Phase 7 - Security Baseline

- [ ] Set root password
- [ ] Create administrative user
- [ ] Verify SSH configuration
- [ ] Enable key-based authentication
- [ ] Disable unused services
- [ ] Verify firewall status
- [ ] Document exposed ports

## Verification

```bash
ss -tulpn
```

```bash
systemctl --failed
```

---

# Phase 8 - Backup Readiness

- [ ] Install backup tooling
- [ ] Document backup targets
- [ ] Verify restore procedure
- [ ] Export configuration backups

## Proxmox

- [ ] Backup datastore configured
- [ ] Backup schedule documented
- [ ] Test restore completed

---

# Phase 9 - Baseline Documentation

Create and save:

```bash
lspci > lspci.txt
```

```bash
lsblk > lsblk.txt
```

```bash
ip addr > ip-addr.txt
```

```bash
ip route > ip-route.txt
```

```bash
pveversion > pveversion.txt
```

```bash
systemctl --failed > failed-services.txt
```

```bash
journalctl -p 3 -xb > boot-errors.txt
```

- [ ] Files archived
- [ ] Documentation committed to repository

---

# Phase 10 - Ready for Service

## Infrastructure

- [ ] Hypervisor validated
- [ ] Networking validated
- [ ] Storage validated
- [ ] Monitoring installed
- [ ] Backups configured
- [ ] Documentation complete

## Status

- [ ] Server accepted into production
- [ ] Server accepted into lab operations
- [ ] Additional remediation required

---

# Notes

## Hardware Findings

_________________________________________________________

_________________________________________________________

_________________________________________________________

## Remediation Actions

_________________________________________________________

_________________________________________________________

_________________________________________________________

## Future Upgrades

_________________________________________________________

_________________________________________________________

_________________________________________________________

---

Build. Protect. Endure.

Technical Stewardship Series
PhoenixProtocol Edition
