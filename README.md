# Azure Landing Zone – Insurance Group
## Customer Demo Package

A set of self-contained HTML pages designed to demonstrate a greenfield Azure Landing Zone architecture for a multi-entity Insurance group migrating from AWS.

---

## Files

| File | Description |
|------|-------------|
| `index.html` | Overview landing page — delivery phases (8 weeks), design principles, compliance frameworks, customer profile |
| `hierarchy.html` | Management Group hierarchy (4-level CAF), all 10 entity MGs, RBAC assignment strategy |
| `subscriptions.html` | Full subscription catalogue (33 subs), naming convention, IP CIDR ranges, tagging strategy |
| `network.html` | Azure Virtual WAN topology diagram, IP address plan, ExpressRoute / VPN connectivity specs |
| `policies.html` | 9 policy initiatives, 52 policies, initiative-to-scope assignment matrix |

---

## How to Use

Open `index.html` in any modern browser — no build step, no server required. All pages are standalone HTML with inline CSS and CDN-loaded Font Awesome icons.

```
file:///C:/Users/hatemelsum/InsuranceUseCase/index.html
```

Navigation links between pages are relative, so all files must remain in the same folder.

---

## Architecture Summary

| Dimension | Design |
|-----------|--------|
| Regions | East US 2 (primary) · West Europe (secondary) |
| Network | Azure Virtual WAN Standard — hub-spoke |
| Firewall | Azure Firewall Premium in each vWAN hub |
| Hybrid Connectivity | ExpressRoute (primary) + Site-to-Site VPN (backup) |
| Management Groups | 17 MGs across 4 levels (CAF Enterprise Scale) |
| Subscriptions | 33 subscriptions across Platform + 10 entities + Online + Sandbox |
| Spoke VNets | Up to 28 VNets (prod + non-prod + DR per entity) |
| Policies | 9 initiatives · 52 policies (Deny / DINE / Audit / Modify) |
| Delivery | 8-week phased deployment |

---

## Naming Convention

```
{org}-{entity}-{env}-{region}-{seq}

Examples:
  ins-conn-prod-eus2-001   →  Connectivity (hub) subscription, EUS2
  ins-ent03-prod-eus2-001  →  Entity 03 production, East US 2
  ins-ent07-nprd-eus2-001  →  Entity 07 non-production, East US 2
  ins-ent03-dr-weu-001     →  Entity 03 DR, West Europe
```

| Segment | Values |
|---------|--------|
| `org` | `ins` |
| `entity` | `conn` · `idnt` · `mgmt` · `online` · `sbx` · `ent01`–`ent10` |
| `env` | `prod` · `nprd` · `dev` · `dr` |
| `region` | `eus2` · `weu` |
| `seq` | `001` |

---

## IP Address Plan (summary)

| Segment | CIDR |
|---------|------|
| vWAN Hub – East US 2 | `10.100.0.0/23` |
| vWAN Hub – West Europe | `10.200.0.0/23` |
| Entity prod VNets (EUS2) | `10.1.0.0/16` – `10.11.0.0/16` |
| Entity non-prod VNets | `172.16.0.0/20` – `172.16.100.0/20` |
| Entity DR VNets (WEU) | `10.101.0.0/16` – `10.109.0.0/16` |

---

## Compliance Frameworks

- ISO/IEC 27001:2022
- SOC 2 Type II
- NIST SP 800-53 Rev 5
- PCI DSS v4.0 (Entities 02, 05, 07)
- HIPAA / HITECH (Entity 03)
- GDPR (West Europe entities)
- Azure Security Benchmark v3
- CIS Controls v8

---

## Delivery Phases

| Phase | Scope | Timeline |
|-------|-------|----------|
| 1 – Foundation | Entra ID, MG hierarchy, vWAN hubs, ExpressRoute | Weeks 1–2 |
| 2 – Platform & Security | Identity/Management subs, Log Analytics, Defender, Sentinel | Weeks 2–3 |
| 3 – Landing Zones | 10 entity subscriptions, spoke VNets, RBAC, policies | Weeks 3–5 |
| 4 – Migration Pilot | First 2–3 entities (EC2 → Azure VMs), DNS cutover prep | Weeks 5–7 |
| 5 – Stabilise & Operate | Production cutover, FinOps, DR runbooks, compliance reporting | Week 8 + Ongoing |

# Sample Prompt
act like you are my solution architect to plan and design Azure landing zone for customer in Insurance. customer is currently hosted in AWS with heavyly on EC2 VMs. would like to draft inital herarichy and ensure to suggest subscription namesd , this customer has multiple entities up to 10 entities , also suggest network diagram and azure policies that we could apply. the outcome should be in html pages that I can demonstrate to customer as ui for greenfield deployment . cusotmer prefrence is to use Virtual WAN to support gloabl and regional expansion.