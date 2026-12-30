# Cybersecurity Home Lab (Proxmox VE)

A home server I built from new and reused parts for practicing networking, system administration and security. It currently runs network-level ad blocking and private remote access, each in its own container.

> Addresses in this repo are examples, not my real network. Passwords, keys and login links are left out.

## Hardware and platform

- Self-built PC: 6-core CPU, 16 GB RAM, wired Ethernet
- Bought new: motherboard, RAM and power supply
- Reused: a CPU from another computer, and the SSD from a Surface Pro that I opened up
- Type 1 hypervisor: Proxmox VE 9.3, installed directly on the PC with no other operating system underneath
- Containers: Debian 13 (LXC, unprivileged), 1 core, 512 MB RAM and 8 GB disk each

## Services

| Service | What it does | Status |
|---|---|---|
| Pi-hole | Blocks ads and trackers by filtering DNS lookups | Working on my Mac; network-wide setup in progress |
| Tailscale | Private remote access without opening router ports | Running |
| OPNsense | Firewall to isolate the lab | Planned |
| Wazuh | Security monitoring (SIEM) | Planned |
| Kali Linux | Security testing machine | Planned |

## How it fits together

```mermaid
flowchart LR
    phone[Phone away from home] -. encrypted Tailscale connection .-> ts
    mac[Mac] -- DNS lookups --> ph
    subgraph server[Proxmox VE server]
        ph[Pi-hole container]
        ts[Tailscale container]
    end
    ph -- allowed lookups --> dns[Public DNS server]
    ts --> lan[Home network]
```

Only DNS lookups go through Pi-hole. Web traffic still goes straight through the router.

## What I did

1. Built the PC from the new and reused parts above.
2. Turned it into a server by installing Proxmox VE from a USB drive and giving it a fixed address.
3. Created a separate Proxmox user with admin access, so I don't use `root` for everyday work.
4. Built a Debian container with a static IP and installed Pi-hole.
5. Tested Pi-hole with `nslookup`, then pointed my Mac's DNS at it.
6. Built a second container for Tailscale and set it up to share the home network's route.

## Problems I solved

- **"Temporary failure resolving"** looked like a DNS problem, but the real cause was a wrong gateway.
- **Tailscale wouldn't start** because its container had no access to the network tunnel device.

The full steps are in [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## What I learned

- An error message shows the symptom, not always the cause. Pinging an IP address before a name separates network problems from DNS problems.
- A container's gateway is the router's address, not the container's own.
- Containers are isolated by default, so hardware such as a tunnel device has to be passed in.
- Testing a DNS change on one computer first avoids breaking the internet for the whole house.

## Next steps

- [ ] Use Pi-hole for the whole network (my router's app currently gives an error when I set it)
- [ ] Add OPNsense to separate the lab from the home network
- [ ] Add Wazuh for monitoring
- [ ] Add a Kali Linux machine and practice targets
