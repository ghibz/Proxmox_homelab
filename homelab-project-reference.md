# Network & Infrastructure Homelab — Project Reference

Purpose: self-contained reference so any LLM chat or reader can understand the project without the original conversation. Factual only. Update the status, change log and checkpoint sections as work proceeds.

Document version: 1.1 (design stage, hardware confirmed) — Date: 2026-12-04

## 1. Objectives

- Build a realistic segmented infrastructure on a single older PC using Proxmox VE and virtual networking.
- Primary focus: networking (VLANs, inter-VLAN routing, firewall policy, DHCP relay, VPN, traffic analysis). Secondary: Windows/Linux administration (AD DS, DNS, DHCP, GPO), monitoring, security monitoring, backup and recovery.
- Produce portfolio evidence for Network Engineer, Systems Administrator, Infrastructure Engineer and NOC Engineer applications (security roles later).
- Every component has a learning objective; no component is included for appearance.

## 2. Owner background

- 23 years old, IT Technician (1+ year), based in Romania, targeting roles in Bucharest. Works on the lab 1–2 hours per day; implementation chats in English; notes in Obsidian.
- BSc Computer Science (Networking), First Class Honours; Cisco CCNA 200-301.
- Strong networking fundamentals; prefers infrastructure work over programming.
- Little or no prior experience (assume) with: Proxmox, OPNsense, Active Directory administration at depth, Zabbix, Wazuh, Sysmon, reverse proxies.
- Implementation happens in later chats, one phase at a time. Answers should assume CCNA-level networking knowledge and explain systems/security tooling more fully.

## 3. Hardware assumptions and limitations

| Item | Value | Status |
|---|---|---|
| CPU | Intel Core i3-8100, 3.6 GHz, 4 cores / 4 threads (no Hyper-Threading), VT-x and VT-d capable | Confirmed |
| RAM | 16 GB | Confirmed |
| sda | Kingston SA400S37120G, 120 GB SATA SSD (111.8 GB usable): Proxmox OS + latency-sensitive VMs | Confirmed, disposable |
| sdc | Kingston SA400S37480G, 480 GB SATA SSD (447 GB usable): VM storage for heavy/optional VMs | Confirmed, disposable |
| sdb | WD Blue-class 1 TB 7200 rpm HDD (931.5 GB usable; model reported as WD19EXEC-08WN4A0, probably WD10EZEX): backups and ISOs | Confirmed HDD, disposable |
| GPU | GTX 1050 Ti | Not used; may be removed to save power and heat |
| NIC | Realtek PCIe gigabit (r8169 driver), wired to the home router | Confirmed; exact model to record |
| Network gear | Home router (gateway 192.168.1.1). No managed switch, no second NIC | Fixed |
| Other equipment | Second PC and two laptops (not disposable, used only as admin/VPN-test clients) | Fixed |

Limitations:
- Single NIC: all VLANs exist on virtual bridges only. No physical 802.1Q trunk unless a managed switch and USB NIC are added (optional, Checkpoint 11.4).
- RAM is the binding constraint. Not every VM runs at once; use run profiles (section 8).
- CPU is 4 threads with no Hyper-Threading, so vCPUs are overcommitted in the larger profiles. Keep vCPU counts low (see inventory), run Windows Update on one VM at a time, and expect slow boots when Wazuh and Windows start together.
- Windows 11 needs UEFI and TPM (emulated). Evaluation licences expire: Windows Server 2022 Evaluation is 180 days, Windows 11 Enterprise Evaluation is typically 90 days (verify on the download page). ws01 is treated as rebuildable; dc01 needs `slmgr /rearm` or a rebuild if the lab outlives 180 days.
- The backup disk (sdb) is in the same machine: it protects against mistakes, not against loss of the PC or disk failure. Copy important backups to the second PC periodically.
- The Realtek NIC can hang under load on some kernels; mitigations are listed in section 13.
- The Proxmox host management interface sits on the home LAN, outside the lab firewall.

## 4. Final architecture

Single Proxmox host (pve01). Two Linux bridges:
- `vmbr0` — bound to the physical NIC; home LAN side ("WAN" for the lab).
- `vmbr1` — VLAN-aware, no physical port; carries lab VLANs as an internal trunk.

fw01 (OPNsense VM) is the only router between VLANs and between the lab and the home LAN. Its WAN interface is on vmbr0 and its LAN trunk interface is on vmbr1 with VLAN sub-interfaces. All other guests attach to vmbr1 with a VLAN tag set in the Proxmox NIC configuration.

