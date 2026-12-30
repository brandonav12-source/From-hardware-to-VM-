# Troubleshooting log

December 2026. Addresses are examples: `192.168.1.1` is the router and `192.168.1.50` is the Pi-hole container.

## 1. "Temporary failure resolving" in the Pi-hole container

**Problem:** `apt update` and `apt install` failed, so I couldn't install Pi-hole.

```
Temporary failure resolving 'deb.debian.org'
```

**What I checked**

| Check | Result | What it told me |
|---|---|---|
| Set the container's DNS servers to `1.1.1.1` and `8.8.8.8` | Still failed | Probably not the DNS setting |
| `ping -c 3 8.8.8.8` in the container | `Network is unreachable` | The container had no route out, so it wasn't a DNS problem |
| `ping -c 3 8.8.8.8` on the Proxmox server | 0% packet loss | The server's own connection was fine |
| `pct config 100` on the server | `gw=192.168.1.50`, `ip=192.168.1.50/24` | The gateway was the container's own address |

**Root cause:** I had entered the container's own IP address as its gateway. It should have been the router's address.

**Fix:** In Proxmox, under the container's **Network → net0**, the gateway needs to be the router:

```
ip=192.168.1.50/24
gw=192.168.1.1
```

Then restart the container:

```
pct shutdown 100
pct start 100
```

**Result:** The Pi-hole installer could download and run. I later confirmed that Pi-hole answers lookups and blocks an ad domain:

```
nslookup google.com 192.168.1.50
nslookup doubleclick.net 192.168.1.50
```

## 2. Tailscale wouldn't connect

**Problem:** `tailscale up` failed, even though the service had just started.

```
failed to connect to local tailscaled; it doesn't appear to be running
```

**What I checked**

```
systemctl status tailscaled --no-pager
ls -l /dev/net/tun
```

The second command returned `No such file or directory`.

**Root cause:** Tailscale needs the tunnel device `/dev/net/tun`, and the container didn't have it.

**Fix:** In Proxmox, open the container's **Resources → Add → Device Passthrough**, enter `/dev/net/tun`, then shut down and start the container.

**Result:** Tailscale came up.

## 3. Router won't accept Pi-hole as the network's DNS (open)

**Problem:** Pi-hole works on my Mac, but setting it as the custom DNS server in the Google Home app gives an error.

**Workaround:** Set the DNS server on each device instead. This also means a Pi-hole outage doesn't take the whole house offline.

**Status:** Still investigating.
