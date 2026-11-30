# Firewall

I first wanted to use UFW, but I kept only the Proxmox firewall. Both write rules in iptables, so they would overwrite each other, and UFW doesn't know anything about the VMs and bridges.

## How it's set up

The Proxmox firewall has three levels: Datacenter, node and VM. Datacenter rules apply to every Proxmox host but not to the VMs. I put my rules there so a second node would get them too.

- Input policy DROP, output policy ACCEPT
- An alias for my LAN, and two rules: web UI (8006) and SSH from the LAN
- Blocked traffic is logged on the node (`log_level_in: info`)

Example: [cluster.fw.example](../configs/firewall/cluster.fw.example)

## Logging

The accept rules are on `nolog`. If I log them, every click on the web UI ends up in the log and I can't see the real drops anymore. What I want to see in the firewall log is what gets blocked.

Accepted logins are already logged by the services themselves:

```bash
journalctl -u ssh | grep Accepted
journalctl -u pvedaemon | grep "successful auth"
```

## What I learned

I tested from my PC: 8006 and 22 open, 3128 blocked and showing up in the log.

Even without my rules, Proxmox keeps 8006 and 22 open for the local network (the `management` ipset), so you don't lock yourself out when you enable it. My LAN rules just make it visible.

The first drops I saw in the log had no port. They were pings, and ICMP has no ports, only a type (`TYPE=8` is an echo request).