dc01 (Windows Server) provides AD DS, DNS and DHCP. VLAN 30 clients receive DHCP from dc01 through a relay on fw01. proxy01 (nginx) in the DMZ publishes an application hosted on lnx01. mon01 (Zabbix) and sec01 (Wazuh) sit in the management VLAN. WireGuard on fw01 provides administrative remote access.

### Topology (Mermaid)

```mermaid
flowchart TB
  Internet((Internet)) --- HomeRouter[Home router 192.168.1.1]
  HomeRouter --- PVE
  AdminPC[Admin PC / laptop] --- HomeRouter

  subgraph PVE[pve01 - Proxmox VE 192.168.1.20]
    vmbr0[[vmbr0 - physical NIC]]
    vmbr1[[vmbr1 - VLAN-aware, internal only]]
    FW[fw01 OPNsense<br/>WAN 192.168.1.21<br/>routing, firewall, NAT, WireGuard, Suricata, DHCP relay]
    vmbr0 --- FW
    FW === vmbr1

    subgraph V10[VLAN 10 MGMT 10.10.10.0/24]
      MON[mon01 Zabbix .21]
      SEC[sec01 Wazuh .22]
    end
    subgraph V20[VLAN 20 SERVERS 10.10.20.0/24]
      DC[dc01 AD DS DNS DHCP .10]
      LNX[lnx01 Ubuntu app and file .20]
    end
    subgraph V30[VLAN 30 CLIENTS 10.10.30.0/24]
      WS[ws01 Windows 11 DHCP]
    end
    subgraph V40[VLAN 40 DMZ 10.10.40.0/24]
      PX[proxy01 nginx .10]
    end
    subgraph V99[VLAN 99 UNTRUSTED 10.10.99.0/24 - optional]
      KALI[kali01 .10]
    end
    vmbr1 --- V10
    vmbr1 --- V20
    vmbr1 --- V30
    vmbr1 --- V40
    vmbr1 --- V99
  end
```

### Traffic flows

1. Client boot: ws01 broadcasts DHCP in VLAN 30; fw01 relays it as unicast to dc01 (10.10.20.10); dc01 replies with a lease (router 10.10.30.1, DNS 10.10.20.10, domain ad.lab.internal). Domain logon follows: DNS SRV lookup, Kerberos (88), LDAP (389), SMB/RPC to dc01 through fw01.
2. Web access: ws01 resolves app.ad.lab.internal to proxy01 (10.10.40.10); HTTPS 443 to proxy01 through fw01; proxy01 forwards to lnx01:8080 through fw01; direct client → lnx01:8080 is denied.
3. DNS: all lab hosts query dc01; dc01 forwards non-AD names to fw01 (Unbound) which uses the home router/upstream.
4. Logging: Wazuh agents (dc01, ws01, lnx01) → sec01 TCP 1514/1515; fw01 syslog and Suricata alerts → sec01.
5. Monitoring: mon01 polls Zabbix agents (TCP 10050) and fw01 SNMP (UDP 161).
6. Admin: Admin PC → WireGuard to fw01 WAN (UDP 51820) → tunnel 10.10.200.0/24 → permitted RDP/SSH/HTTPS to MGMT and SERVERS.
7. Detection test: kali01 (VLAN 99) scans or attacks ws01/lnx01/dc01 → Suricata on fw01 and Wazuh agents generate alerts → visible in the Wazuh dashboard.

## 5. Networks, VLANs and addressing

Convention: VLAN ID = third octet. Gateway = .1 on fw01.

| Network | VLAN | Subnet | Gateway | DHCP | Purpose |
|---|---|---|---|---|---|
| Home LAN (lab WAN) | — | 192.168.1.0/24 (assumed; adjust to actual) | 192.168.1.1 | Home router | Upstream, pve01 management, fw01 WAN |
| MGMT | 10 | 10.10.10.0/24 | 10.10.10.1 | fw01 pool .200–.240 (temporary devices only) | Monitoring, SIEM, admin access target |
| SERVERS | 20 | 10.10.20.0/24 | 10.10.20.1 | None (static) | dc01, lnx01 |
| CLIENTS | 30 | 10.10.30.0/24 | 10.10.30.1 | dc01 scope .100–.199 via relay | Domain-joined workstations |
| DMZ | 40 | 10.10.40.0/24 | 10.10.40.1 | None (static) | Reverse proxy |
| UNTRUSTED (optional) | 99 | 10.10.99.0/24 | 10.10.99.1 | None (static) | Attack simulation host |
| WireGuard | — | 10.10.200.0/24 | 10.10.200.1 (fw01) | Static peers | Remote admin |

