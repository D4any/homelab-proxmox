# homelab-proxmox

I had an old gaming PC I wasn't using anymore, so I thought why not turn it into my own homelab with Proxmox. The idea is to build things that interest me and understand how they work, mostly around networking and security.

## What I built

- Proxmox VE 9 on a single node: SSD for the system and the VMs, 2 TB HDD for backups and ISOs
- Hardened host: unused services disabled, only SSH and the web UI exposed, 2FA (TOTP), SSH with keys only
- Proxmox firewall with a default DROP policy and logging of what gets blocked
- Remote access with Tailscale, no port opened on my router, filtered by both Tailscale ACLs and the Proxmox firewall
- Automatic security updates (Debian security only)
- Network segmentation: a separate VLAN aware bridge for the VMs behind a pfSense VM, with the host only in a management VLAN

Still figuring out how I can monitor my Proxmox host.

## Problems I ran into

**Tailscale was bypassing my firewall.** My rules only allowed the LAN, but the web UI was still reachable through Tailscale and nothing showed up in the logs. Looking at `iptables`, I saw that Tailscale adds its own chain before the Proxmox one and accepts everything coming from `tailscale0`. I turned that off with `--netfilter-mode=off` so the Proxmox firewall decides. [Details](docs/04-tailscale.md)

**Reaching pfSense remotely.** pfSense only allows its web UI from the LAN side, and I was away with only Tailscale access to the host. Instead of opening the WAN or adding an admin VM, I created a management VLAN where only the host and pfSense have an IP, and I reach the web UI with an SSH tunnel. [Details](docs/05-network.md)

**UFW or the Proxmox firewall.** I first wanted to use UFW, but both write rules in iptables and would overwrite each other. I kept only the Proxmox firewall. [Details](docs/03-firewall.md)

**Clock one hour ahead.** Lots of `RRD update error` after the install. The PC was on Windows before, and Windows stores local time in the BIOS while Linux expects UTC. [Details](docs/01-post-install.md)

## Docs

1. [Post-install](docs/01-post-install.md)
2. [Hardening the host](docs/02-hardening.md)
3. [Firewall](docs/03-firewall.md)
4. [Tailscale](docs/04-tailscale.md)
5. [Network](docs/05-network.md)

Config examples are in [configs/](configs/). IPs, usernames and device names are replaced with placeholders.
