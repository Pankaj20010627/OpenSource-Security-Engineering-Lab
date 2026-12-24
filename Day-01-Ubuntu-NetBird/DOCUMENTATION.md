# Day 01 — Ubuntu Server and NetBird

## Objective
Establish the Linux server foundation for the Open-Source Security Engineering Lab and install NetBird for private, encrypted connectivity between authorised lab devices.

## Environment
- Guest OS: Ubuntu Server 24.04.5 LTS
- Hypervisor: QEMU/KVM through GNOME Boxes
- Networking: NetBird (WireGuard-based mesh networking)
- Host: HP Victus running Ubuntu Linux

> **Status accuracy:** Ubuntu Server installation and NetBird installation have been reported complete. NetBird service health, management connectivity, peer connectivity, and end-to-end reachability must be verified before being marked successful.

## Implementation record

### 1. Ubuntu Server
Ubuntu Server 24.04.5 LTS was installed as the initial lab server. It will act as the foundation for later infrastructure and security-monitoring services.

### 2. NetBird
NetBird was installed on the Ubuntu Server VM to provide secure private connectivity with enrolled lab peers.

### 3. Verification commands
Run these inside the Ubuntu Server VM and retain sanitised output.

Check the service:
```bash
sudo systemctl status netbird --no-pager
sudo systemctl is-active netbird
```

Check NetBird connection and peers:
```bash
sudo netbird status
sudo netbird status -d
```

Inspect network interfaces and routes:
```bash
ip -brief address
ip route
```

Check DNS and internet reachability:
```bash
getent hosts google.com
ping -c 4 1.1.1.1
ping -c 4 google.com
```

Check peer reachability (replace the placeholder with an authorised peer's NetBird IP):
```bash
ping -c 4 <PEER_NETBIRD_IP>
```

ICMP may be blocked by host firewalls or NetBird network policies. A failed ping alone does not prove that the tunnel is down; check peer status and test an explicitly permitted service where appropriate.

## Intended architecture
```text
Authorised lab devices
        |
   NetBird network
        |
 Ubuntu Server VM
        |
 Future Docker workloads
        |
 Wazuh | Suricata | Zeek
```

## Security considerations
- Enrol only devices that are owned by the lab operator or explicitly authorised.
- Apply least-privilege NetBird access policies; do not expose all peers by default.
- Keep management credentials, setup keys, private keys, and access tokens out of Git.
- Use sanitised command output and screenshots as evidence.
- Keep vulnerable test systems isolated from production networks.

## Current status
| Item | Status |
|---|---|
| Ubuntu Server installed | Complete (reported) |
| NetBird package installed | Complete (reported) |
| NetBird service active | Awaiting verification |
| Management connection established | Awaiting verification |
| Peer-to-peer connectivity | Awaiting verification |
| Internet/DNS connectivity | Awaiting verification |

## Next milestone
Verify the service and peer connectivity, then install Docker Engine and the Docker Compose plugin. Add Wazuh only after checking available RAM, CPU, and storage.

## Change log
- Day 01: Ubuntu Server installed and NetBird installation completed (reported).