DNS/AD: forest and domain `ad.lab.internal`, NetBIOS `LAB`. (`.internal` is reserved for private use; avoids the `.local` mDNS conflict.)

### Host addressing

| Host | Type | VLAN | IP | Notes |
|---|---|---|---|---|
| pve01 | Proxmox host | home LAN | 192.168.1.20 | vmbr0; reserve on home router |
| fw01 WAN | VM | home LAN | 192.168.1.21 | Reserve on home router |
| fw01 LAN | VM | trunk | .1 in each VLAN | VLAN sub-interfaces on vmbr1 |
| mon01 | LXC or VM | 10 | 10.10.10.21 | Zabbix |
| sec01 | VM | 10 | 10.10.10.22 | Wazuh all-in-one |
| dc01 | VM | 20 | 10.10.20.10 | AD DS, DNS, DHCP |
| lnx01 | VM | 20 | 10.10.20.20 | Ubuntu, AD-joined, app on 8080, SMB share |
| ws01 | VM | 30 | DHCP (reservation 10.10.30.101) | Windows 11 domain client |
| proxy01 | LXC | 40 | 10.10.40.10 | nginx reverse proxy, TLS |
| kali01 | VM (optional) | 99 | 10.10.99.10 | Attack simulation, on demand |

## 6. Virtual machine and container inventory

| Name | OS | vCPU | RAM (GB) | Disk (GB) | Autostart | Profile |
|---|---|---|---|---|---|---|
| pve01 (host reserve) | Proxmox VE | — | 1.5 | SSD | — | All |
| fw01 | OPNsense | 2 | 1.5–2 | 16 | Yes | Core |
| dc01 | Windows Server 2022 Evaluation | 2 | 2.5–3 | 60 | Yes | Core |
| lnx01 | Ubuntu Server 24.04 LTS | 1 | 1–1.5 | 32 | Yes | Core |
| proxy01 | Debian LXC | 1 | 0.25 | 4 | Yes | Core |
| ws01 | Windows 11 Enterprise Evaluation | 2 | 3–4 | 64 | No | Client |
| mon01 | Debian/Ubuntu with Zabbix (LXC) | 1 | 1 | 16 | No | Monitoring |
| sec01 | Ubuntu with Wazuh all-in-one | 2 | 3.5–4 | 60 | No | Security |
| kali01 | Kali or Debian headless | 1 | 1 | 40 | No | Attack |

Thin-provisioned disk total is roughly 300 GB.

### Storage layout

| Disk | Role | Contents |
|---|---|---|
| sda (111.8 GB) | Proxmox install (root about 25 GB, swap 4 GB, rest LVM-thin `local-lvm`) | pve01, fw01, dc01, lnx01, proxy01. Expected real usage about 50 GB; keep the thin pool under 80 percent |
| sdc (447 GB) | LVM-thin pool `vm-fast` | ws01, sec01, mon01, kali01 |
| sdb (931.5 GB) | Directory storage `backup` (and ISOs) | vzdump backups, ISO images, exports |

Both SSDs are budget DRAM-less SATA drives (A400: about 40 TBW on 120 GB, 160 TBW on 480 GB). Sustained writes (Wazuh indexing, Windows installs) will be slower than on a good SSD; this is acceptable. To reduce wear on sda, disable unused Proxmox cluster/HA services on the single node and keep swap use low.

Operational rules: set discard/SSD emulation on VM disks, monitor the thin pool with `lvs`, never let a thin pool reach 100 percent.

## 7. Server roles and service dependencies

| Service | Host | Depends on |
|---|---|---|
| Routing, firewall, NAT, DHCP relay, WireGuard, Suricata, Unbound | fw01 | pve01 bridges, home router |
| AD DS, DNS, DHCP (VLAN 30), time source | dc01 | fw01 (routing, forwarder, time upstream) |
| Domain-joined workstation | ws01 | dc01 (DHCP, DNS, Kerberos, GPO), fw01 |
| Linux server, app on 8080, SMB share | lnx01 | dc01 (DNS, Kerberos/SSSD) |
| Reverse proxy and TLS | proxy01 | lnx01 (backend), dc01 (DNS), internal CA distributed via GPO |
| Monitoring | mon01 | agents on hosts, SNMP on fw01 |
| SIEM | sec01 | agents, fw01 syslog and Suricata |

