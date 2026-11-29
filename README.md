# Awesome Network Security

**English** | [Français](README.fr.md) | [Español](README.es.md) | [中文](README.zh-CN.md) | [日本語](README.ja.md) | [Русский](README.ru.md)

A practitioner-oriented catalog of network security tools: firewalls, intrusion detection, packet analysis, honeypots, DNS controls, monitoring, forensics, secure connectivity, and detection engineering.

This list favors accurate operational descriptions over slogans. Entries state what a tool does, where it fits, and a limitation or prerequisite when that limitation changes the buying or deployment decision.

## How to use this list

- Treat visibility, control, and evidence retention as separate layers before choosing products.
- Check platform support, license, maintenance activity, data sensitivity, and enforcement impact in your own environment.
- Entry counts are included in each section heading so the scope of the catalog is explicit.
- Open source is common here, but not universal; commercial and freemium entries are labeled in the platform or description text.
- Use active scanning, interception, poisoning, fuzzing, honeypots, and credential extraction only on systems you own or are explicitly authorized to test.

## Contents

- [Application-layer outbound firewalls (7)](#application-layer-outbound-firewalls)
- [Network firewalls and edge platforms (11)](#network-firewalls-and-edge-platforms)
- [IDS, IPS, and network detection (13)](#ids-ips-and-network-detection)
- [Packet capture and protocol analysis (13)](#packet-capture-and-protocol-analysis)
- [Scanning and attack-surface discovery (11)](#scanning-and-attack-surface-discovery)
- [Honeypots and deception (9)](#honeypots-and-deception)
- [DNS security and privacy (10)](#dns-security-and-privacy)
- [Network monitoring and flow visibility (11)](#network-monitoring-and-flow-visibility)
- [Network forensics and PCAP utilities (9)](#network-forensics-and-pcap-utilities)
- [Secure remote access and overlay networks (10)](#secure-remote-access-and-overlay-networks)
- [Testing, emulation, and packet crafting (8)](#testing-emulation-and-packet-crafting)
- [Detection content and threat intelligence (9)](#detection-content-and-threat-intelligence)
- [Build a defensible network security stack](#build-a-defensible-network-security-stack)
- [Evaluation checklist](#evaluation-checklist)
- [Operational workflows](#operational-workflows)
- [Glossary](#glossary)
- [Contributing](#contributing)
- [License](#license)

## Application-layer outbound firewalls (7)

Outbound firewalls answer the question packet filters cannot: which local process initiated this connection, and should that process be allowed to speak? They are host controls, not network-wide controls, so they complement rather than replace perimeter filtering.

This comparison is deliberately explicit about cost and lock-in. A polished proprietary product can be the right choice, but the tradeoff should be visible before installation.

| Tool | Platform or model | What it actually does |
|---|---|---|
| [Wiretap](https://github.com/aixisstudio/Wiretap) | Windows, macOS, Linux; AGPL-3.0 | Process-aware outbound firewall and live network monitor that blocks through OS-native firewall primitives, keeps enrichment local, and adds Sigma-compatible detection. It is cross-platform and privacy-oriented, but younger and less battle-tested than the long-established incumbents. |
| [OpenSnitch](https://github.com/evilsocket/opensnitch) | Linux; GPL-3.0 | Interactive Linux application firewall that prompts when a process first connects, then stores granular allow or deny rules. The daemon plus GUI model is powerful, although packaging and desktop integration still vary by distribution. |
| [Portmaster](https://github.com/safing/portmaster) | Windows, Linux; open core | Application firewall with per-app rules, encrypted DNS handling, and system-wide tracker and malware filtering. The core is free and open source, while network history, bandwidth detail, and the SPN privacy network are paid; macOS is not supported. |
| [Little Snitch](https://www.obdev.at/products/littlesnitch/index.html) | macOS; commercial proprietary | Long-established macOS outbound firewall with polished connection alerts, a live network monitor, and finely scoped rules by process, host, port, and protocol. It is closed source and requires a paid license after the demo mode. |
| [LuLu](https://github.com/objective-see/LuLu) | macOS; GPL-3.0 | Free open-source macOS firewall that alerts on unknown outgoing connections and creates simple process-oriented rules using Apple Network Extension APIs. It is lighter and more transparent than commercial tools, but offers fewer analytics and less rule refinement. |
| [simplewall](https://github.com/henrypp/simplewall) | Windows; GPL-3.0 | Small Windows Filtering Platform controller for explicit allow and block lists, including services, Store apps, and WSL traffic. It deliberately avoids constant popups and is not a management interface for the built-in Windows Firewall. |
| [GlassWire](https://www.glasswire.com/) | Windows and Android; proprietary freemium | Visual per-application network monitor with click-to-block firewall controls and alerts for new network activity. The Windows free tier has limited history and omits several firewall controls, so it is best evaluated as a commercial product with a free entry level. |

Selection and deployment notes:

- Choose Portmaster when DNS filtering and safe defaults matter more than minimalism.
- Choose LuLu or Little Snitch on macOS when you want mature Network Extension integration; choose LuLu for open source, Little Snitch for refinement.
- Choose simplewall on Windows when you want explicit control without alert fatigue.
- Choose Wiretap when cross-platform local-first visibility and process attribution are the priority, while remembering that younger projects need more validation in production.
- None of these tools can inspect traffic from other devices on the LAN; use network capture, DNS telemetry, or a perimeter sensor for that.

## Network firewalls and edge platforms (11)

These tools filter packets, translate addresses, terminate VPNs, or provide a complete routing platform. Host firewalls protect one machine; edge firewalls enforce policy for a segment or an entire organization.

For new Linux deployments, nftables is generally the relevant underlying framework even when a friendlier front end is used.

| Tool | Platform or model | What it actually does |
|---|---|---|
| [nftables](https://netfilter.org/projects/nftables/) | Linux kernel framework | Modern Linux packet classification framework supporting stateful rules, NAT, sets, maps, concatenated matches, and mixed IPv4/IPv6 policy. It replaces the older iptables, ip6tables, arptables, and ebtables toolchains. |
| [iptables](https://netfilter.org/projects/iptables/) | Linux; legacy but widespread | Classic IPv4 and IPv6 packet-filtering and NAT administration tool. Large amounts of production documentation still depend on it, but new rule sets are usually better expressed in nftables. |
| [PF](https://www.openbsd.org/faq/pf/) | OpenBSD, FreeBSD, NetBSD, macOS | Stateful packet filter with a readable configuration language, NAT, queuing, redirection, tables, and anchors. It is central to OpenBSD and is also the low-level firewall mechanism exposed on macOS. |
| [firewalld](https://github.com/firewalld/firewalld) | Linux; GPL-2.0 | Dynamic zone-based firewall manager that separates runtime and permanent configuration and usually programs nftables underneath. It suits servers and desktops that need service-oriented rules without hand-writing every netfilter primitive. |
| [UFW](https://wiki.ubuntu.com/UncomplicatedFirewall) | Linux; GPL | Uncomplicated Firewall provides a small command-line interface for common host allow and deny rules. It is intentionally simple and is not a router distribution or a replacement for complex nftables policy. |
| [OpenWrt](https://github.com/openwrt/openwrt) | Embedded Linux router OS; GPL | Linux distribution for routers and embedded devices with a modern nftables-based firewall4 stack, VLANs, routing, Wi-Fi configuration, package management, and extensive hardware support. |
| [pfSense CE](https://github.com/pfsense/pfsense) | FreeBSD appliance; open source | PF-based firewall and router distribution with a mature web interface, stateful NAT, VPN options, high availability, traffic shaping, and add-on packages. CE is the community edition of a broader commercial product line. |
| [OPNsense](https://github.com/opnsense/core) | FreeBSD appliance; BSD-2-Clause | Fork of the pfSense codebase with frequent releases, a modern management UI, plugins, unbound DNS integration, intrusion detection options, and API-oriented configuration management. |
| [VyOS](https://github.com/vyos/vyos-build) | Linux network OS; open source | CLI-driven routing and firewall platform for virtual machines and bare metal. It combines routing protocols, VPNs, NAT, zone-based firewall policy, automation-friendly configuration, and rolling or LTS release streams. |
| [IPFire](https://www.ipfire.org/) | Linux firewall distribution; open source | Independent firewall distribution with a web UI, zone model, VPN support, web proxy features, and an optional Suricata-based intrusion prevention add-on. It is aimed at small offices and home networks. |
| [Shorewall](https://shorewall.org/) | Linux; GPL | High-level compiler for netfilter firewall configurations using structured text files. It can express sophisticated multi-zone routing policy, although its file-centric workflow feels less approachable than newer graphical systems. |

Selection and deployment notes:

- Use a full appliance when you need VPNs, VLANs, high availability, reporting, and administration in one place.
- Use nftables directly when the host is already managed by infrastructure-as-code and a full distribution would add unnecessary moving parts.
- Document whether management access is restricted to a dedicated interface or VLAN before exposing any web UI.
- Test failover and rollback before changing remote edge firewalls; a valid rule set can still lock you out if applied in the wrong order.

## IDS, IPS, and network detection (13)

Intrusion detection systems alert on suspicious traffic. Intrusion prevention systems sit inline or manipulate enforcement points to block it. Network security monitoring tools emphasize rich evidence over binary alerts, which is often more useful during an investigation.

Rules alone do not make a detection program. Sensor placement, packet loss, log retention, asset context, and analyst workflow determine whether these tools produce signal or noise.

| Tool | Platform or model | What it actually does |
|---|---|---|
| [Suricata](https://github.com/OISF/suricata) | Linux, BSD, macOS, Windows; GPL-2.0 | Multithreaded IDS, IPS, and network security monitoring engine that combines signature matching with protocol transaction logs, file extraction, TLS metadata, flow records, and EVE JSON output. |
| [Snort 3](https://github.com/snort3/snort3) | Linux, BSD, macOS; GPL-2.0 | Cisco-maintained open-source intrusion detection and prevention engine using inspectors, service-aware rules, and a modernized configuration model. Officially verified platforms are Unix-like systems; native Windows support has been in progress rather than a stable mainstream deployment path. |
| [Zeek](https://github.com/zeek/zeek) | Linux, BSD, macOS; BSD license | Network security monitoring framework that converts traffic into structured protocol events and logs, then lets analysts write detection logic in a Turing-complete scripting language. It is evidence-first rather than signature-first. |
| [Security Onion](https://github.com/Security-Onion-Solutions/securityonion) | Linux platform; open source | Network and host security monitoring distribution that integrates Zeek, Suricata, Elastic components, endpoint telemetry, alert triage, and hunting workflows. It is capable but resource-hungry and best treated as a platform, not a single-agent install. |
| [SELKS / Clear NDR Community](https://github.com/StamusNetworks/Clear-NDR-ISO) | Linux platform; GPL-3.0 | Turnkey Suricata network detection and response platform that evolved from SELKS into Clear NDR Community. Current releases use Suricata, Fluentd, OpenSearch, EveBox, Arkime, and the Scirius hunting interface, making it a practical way to evaluate Suricata telemetry. |
| [Malcolm](https://github.com/idaholab/Malcolm) | Containerized Linux platform; open source | Network traffic analysis framework combining full packet capture, Zeek logs, Suricata alerts, Arkime session search, and dashboards. It is especially strong for retrospective analysis and small sensor deployments. |
| [Wazuh](https://github.com/wazuh/wazuh) | Linux manager; agents for major operating systems | Open-source XDR and SIEM platform using endpoint agents, log analysis, file integrity monitoring, vulnerability context, configuration assessment, and active response. It is not a pure network IDS, but it correlates host evidence that network sensors miss. |
| [OSSEC](https://github.com/ossec/ossec-hids) | Unix-like systems; GPL | Original host-based intrusion detection system for log analysis, file integrity monitoring, rootkit checks, and active response. The codebase is historically important, but most new deployments should evaluate the actively developed Wazuh fork first. |
| [CrowdSec](https://github.com/crowdsecurity/crowdsec) | Linux, Windows, containers; open core | Behavioral intrusion prevention engine that parses logs, detects attacks such as brute force and web exploitation, and applies community-powered IP reputation through separate enforcement bouncers. |
| [fail2ban](https://github.com/fail2ban/fail2ban) | Unix-like systems; GPL | Log-scanning daemon that bans source addresses after repeated authentication failures or other configurable events. It is simple and useful for small services, but it is reactive, host-centric, and not a substitute for a real detection pipeline. |
| [RITA](https://github.com/activecm/rita) | Linux with Docker; GPL-3.0 | Framework that ingests Zeek logs and hunts command-and-control behavior through beaconing analysis, long connections, DNS tunneling indicators, and threat-intelligence checks. It assumes you already collect good Zeek telemetry. |
| [Maltrail](https://github.com/stamparm/Maltrail) | Linux and other Python platforms; MIT | Lightweight malicious-traffic detection system that correlates network events with public blacklists, static trails, and simple heuristics. It is easy to trial but requires tuning because public indicators can be broad or stale. |
| [EveBox](https://github.com/jasonish/evebox) | Linux and web UI; open source | Web interface and event management layer for Suricata EVE JSON. It helps analysts search, review, comment on, and pivot through alerts without building a full SIEM first. |

Selection and deployment notes:

- A SPAN port or network tap that drops packets under load will make every downstream detection tool look worse than it is.
- Suricata signatures and Zeek metadata answer different questions; mature deployments commonly use both.
- Inline IPS can block attacks and can also block business traffic, so start in detection mode and measure false positives.
- Retain protocol logs and flow metadata even when full packet capture is too expensive.

## Packet capture and protocol analysis (13)

Packet analysis tools expose what actually crossed the wire. Some are interactive dissectors, some are lightweight capture daemons, and some are large-scale indexing systems.

Capturing traffic can reveal credentials, personal data, and sensitive business content. Capture only on networks you own or are authorized to assess, and control access to resulting files.

| Tool | Platform or model | What it actually does |
|---|---|---|
| [Wireshark](https://gitlab.com/wireshark/wireshark) | Windows, macOS, Linux, Unix; GPL-2.0 | Reference graphical protocol analyzer with deep dissectors, display filters, stream reconstruction, statistics, export objects, and support for many capture formats. It is the standard tool for packet-level investigation. |
| [tcpdump](https://github.com/the-tcpdump-group/tcpdump) | Unix-like systems; BSD license | Foundational command-line packet capture tool using libpcap and BPF filters. It is ideal for quick captures on servers, although Windows use requires Npcap or WinPcap support and most Windows analysts choose Wireshark instead. |
| [TShark](https://www.wireshark.org/docs/man-pages/tshark.html) | Windows, macOS, Linux, Unix | Command-line protocol analyzer built on the Wireshark engine. It applies display filters, prints selected fields, converts formats, and fits packet analysis into scripts and incident-response automation. |
| [dumpcap](https://www.wireshark.org/docs/man-pages/dumpcap.html) | Windows, macOS, Linux, Unix | Capture component distributed with Wireshark that writes packets efficiently to disk with ring-buffer and privilege-separation support. It is often the right capture engine when Wireshark or TShark is only needed later for analysis. |
| [termshark](https://github.com/gcla/termshark) | Linux, macOS, Windows, BSD, Termux; MIT | Terminal user interface for TShark that resembles Wireshark and can inspect live interfaces or pcap files. It is useful on remote systems, but the upstream release cadence has been slow since version 2.4.0. |
| [Sniffnet](https://github.com/GyulyVGC/sniffnet) | Windows, macOS, Linux; open source | Rust graphical traffic monitor focused on live flow visibility, application protocols, endpoints, geography, notifications, and report export. It is approachable, but it is not a byte-level replacement for Wireshark. |
| [Arkime](https://github.com/arkime/arkime) | Linux; Apache-2.0 | Large-scale full packet capture and session indexing system with search, SPI data, multi-cluster support, and integrations with intrusion-detection evidence. It is designed for sensors and retention, not laptop triage. |
| [mitmproxy](https://github.com/mitmproxy/mitmproxy) | Windows, macOS, Linux; MIT | Interactive interception proxy for HTTP, HTTPS, WebSocket, and related traffic. It requires a trusted local CA and explicit client configuration, which makes it excellent for debugging but unsuitable for passive network-wide capture. |
| [bettercap](https://github.com/bettercap/bettercap) | Linux, macOS, Windows; GPL-3.0 | Modular network attack and monitoring framework covering reconnaissance, credential capture, MITM techniques, Wi-Fi, BLE, and scripted automation. Its capabilities are dual-use and should be run only in authorized labs or assessments. |
| [ngrep](https://github.com/jpr5/ngrep) | Unix-like systems; open source | Network grep that matches regular expressions against packet payloads while honoring BPF-style capture filters. It is fast for plaintext protocols, but modern encryption removes much of the payload visibility it was designed around. |
| [NetworkMiner](https://www.netresec.com/?page=NetworkMiner) | Primarily Windows; GPLv2 free edition | Passive network forensic tool that extracts hosts, sessions, files, images, credentials in legacy protocols, and certificates from live traffic or pcap files. The free edition is open source; the professional edition adds commercial features. |
| [EtherApe](https://etherape.sourceforge.io/) | Linux and Unix-like systems; GPL | Graphical live network traffic browser that displays hosts and protocols as a changing topology. It is helpful for immediate situational awareness, not for rigorous forensic reconstruction. |
| [pktmon](https://learn.microsoft.com/windows-server/networking/technologies/pktmon/pktmon) | Windows; built-in proprietary | Microsoft packet capture and diagnostic utility included with modern Windows versions. It can capture traffic without installing a third-party driver, export data for analysis, and help triage filtering or connectivity problems with administrative rights. |

Selection and deployment notes:

- Capture first with tcpdump or dumpcap when disk and CPU are constrained; analyze later with Wireshark.
- Full packet capture is evidence and sensitive data at the same time, so encrypt storage and define retention.
- TLS means metadata such as endpoints, timing, certificate details, and flow volume often matters more than payload content.
- A cloud pcap service should never receive unsanitized production captures without approval.

## Scanning and attack-surface discovery (11)

Discovery tools identify live hosts, exposed services, certificate behavior, and sometimes vulnerabilities. Scan speed and scan depth are different goals: internet-wide scanners trade state and context for throughput, while Nmap and vulnerability scanners collect richer evidence.

Scan only networks and services you own or are explicitly authorized to test. Even low-rate scans can disrupt fragile embedded devices.

| Tool | Platform or model | What it actually does |
|---|---|---|
| [Nmap](https://github.com/nmap/nmap) | Windows, macOS, Linux, BSD; open source | Host discovery, port scanning, service and version detection, OS inference, traceroute, and the extensible Nmap Scripting Engine. It remains the reference tool for detailed network discovery. |
| [Masscan](https://github.com/robertdavidgraham/masscan) | Linux, macOS, Windows, BSD; AGPL-3.0 | Asynchronous Internet-scale TCP and UDP scanner that can transmit millions of packets per second on suitable Linux hardware. It is extremely fast and easy to misuse, so rate limits, exclusions, and authorization matter. |
| [ZMap](https://github.com/zmap/zmap) | Linux, macOS, BSD; Apache-2.0 | Stateless single-packet scanner designed for Internet-wide research scans of one port or probe type. It supports Linux, macOS, and BSD, but not Windows, and pairs with ZGrab for application handshakes. |
| [ZGrab 2](https://github.com/zmap/zgrab2) | Unix-like systems; Apache-2.0 | Stateful application-layer scanning framework that performs protocol handshakes after discovery, including HTTP, TLS, SSH, and other services. It turns a list of open endpoints into structured service evidence. |
| [RustScan](https://github.com/RustScan/RustScan) | Windows, macOS, Linux; GPL-3.0 | Fast port scanner intended to find open ports quickly and hand them to Nmap for detailed service inspection. Practical speed depends on file-descriptor limits and target behavior, not just the scanner itself. |
| [Naabu](https://github.com/projectdiscovery/naabu) | Windows, macOS, Linux; MIT | Lightweight ProjectDiscovery port scanner with pipe-oriented input and output, SYN or connect scanning, rate control, and integration with other reconnaissance tools. It prioritizes composability over deep analysis. |
| [Nuclei](https://github.com/projectdiscovery/nuclei) | Windows, macOS, Linux; MIT | Template-driven scanner for vulnerabilities, exposures, misconfigurations, and technology fingerprints. It is not a conventional port scanner; its value depends on template quality, scope control, and careful interpretation. |
| [Greenbone Community Edition](https://greenbone.github.io/docs/latest/) | Linux; open source | Full vulnerability-management stack built around the OpenVAS scanner, vulnerability-test feed, gvmd management daemon, and web interface. It is heavier than template scanners but provides credentialed scanning and lifecycle-oriented reporting. |
| [arp-scan](https://github.com/royhills/arp-scan) | Linux, macOS, BSD; GPL | Layer-2 discovery tool that sends ARP requests and identifies local-network devices by MAC address and vendor. It works only on the local broadcast domain, but often finds hosts that ignore ping. |
| [netdiscover](https://github.com/netdiscover-scanner/netdiscover) | Linux and Unix-like systems; GPL | Active and passive ARP reconnaissance tool for mapping local networks, spotting unexpected stations, and observing address changes. It is most useful on switched or wireless LANs where ARP is visible. |
| [Angry IP Scanner](https://angryip.org/) | Windows, macOS, Linux; GPL | Cross-platform graphical IP and port scanner with plugin-based fetchers for hostnames, MAC addresses, ports, and other basic facts. It is simple enough for non-specialists and small networks. |

Selection and deployment notes:

- Start with a slow, documented scope and increase rate only after watching loss and target impact.
- Masscan and ZMap find exposure quickly, but Nmap or application handshakes are usually needed to understand what the service actually is.
- Internet-wide scanning requires exclusion handling, abuse contact preparation, and a defensible research purpose.
- Scanner output becomes much more valuable when joined with asset ownership and business context.

## Honeypots and deception (9)

Honeypots are controlled decoys that observe scanning, exploitation, credential guessing, or post-compromise behavior. Low-interaction systems emulate services; high-interaction systems expose a real or realistic environment and require stronger isolation.

A honeypot must never contain sensitive data or become a useful pivot into production. Treat egress control, logging, snapshotting, and legal review as part of the deployment.

| Tool | Platform or model | What it actually does |
|---|---|---|
| [Cowrie](https://github.com/cowrie/cowrie) | Linux and Python platforms; BSD-style | Medium-to-high-interaction SSH and Telnet honeypot that emulates a Unix shell, records credentials and commands, saves uploaded files, supports replayable terminal logs, and can proxy to a controlled backend. |
| [T-Pot](https://github.com/telekom-security/tpotce) | Linux multi-container platform; GPL-3.0 | All-in-one multi-honeypot platform packaging more than twenty decoys with Elastic-based visualization, attack maps, Suricata, and supporting analysis tools. It is an excellent lab or research sensor but needs substantial memory, disk, and isolation. |
| [Dionaea](https://github.com/DinoTools/dionaea) | Linux and Unix-like systems; GPL | Low-interaction honeypot that emulates services such as SMB, HTTP, FTP, and MSSQL to capture exploit attempts and malware payloads. It is useful for malware collection, but many protocol emulations are intentionally shallow. |
| [OpenCanary](https://github.com/thinkst/opencanary) | Linux and Python platforms; BSD-style | Lightweight daemon that imitates services such as SSH, HTTP, FTP, SMB, and databases and emits simple alerts when touched. It is easy to distribute internally as a tripwire rather than a research honeypot. |
| [Beelzebub](https://github.com/beelzebub-labs/beelzebub) | Linux and containers; GPL-3.0 | Low-code deception framework using YAML-defined services, static responses, plugins, and optional LLM-generated interactions. It can create flexible decoys, but LLM cost, fingerprintability, and prompt design must be controlled. |
| [Galah](https://github.com/0x4D31/galah) | Linux and containers; Apache-2.0 | LLM-powered web honeypot that dynamically generates HTTP headers and bodies for arbitrary requests and optionally matches requests with a subset of Suricata rules. It is innovative but expressly experimental and potentially easy to fingerprint. |
| [Conpot](https://github.com/mushorg/conpot) | Linux and Python platforms; open source | Industrial-control-system honeypot that emulates devices and protocols such as Modbus, S7, BACnet, SNMP, and IPMI. It helps study OT scanning, but a shallow emulation cannot faithfully reproduce a real plant or controller. |
| [Endlessh](https://github.com/skeeto/endlessh) | Unix-like systems; open source | SSH tarpit that slowly sends endless banner text to clients, wasting scanner time and exposing attempted sources. It is a tarpit rather than a full honeypot and records limited interaction detail. |
| [Canarytokens](https://github.com/thinkst/canarytokens) | Hosted service or self-hosted server | Deception tokens such as DNS names, URLs, documents, cloud keys, and files that alert when touched. They are not service honeypots; they create high-signal tripwires inside real systems and data stores. |

Selection and deployment notes:

- Put honeypots in a separate security zone with no implicit trust to internal networks.
- Decide whether outbound connections are allowed before deployment; malware downloaded by a honeypot may try to spread.
- Rotate or rebuild high-interaction environments after meaningful compromise.
- Alert on every internal touch of a deception asset, because normal users should have no reason to connect.

## DNS security and privacy (10)

DNS is both a control point and a source of evidence. Resolvers can enforce policy, encrypted transports can reduce local network exposure, and resolver logs can reveal tunneling or command-and-control behavior.

Encrypted DNS improves confidentiality from some observers but also moves trust to the chosen upstream resolver. In enterprises it can bypass security telemetry unless deliberately controlled.

| Tool | Platform or model | What it actually does |
|---|---|---|
| [Pi-hole](https://github.com/pi-hole/pi-hole) | Linux; open source | Network-wide DNS sinkhole that blocks advertising and tracking domains, caches responses, optionally serves DHCP, and provides query statistics. It is simple to deploy but requires careful upstream and blocklist choices. |
| [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) | Windows, macOS, Linux, BSD; GPL-3.0 | DNS filtering server with per-client rules, encrypted upstream DNS, parental-control categories, DHCP features, query logs, and a polished web interface. It overlaps Pi-hole but has richer client-aware policy. |
| [Technitium DNS Server](https://github.com/TechnitiumSoftware/DnsServer) | Windows, macOS, Linux; GPL-3.0 | Cross-platform authoritative and recursive DNS server with DNSSEC, encrypted DNS protocols, zone hosting, blocking apps, APIs, clustering features, and detailed logging. It can replace several simpler DNS components in a small network. |
| [Unbound](https://github.com/NLnetLabs/unbound) | Linux, BSD, macOS, Windows; BSD license | Validating, recursive, caching DNS resolver designed around standards compliance, DNSSEC validation, modularity, and high performance. It is a strong local or organizational resolver rather than a filtering product. |
| [Knot Resolver](https://www.knot-resolver.cz/) | Linux, BSD, macOS; open source | Caching DNS resolver with a Lua-based policy engine, DNSSEC validation, aggressive caching features, and flexible forwarding rules. It suits operators who need programmable resolution behavior. |
| [dnscrypt-proxy](https://github.com/DNSCrypt/dnscrypt-proxy) | Windows, macOS, Linux, BSD; ISC license | Local encrypted DNS proxy supporting DNSCrypt, DNS-over-HTTPS, and related routing, filtering, caching, and anonymization options. It gives fine control but expects the administrator to understand resolver trust and failover. |
| [dnsdist](https://dnsdist.org/) | Linux and Unix-like systems; open source | DNS-aware load balancer, traffic shaper, firewall, and abuse-protection layer placed in front of recursive or authoritative servers. It is built for high-volume operators rather than casual home use. |
| [blocky](https://github.com/0xERR0R/blocky) | Linux, containers, small appliances; open source | DNS proxy and blocker for small networks with caching, conditional upstreams, per-client blocking groups, metrics, and straightforward static-binary deployment. |
| [CoreDNS](https://github.com/coredns/coredns) | Linux, containers, Kubernetes; Apache-2.0 | Plugin-based DNS server used heavily for service discovery and Kubernetes, with plugins for forwarding, caching, rewriting, metrics, and policy. It is infrastructure software rather than a dedicated security appliance. |
| [Stubby](https://github.com/getdnsapi/stubby) | Linux, macOS, Windows, BSD; open source | DNS Privacy stub resolver that forwards local stub queries over DNS-over-TLS using getdns. It is a focused endpoint component, not a filtering server or authoritative DNS platform. |

Selection and deployment notes:

- Log enough DNS metadata to investigate abuse, but avoid retaining more personal browsing detail than policy permits.
- Blocklists reduce noise but cannot replace behavior analysis; malware can use newly registered or compromised legitimate domains.
- Long high-entropy labels, unusual TXT volume, and many unique subdomains can indicate tunneling.
- Force or redirect unmanaged clients to approved resolvers only after considering split-horizon DNS and captive portals.

## Network monitoring and flow visibility (11)

Monitoring tools tell you what is normal before you try to identify what is malicious. Interface counters, per-process bandwidth, flow records, wireless observations, and latency history each answer different operational questions.

Security monitoring benefits from boring availability data: packet loss, congestion, and misconfiguration can mimic attacks and can also hide them.

| Tool | Platform or model | What it actually does |
|---|---|---|
| [ntopng](https://github.com/ntop/ntopng) | Linux, Windows, embedded systems; open core | Web-based traffic visibility platform using nDPI application classification, host and flow views, alerts, historical data, and optional add-ons. The community edition is open source, while several advanced features are commercial. |
| [Kismet](https://github.com/kismetwireless/kismet) | Primarily Linux; GPL | Wireless network detector, sniffer, and intrusion-detection component for Wi-Fi, Bluetooth, and some software-defined-radio sources. It excels at discovering radios and wireless behavior rather than wired-flow accounting. |
| [Netdata](https://github.com/netdata/netdata) | Linux, macOS, Windows, containers; open core | High-resolution host and infrastructure metrics collector with per-second charts, alarms, and distributed visibility. It is not a dedicated security monitor, but rapid detection of resource and network anomalies makes it useful to defenders. |
| [vnStat](https://github.com/vergoh/vnstat) | Linux, BSD, macOS; GPL | Small traffic-accounting daemon that records interface throughput and historical byte counts using kernel statistics rather than packet capture. It is lightweight, privacy-preserving, and limited to volume accounting. |
| [iftop](https://pdw.ex-parrot.com/iftop/) | Unix-like systems; GPL | Terminal display of current bandwidth use by host pair, analogous to top for network traffic. It is useful for quickly finding the conversation consuming a link, but it does not maintain deep history. |
| [nethogs](https://github.com/raboof/nethogs) | Linux; limited macOS and FreeBSD builds; GPL | Terminal tool that groups live bandwidth use by process rather than by connection. Full process attribution depends on the Linux /proc filesystem; macOS and FreeBSD builds can show connections but not the same process detail. |
| [nfdump](https://github.com/phaag/nfdump) | Unix-like systems; open source | NetFlow version 5, version 9, and IPFIX collection, storage, filtering, and analysis toolkit. It is a mature low-overhead way to retain long-lived traffic metadata. |
| [softflowd](https://github.com/irino/softflowd) | Unix-like systems; open source | Passive flow exporter that observes packets with libpcap and exports NetFlow or IPFIX records to a collector. It is useful when a router cannot export flows or when a Linux sensor already sees the traffic. |
| [pmacct](https://github.com/pmacct/pmacct) | Linux and Unix-like systems; GPL | Passive network accounting suite that collects flows, BGP metadata, and packet telemetry, then correlates and exports them to databases, message queues, or analytics systems. |
| [Smokeping](https://oss.oetiker.ch/smokeping/) | Linux and Unix-like systems; GPL | Latency, jitter, and packet-loss measurement system with long-term graphing and alerting. It is excellent for proving whether a suspected security event is actually a chronic path-quality problem. |
| [darkstat](https://github.com/emikulic/darkstat) | Linux, BSD, macOS; GPL and ISC-style components | Small packet-capture statistics daemon that serves interface graphs and host tables over HTTP. It is lightweight and convenient for small systems, but far simpler than NetFlow or an NSM stack. |

Selection and deployment notes:

- Use flow data for long retention and packet capture for short, high-fidelity windows; they solve different cost problems.
- Process-level bandwidth tools answer host questions but do not replace a central flow collector.
- Baseline normal DNS, update-service, cloud, backup, and management traffic before writing anomaly rules.
- Wireless visibility needs appropriate adapters and monitor-mode support; not every Wi-Fi chipset can capture usefully.

## Network forensics and PCAP utilities (9)

Forensic tools extract objects, credentials exposed by legacy protocols, conversations, and metadata from captures. The same extraction features can be abused, so authorization and evidence handling are essential.

Online analyzers are convenient, but uploaded pcaps may contain personal data, credentials, internal addresses, and business secrets. Sanitize or use local tooling when in doubt.

| Tool | Platform or model | What it actually does |
|---|---|---|
| [BruteShark](https://github.com/odedshimon/BruteShark) | Windows GUI; Windows and Linux CLI; GPL-3.0 | Network forensic analysis tool that reconstructs sessions, maps hosts, extracts files and credentials from legacy or weakly protected protocols, and exports password hashes in cracking-friendly formats. Development has been slower in recent years, so validate it on modern captures. |
| [PCredz](https://github.com/lgandx/PCredz) | Linux, macOS, Windows; open source | Python credential extraction tool that parses pcaps or live interfaces for plaintext credentials, NTLM material, Kerberos data, SNMP communities, and other exposed authentication artifacts. Its findings demonstrate why legacy protocols should be eliminated. |
| [Wireshark CLI utilities](https://www.wireshark.org/docs/man-pages/) | Windows, macOS, Linux, Unix | Family of utilities including editcap, mergecap, capinfos, reordercap, and text2pcap for slicing, merging, inspecting, correcting, and converting capture files. They are essential for preparing evidence before deep analysis. |
| [tcpflow](https://github.com/simsong/tcpflow) | Linux, macOS, BSD; open source | TCP stream reassembly tool that stores each flow as a separate file and extracts metadata in structured reports. It is useful when object reconstruction matters more than packet-by-packet browsing. |
| [Xplico](https://github.com/xplico/xplico) | Linux; open source; legacy | Network forensic analysis framework that decodes application sessions and reconstructs artifacts from pcaps. The project is old and slow-moving, so treat it as a specialized legacy option rather than a modern default. |
| [pcapfix](https://f00l.de/pcapfix/) | Windows, Linux, macOS; open source | Utility that attempts to repair corrupted or truncated pcap and pcapng files by reconstructing headers and packet boundaries. It is a recovery utility, not a guarantee that incomplete evidence can be trusted. |
| [A-Packets](https://apackets.com/) | Web service; freemium | Browser-based pcap analysis service that surfaces protocols, sessions, files, findings, and host relationships. Free public analyses can expose uploaded captures, so use it only for nonsensitive or deliberately shareable data. |
| [Malware-Traffic-Analysis.net](https://malware-traffic-analysis.net/) | Public dataset and training resource | Long-running collection of malware infection pcaps, exercises, alerts, and write-ups. It is a strong practice corpus because analysts can compare their independent findings with documented answers. |
| [Netresec Public PCAP list](https://www.netresec.com/?page=PcapFiles) | Public dataset index | Curated index of publicly available capture files from competitions, malware analysis, research, and network troubleshooting. It saves analysts from creating artificial traffic when realistic examples already exist. |

Selection and deployment notes:

- PacketTotal no longer exists as a current service; it became DynamiteLab and the public service was later discontinued, so old blog references should not be copied blindly.
- Record capture time zone, interface, filter, dropped-packet count, and analyst identity in the case notes.
- Do not crack extracted authentication hashes unless that activity is explicitly within scope.
- Preserve the original capture hash before editing or filtering a derivative file.

## Secure remote access and overlay networks (10)

Remote-access and overlay tools create encrypted connectivity across untrusted networks. They differ sharply in identity management, peer discovery, access-control granularity, and dependence on hosted coordination services.

A VPN is not automatically a zero-trust architecture. It often broadens network reach unless paired with segmentation, identity-aware policy, device posture, and application-level authorization.

| Tool | Platform or model | What it actually does |
|---|---|---|
| [WireGuard](https://www.wireguard.com/) | Linux, Windows, macOS, mobile, BSD; open source | Small, modern VPN protocol and implementations using public-key authentication, roaming-friendly design, and very little configuration surface. It is intentionally simple and leaves identity distribution and user management to external tooling. |
| [OpenVPN Community Edition](https://github.com/OpenVPN/openvpn) | Windows, macOS, Linux, mobile; GPL | Mature TLS-based VPN implementation with broad platform support, flexible authentication, and extensive deployment documentation. It is more verbose and generally less elegant than WireGuard but remains widely interoperable. |
| [strongSwan](https://www.strongswan.org/) | Linux, BSD, Android; GPL | IPsec keying and VPN implementation supporting IKEv2, certificate authentication, road-warrior and site-to-site designs, and integration with operating-system networking. It fits standards-based interoperability requirements. |
| [Tailscale](https://github.com/tailscale/tailscale) | Windows, macOS, Linux, mobile; client open source | WireGuard-based mesh network service that simplifies identity, NAT traversal, ACLs, device keys, and subnet routing. Clients are open source, but the default coordination service is hosted and commercial controls apply at scale. |
| [Headscale](https://github.com/juanfont/headscale) | Linux servers; open source | Open-source implementation of a Tailscale coordination server for self-hosting control-plane functions. It reduces dependence on the hosted service but moves availability, backups, upgrades, and policy operations onto your team. |
| [NetBird](https://github.com/netbirdio/netbird) | Windows, macOS, Linux, mobile; open source | WireGuard management plane with identity integration, peer groups, ACLs, setup keys, and self-hosting options. It is a strong open alternative when centralized but self-controlled WireGuard administration is required. |
| [Nebula](https://github.com/slackhq/nebula) | Linux, Windows, macOS, BSD, mobile ports; MIT | Certificate-authority-based overlay networking system originally created at Slack. Lighthouse nodes help peers discover each other while cryptographic certificates define identity and firewall groups. |
| [innernet](https://github.com/tonarino/innernet) | Linux and other Unix-like systems; MIT | WireGuard-based private network system that models peers and access in terms of CIDRs. It is actively maintained but still describes itself as experimental and has not received an independent security audit. |
| [ZeroTier](https://github.com/zerotier/ZeroTierOne) | Windows, macOS, Linux, mobile; source-available | Virtual Ethernet overlay with encrypted peer-to-peer transport, network controllers, and simple device onboarding. Its licensing is not a conventional OSI open-source license, so review terms before embedding or commercial deployment. |
| [OpenZiti](https://github.com/openziti/ziti) | Windows, macOS, Linux, mobile, embedded; Apache-2.0 | Zero-trust networking platform that embeds identity and policy into application connectivity rather than exposing broad network subnets. It is more architecturally involved than a VPN but enables narrower service-level access. |

Selection and deployment notes:

- Prefer device and user identity over static shared keys when people or fleet operations are involved.
- Decide whether subnet routers create lateral movement paths that bypass existing segmentation.
- Self-hosting the coordination plane improves control but does not remove the need for backup, monitoring, and incident response.
- Measure performance separately from security; NAT traversal, relay fallback, MTU, and encryption overhead can dominate user experience.

## Testing, emulation, and packet crafting (8)

Testing tools generate controlled traffic, replay captures, craft malformed packets, or emulate adversary behavior. They are indispensable for validating sensors and firewall rules, and several are intentionally dual-use.

Run active emulation only in a lab or within written authorization. Tools such as credential poisoners can disrupt real authentication systems and capture real secrets.

| Tool | Platform or model | What it actually does |
|---|---|---|
| [Scapy](https://github.com/secdev/scapy) | Cross-platform Python; GPL-2.0 | Interactive packet crafting, decoding, scanning, fuzzing, and injection library. It is the fastest way to prototype unusual packets and validate whether a sensor understands a protocol correctly. |
| [hping3](https://github.com/antirez/hping) | Unix-like systems; GPL | Command-line TCP, UDP, ICMP, and raw-IP packet generator used for firewall testing, path discovery, traceroute variants, and controlled denial-of-service research. It is old but still useful for precise packet experiments. |
| [tcpreplay](https://github.com/appneta/tcpreplay) | Linux, macOS, BSD, Windows support varies; GPL | Suite for replaying captured traffic at controlled speeds, editing endpoints, splitting traffic across interfaces, and testing IDS, IPS, firewall, and capture pipelines with realistic pcaps. |
| [Ostinato](https://github.com/pstavirs/ostinato) | Windows, macOS, Linux; GPL | Packet and traffic generator with a GUI, programmable streams, protocol templates, statistics, and a Python API. It is useful when repeatable load and protocol variation matter more than one-off packet injection. |
| [impacket](https://github.com/fortra/impacket) | Cross-platform Python; Apache license with exceptions | Collection of Python classes and example tools for low-level Windows network protocols including SMB, MSRPC, Kerberos, LDAP, and WMI. It is essential for protocol research and authorized Active Directory assessments. |
| [Responder](https://github.com/lgandx/Responder) | Linux and Windows; open source | LLMNR, NBT-NS, and mDNS poisoning framework that can capture or relay authentication material in misconfigured Windows networks. It is powerful, intrusive, and appropriate only during explicitly authorized assessments. |
| [mitm6](https://github.com/dirkjanm/mitm6) | Linux and Windows; open source | IPv6 man-in-the-middle testing tool that abuses rogue router advertisements, DHCPv6, and DNS behavior in Windows domains. It demonstrates why unused IPv6 must still be governed. |
| [boofuzz](https://github.com/jtpereyda/boofuzz) | Cross-platform Python; GPL-2.0 | Maintained successor to the Sulley network-protocol fuzzing framework with structured protocol definitions, instrumentation, failure detection, and test-case recording. It is aimed at finding robustness and parser flaws. |

Selection and deployment notes:

- Validate a rule change by replaying both malicious and benign samples; blocking the attack while breaking production is not a pass.
- Keep poisoning and relay tools out of shared or production networks unless the rules of engagement explicitly permit them.
- Record packet rates and interface statistics during tests so sensor packet loss is visible.
- Fuzz outputs are evidence about parser robustness, not automatically exploitable vulnerabilities.

## Detection content and threat intelligence (9)

Detection content and intelligence feeds provide reusable knowledge, but indicators age quickly and context matters more than volume. The strongest programs measure precision, coverage, and operational cost instead of counting imported indicators.

Community indicators are leads, not verdicts. Validate them against your telemetry, asset criticality, and collection quality.

| Tool | Platform or model | What it actually does |
|---|---|---|
| [Sigma](https://github.com/SigmaHQ/sigma) | Detection format and rule repository | Vendor-neutral detection-rule format with a large public repository for log-based detections. Rules usually need conversion, field mapping, environment tuning, and testing before they become useful in a SIEM. |
| [YARA](https://github.com/VirusTotal/yara) | Cross-platform; BSD license | Pattern-matching engine for identifying and classifying files or memory using textual and binary rules. It is not network-specific, but network-extracted files and malware samples often become YARA inputs. |
| [Emerging Threats Open rules](https://rules.emergingthreats.net/) | Snort and Suricata rules; community feed | Public rule set covering exploit activity, malware families, command-and-control endpoints, scanning behavior, and policy violations. It is a useful baseline, but broad rules require local tuning. |
| [URLhaus](https://urlhaus.abuse.ch/) | abuse.ch community service | Database and feeds of malware-distribution URLs contributed for sharing and blocking. URL indicators expire quickly and should be treated as time-sensitive intelligence. |
| [ThreatFox](https://threatfox.abuse.ch/) | abuse.ch community service | Indicator-sharing platform for malware-related IPs, domains, URLs, hashes, and other observables with export formats suitable for detection pipelines. |
| [Feodo Tracker](https://feodotracker.abuse.ch/) | abuse.ch community service | Tracks command-and-control infrastructure associated with selected botnet families and publishes blocklists in multiple formats. Lists are operationally useful but must be reviewed before automated blocking. |
| [MISP](https://github.com/MISP/MISP) | Linux platform; open source | Threat-intelligence sharing and management platform supporting events, attributes, galaxies, taxonomies, feeds, correlations, and sharing communities. It is a system of record and exchange, not a sensor. |
| [OpenCTI](https://github.com/OpenCTI-Platform/opencti) | Linux and containers; open source | Cyber threat-intelligence knowledge platform centered on entities, relationships, observables, reports, and graph-oriented analysis. It suits mature programs that need structured intelligence rather than simple feeds. |
| [CISA Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | Public vulnerability catalog | Catalog of vulnerabilities known to be exploited in the wild, maintained by CISA. It is an excellent prioritization input because exploitation evidence is more actionable than a raw CVSS score. |

Selection and deployment notes:

- Measure true positives, false positives, time-to-detect, and analyst cost for each feed.
- Expire indicators automatically; a years-old IP address may now belong to an unrelated service.
- Separate strategic intelligence, operational actor context, and tactical machine-readable indicators.
- Never let a public feed become the sole basis for severe automatic action against critical infrastructure.

## Build a defensible network security stack

A strong stack is a set of observations and controls that fail independently. Do not begin by buying every category in this list; begin by deciding which questions you must be able to answer during an incident.

| Environment | Minimum useful combination | What it lets you answer | First scaling step |
|---|---|---|---|
| Personal or home network | One outbound host firewall, one DNS resolver, one capture tool | Which process connected where, which domains were requested, what crossed the wire | Add flow history and a small honeypot or canarytoken |
| Small office | Managed edge firewall, DNS filtering, Wireshark or tcpdump, fail2ban or CrowdSec, immutable remote logs | Which device talked to which service, whether brute force occurred, what changed at the edge | Add Suricata in detection mode and centralized flow export |
| Growing organization | Zeek plus Suricata, NetFlow/IPFIX retention, Wazuh or a SIEM, controlled egress, vulnerability management | Which assets are exposed, which sessions look abnormal, whether endpoint evidence confirms network evidence | Add packet capture windows, formal detection engineering, and threat-intelligence governance |
| Industrial or sensitive network | Passive monitoring first, strict segmentation, no uncontrolled active scanning, protocol-aware rules, tested rollback | Whether unexpected commands, scanning, or new relationships appear between zones | Add deception assets and carefully approved active validation in a maintenance window |

### Layer relationships

- Host outbound firewalls control process egress but cannot see unmanaged devices.
- Edge firewalls control segments but often cannot attribute traffic to a process or user.
- DNS controls are inexpensive and broad but fail when malware uses hard-coded IP addresses or approved resolvers are bypassed.
- IDS signatures find known patterns, while Zeek-style metadata supports questions the rule author never anticipated.
- Honeypots and canarytokens produce high-signal alerts because legitimate users should never touch them.
- Full packet capture is the most faithful evidence and usually the most expensive and sensitive telemetry.

## Evaluation checklist

Use these questions before putting any tool into production:

1. Is the project actively maintained, and are security issues handled through a visible process?
2. Does the license permit your intended use, redistribution, modification, and commercial deployment?
3. Which operating system versions and kernel or driver dependencies are actually supported?
4. Does the tool enforce policy, only observe traffic, or do both?
5. Can enforcement be disabled quickly, and is rollback tested rather than assumed?
6. Where do logs, pcaps, credentials, geolocation data, or threat-intelligence lookups leave the host?
7. What happens when the vendor feed, cloud service, license server, or coordination plane is unavailable?
8. How are false positives measured before automation is enabled?
9. Can output be exported in stable formats such as JSON, EVE, NetFlow, syslog, or OpenMetrics?
10. Does the tool still behave correctly under packet loss, IPv6, encryption, NAT, VLAN tags, and asymmetric routing?
11. Are administrative interfaces protected by strong authentication, least privilege, and network restrictions?
12. Can the deployment be recreated through version-controlled configuration rather than manual clicks?

## Operational workflows

### Validate a new firewall rule safely

1. Write the rule in a version-controlled configuration or document it as an exact change request.
2. Identify the expected source, destination, service, direction, account, and business owner.
3. Measure current traffic for long enough to catch weekly or monthly jobs.
4. Apply the rule in log-only or alert-only mode when the platform supports it.
5. Compare expected and unexpected matches, including IPv6 and NAT variants.
6. Enable enforcement during a rollback window with a responsible administrator online.
7. Keep the rollback path independent of the firewall being modified.
8. Record what was blocked, what was allowed, and when the rule should be reviewed again.

### Build a first network detection lab

1. Create one victim VM, one attacker VM, and one sensor VM on an isolated virtual network.
2. Install Zeek and Suricata on the sensor, then confirm that it sees traffic promiscuously.
3. Generate ordinary browsing, DNS, SSH, and file-transfer traffic and save the logs.
4. Replay a public malware-traffic capture with tcpreplay and compare alerts with the documentation.
5. Write one detection for behavior you understand, such as periodic outbound connections to a test host.
6. Deliberately create false positives by varying update services, cloud endpoints, and scan timing.
7. Add a Cowrie honeypot and verify that every interaction is forwarded to your log store.
8. Capture packets only for short windows and practice extracting evidence with Wireshark and TShark.
9. Document what the sensor cannot see: encrypted payload content, host process identity, and traffic that bypasses the tap.

### Investigate a suspicious outbound connection

1. Identify the local process, user, parent process, executable path, signer, hash, and command line.
2. Resolve the destination carefully through passive DNS, certificate transparency, ASN data, and internal DNS logs.
3. Check whether the destination is a shared cloud, content-delivery, update, or collaboration service before calling it malicious.
4. Examine timing, byte volume, session duration, jitter, and repetition rather than only the domain reputation.
5. Look for related connections from the same process and similar connections from other hosts.
6. Preserve volatile evidence before terminating the process or isolating the host.
7. Contain by host firewall, EDR network isolation, DNS policy, or edge rule according to speed and blast radius.
8. Search retrospectively through DNS, flow, proxy, and authentication telemetry for earlier exposure.
9. Write down which telemetry layer first revealed the behavior and which layer would have been faster.

### Deploy a low-risk deception control

1. Choose an asset nobody should touch, such as a fake database listener or an unused document token.
2. Place it where a real attacker would plausibly look, not in an isolated corner nobody can reach.
3. Ensure legitimate indexing, vulnerability scanners, backup agents, and administrators are documented exceptions.
4. Send alerts to a monitored channel with host, user, source, time, and token context.
5. Test the alert path quarterly and review whether scans or misconfigurations create noise.

## Glossary

| Term | Practical meaning |
|---|---|
| Egress filtering | Control of outbound traffic, often used to stop malware callbacks and unapproved data transfer |
| Flow record | Metadata summary of a conversation, typically endpoints, ports, protocol, bytes, packets, and timing |
| Full packet capture | Storage of packet headers and payloads, giving high fidelity but high cost and sensitivity |
| Honeypot | A deliberately exposed decoy system or service used to observe unauthorized interaction |
| IDS | Intrusion detection system, primarily producing alerts or evidence |
| IPS | Intrusion prevention system, placed or integrated so it can block traffic |
| NSM | Network security monitoring, emphasizing evidence collection and analysis rather than signatures alone |
| SPAN port | Switch feature that copies selected traffic to a monitoring port, sometimes imperfectly under load |
| TAP | Passive or active hardware access point for copying network traffic to a sensor |
| Beaconing | Repeated outbound connections with timing or size regularity that may indicate command-and-control activity |
| DNS tunneling | Abuse of DNS queries and responses as a covert data channel |
| Deception token | A fake credential, URL, hostname, file, or object that alerts when touched |


## Monitoring tools compared: what they see and what they miss

No monitoring product sees "the network" as a single objective object. It sees a vantage point, a data model, and a retention budget. This table is the shortest useful mental model.

| Tool or telemetry layer | What it sees well | What it misses | Best first question it answers |
|---|---|---|---|
| Wiretap | Local process identity, outbound destinations, timing, volume, user-presence context, and host-level enforcement decisions | Devices not running it, switched-network traffic, most encrypted payload content, and complete LAN topology | Which application on this machine sent data, when, and under what user context? |
| Wireshark or tcpdump | Packets that cross the capture interface, protocol fields, retransmissions, malformed traffic, and precise timing | Traffic outside the capture path, host process attribution, most plaintext inside TLS, and long-term behavioral context | Exactly what bits or protocol behavior appeared in this capture window? |
| Zeek | Structured protocol metadata for long periods: DNS, TLS certificates, HTTP, SSH, files, unusual events, and connection summaries | Payload semantics inside encryption, process identity, and traffic that bypasses the sensor | What does normal protocol behavior look like, and where does this event deviate? |
| Suricata or Snort | Known signatures, protocol anomalies, flow events, file metadata, and optionally inline blocking opportunities | Attacks without useful signatures or metadata, encrypted internals, and traffic lost before inspection | Is there a known-bad or policy-breaking pattern in inspected traffic? |
| ntopng | Application-classified traffic, top talkers, interfaces, risks, and operational traffic distribution | Payload truth, endpoint process proof, and some low-level packet behavior | Who is using the network, how much, and toward which services? |
| NetFlow or IPFIX in nfdump | Compact long-term conversation summaries, volume, endpoints, ports, and rough timing | Payloads, exact packet timing, process identity, and rich application semantics | Which rare or repeated communication relationship occurred weeks ago? |
| Arkime | Indexed sessions plus retrievable full packets when capture succeeds | Anything outside sensor placement or retention, plaintext inside encryption, and host intent | Can we retrieve the actual packets for a session that happened days ago? |
| DNS resolver logs | Names requested by clients that use the resolver, response data, and filtering decisions | Direct-IP connections, application-controlled encrypted DNS, and whether a connection succeeded | Which client asked for this name and how often? |
| Honeypot telemetry | High-signal interaction with a decoy, credentials tried, commands, exploit probes, and attacker tooling | Legitimate production context and attacks that never encounter the decoy | Is anyone scanning, touching, or exploiting something no user should touch? |

The practical lesson is to pair at least one **process-aware** source with at least one **wire-aware** source. Process-aware data tells you who initiated traffic. Wire-aware data tells you what the network really carried. Neither is sufficient alone in a serious investigation.

## Verifying what tools actually do on your network

Security tools make claims: "no telemetry", "blocks trackers", "inspect encrypted traffic", "zero trust", "AI correlation", or "local only". Treat those claims as hypotheses. The unique angle of this repository is verification: observe the real behavior of the tool itself before trusting the behavior it reports in other software.

[Wiretap](https://github.com/aixisstudio/Wiretap), maintained by the author of this list, was built for this problem. It observes real outbound network behavior at the endpoint, attributes connections to processes, enriches them locally, and lets a user or administrator test whether software behaves the way its documentation claims. It is not magic and it does not decrypt arbitrary TLS; its value is that it ties destinations, timing, volume, and process identity together in a way packet-only tools usually cannot.

### Recipe 1: verify whether an application sends telemetry

1. Install the application in a disposable VM or test user profile.
2. Start Wiretap and a packet capture at the same time, recording exact start timestamps.
3. Create a no-input baseline for at least 15 minutes before launching the application.
4. Launch the application, do not sign in, and record every new process-to-destination relationship.
5. Compare endpoints seen by Wiretap with DNS resolver logs and the packet capture.
6. Distinguish operating-system connections, crash reporting, update checks, document synchronization, and application telemetry.
7. Change one privacy setting at a time and repeat the measurement; do not infer causality from a single run.
8. Export or preserve evidence before deciding whether the behavior is acceptable, expected, or deceptive.

### Recipe 2: verify that an outbound firewall really blocks

1. Select a harmless controlled destination such as a host you own or a documentation IP range used only inside a lab.
2. Establish a successful connection before enforcement and preserve the flow evidence.
3. Add a narrow rule for one process or destination rather than a broad emergency rule.
4. Retry the connection and confirm the failure mode: reset, timeout, silent drop, or application-level error.
5. Confirm in packet capture that SYNs leave, do not leave, or are answered differently than expected.
6. Test a second executable with the same destination to ensure the rule scope is exactly what you intended.
7. Disable the rule and verify restoration; a control without tested rollback is operational risk.
8. Document whether enforcement occurred in the endpoint firewall, DNS layer, proxy, browser extension, or edge device.

### Recipe 3: verify IDS sensor placement

1. Generate benign DNS, HTTP, TLS, SSH, and file-transfer traffic from a controlled host.
2. Replay or generate one harmless test signature in an isolated lab.
3. Confirm that Zeek, Suricata, Snort, or Arkime sees both sides of the conversation rather than only outbound or inbound packets.
4. Introduce VLAN tags, NAT, IPv6, or asymmetric routing representative of production and retest.
5. Measure packet loss at the sensor during peak load; alerts are meaningless if the sensor drops the evidence.
6. Record the exact capture path, interface, span or tap configuration, and time source in the detection runbook.

### Recipe 4: verify DNS filtering claims

1. Force a client to use the intended resolver and verify with `dig` or an equivalent direct resolver query.
2. Query a blocked test domain and record whether the result is NXDOMAIN, a sinkhole address, or a block page.
3. Query the same name over a different resolver or encrypted DNS path only inside an authorized test environment.
4. Attempt a direct connection to a controlled IP address to confirm that DNS filtering is not IP egress filtering.
5. Review per-client logs to ensure the right device, not a router or NAT host, is being attributed.
6. Watch retries after blocking; repeated blocked lookups can reveal persistence even when the application never connects.

### Verification evidence matrix

| Claim to verify | Strong evidence | Weak evidence | Common mistake |
|---|---|---|---|
| Application sends no telemetry | No unexplained flows across repeated controlled runs in Wiretap, resolver logs, and packet capture | Vendor privacy policy or a settings screenshot | Testing only during first launch or ignoring operating-system traffic |
| Firewall rule blocks one process | Process-scoped deny evidence plus packet-level confirmation and successful negative control | The application displays a generic network error | Assuming one process represents every helper process or updater |
| IDS sees the required path | Controlled bidirectional test traffic appears complete in sensor logs | Sensor service is running and interface is up | Ignoring VLAN tags, encryption, asymmetric routing, or span-port loss |
| DNS filter is enforced network-wide | Direct resolver tests from representative clients plus blocked direct-IP control test | Router configuration screen shows filtering enabled | Missing guest VPNs, browser DoH, IPv6 resolvers, or hard-coded DNS |
| Monitor has complete asset coverage | Inventory reconciliation and controlled tests from each network segment | Dashboard displays many devices | Mistaking visible devices for all devices |
| Packet capture is reliable | capinfos metadata, expected test traffic, synchronized timestamps, low drop count | File contains large numbers of packets | Assuming capture volume proves capture completeness |

### A healthy skepticism checklist

- Verify the tool's own outbound connections before using it to judge others.
- Check whether enrichment calls leave the device for DNS, IP reputation, geolocation, updates, or cloud synchronization.
- Record versions and configuration hashes because behavior can change after an update.
- Prefer controls that use operating-system enforcement or documented kernel interfaces over opaque user-space tricks.
- Treat cloud dashboards as evidence copies, not original evidence, unless the architecture and retention are understood.
- Write down blind spots next to every deployment diagram; a diagram without blind spots is usually marketing.

## Contributing

Corrections are welcome, especially for maintenance status, platform support, licensing, inactive projects, and descriptions that overclaim. A useful contribution names the tool, links to primary documentation, and states one concrete operational strength plus one relevant limitation.

Maintained by [aixisstudio](https://github.com/aixisstudio), author of [Wiretap](https://github.com/aixisstudio/Wiretap), a local-first application firewall and network monitor.

## License

MIT
