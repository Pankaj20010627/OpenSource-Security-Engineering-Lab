# PoC 01 — NetBird Secure Connectivity

## Objective
Verify that the Ubuntu Server VM is connected to NetBird and has an authorised peer connected.

## Environment observed
- OS: Ubuntu 24.04.5 LTS
- Kernel: Linux 6.8.0-163-generic x86_64
- NetBird daemon / CLI: 0.85.2
- Profile: default
- FQDN: `ubuntuserver.netbird.cloud`

## Screenshot evidence

![NetBird status output](evidence/netbird-status.webp)

The screenshot above is the terminal evidence supplied for this PoC.

## Observed results

| Check | Screenshot output | Result |
|---|---|---|
| Management connection | Connected | PASS |
| Signal connection | Connected | PASS |
| Relay availability | 4/4 available | PASS |
| Overlay IPv4 | 100.90.227.200/16 | PASS |
| Overlay IPv6 | Assigned | PASS |
| Interface type | Kernel | Recorded |
| WireGuard port | 51820 | Recorded |
| SSH server | Enabled (1 active session) | Recorded |
| VNC server | Disabled | Recorded |
| Connected peers | 1/1 Connected | PASS |

## What this proves
The NetBird client reports that it is connected to the management and signal services, has all four relays available, has overlay IPv4 and IPv6 addresses, and sees its configured peer as connected.

## What is not yet proven
This screenshot alone does not prove:
- End-to-end application traffic or ICMP reachability to the peer.
- DNS resolution or general internet access.
- systemd service state or whether it is enabled at boot.

## Remaining validation commands

Run on Ubuntu Server and save the output:

```bash
sudo systemctl is-active netbird
sudo systemctl is-enabled netbird
ip -brief address
ip route
getent hosts google.com
ping -c 4 google.com
```

For an end-to-end peer test, use the authorised peer's NetBird IP:

```bash
ping -c 4 <PEER_NETBIRD_IP>
```

ICMP may be blocked by firewall or NetBird policy. If so, test a permitted application service and record that result.

## Security and evidence handling
Before making this repository public, review the screenshot for infrastructure details you do not want to disclose. The screenshot includes the lab FQDN, overlay IP addresses, and SSH session status. Never publish setup keys, access tokens, private keys, or passwords.

## Conclusion
**NetBird status verification: PASS**, based on the supplied screenshot. End-to-end peer traffic, DNS/internet connectivity, and service boot-state checks remain pending.