Start order after power loss: pve01 → fw01 → dc01 → lnx01 → proxy01 → ws01/mon01/sec01. If dc01 is down, clients lose DNS and DHCP; if fw01 is down, nothing routes.

Active Directory integration: dc01 is the single DNS server for all VLANs (AD SRV records required for domain join and logon). DHCP on dc01 serves VLAN 30 with DNS option 10.10.20.10. Linux joins through SSSD/realmd; AD groups control SSH and sudo on lnx01. GPOs distribute baseline policy, drive mappings and the internal CA certificate.

Security component interaction: Suricata on fw01 inspects inter-VLAN and egress traffic and sends alerts to sec01. Wazuh agents with Sysmon on Windows and auditd/syslog on Linux supply host telemetry. Zabbix is for availability and performance; Wazuh is for security events. The two are intentionally separate.

## 8. Firewall and routing design

Routing: fw01 is the only L3 device. Directly connected VLAN routes; default route to the home router (192.168.1.1). Outbound NAT from lab networks to the WAN address. No dynamic routing in the base design (optional later: OSPF/BGP exercise with a second FRR router VM).

OPNsense rules are evaluated per interface on ingress, first match wins. Policy: default deny between VLANs, log denies, explicit allows below. WAN note: disable "Block private networks" and "Block bogon networks" on the WAN interface because it sits on a private home LAN.

Aliases: `AD_PORTS` = TCP/UDP 53, 88, 135, 389, 445, 464, 636, 3268, 3269, TCP 49152–65535 (RPC dynamic); `LAB_NETS` = VLAN 10/20/30/40/99 subnets; `RFC1918`; `ADMIN_HOSTS`.

| # | From | To | Service | Action |
|---|---|---|---|---|
| 1 | CLIENTS | dc01 | AD_PORTS, DHCP relay (UDP 67) | Allow |
| 2 | CLIENTS | proxy01 | TCP 443 | Allow |
| 3 | CLIENTS | lnx01 | SMB 445 (share only) | Allow |
| 4 | CLIENTS | Internet | TCP 80/443 | Allow (block all other egress DNS to prevent resolver bypass) |
| 5 | CLIENTS | MGMT, DMZ (other), SERVERS (other) | Any | Deny + log |
| 6 | SERVERS | Internet | TCP 80/443, UDP 123 | Allow |
| 7 | SERVERS (all) | sec01 | TCP 1514/1515 (agents), syslog | Allow |
| 8 | dc01 | fw01 | DNS 53 (forwarder), NTP 123 | Allow |
| 9 | SERVERS | CLIENTS, DMZ, MGMT | Any | Deny + log |
| 10 | DMZ proxy01 | lnx01 | TCP 8080 | Allow |
| 11 | DMZ proxy01 | dc01 | DNS 53 | Allow |
| 12 | DMZ | Any other internal | Any | Deny + log |
| 13 | MGMT mon01 | All hosts | TCP 10050 (Zabbix agent), UDP 161 (fw01 SNMP) | Allow |
| 14 | MGMT sec01 | Internet | TCP 443 (rule feeds, updates) | Allow |
| 15 | MGMT (admin devices) | SERVERS, DMZ | RDP 3389, SSH 22, HTTPS 443, WinRM 5986 | Allow |
| 16 | UNTRUSTED | CLIENTS, DMZ, SERVERS | Any (attack scenarios, enable only during tests) | Allow when testing, else deny |
| 17 | UNTRUSTED | MGMT, fw01 | Any | Deny + log |
| 18 | WireGuard (admin peer) | MGMT, SERVERS | RDP, SSH, HTTPS | Allow |
| 19 | WAN (home LAN admin PC) | fw01 | TCP 443 (GUI), UDP 51820 | Allow (GUI rule temporary; remove after VPN works) |
| 20 | Any | Any | Any | Deny + log (default) |

Clients, DMZ and servers must use dc01 for DNS; MGMT and UNTRUSTED may use dc01 or fw01.

## 9. Implementation phases

| Phase | Name | Main result |
|---|---|---|
| 0 | Preparation | Hardware verified, repo and addressing plan, ISOs |
| 1 | Hypervisor and virtual networking | Proxmox with vmbr0/vmbr1 |
| 2 | Firewall and routing | fw01 with VLANs, NAT, baseline policy, segmentation tests |
| 3 | AD, DNS, DHCP | dc01 domain, DHCP relay, OU/GPO structure |
| 4 | Clients and Linux integration | ws01 joined, lnx01 joined, shares |
| 5 | DMZ and reverse proxy | proxy01 with TLS, tightened DMZ policy |
| 6 | VPN | WireGuard admin access |
| 7 | Monitoring and logging | Zabbix, SNMP, alerts, syslog |
| 8 | Security monitoring | Wazuh, Sysmon, Suricata, attack tests |
| 9 | Hardening, backup, recovery | Baselines, vzdump, restore tests |
| 10 | Troubleshooting and portfolio | Break/fix write-ups, evidence pack, publication |
| 11 | Optional extensions | Automation, dc02, PBS, physical trunk, IPS, AD CS |

