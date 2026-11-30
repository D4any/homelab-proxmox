# Post-install

## Repositories

Out of the box Proxmox uses the enterprise repositories, which need a paid subscription, so updates failed with a 401 error. I disabled the enterprise repos (Proxmox and Ceph, I don't need Ceph on a single node) and added the no-subscription one.

Proxmox doesn't install updates by itself, a daily job only checks what is available. I update with `apt full-upgrade` and not `apt upgrade`, because new kernels can need new dependencies.

## Storage

The installer splits the SSD between the system (`local`) and the VM disks (`local-lvm`). I added the 2 TB HDD as a directory storage called `hdd` for backups, ISOs and templates. VM disks stay on the SSD because it is faster.

## Clock

After the install I had a lot of `RRD update error` in the logs. The clock was one hour ahead: the PC was on Windows before, and Windows stores local time in the BIOS while Linux expects UTC. Once NTP synced, `timedatectl` showed `RTC in local TZ: no` and the errors stopped.
