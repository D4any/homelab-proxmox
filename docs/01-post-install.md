# Post-install

## Repositories

Out of the box Proxmox uses the enterprise repositories, which need a paid subscription, so updates failed with a 401 error. I disabled the enterprise repos (Proxmox and Ceph, I don't need Ceph on a single node) and added the no-subscription one.

## Updates

I saw that updates are not installed automatically. Proxmox only checks every night what is available. So I installed `unattended-upgrades` and focused it on Debian security updates only: [52unattended-upgrades-local](../configs/apt/52unattended-upgrades-local).

Proxmox packages, the kernel and Tailscale stay manual. I update them with `apt full-upgrade` and not `apt upgrade`, because new kernels can need new dependencies. No automatic reboot, I choose when.

## Storage

The installer splits the SSD between the system (`local`) and the VM disks (`local-lvm`). I added the 2 TB HDD as a directory storage called `hdd` for backups, ISOs and templates. VM disks stay on the SSD because it is faster.

## Clock

After the install I had a lot of `RRD update error` in the logs. The clock was one hour ahead: the PC was on Windows before, and Windows stores local time in the BIOS while Linux expects UTC. Once NTP synced, `timedatectl` showed `RTC in local TZ: no` and the errors stopped.