Detailed checkpoints and completion conditions are in the separate checklist file (numbering 0.1–11.7). Use the same numbering when logging progress.

Run profiles (to fit 16 GB): Core = pve01 + fw01 + dc01 + lnx01 + proxy01 (about 6.75 GB). Client = Core + ws01 + mon01 (about 10.75 GB). Security = Client + sec01 (about 14.25 GB). Attack = Security with mon01 stopped and kali01 started. Tune sec01 (indexer JVM heap) and enable zram/swap on pve01 if memory is tight. Disable ballooning on Windows guests if they become unstable.

## 10. Current project status

| Phase | Status |
|---|---|
| 0 Preparation | Not started |
| 1 Hypervisor and virtual networking | Not started |
| 2 Firewall and routing | Not started |
| 3 AD, DNS, DHCP | Not started |
| 4 Clients and Linux integration | Not started |
| 5 DMZ and reverse proxy | Not started |
| 6 VPN | Not started |
| 7 Monitoring and logging | Not started |
| 8 Security monitoring | Not started |
| 9 Hardening, backup, recovery | Not started |
| 10 Troubleshooting and portfolio | Not started |
| 11 Optional extensions | Not started |

Hardware confirmed: Yes (see section 3, including disk types). Home LAN: 192.168.1.0/24, gateway 192.168.1.1, router DHCP pool 192.168.1.128–.254 (lease 86400 s), router provides DNS relay. Static lab addresses below the pool: pve01 192.168.1.20, fw01 WAN 192.168.1.21.

## 11. Technical decisions and reasoning

| Decision | Reason | Alternative |
|---|---|---|
| Proxmox VE on bare metal | Free, widely used, supports VMs and LXC, VLAN-aware bridges, built-in backup | ESXi (free tier gone, driver issues); Hyper-V (limited networking) |
| ext4/LVM-thin storage, no ZFS | ZFS ARC consumes RAM that VMs need | ZFS if RAM or an SSD mirror becomes available |
| OPNsense as the single firewall/router | Free, full VLAN, NAT, DHCP relay, WireGuard, Suricata, SNMP; real firewall skills transfer to pfSense, Fortinet, Palo Alto concepts | pfSense (equivalent); VyOS or Linux nftables (less GUI, valuable but slower to build) |
| Router-on-a-stick over vmbr1 | Mirrors real trunk/sub-interface designs; works without extra hardware | Multiple vmbr bridges, one per network (simpler, less realistic) |
| Proxmox firewall disabled | One enforcement point (fw01) avoids double-filtering confusion | Enable later for host protection only |
| Windows DHCP on dc01 with relay on fw01 | Exercises ip-helper style relay, AD-integrated DHCP | OPNsense DHCP (simpler) |
| `ad.lab.internal` | Valid private TLD, avoids `.local` issues | Subdomain of an owned domain |
| Reverse proxy in DMZ, app in SERVERS | Demonstrates DMZ pattern with minimal allowed flows | Forward proxy (less relevant to the target roles) |
| Zabbix for monitoring | SNMP and agent monitoring common in NOC environments | LibreNMS, Prometheus/Grafana |
| Wazuh for SIEM/XDR | Free, widely used, agent-based, handles Windows/Linux/syslog | Security Onion (too heavy for 16 GB), ELK (more manual work) |
| Suricata in IDS mode first | Avoids breaking lab traffic while learning rule tuning | IPS after tuning (11.5) |
| WireGuard | Simple, modern, built into OPNsense | OpenVPN, IPsec (add as comparison later) |
| Evaluation licences only | No licensing cost | Samba AD (different skill set) |

## 12. Known limitations

