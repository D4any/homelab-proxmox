# Network

## How I thought about segmentation

Before creating any VM, I thought about how to separate them. My Proxmox host and my home devices are on my home LAN (`vmbr0`), and I don't want a VM to be on the same network as them. If a VM gets compromised, it should not be able to reach the Proxmox web UI or my PC.

So the idea is to isolate the VMs as much as possible:

- `vmbr0`: my home LAN, where the Proxmox host has its IP
- `vmbr1`: a new bridge only for the VMs

## The bridge for the VMs

I created `vmbr1` without any physical port, and the host has no IP on it, except in the management VLAN (see below). A VM on `vmbr1` has nothing to talk to on the host side.

```
auto vmbr1
iface vmbr1 inet manual
        bridge-ports none
        bridge-stp off
        bridge-fd 0
        bridge-vlan-aware yes
        bridge-vids 2-4094
        ipv6-addrgen off
```

The bridge is VLAN aware, so later I can split it into several networks without creating a new bridge each time. On a VLAN aware bridge, a VM without a VLAN tag can see all the VLANs, so every VM gets its tag.

Even without an IPv4, the host still had an IPv6 link-local address (`fe80::`) on `vmbr1`, so it was reachable from the untagged network. `ipv6-addrgen off` removes it.

## pfSense

pfSense is the only VM with a foot in both bridges:

- WAN on `vmbr0` (my home LAN)
- its second NIC on `vmbr1`, without a VLAN tag, so it can receive any VLAN. For now it only has the management VLAN (`vtnet1.99`). Each VLAN I add later will get its own interface on pfSense.

The VMs will have to go through pfSense to reach another VLAN or the internet, so that's where the filtering will happen.

## Managing pfSense remotely

After the install, pfSense only allows its web UI from the LAN side. I wasn't at home, I only had access to the Proxmox host through Tailscale, and the host had no IP on `vmbr1`. So I had no way to reach it.

I thought about three options:

1. **Open the web UI on the WAN** and reach it with an SSH tunnel through the host. To add the rule I would have had to turn off the pfSense filtering for a few minutes, and the admin page would stay open on the WAN side. I didn't want that.
2. **A VM only for admin (a bastion)** in the VM network. It's a common setup, but with 16 GB of RAM it's not worth it for me, and it's one more machine to update and secure.
3. **A management VLAN.** That's the one I chose.

I created VLAN 99 for management. On pfSense, the LAN interface became `vtnet1.99`, so the default anti-lockout rule protects it. I did it all from the pfSense console, without touching the WAN. On the host, I added an interface only in this VLAN, without a gateway:

```
auto vmbr1.99
iface vmbr1.99 inet static
        address <PVE_MGMT_IP>/24
```

Now I reach the web UI with an SSH tunnel through the host:

```
ssh -L 8443:<PFSENSE_MGMT_IP>:443 root@<PVE_TS_IP>
```

The WAN stays closed, "Block private networks" is still on, and the filtering was never turned off.

Giving the host an IP on `vmbr1` goes against what I said above, so I thought about it. If pfSense gets compromised, it already has a foot in `vmbr0` where the host has its IP, so the VLAN doesn't add any risk there. The real risks are config mistakes: a VM without a tag, or a pfSense rule too wide that lets a VLAN reach the management one. And the Proxmox firewall (DROP policy) is still behind.
