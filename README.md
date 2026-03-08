# CRA Compliance Resources for Hardware Manufacturers

> A curated, fact-checked resource list for hardware engineers and product managers preparing for the EU Cyber Resilience Act (Regulation (EU) 2024/2847).

📖 **Full compliance guide:** [CRA Hardware Compliance — What It Means for Embedded Systems](https://inovasense.com/en/glossary/cra)

---

## What Is the CRA?

The **Cyber Resilience Act** (Regulation (EU) 2024/2847) introduces mandatory cybersecurity requirements for all **products with digital elements** placed on the EU market. Unlike the RED Delegated Act (which covers radio equipment), the CRA covers every product that contains software or firmware — including embedded hardware, industrial controllers, consumer electronics, and connected devices.

---

## Key Dates

| Date | Milestone |
|---|---|
| **December 10, 2024** | CRA entered into force (published in Official Journal) |
| **June 11, 2026** | Chapter IV applies: notification of conformity assessment bodies |
| **September 11, 2026** | Vulnerability reporting obligations become mandatory |
| **December 11, 2027** | Full CRA requirements apply to all products placed on the EU market |

> ⚠️ Products placed on the market **before December 11, 2027** that are not substantially modified may be subject to transitional provisions. Verify with your legal team.

---

## Scope: Is Your Product In Scope?

**In scope:**
- Embedded hardware with firmware (microcontrollers, SoCs, DSPs with software)
- IoT devices (sensors, gateways, actuators)
- Consumer electronics with wireless connectivity
- Industrial control systems with network interfaces
- Routers, switches, network equipment
- Software sold separately (including open-source in commercial context)

**Exemptions:**
- Medical devices (covered by MDR/IVDR)
- Aviation equipment (covered by EASA regulations)
- Automotive components (covered by UNECE R155/R156)
- Open-source software developed outside commercial activity
- Products exclusively for national security or defence

---

## Core Requirements Summary

### Technical Security Requirements (Annex I, Part I)

- Products must be designed with cybersecurity in mind from the start (security by design)
- No known exploitable vulnerabilities at time of market placement
- Secure by default configuration — no unnecessary open ports or services
- Software update mechanism that ensures timely security patches
- Access control and authentication mechanisms proportionate to risk
- Protection of data in transit (encryption where appropriate)
- Resilience against denial-of-service attacks
- SBOM (Software Bill of Materials) for all software components

### Lifecycle Obligations (Annex I, Part II)

- Security support period must be defined and communicated — minimum **5 years** unless product lifecycle is shorter
- Security updates must be provided free of charge for the defined support period
- Vulnerabilities addressed within a reasonable timeframe
- Coordinated vulnerability disclosure policy published

---

## SBOM Requirements

| Requirement | Detail |
|---|---|
| **Format** | Machine-readable (CycloneDX 1.6+, SPDX 3.0+, JSON/XML) |
| **Content** | Top-level dependencies minimum; unique identifiers for each component |
| **Public disclosure** | Not required — must be in Technical Documentation, available to surveillance authorities on request |
| **Updates** | Must be maintained throughout the product lifecycle |

---

## Vulnerability Reporting Obligations (from September 11, 2026)

| Deadline | Required action |
|---|---|
| **24 hours** | Early warning to ENISA + national CSIRT (affected member states, basic description) |
| **72 hours** | Full vulnerability report (detailed assessment, severity, affected products) |
| **14 days** | Final report once a corrective measure is available |

For **severe incidents** (not actively exploited): 72-hour notification, final report within 1 month.

> Reports submitted via the **ENISA CRA Single Reporting Platform** (expected operational September 2026).

---

## Conformity Assessment Paths

| Product Category | Assessment |
|---|---|
| Default / non-critical products | Self-declaration (Module A) |
| Class I products (network equipment, password managers, etc.) | Third-party audit OR harmonized standard |
| Class II products (HSMs, smart cards, industrial controllers, etc.) | Notified Body certification required |

> 📋 Product classification defined in Annex III of the CRA. Always verify against the current annex text.

---

## Relationship to Other EU Regulations

| Regulation | Scope | CRA Relationship |
|---|---|---|
| **RED Delegated Act (EU 2022/30)** | Internet-connected radio equipment | CRA will eventually supersede; EN 18031 provides hardware security foundation |
| **NIS2 Directive (EU 2022/2555)** | Operators of essential/important services | CRA covers products; NIS2 covers service operators |
| **GDPR (EU 2016/679)** | Personal data protection | CRA complements GDPR |
| **MDR (EU 2017/745)** | Medical devices | CRA does **not** apply to MDR-regulated devices |
| **Machinery Regulation (EU 2023/1230)** | Machinery | Overlap possible — verify per product |

---

## Official References

- [Regulation (EU) 2024/2847 — Cyber Resilience Act full text](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R2847) — EUR-Lex
- [European Commission — CRA overview](https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act) — European Commission
- [ENISA — CRA resources and guidance](https://www.enisa.europa.eu/topics/cybersecurity-policy/cyber-resilience-act) — ENISA
- [EN 18031 — Hardware security requirements for RED (prerequisite for CRA readiness)](https://inovasense.com/en/insights/red-delegated-act-en-18031) — Inovasense

---

## About

Maintained by [Inovasense](https://inovasense.com) — embedded hardware design and EU compliance engineering (CRA, RED, CE marking, LVD).

*Corrections and contributions welcome via Issues. All factual claims are sourced from official EU legislation.*
