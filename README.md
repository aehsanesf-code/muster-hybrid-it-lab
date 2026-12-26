# Muster GmbH: Windows Infrastructure Home Lab

A small company network that I designed and built from scratch in virtual machines. The fictional company is "Muster GmbH" with an office in Berlin. The goal was to practise the work of a systems administrator end to end: planning the network, securing it, building the domain, giving users the right access, and writing down what I did and what went wrong.

All names, addresses and accounts are made up for this lab. This is a private learning project, not professional work experience.

**Status:** Phase 1 (core infrastructure) is finished. Open points and next steps are listed at the end.

## Lab environment

- Host: laptop with an Intel Core i5-12450H (8 cores, 12 threads) and 16 GB RAM
- Hypervisor: VMware Workstation Pro

Virtual machines:

- RT-BER: MikroTik RouterOS 7.24.8 (CHR), router, NAT and firewall
- DC01: Windows Server 2022 Standard, Active Directory Domain Services, DNS, DHCP
- FS01: Windows Server 2022 Standard, member server used as file server
- CL01: Windows 11, domain-joined workstation

## Network design

The router has four virtual ports. Each port is connected to its own VMware LAN Segment, which works like a separate switch.

- wan: internet through VMware NAT, address by DHCP
- mgmt: 10.10.10.0/24, gateway 10.10.10.1, reserved for administration
- servers: 10.10.20.0/24, gateway 10.10.20.1, DC01 = 10.10.20.11, FS01 = 10.10.20.13
- clients: 10.10.30.0/24, gateway 10.10.30.1, DHCP pool 10.10.30.100 to 10.10.30.200

Servers get fixed addresses so that everything else can always find them. The range 10.10.30.2 to .99 is kept free for devices with static addresses, such as printers.

I did not use VLANs in this phase. The separation comes from one LAN Segment per network. A VLAN exercise is planned separately.

## Router and firewall

- Ports renamed after their role (wan, mgmt, servers, clients)
- NAT: masquerade for traffic leaving through wan
- DHCP relay on the clients port that forwards requests to DC01 (10.10.20.11). Without it, a client's broadcast would never leave its own network.
- Forward chain, top to bottom:
  1. accept established and related connections
  2. accept clients (10.10.30.0/24) to servers (10.10.20.0/24)
  3. accept clients to wan
  4. accept servers to wan
  5. drop everything else

Rule order matters because RouterOS reads the rules from top to bottom and stops at the first match. The final drop rule means a connection is blocked unless one of the rules above allows it. The servers-to-wan rule is needed so that DC01 can forward DNS queries and fetch updates.

## Active Directory

- Domain: ad.muster.internal (NetBIOS name MUSTER)
- DC01 was renamed before it was promoted, because renaming a domain controller afterwards is more work
- DNS on DC01 answers for the internal zone and forwards everything else to 1.1.1.1 and 8.8.8.8
- Servers and clients use only the domain DNS server. A public resolver on the network card would not know the internal domain and could break logons and Group Policy.
- DHCP scope "Berlin-Clients": 10.10.30.100 to .200, 8-day lease, router 10.10.30.1, DNS 10.10.20.11

OU structure:

- Muster
  - Users (with the sub-OUs IT and Sales)
  - Computers
  - Servers
  - Groups

I created my own OUs instead of using the default Users and Computers containers, because Group Policy cannot be linked to those containers.

Accounts follow the pattern first initial, dot, surname (for example m.weber).

## File access (AGDLP)

Permissions are not given to people directly.

- User accounts go into global groups: GG-IT, GG-Sales
- Global groups go into domain local groups: DL-IT-RW, DL-Sales-RW
- The domain local groups get the permissions on the folders

On FS01 the folders `C:\Shares\IT` and `C:\Shares\Sales` are shared separately. Share permission: Change for Authenticated Users. NTFS permission: Modify for the matching DL group, with inheritance turned off so that the default permissions of drive C do not apply. The effective result is the stricter of the two. A new employee only has to be added to one global group.

## Group Policy

The GPO "U-DriveMaps" is linked to the Users OU and uses Group Policy Preferences (Drive Maps) with item-level targeting:

- drive I: points to `\\FS01\IT` for members of GG-IT
- drive S: points to `\\FS01\Sales` for members of GG-Sales

## What I tested

- CL01 received 10.10.30.100 from DC01 through the DHCP relay, with the correct gateway and DNS server
- nslookup resolves the internal name dc01.ad.muster.internal and internet names
- CL01 and FS01 joined the domain
- Logged in as m.weber (IT): the share `\\FS01\Sales` gives "Access denied". The Effective Access tool on the IT folder shows write permissions for this user.
- After logging in as m.weber, drive I: appeared automatically
- Ping from the clients network reaches the internet and DC01. A TTL of 127 shows that the packets passed through exactly one router.

## Screenshots

Router and firewall

