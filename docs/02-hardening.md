# Hardening the host

After the first installation, before starting to play around with Proxmox and adding VMs, I had to harden the OS.

## Listening ports

First of all, I looked at which ports were listening with `ss -tulnp`. I found multiple ports, then I looked into each one to see whether I was going to use it or not. If not, I removed it.

| Port | Service | What it does | Listens on | Decision |
|---|---|---|---|---|
| 8006 | pveproxy | Web UI and API | network | keep |
| 22 | sshd | SSH | network | keep |
| 85 | pvedaemon | Does the root actions for pveproxy | localhost | keep |
| 25 | postfix | Sends notification emails | localhost | keep |
| 111 | rpcbind | Only needed for NFS v3 | network | removed |
| 3128 | spiceproxy | SPICE console | network | removed |

I don't have a NAS with NFS and the noVNC console through 8006 is enough for servers, so I don't need SPICE:

```bash
systemctl disable --now rpcbind.service rpcbind.socket
systemctl disable --now spiceproxy
```

The socket has to be disabled too, otherwise systemd keeps port 111 open and starts rpcbind again on the first connection.

Now only 22 and 8006 are reachable from the network.

## Users and 2FA

I don't use `root@pam` every day. I created my own user in the Proxmox realm (`@pve`) with the `Administrator` role.

Then I opened the web interface as an admin and added 2FA (TOTP) on my user and on root, with recovery keys.

TOTP doesn't need any connection between my phone and Proxmox. The QR code shares a secret once, then both compute a code from that secret and the current time every 30 seconds. That's why the clock has to be right.

## SSH with keys only

2FA only protects the web interface and the API, not SSH. So I switched SSH to keys only, with a passphrase on the key, and disabled password login: [10-hardening.conf](../configs/ssh/10-hardening.conf).

## Known risks

Things I know and accept for now:

- Every device on my LAN can reach 22 and 8006. 2FA and SSH keys still protect them.
- No VM goes on `vmbr0` (my LAN), otherwise a compromised VM could reach the web UI.
- No backups outside the machine yet.
- No alert when someone logs in.
