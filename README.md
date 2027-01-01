# soc-analyst-portfolio
week01-networking-cloud
# Week 1 — Networking & Cloud Fundamentals


Week 1 — Networking & Cloud Fundamentals

**Phase 1: Foundations | Day 2 of 7**

# What I'm learning this week
- OSI and TCP/IP models
- Cloud networking (VPC, subnets, security groups, NACLs)
- Where encryption fits in modern traffic (TLS 1.3, QUIC, DoH)
- How a SOC analyst *sees* each layer in logs

## Day 1 — OSI/TCP-IP models -  L5, L6, L7 are all happening at the same time on the same packet. They're not sequential steps
**

**What confused me:, "where TLS sits in the model" -TLS doesn't map cleanly to one OSI layer. It rides on L4 (TCP), manages the session at L5, and carries encrypted application data at L6–L7. Saying 'TLS is L5' or 'TLS is L7' is both wrong and right — it straddles them." That answer signals you actually understand it.


**Resource used:** Professor Messer Network+ — OSI Model + TCP/IP Model videos

## Day 2 — Cloud networking vocabulary + OSI→Cloud→SOC mapping

**Six cloud terms I now understand:**
1. VPC — your own private network in the cloud
2. Subnet (public vs private) — a slice of the VPC(public subnet gas route to the internet, private doesn’t
3. Internet Gateway —  your access to the internet through a private local network and public internet allowing data to flow safely between them
4. NAT Gateway — is a managed cloud service that allows resources in a private subnet to access the public internet or external networks while blocking unsolicited inbound connections from the outside.
5. Security Group (stateful) — it tracks the state of active connections and automatically allows return traffic for any request that has already been permitted
6. NACL (stateless) —  stateless firewall on the subnet (allow + deny rules)

**My VPC diagram:** `vpc-diagram.png` (draw.io → export PNG)

**The mapping table:**

| OSI Layer | What lives here | Cloud component | SOC log source |
|-----------|-----------------|-----------------|----------------|
| L7 Application | HTTP, DNS, app protocols | ALB, WAF, Route 53 | ALB logs, WAF logs, DNS query logs |
| L6 Presentation | Encryption, encoding, certificates | TLS termination, KMS, ACM | Cert metadata, KMS/CloudTrail events |
| L5 Session | Session setup/state, TLS handshake | LB session affinity, SG connection tracking | JA3 fingerprints, ALB logs |
| L4 Transport | TCP/UDP, ports | Security Groups | VPC Flow Logs (ports, flags) |
| L3 Network | IP, routing, packets | Route tables, IGW, NAT, NACLs | VPC Flow Logs |
| L2 Data Link | MAC addresses, switching | ENIs, virtual switch | VPC Flow Logs (partial); mostly abstracted |
| L1 Physical | Cables, hardware, data centers | Regions, AZs | Provider-managed; not customer-visible |
| **Control Plane** | **API calls that change infra** | **IAM, cloud management API** | **CloudTrail (AWS) / Activity Log (Azure)** |



## Day 3 — Subnetting (block-size method)

**Time spent:** 5hrs | **Confidence:** [1–5] 4.5

### Why a SOC analyst needs this
Flow logs give me raw IPs. Subnetting is how I turn them into meaning:
- Is this internal or external? (`10.x.x.x` = private, anything else = egress)
- Are these two hosts on the same subnet? (same = local; different = cross-subnet = lateral movement candidate)
- Does this security group rule actually cover this IP?
- Is `169.254.x.x` an attack or just a misconfigured instance?

Without subnetting I can't triage a single flow log line.

### The method (3 formulas)
For any subnet — block size `B`, network address `N`:
1. **Network address** = the boundary your IP sits above
2. **Broadcast** = `N + B − 1`
3. **Usable hosts** = `B − 2` (1 network + 1 broadcast reserved)

**Block size ladder (halves each step):**
| CIDR | Block | Usable | Subnet boundaries (4th octet) |
|------|-------|--------|-------------------------------|
| /24 | 256 | 254 | 0 |
| /25 | 128 | 126 | 0, 128 |
| /26 | 64 | 62 | 0, 64, 128, 192 |
| /27 | 32 | 30 | 0, 32, 64, 96, 128, 160, 192, 224 |
| /28 | 16 | 14 | 0, 16, 32, 48, ... 240 |
| /29 | 8 | 6 | 0, 8, 16, ... 248 |
| /30 | 4 | 2 | 0, 4, 8, ... 252 |

**Derivation (so I don't just memorize):** `/N` = first N bits are network, rest are host.
Block size = `2^(host bits in that octet)`. `/26` = 6 host bits = 2⁶ = 64.
Which octet is "interesting" = `ceil(N / 8)`. `/22` → ceil(22/8) = 3 → 3rd octet.

**Edge cases:** `/31` = 2 usable (point-to-point, RFC 3021). `/32` = 1 (single host). Everything /30 and below: usable = B − 2.

### Drills I completed

**Drill 1: `10.0.0.100/26`** — *got wrong first attempt (subtracted network/broadcast incorrectly), corrected*
- Block 64 → boundaries 0, 64, 128, 192 → 100 sits between 64 and 127
- Network `10.0.0.64` | Broadcast `10.0.0.127` | Usable `.65–.126` = **62**

**Drill 2: `192.168.5.200/27`** — *got wrong first attempt, corrected*
- Block 32 → boundaries 0, 32, ... 192, 224 → 200 sits between 192 and 223
- Network `192.168.5.192` | Broadcast `192.168.5.223` | Usable `.193–.222` = **30**

**Drill 3: `10.0.4.17/26` vs `10.0.4.50/26`**
- Both fall in 0–63 → **same subnet** (`10.0.4.0/26`)

**Self-test: `10.0.8.45/28`**
- Block 16 → boundaries 0, 16, 32, 48 → 45 sits between 32 and 47
- Network `10.0.8.32` | Broadcast `10.0.8.47` | Usable **14**

### Mistake log (what I got wrong and why)
- **Mistake:** subtracted network/broadcast incorrectly when computing usable range
- **Root cause:** [fill in — e.g., "confused broadcast address with the next subnet's network address"]
- **Fix:** broadcast = `N + B − 1`, not `N + B`. The next subnet starts at `N + B`.
- **Lesson:** usable = block − 2; don't hand-count the range.

### 5 flow log lines — what subnetting tells me

1. `10.0.4.17 → 10.0.9.3:22` — **cross-subnet**, both internal → lateral movement candidate
2. `10.0.4.17 → 203.0.113.45:443, 4.8MB` — internal → **external**, high volume, encrypted → exfil candidate
3. `10.0.4.17 → 198.51.100.20:8443, 412 bytes every 60s` — regular beaconing, unusual port → **C2 candidate**, pull PCAP + JA3 next
4. `169.254.169.254 → 10.0.4.17:80` — link-local / metadata endpoint → **misconfiguration, not attack**
5. `10.0.4.17 → 10.0.5.10:3389` — SG rule says `10.0.4.0/24`; `10.0.5.10` is **outside** that range → policy/log mismatch → check CloudTrail

### AI usage & verification log
- **Asked the LLM:** [e.g., "walk me through /26 subnetting with block size method"]
- **Verified independently:** [e.g., `python3 -c "import ipaddress; ..."` on every drill answer]
- **What I corrected:** [e.g., "I was computing broadcast as N+B; verified against ipaddress module that it's N+B−1"]

### Questions I still have
- [ ] [e.g., "how do I read the 3rd-octet case (/22) quickly in my head?"]

**/31 and /32 exceptions:**
- /31 → block 2, both usable (point-to-point link, RFC 3021 — no network/broadcast needed)
- /32 → block 1, the one address IS usable (single host: SG rule, DNS A record, allowlist)

**SOC shortcut:** `/32` in an SG rule = one specific IP (locked down). `0.0.0.0/0` = everyone (red flag). The smaller the CIDR number, the more locked-down the rule.



Day 4 — Build the 3‑tier VPC in AWS (with Zero Trust annotations)


Time: ~2 hrs | What you produce: A working VPC + architecture diagram + README section with Zero Trust annotations and 3 detection hypotheses.
### Zero Trust annotations

| Component | Assume breach | Least privilege | Verify explicitly |
|-----------|---------------|-----------------|-------------------|
| **IGW** | Only public subnet is  reachable; private tiers hidden behind NAT | Only route from `public-rt` | — (network layer) |
| **Public subnet (web)** | If web server is compromised, blast radius = web tier only. App and DB are firewalled. | SG allows 80/443 from `0.0.0.0/0`  which is necessary for public web); SSH only from `10.0.0.0/16` | TLS at ALB, cert validation |
| **NAT Gateway** | Outbound only — inbound cannot traverse NAT. If app is compromised, attacker can exfil *outbound* (that's a residual risk → detection: see hypothesis #2). | NAT allows only established outbound flows | — |
| **Private app subnet** | If app server compromised, it can reach DB (expected) but not the internet directly except via NAT | SG `sg-app` accepts only port 8080 from `10.0.1.0/24` | App-layer auth (future: IAM roles) |
| **Private DB subnet** | If DB compromised, it can reach nothing else — no internet route at all | SG `sg-db` accepts only 3306 from `10.0.2.0/24` | DB credentials, encryption at rest (KMS) |
| **Control plane (IAM + CloudTrail)** | Attacker with stolen IAM key can open SGs or delete logs — this is the most likely breach vector in cloud | IAM least privilege (admin user ≠ app user) + MFA on console login | CloudTrail logs every API call → detection: hypothesis #1 & #3 |



The 3 detection hypotheses

### Detection hypotheses (what I would monitor in this VPC)

**Hypothesis 1 — Unauthorized security group change**
> If someone modifies an SG to allow `0.0.0.0/0` on port 22,
> I would see a CloudTrail `AuthorizeSecurityGroupIngress` event.
> I would triage by checking: who made the change, from what IP, was MFA used,
> and whether the change was preceded by a console login from a new location.

**Hypothesis 2 — Outbound exfiltration from private subnet**
> If an app server in `10.0.2.0/24` is compromised and exfiltrates data,
> I would see it in **VPC Flow Logs** as `10.0.2.x → <external-IP>:443` with
> unusual volume. The NAT Gateway is the path.
> I would triage by: checking destination IP against threat intel, looking at
> byte count over time (beaconing vs bulk transfer), and checking if the
> destination is a known domain or a random one.

**Hypothesis 3 — Attacker covering tracks by disabling logging**
> If an attacker gains control plane access, one of their first moves is to
> blind the SOC. I would alert on CloudTrail events:
> `StopLogging`, `DeleteTrail`, `UpdateTrail` (with suspicious source IP).
> This is critical severity — no legitimate admin disables CloudTrail.
> Triage: check who, when, from where; check for a preceding
> `ConsoleLogin` without MFA or a `CreateAccessKey` on another user.
>
> * Notice the pattern for each: If [behavior] → I would see [log source] → I would triage by [3 things]. That's exactly the format senior analysts write tickets in. Practising it now makes you sound experienced.
>
> Day 4
>
> ## Day 4 — Built the 3-tier VPC (AWS free tier)

**Time:** [X hrs] | **Cost:** $0 (NAT Gateway deleted after screenshots)

### Architecture
![VPC diagram](vpc-diagram.png)

**VPC:** `10.0.0.0/16` (65,536 addresses)
| Subnet | CIDR | AZ | Public? | Purpose |
|--------|------|-----|---------|---------|
| public-web | 10.0.1.0/24 | eu-west-1a | ✅ (IGW) | Web/ALB |
| private-app | 10.0.2.0/24 | eu-west-1a | Outbound-only (NAT) | App server |
| private-db | 10.0.3.0/24 | eu-west-1a | ❌ no internet route | Database |

### Zero Trust annotations
[fill in the table — assume breach / least privilege / verify explicitly]

### Detection hypotheses
1. Unauthorized SG change → CloudTrail `AuthorizeSecurityGroupIngress`
2. Outbound exfil from app subnet → VPC Flow Logs + NAT
3. Logging disabled → CloudTrail `StopLogging`/`DeleteTrail`

### What I got stuck on
[honest list — e.g., "NAT Gateway pricing confused me", "NACL vs SG association still fuzzy"]

### AI usage & verification log
- Asked LLM: [e.g., "explain NAT Gateway in one sentence"]
- Verified independently: [e.g., AWS docs page on NAT pricing]
- Corrected: [e.g., "LLM said NAT was stateless; AWS docs say stateful"]

### Cost safety
- NAT Gateway + Elastic IP deleted after screenshots. VPC/subnets/SGs are free-tier safe.
- Billing alarm set at $1.

## Day 5 — Wireshark & Encrypted Traffic Visibility

### What a SOC can and cannot see
- **Unencrypted (HTTP/DNS):** We can see everything (URLs, passwords, queries). This is dead for most modern apps, but malware still sometimes uses plain HTTP.
- **TLS 1.3:** We cannot see the payload. But we *can* see the **SNI** (the domain name) in the Client Hello. This is how we block malicious domains at the firewall.
- **QUIC (HTTP/3):** Runs over UDP 443. It's fast and encrypted. We must look at metadata (IP, port, SNI) to detect anomalies.
- **DoH (DNS over HTTPS):** Hides DNS queries inside HTTPS. This blinds the SOC. We detect it by looking for traffic to known DoH providers (like Cloudflare or Google) instead of internal DNS servers.

### Screenshots from my lab

https://github.com/Tmajor97/soc-analyst-portfolio/blob/d1f811db706940a78cb33a93b4f5da3bf53797f7/screenshots/%20QUIC%20filter.png

https://github.com/Tmajor97/soc-analyst-portfolio/blob/1de8d970d6c1288b06d37536caa42dfc62a49b03/screenshots/TLS%201.3%20Client%20Hello%20with%20the%20SNI%20visible.png

### SOC Takeaway
Attackers use TLS 1.3 and QUIC to hide Command & Control (C2) traffic. If I can't read the packet, I must rely on **JA3 fingerprints** (the unique way malware says "hello") and **SNI/DNS** logs to detect them.

Day 6 — Malicious PCAP Triage (The Real SOC Work)

Go to malware-traffic-analysis.net (the gold standard for this).
2026-10-01 -- Traffic analysis exercise: Natureforce

Your Mission: The 5 Questions
According to the official exercise page, your goal is to answer these questions for your incident report:

What is the IP address of the infected Windows client?
* 10.10.1.128

What is the MAC address of the infected Windows client?
* 00:22:fb:ec:7e:e7

What is the host name of the infected Windows client?
* DESKTOP-4VGYQX7

What is the user account name from the infected Windows client?
* Bdiaz

- kerberos.CNameString && !kerberos.CNameString contains "$"
- kerberos.msg_type == 10 && ip.src == 10.10.1.128

What is the SHA-256 hash of the Windows EXE file sent from 107.175.82[.]242:9000?
* b789adce70c028a6d17be45ec34667aa95586350ee0c4057e75b138b1ad35061

### IOCs
- **Payload host (HTTP/2, TCP 9000):** `107.175.82.242`
- **C2 (HTTPS 443):** `195.64.128.106`
- **SHA-256:** `b789adce70c028a6d17be45ec34667aa95586350ee0c4057e75b138b1ad35061`
- **Victim:** `10.10.1.128` / `00:22:fb:ec:7e:e7` / `DESKTOP-4VGYQX7` / `bdiaz`
- detection ratio - 48/69
- malware family  - Capdoor zusy misc
- Threat categories - trojan
mportant distinction:

107.175.82.242 = payload host (where the file was downloaded from)

195.64.128.106 = C2 server (where the infected machine calls home afterward)
- They are not the same. The README should list both clearly.

The short version (what actually happened)
*
A user (bdiaz) on a company computer (DESKTOP-4VGYQX7) was tricked into downloading a malicious Windows .exe.

The file didn’t come from a normal website on port 80/443. It came from an attacker IP (107.175.82.242) over port 9000 using HTTP/2 — an evasive setup designed to slip past basic filters.

After the download, the malware ran and “phoned home” to a Command & Control (C2) server at 195.64.128.106 over HTTPS port 443.

That C2 connection is how the attacker controls the infected machine — send commands, steal data, install more malware, etc.
