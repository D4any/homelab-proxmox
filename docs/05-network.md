# Network

## How I thought about segmentation

Before creating any VM, I thought about how to separate them. My Proxmox host and my home devices are on my home LAN (`vmbr0`), and I don't want a VM to be on the same network as them. If a VM gets compromised, it should not be able to reach the Proxmox web UI or my PC.

So the idea is to isolate the VMs as much as possible:

- `vmbr0`: my home LAN, where the Proxmox host has its IP
- `vmbr1`: a new bridge only for the VMs

## The bridge for the VMs

I created `vmbr1` without any IP and without any physical port. The host doesn't have an IP on it, so a VM on `vmbr1` has nothing to talk to on the host side.

```
auto vmbr1
iface vmbr1 inet manual
        bridge-ports none
        bridge-stp off
        bridge-fd 0
        bridge-vlan-aware yes
        bridge-vids 2-4094
```

The bridge is VLAN aware, so later I can split it into several networks without creating a new bridge each time. On a VLAN aware bridge, a VM without a VLAN tag can see all the VLANs, so every VM gets its tag.

## pfSense

pfSense is the only one with a foot in both bridges:

- WAN on `vmbr0` (my home LAN)
- LAN on `vmbr1` (the VMs)

Everything going in or out of the VM network goes through it, so that's where the filtering happens.