![Forward chain with the five firewall rules](screenshots/04-firewall-forward-rules.png)

![DHCP relay on the clients port](screenshots/05-dhcp-relay.png)

Domain and Group Policy

![OU structure in Active Directory](screenshots/06-ad-ou-structure.png)

![Drive maps in the GPO U-DriveMaps](screenshots/10-gpo-drive-maps.png)

Access control and client

![Effective access of m.weber on the IT folder](screenshots/12-effective-access-weber.png)

![DHCP lease on CL01, received through the relay](screenshots/13-client-dhcp-lease.png)

![Access denied for m.weber on the Sales share](screenshots/14-access-denied-sales.png)

![Drive I: mapped automatically by Group Policy](screenshots/15-mapped-drive-i.png)

The folder screenshots contains the remaining images, such as the router interfaces and addresses, the NAT rule, group membership, DHCP scope options, DNS forwarders and the NTFS permissions.

## Problems I ran into

**1. Server reached the router but not the internet.**
Ping to the gateway worked, ping to 8.8.8.8 failed with "Destination host unreachable" from the server's own address. The router itself could reach the internet and the NAT rule was correct. ipconfig /all on DC01 showed two default gateways, 0.0.0.0 and 10.10.20.1. I removed the default route and added a single route to 10.10.20.1. After that the ping worked.

**2. Packet loss and high latency inside the lab.**
Pings to the router's address inside the lab lost between 35 and 50 percent of the packets and some replies took more than 100 ms, although the network is virtual and should answer in under 1 ms. Task Manager showed 95 percent memory use on the host. The router was not the cause: it had a CPU load of 0 percent and enough free memory (I raised it to 512 MB and 2 vCPUs anyway). With only RT-BER and DC01 running, the same test gave 0 percent loss and 1 ms. With all four machines running, the problem came back.

## Limitations and open points

- With all four machines running at once the laptop is under too much load. For tests I start only the machines I need. The laptop has a free memory slot, so more RAM is the planned fix.
- The input chain of the router (access to the router itself) is not hardened yet
- The mgmt network exists but is not used yet
- Only one domain controller and no backup yet
- Lab passwords only. No real credentials are stored in this repository.

## Roadmap

- Second domain controller (Server Core) and a replication check
- Munich branch with a WireGuard site-to-site tunnel
- Backup with Veeam Community Edition and a documented restore test
- Monitoring with Zabbix
- PowerShell script that creates and disables users from a CSV file
- Review against BSI IT-Grundschutz and the GDPR (DSGVO)
- Optional: hybrid setup with Microsoft Entra ID

## Repository layout

- docs: diagrams, address plan, notes
- network: exported router configuration with secrets removed
- scripts: PowerShell scripts
- screenshots: proof of the configuration and the tests

---

# Deutsche Kurzfassung

Dieses Projekt ist ein privates Übungslabor. Ich habe das Netzwerk einer kleinen, erfundenen Firma ("Muster GmbH", Standort Berlin) in virtuellen Maschinen geplant und aufgebaut. Alle Namen und Adressen sind frei erfunden. Es handelt sich um ein Lernprojekt und nicht um Berufserfahrung in einem Unternehmen.

**Umgesetzt (Phase 1):**

- Segmentiertes Netzwerk mit einem MikroTik-Router (RouterOS 7): getrennte Netze für Server, Clients und Verwaltung, NAT, DHCP-Relay
- Firewall nach dem Prinzip "alles verboten, was nicht ausdrücklich erlaubt ist"
- Active-Directory-Domäne ad.muster.internal mit DNS und DHCP auf Windows Server 2022
- Eigene OU-Struktur für Benutzer, Computer, Server und Gruppen
- Dateiserver mit Zugriffsrechten nach dem AGDLP-Prinzip (Konten, globale Gruppen, lokale Domänengruppen, Berechtigungen)
- Gruppenrichtlinie, die jeder Abteilung automatisch das passende Netzlaufwerk zuordnet
- Windows-11-Client, der der Domäne beigetreten ist

**Getestet:** Adressvergabe über das DHCP-Relay, Namensauflösung, Domänenbeitritt, Zugriffsverweigerung auf die Freigabe einer fremden Abteilung und automatisches Verbinden des Laufwerks.

**Fehlersuche:** Dokumentiert sind zwei Fälle: ein doppeltes Standardgateway auf dem Server und Paketverluste durch zu wenig Arbeitsspeicher auf dem Host-Rechner.

**Offene Punkte:** Absicherung des Routers selbst (Input-Chain), zweiter Domänencontroller, Datensicherung.

**Geplant:** Standort München mit WireGuard-VPN, Backup mit Veeam und Wiederherstellungstest, Monitoring mit Zabbix, PowerShell-Automatisierung für Benutzerkonten, Prüfung nach BSI IT-Grundschutz und DSGVO sowie optional eine Anbindung an Microsoft Entra ID.