- Virtual-only VLANs: no physical switch, no STP, no trunk or port-security practice unless Checkpoint 11.4 is done.
- pve01 management is on the home LAN, not the MGMT VLAN.
- Double NAT (home router + fw01); remote VPN needs a port forward on the home router.
- Performance is limited; Windows boots and Wazuh indexing are slow on HDD storage.
- Evaluation licences expire; plan rebuilds or use rearm; snapshots do not extend licences.
- Single domain controller, no high availability, single host as a single point of failure.
- OPNsense on virtio: disable hardware checksum offload if odd throughput or TCP issues appear.
- Real-world scale, WAN circuits, BGP/MPLS and wireless are out of scope (CCNA practice via Packet Tracer or CML-free alternatives is separate).

## 13. Troubleshooting conventions

- Work bottom-up: bridge/tag (Proxmox) → interface/VLAN (fw01) → IP and gateway → ARP → routing/NAT → firewall rule → DNS → service.
- One change at a time; record each in the change log before and after.
- Test from the client's viewpoint first: `ping` gateway, `ping` target IP, `nslookup`/`Resolve-DnsName`, `Test-NetConnection -Port`, `curl -v`.
- Check the firewall live log (Firewall → Log Files → Live View) filtered by source IP.
- Capture traffic at the right point: `tcpdump -i vmbr1 -e -n vlan` on pve01, Packet Capture on fw01, Wireshark on the client. Compare what leaves and what arrives.
- Verify VLAN tags with `bridge vlan show` on pve01.
- For AD issues: `dcdiag /v`, `nltest /dsgetdc:ad.lab.internal`, `repadmin /replsummary`, check DNS SRV records and clock skew.
- Naming: hostnames lowercase, role plus number (dc01); firewall rule descriptions begin with `[SRC→DST]`.
- When asking another chat for help, paste: the phase/checkpoint, symptom, the relevant section of this document, and the exact command outputs.

### Operating notes

- Power: the lab PC is not always on. Configure Proxmox start order with delays (fw01 first, then dc01, then others). Always shut down from the Proxmox UI, not the power button. In BIOS set "restore on AC power loss" to a sensible value; enable Wake-on-LAN only if it works with the Realtek NIC.
- Snapshot rule: snapshot or restore all domain members (dc01, ws01, lnx01) together. Reverting dc01 alone can break machine-account trust and Kerberos for members.
- Time: Proxmox host syncs NTP; dc01 is the domain time source; VMs must not use host time sync against dc01.
- Realtek NIC mitigations if link drops or "transmit queue timed out" appears: disable offloads on the physical NIC (`ethtool -K <nic> tso off gso off gro off`, persist in `/etc/network/interfaces`), then try `pcie_aspm=off` on the kernel command line, then consider a USB NIC with a different chipset.
- Windows Update: disable automatic updates on lab Windows VMs (GPO) and update one VM at a time.
- Pacing estimate at 1–2 hours per day: Phases 0–2 about 2 weeks, Phase 3 about 1.5 weeks, Phases 4–5 about 2 weeks, Phase 6 about 0.5 week, Phases 7–8 about 3 weeks, Phases 9–10 about 2.5 weeks. Total about 12–14 weeks. Build ws01 no earlier than Phase 4 so the 90-day evaluation clock is not wasted.

## 14. Configuration change log

Format: Date | Checkpoint | Host | Change | Reason | Result | Rollback

| Date | Checkpoint | Host | Change | Reason | Result | Rollback |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

## 15. Completed checkpoints

Format: Checkpoint | Date completed | Evidence location | Notes

| Checkpoint | Date | Evidence | Notes |
|---|---|---|---|
| — | — | — | — |

## 16. Portfolio evidence checklist

Diagram (Mermaid and exported image), addressing table, firewall rule export (sanitized), routing table, AD OU/group structure screenshot, GPO list and `gpresult` output, DHCP relay proof (packet capture), allowed/blocked flow test tables, VPN test, Zabbix dashboard, Wazuh alerts for each simulated attack, Suricata alert, hardening before/after results, backup and restore timing, break/fix write-ups.

## 17. Future improvements

Ansible and PowerShell automation, second domain controller, Proxmox Backup Server, physical managed-switch trunk with a USB NIC, Suricata IPS, AD Certificate Services, FRR router VM for OSPF/BGP, NetFlow analytics, IPv6, a second site over WireGuard (site-to-site), SSO or MFA for the proxy.

## 18. Open items

- Confirm 192.168.1.20 and .21 do not answer a ping and are not in the ARP table before assigning them.
- Record the exact Realtek NIC model (`lspci -nn | grep -i ethernet`).
- Have a USB stick of 8 GB or more (will be wiped), plus a monitor and keyboard for the Proxmox install.
- Optional: check free RAM slots (a 32 GB upgrade removes most RAM constraints).
