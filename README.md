# Linux Virtualization & Networking Lab

A home lab where I practice Linux administration, virtualization, networking and basic security hardening using an Ubuntu VM in Oracle VirtualBox.

## Environment
| Item | Details |
|---|---|
| Host | Windows desktop PC |
| Hypervisor | Oracle VirtualBox |
| Guest | Ubuntu Linux VM (`lsb_release -a`: [VERIFY VERSION]) |
| Tools | OpenSSH Server, UFW, Nmap, ip, ping, ifconfig, traceroute, netstat |
| SSH clients | Windows PowerShell and Command Prompt, from a desktop and a laptop |

## Network design
The VM has two VirtualBox adapters:

1. **Bridged Adapter** (originally NAT): puts the VM on my home network so my laptop can reach it.
2. **Host-only Adapter**: a private network between the desktop and the VM, with no internet access by itself.

| Interface | Subnet | Purpose |
|---|---|---|
| Bridged (`enp0s3`) | home LAN, 192.168.1.0/24 | Laptop to VM |
| Host-only (`enp0s8`) | 192.168.56.0/24 | Desktop to VM |

> Addresses are from my original setup, not static assignments. [RE-VERIFY WITH `ip a` BEFORE PUBLISHING]

![Network adapters](screenshots/virtualbox-adapters.png)

## Remote access with SSH
I administer the VM from a terminal on both my desktop (over host-only) and my laptop (over the home network).

```powershell
ssh <user>@<vm-host-only-ip>    # desktop
ssh <user>@<vm-lan-ip>          # laptop
```

![SSH session](screenshots/ssh-session.png)

## Firewall (UFW)
- Default policy: deny incoming
- Allowed SSH (TCP 22) only from specific source IPs: my desktop's host-only address and my laptop's address
- Logging enabled (`sudo ufw logging low`)

```bash
sudo ufw allow from <desktop-host-only-ip> to any port 22 proto tcp
sudo ufw allow from <laptop-ip> to any port 22 proto tcp
sudo ufw delete allow from 192.168.56.0/24 to any port 22 proto tcp
```

UFW matches source IP addresses, not device identities, so this narrows access but is not authentication.

```text
[PASTE OUTPUT OF: sudo ufw status numbered]
```

## SSH key authentication
I created a separate Ed25519 key pair on each Windows device. Private keys stay on their own device, and each public key is appended to `~/.ssh/authorized_keys` on the VM (permissions 700 on `~/.ssh`, 600 on `authorized_keys`).

```powershell
ssh-keygen -t ed25519 -C "desktop-ubuntu-lab"
```

I tested key-only login from both devices:

```powershell
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no <user>@<vm-ip>
```

### Disabling SSH password login
[INCLUDE ONLY AFTER YOU CONFIRM IT. Otherwise write "Planned next step".]

```text
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
```

```bash
sudo sshd -t
sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication) '
```

[PASTE OUTPUT AND THE FAILED PASSWORD-ONLY TEST]

## Troubleshooting log
### 1. Misreading firewall logs
I saw packets from my router (192.168.1.1) in the UFW log while debugging a failed laptop SSH connection and first assumed they were my laptop. The entries showed `DST=224.0.0.1` and `PROTO=2`, which are IGMP multicast packets from the router, unrelated to SSH. Lesson: for blocked SSH, look for `[UFW BLOCK]`, `PROTO=TCP` and `DPT=22`.

```bash
sudo journalctl -k -f | grep UFW
```

### 2. UFW blocks vs. AppArmor denials
Both appeared in terminal output. UFW messages are network blocks, while AppArmor `DENIED` messages are application permission events, so they have different causes and fixes.

### 3. Ping from the VM to the host got no replies
`ping 192.168.56.1` from the VM showed no replies even though SSH worked. Windows Firewall dropping ICMP was my hypothesis, and I enabled dropped-packet logging on the host to check. [ADD RESULT ONCE YOU TEST IT, OR MARK AS UNRESOLVED]

### 4. PowerShell vs. Command Prompt syntax
`$env:USERPROFILE` and `Get-Content` in PowerShell, `%USERPROFILE%` and `type` in Command Prompt.

## Nmap
[ADD A REAL SCAN. Example: `nmap -sV <vm-ip>`, run once before and once after a firewall change, with output pasted below and one sentence on what changed.]

## Next steps
- Confirm key-only SSH and document the results
- Add a second VM and test traffic between the two
- Export the VM as an OVA for backup
- Monitor home-network traffic

## Security note
Private keys, passwords and public IP addresses are not included in this repo.
