# 6WIND Virtual Service Router: Which of the 9 VSR Products Fits, What Hardware It Runs On, and Why There's No Public Price (Capacity Table, Dell Appliance Sizes, Licensing)

6WIND Virtual Service Router is a family of nine software routers that run on commercial x86 or Arm servers, as bare metal, virtual machines or containers. **6WIND publishes no price list for any of them.** Each of the nine products needs its own licence, and a second layer of application licences unlocks IPsec, CG-NAT, UPF, PPPoE server, IPoE, DDoS protection and the fast-path firewall. There is no self-service checkout. A budget number comes from a quote or an evaluation request, and that is the single most useful thing to know before you read a feature list.

The rest of this article is aimed at people who already know they want a software router and now have to justify one: which of the nine roles matches your network, what 8 GB of RAM actually buys in routes and sessions, which NICs are in 6WIND's CI, how the Dell R470XL appliance sizes map to cores and ports, and the questions to put in the first email so the quote comes back usable.

> **Short version:** pick the product by role first (edge, subscriber, security, mobility), size the capacity second, ask for the licence list third. No public pricing, no published pps or latency figures, so plan a PoC into the purchase rather than after it.
>
> 👉 [Start a 6WIND VSR licensing and pricing request here](https://sixtynet.net/aff.php?aff=39)

## The nine products, and the extra licence each one tends to need

6WIND's own documentation (version 3.8.12) lists nine products. Older datasheets showed six or eight, so anyone comparing notes with a colleague may be looking at a stale list. Version 3.6.25 had no vBNG, vFW or vUPF at all; the current family does.

| Product | What it is for | Extra application licence |
| --- | --- | --- |
| Virtual Border Router (vBR) | Ready-to-use border router between your network and the outside world | IPsec if you terminate tunnels |
| Virtual Provider Edge (vPE) | IP/MPLS edge services, positioned as an alternative to a physical PE router | IPsec, CG-NAT as needed |
| Virtual Security Gateway (vSecGW) | End-to-end IPsec aggregation for CSP, MNO and enterprise networks | IPsec |
| Virtual Carrier Grade NAT (vCGNAT) | IPv4 address exhaustion, NAT44 and NAT64/DNS64 | CG-NAT |
| Virtual Broadband Network Gateway (vBNG) | Subscriber-aware BNG, multi-million session management | PPPoE server / IPoE |
| Virtual Firewall (vFW) | L3/L4 firewalling inside virtualised and cloud environments | Fast Path Firewall, DDoS |
| Virtual Cell Site Router (vCSR) | Aggregates baseband unit traffic and backhauls it to the core | IPsec, depending on design |
| Virtual CPE (vCPE) | Routing, security and VPN on cheap on-site x86 hardware (uCPE) | IPsec |
| Virtual UPF | 5G user plane: PFCP, PDR/FAR/QER, downlink buffering | UPF |

The takeaway from that table: **the product licence and the application licence are separate purchases.** A vBNG without PPPoE server or IPoE licensing will not terminate subscribers, and a vSecGW without the IPsec application licence will not build tunnels. When you ask for a quote, ask for the licence list, not just the product name.

A few role-level judgements worth making early. If all you need is an IPsec concentrator plus a BGP edge, vSecGW or vBR covers it and there is no reason to take on vBNG's subscriber management surface. If you are replacing an aging PE box with IP/MPLS services, vPE is the direct analogue. If the requirement is mobile, the split is vCSR for RAN backhaul and Virtual UPF for the 5G user plane, and those are different products with different licences.

👉 [Ask which VSR product and licences match your use case](https://sixtynet.net/aff.php?aff=39)

## Dell R470XL appliance: six sizes, published hardware, unpublished price

Since late 2025 there has been a second way to buy: a 1U Dell PowerEdge R470XL pre-integrated, validated and supported by Dell, running the same VSR software. 6WIND describes it as software agility delivered as a turnkey appliance, with procurement, support and lifecycle handled through Dell and its authorised partners.

The hardware is on the datasheet: Intel Xeon 6 P-cores, up to 256 GB of DDR5-6400 RDIMM ECC, PCIe Gen5, OCP 3.0 slots, onboard Intel I350 1G ports, dual hot-swappable SSDs in RAID 1, redundant AC or DC Titanium power supplies and hot-swappable fans. NIC options are NVIDIA/Mellanox ConnectX-6 or ConnectX-7, from 4×25G up to 8×25G, 2×100G up to 8×100G, and up to 4×400G on the largest bin.

| Size | Cores | Memory | Port options |
| --- | --- | --- | --- |
| S | 12 | 16 GB | 4×10G, 4×25G |
| M | 24 | 32 GB | 8×10G, 8×25G |
| M' | 24 | 32 GB | 2×100G |
| L | 32 | 64 GB | 4×100G |
| XL | 48 | 128 GB | 6×100G, 8×100G |
| XXL | 64 | 256 GB | 4×400G |

Two notes on reading that table. The M' bin exists because port count matters more than core count for some edge roles: same 24 cores as M, but two 100G ports instead of eight 25G. And the XXL bin carries 64 cores, which is the number to quote if someone asks how far the platform scales. Prices for all six bins are quoted, not listed.

## What 8 GB of RAM actually buys: routes, tunnels, CG-NAT sessions

6WIND publishes a capability table for an 8 GB footprint. It is the closest thing to a sizing worksheet you will get without a sales call, and it is worth reading closely because the numbers are not small.

| Resource | Capacity at 8 GB RAM |
| --- | --- |
| Virtual routers (VRs) | 32 |
| Routes | 1,000,000 |
| Next-hops | 200,000 |
| Neighbours | 10,300 |
| PBR rules | 4,096 |
| Netfilter rules / conntrack | 10,000 / 262,144 |
| VXLAN interfaces | 512 |
| IPsec tunnels | 100,000 |
| CG-NAT conntracks / NAT entries | 4M / 4M |
| CG-NAT CPE users / blocks | 20K / 80K |

The CG-NAT figures are explicitly labelled empirical and may need tuning per use case, so treat 4M conntracks and 20,000 CPE users as a starting assumption rather than a guarantee. The routing numbers are more solid: a million routes and 200,000 next-hops in 8 GB is the kind of figure that decides whether one instance can hold a full table or whether you need to think about summarisation.

Resource floors are lower than most people assume. Bare metal and VNF deployments need at least 2 GB of RAM and 2 CPU cores, and the default capabilities scale automatically with available memory. Container deployments are where teams get caught out: 6WIND recommends 6 GB of hugepages, 2 GB of standard memory and 512 MB of POSIX shared memory, with an absolute floor of 1 GB hugepages, 1 GB standard memory and 64 MB shared memory. If your Kubernetes node profile was written for stateless microservices, it will not fit a CNF VSR without a dedicated hugepages pool. Container storage is listed as 1 GB minimum, 8 GB recommended.

## Supported CPUs, NICs and platforms (the asterisk is the part that matters)

The 3.8.12 support list covers Intel Xeon E5 v2, v3 and v4, Xeon E7 v2, v3 and v4, Xeon Scalable across Skylake, Cascade Lake, Ice Lake and Sapphire Rapids, Atom C3000, Xeon D, Ampere Altra "Server Snow" and AWS Graviton2. Arm is a first-class target, not an afterthought, which matters if you are standardising on Graviton or Altra for cost reasons.

Virtualisation and cloud: KVM, VMware, AWS and Azure, with virtio, VMXNET3, ENA, PCI passthrough and SR-IOV as the NIC modes. Containers: Docker, Podman, Kubernetes, Red Hat OpenShift and VMware Telco Cloud Platform, the last two added in 3.8.12. Images ship as qcow2, OVA and ISO, with PXE and USB installation, cloud-init and Ansible for provisioning.

NICs are where the fine print lives:

- Intel 1G: 82573, 82576, 82580, I210, I211, I350, I354
- Intel 10G: 82599\*, X520\*, X540, X550\*
- Intel 10G/40G: X710\*, XL710\*, X722, XXV710\*
- Intel 25G/100G: E810\*
- Mellanox ConnectX-4/5/6, 10G to 100G\*
- Broadcom NetXtreme E-Series 100G\*

**`*` means the NIC is integrated in 6WIND's CI with full functional and performance test coverage.** X540 and X722 carry no asterisk. They are listed as supported, but they are not in the tested matrix, and on a router that lives or dies by packet processing that difference is worth more than the price of a different card. If your server bill of materials was inherited from a storage or general compute project, check the NIC part number before you commit to a throughput target.

The feature list is broad enough that repeating all of it would waste your time. What actually differentiates it in an evaluation: BGP, OSPFv2/v3, IS-IS, MPLS LDP, BGP L3VPN, VXLAN EVPN, SR-TE, PCEP and SRv6 on the routing side; IKEv1/v2 with X509 or PSK, AES-GCM, DH groups 31 and 32, AES-NI and QAT acceleration, and static or dynamic SVTI for IPsec; NAT44, NAT64 with DNS64, port block allocation and deterministic NAT for CG-NAT; ACLs, uRPF, BGP Flowspec and a 5-tuple fast-path firewall; PQ, PB-DWRR and HTB scheduling with SFQ for QoS; VRRP plus IPsec session synchronisation for HA.

Management deserves a line of its own because it is often the reason a software router gets rejected by an operations team. CLI and NETCONF/YANG are both there, alongside SNMP, YANG-based telemetry, sFlow, NetFlow/IPFIX, BMP, RBAC with TACACS or Radius, and streaming exports to InfluxDB, Elasticsearch, Kafka, Amazon CloudWatch or Graphite. If your monitoring stack already ingests Kafka, that is a shorter integration than a proprietary collector.

## Why there is no price list, and how to get a number you can budget with

6WIND describes its model as pay-as-you-grow, with an online licensing system that enables features and capacity flexibly. Nothing in the public material states a price, a currency, a billing period, a discount structure, a trial length or a refund policy. Anyone quoting you a figure for a VSR licence is either working from an actual quote or making it up.

That is not a flaw in the research, it is the commercial model: capacity-based licensing sold through a quote, plus application licences that vary by deployment. You can still get to a budget quickly if the first email asks the right four things:

1. Which product licences are required for the role you described, and which application licences sit on top (IPsec, CG-NAT, UPF, PPPoE/IPoE, DDoS, Fast Path Firewall).
2. What the capacity metric is for the tier you are being quoted, and what triggers a step up to the next tier.
3. Whether support, updates and the licence term are bundled or line items.
4. For the Dell appliance route, whether the licence is included in the appliance SKU or quoted separately by Dell or the partner.

Get those four in writing and the comparison against a hardware router stops being apples to oranges. Skip them and you will be comparing a software-only number against a fully supported appliance.

👉 [Request a VSR quote with the licence breakdown in writing](https://sixtynet.net/aff.php?aff=39)

## The performance claim is relative, so budget for a PoC

6WIND's public statements on throughput are consistent but deliberately unquantified: multiple Gigabits of forwarding per CPU core, physical or virtual, scaling linearly to multiple hundreds of Gigabits on a single instance. The architecture behind that claim is specific enough to be checkable. Control, data and management planes are isolated; the data plane runs a lockless stack with poll-mode drivers and a run-to-completion model, and hands off to hardware acceleration when present. Separating control-plane and data-plane CPU cores is what shortens routing table convergence and keeps forwarding deterministic under load.

What is missing is the number a network architect actually needs: packets per second at a given packet size, latency under load, and throughput per NIC model. The datasheets do not publish pps or microsecond figures, and there is no independent benchmark to fall back on.

The one concrete vendor figure in circulation comes from a 6WIND demo write-up rather than a datasheet: 200 Gbps of aggregate IPsec throughput on a stock COTS server using 15 CPU cores with no hardware acceleration, on VSR 3.4 in bare-metal mode with AES-256-GCM and 32 tunnels, with the ceiling set by the two 100G ports on the test NIC rather than by the software. The same note claims up to 480 Gbps with IMIX if all cores were allocated. Treat it as a vendor demonstration on a version two releases old, not as a spec sheet, but it does tell you the order of magnitude the architecture is built for.

That gap is the reason to insist on an evaluation rather than accept a reference number. Bring your own traffic profile, your own NICs, and your own packet mix, because a 64-byte throughput test and an IMIX test on the same box can differ by an order of magnitude.

👉 [Book a 6WIND VSR evaluation and test it on your own hardware](https://sixtynet.net/aff.php?aff=39)

## Software VSR or the Dell appliance: the decision rule

Both routes run the same software, so the choice is about procurement and operations, not features.

**Take the software route if** you already run x86 or Arm capacity you can dedicate, you are deploying into AWS, Azure, KVM or a container platform, or you want the router inside an existing automation pipeline with cloud-init and Ansible. This is also the only route that works if you need the CNF form factor on OpenShift or VMware Telco Cloud Platform.

**Take the Dell R470XL appliance if** you want one support contract covering hardware and software, a 1U box that arrives validated, and ports up to 400G without a separate integration project. The trade is flexibility: you buy a fixed bin from S to XXL instead of scaling cores on your own schedule.

A practical middle path: software VSR in the lab for the PoC, appliance in production once the sizing is settled. The licence question to resolve first is whether the appliance SKU includes the product and application licences or whether they are two separate line items in the same quote.

## FAQ

### Does 6WIND VSR run on VMware, AWS and Azure?

Yes to all three, plus KVM on-premises. AWS and Azure support is listed with ENA and SR-IOV modes for the cloud side, and virtio, VMXNET3 and PCI passthrough for the on-premises hypervisors.

### Is there an Arm build?

Yes. Ampere Altra "Server Snow" and AWS Graviton2 are both on the supported processor list for 3.8.12, alongside the Intel Xeon families.

### Is the Virtual UPF part of the family?

It is in 3.8.12 and needs its own UPF application licence. Anyone working from a 2023 or 2024 datasheet will not see it, because those listed eight products, and 3.6.25 listed six.

### What changed between 3.6 and 3.8?

SRv6, PCEP, VXLAN EVPN, the Virtual UPF, DDoS protection, OpenShift and VMware Telco Cloud Platform support, Azure, Sapphire Rapids CPUs, E810 and ConnectX-6 NICs. The capacity table also moved: next-hops went from 100,000 to 200,000 and neighbours from 5,000 to 10,300 for the same 8 GB footprint. If you are sizing from an older document, you are undersizing.

### How many CG-NAT users fit on one instance?

The 8 GB reference figure is 20,000 CPE users with 4M conntracks, 4M NAT entries and 80,000 blocks. 6WIND flags those as empirical and case-dependent, so treat them as a planning starting point and confirm with a session profile that matches your subscriber behaviour.

### How is licensing counted?

Per product, plus application licences for the specific features you enable, with capacity-based tiers and an online licensing system for enabling features and capacity. There is no published price or tier table, so the exact unit of capacity has to come from the quote.

## Which one to shortlist

Match the product to the role before you think about cores:

- IPsec aggregation for RAN or enterprise traffic → **vSecGW**, with the IPsec application licence
- BGP edge with no subscriber management → **vBR**
- IP/MPLS provider edge replacing a physical router → **vPE**
- IPv4 exhaustion, NAT44 and NAT64 → **vCGNAT**
- Broadband subscribers at scale, PPPoE or IPoE access → **vBNG**, plus the access licences
- RAN backhaul aggregation → **vCSR**; 5G user plane → **Virtual UPF**
- Branch or uCPE on inexpensive on-site x86 → **vCPE**
- L3/L4 firewalling inside a virtualised estate → **vFW**, plus Fast Path Firewall and DDoS licences

Three things to confirm before you sign anything: the full licence list including application licences, the capacity metric behind the tier and what a step-up costs, and whether support and updates are inside the term. If you go the appliance route, add one more: whether the hardware support contract sits with Dell while the software licence sits with 6WIND, or whether one order covers both.

👉 [Take the product list and licence questions to 6WIND VSR](https://sixtynet.net/aff.php?aff=39)
