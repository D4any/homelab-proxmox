# Tailscale

I wanted to manage Proxmox from outside without opening any port on my router. Tailscale creates an outgoing WireGuard connection, so nothing is exposed.

I installed it on the host and not in a VM. If my remote access goes through a VM and that VM crashes, I lose access to the only thing that could fix it. Admin access should only depend on the host.

I installed it from the official repo so it updates with the rest of the system, with `--accept-dns=false` because otherwise Tailscale rewrites `/etc/resolv.conf`, which Proxmox manages. I don't use Tailscale SSH (it would replace my SSH keys) and the host is not a subnet router or exit node.

## The firewall bypass

At the beginning, Tailscale was bypassing the Proxmox firewall. My rules only allowed the LAN, but `https://<PVE_TS_IP>:8006` still opened, and there was nothing in the firewall log. I didn't really understand the problem.

Then by looking at iptables I understood:

```bash
iptables -S INPUT
iptables -S ts-input
```

Tailscale adds its own chain `ts-input` before the Proxmox one and accepts everything coming from `tailscale0`. So the packets never reached the Proxmox rules, because Tailscale let them pass just before. Same problem as UFW: two tools managing the same firewall.

So I ran:

```bash
tailscale up --accept-dns=false --netfilter-mode=off
```

Now Tailscale doesn't touch iptables anymore and the Proxmox firewall decides. I added two rules (8006 and SSH) allowing only my PC's Tailscale IP.

My first try didn't work because I copied the LAN rules and the destination was still the LAN IP. `iptables -S | grep 8006` showed it. To check the fix, I set the rule to REJECT for a moment: the page was blocked and the drop showed up in the log.

## ACL

Tailscale ACLs are applied by Tailscale itself, not by iptables, so they still work with `netfilter-mode=off`. The default policy allows everything to everything. Mine only allows my PC to reach Proxmox on 8006 and 22: [policy.hujson](../configs/tailscale/policy.hujson).

That gives two independent layers. If my Tailscale account gets compromised, the Proxmox firewall still blocks the rest.

Key expiry is disabled on Proxmox so it doesn't leave the tailnet after 180 days, and kept on my PC so its access expires if it gets stolen.
