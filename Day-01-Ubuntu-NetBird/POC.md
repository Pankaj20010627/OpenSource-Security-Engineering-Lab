# PoC 01 — NetBird Secure Connectivity

## Objective
Validate that the Ubuntu Server VM is enrolled in NetBird and can communicate with an authorised lab peer over the private overlay network.

## Scope and prerequisites
- Ubuntu Server 24.04.5 LTS VM.
- NetBird installed.
- A second authorised device enrolled in the same NetBird network.
- Access to the Ubuntu VM terminal.
- Do not test against devices or networks without permission.

## Test procedure

### Test 1 — Service state
```bash
sudo systemctl is-active netbird
sudo systemctl status netbird --no-pager
```
**Pass condition:** systemd reports the service as active.

### Test 2 — NetBird connection and peer list
```bash
sudo netbird status
sudo netbird status -d
```
**Pass condition:** the client reports a connected management/management-plane state and shows the expected authorised peer(s). Record the actual output; do not infer success from installation alone.

### Test 3 — Overlay interface and address
```bash
ip -brief address
ip route
```
**Pass condition:** the NetBird interface is present and an overlay address is assigned.

### Test 4 — Peer reachability
Find the authorised peer's NetBird IP from the status output or NetBird admin interface, then run:
```bash
ping -c 4 <PEER_NETBIRD_IP>
```
**Pass condition:** replies are received, if ICMP is allowed by the peer firewall and NetBird policy. If ICMP is blocked, validate a permitted application port instead and document the method.

### Test 5 — Internet and DNS baseline
```bash
getent hosts google.com
ping -c 4 1.1.1.1
ping -c 4 google.com
```
**Pass condition:** DNS resolution and outbound connectivity work. These tests validate the VM's internet path, not NetBird peer connectivity.

## Evidence to capture
Save sanitised evidence under `Day-01-Ubuntu-NetBird/evidence/`:
1. `01-netbird-service.png` — service state.
2. `02-netbird-status.png` — connection and peer status.
3. `03-overlay-interface.png` — interface and assigned overlay IP (redact public or sensitive details as needed).
4. `04-peer-connectivity.png` — successful permitted peer test.
5. `05-internet-dns.png` — DNS and internet baseline.

Do not include setup keys, access tokens, private keys, account secrets, or unrelated personal information.

## Results log
Fill this table only after running each test.

| Test | Result | Evidence |
|---|---|---|
| Service active | Not yet tested | — |
| NetBird management connected | Not yet tested | — |
| Overlay IP assigned | Not yet tested | — |
| Authorised peer reachable | Not yet tested | — |
| DNS/internet working | Not yet tested | — |

## Conclusion
The installation milestone is reported complete. The PoC is **pending execution** until the tests above have been run and evidence recorded. Update the results table with observed outcomes; do not mark tests as passed without evidence.

## Troubleshooting notes
- If the service is inactive: inspect `sudo journalctl -u netbird -b --no-pager`.
- If management is disconnected: check VM internet/DNS, system time, and NetBird client status; re-authenticate only through the official client workflow.
- If a peer is visible but unreachable: review NetBird access policies, peer firewall rules, and whether the chosen test protocol is permitted.
