# 🌐 Neelkanth Quantum Governance

<a href="https://lounge.ai/@dipankar1055-sketch"><img src="https://lounge.ai/api/badge/dipankar1055-sketch" alt="Dipankar Kundu on AI Lounge" height="28"></a>

**Version:** 5.0.0  
**Focus:** Enterprise Quantum Readiness • Cryptographic Resilience • Post-Quantum Cryptography (PQC) Migration Governance • Accountable Technology Controls

> **Making AI Governance Provable.**  
> Human-Governed Operations. Accountable AI. Practitioner Training.

## The enterprise question

**Is your organisation quantum-ready—or merely discussing quantum readiness?**

Quantum readiness is not a technology procurement exercise. It is an enterprise governance, cryptographic-inventory, third-party-risk, migration and operational-assurance challenge.

The practical challenge is to establish:
- What cryptography is used, where, by whom and for which business purpose?
- Which information and systems require protection over long time horizons?
- Who owns cryptographic risk, approves standards and authorises change?
- How are suppliers, cloud services, products and legacy dependencies assessed?
- How will migration, interoperability, performance, rollback and exceptions be evidenced?
- Can management demonstrate progress and residual risk to the Board, regulators, clients and independent assurance?

Neelkanth Quantum Governance is a **proposed enterprise governance framework** to help structure these questions and the evidence needed to answer them.

## Status and scope — read before reuse

This repository documents a proposed governance architecture and roadmap. It is **not**:
- a production PQC implementation, cryptographic library or quantum-resistant product;
- a certification, regulatory approval or compliance guarantee;
- proof that any organisation is quantum-safe or has completed migration;
- a substitute for cryptographic engineering, security testing, legal advice or independent assurance.

All named components in this repository are design proposals unless an implementation, test result and release record are explicitly published. Any readiness statement must be scoped, dated and supported by evidence, exclusions and residual-risk disclosure.

## Why now?

The post-quantum transition is moving from research discussion into standards, planning and institutional readiness.

- **RBI:** The Reserve Bank of India published its Q-SAFE committee report on 9 December 2026. The report sets out a proposed SETU framework, recommendations and readiness considerations for the Indian financial sector. Its recommendations and proposed roadmap should not be represented as binding final regulation unless and until formally adopted.
- **NIST:** The US National Institute of Standards and Technology has published the first post-quantum cryptography standards: FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA). NIST's transition guidance provides a basis for planning migration from quantum-vulnerable public-key cryptography.
- **G7 central banks:** The G7 Quantum Technologies Working Group has examined quantum technologies and implications for the financial system.

The immediate enterprise priority is **cryptographic resilience and governed PQC migration**, not speculative claims of near-term quantum productivity in mainstream operations.

### Primary references

1. RBI, [Q-SAFE Committee Report](https://www.rbi.org.in/Scripts/PublicationReportDetails.aspx?ID=1330&UrlPage=) (9 December 2026).
2. RBI, [Press release on the Q-SAFE report](https://www.rbi.org.in/SCRIPTs/BS_PressReleaseDisplay.aspx?prid=64154) (9 December 2026).
3. NIST, [Post-Quantum Cryptography project and standards](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography).
4. NIST, [IR 8547 — Transition to Post-Quantum Cryptography Standards](https://www.nist.gov/publications/transition-post-quantum-cryptography-standards) (27 October 2026).
5. Deutsche Bundesbank, [G7 Quantum Technologies Working Group](https://www.bundesbank.de/en/tasks/financial-and-monetary-system/international-cooperation/g7/g7-quantum-technologies-working-group).
6. Banque de France, [G7 central banks publish reference report on quantum technologies](https://www.banque-france.fr/en/press-release/g7-central-banks-publish-first-reference-report-quantum-technologies-and-their-implications).

## Logic Drift governance and the Five Pillars

Neelkanth also addresses **Logic Drift**: the gradual divergence between policy, process, human interpretation and machine interpretation. Unchecked divergence can accumulate into a **Logic Drift Tax** through rework, audit exceptions, remediation, service disruption and institutional knowledge loss.

The companion module defines three core principles—**#MehendiPrinciple** (human accountability), **#LongewalaDoctrine** (lean, proportionate governance structures) and **#GumnamKuheliPrinciple** (institutional memory preservation)—and the **Five Pillars of Neelkanth**: user engagement, precision/action, cognitive depth, seamless experience and human-in-the-loop trust.

Read the full [Logic Drift, Core Principles and Five Pillars reference](docs/logic-drift-and-five-pillars.md) for the problem statement, operating lifecycle, proposed functional roles, validation measures, resilience discipline, scenarios and presentation-ready narrative.

**Claims boundary:** the 1:6 governance span, sub-five-minute detection and other numeric measures are design hypotheses or candidate targets unless a specific, scoped test or deployment record demonstrates otherwise. The principles and role names do not imply production implementation, certification or regulatory endorsement.

## V5 governance architecture

The framework connects accountable authority, approved policy, asset visibility, risk prioritisation, controlled change, human authorisation, verification and evidence.

**Governance chain**

`Authority → Policy → Asset → Risk → Human Authorisation → Change / Execution → Verification → Evidence → Closure`

### 1. Authority Anchor
Defines accountable ownership and separation of duties:
- business/system owner and risk owner;
- security authority and cryptographic design authority;
- change proposer, approver and implementer;
- independent verifier and exception owner;
- emergency containment and rollback authority.

### 2. Policy Anchor
Defines the approved, version-controlled rules:
- permitted cryptographic standards and algorithms;
- key, certificate and secrets lifecycle requirements;
- data classification, retention and protection horizon;
- system criticality and migration priorities;
- supplier, cloud and product requirements;
- testing, interoperability, exception, rollback and evidence requirements.

### 3. Model / System Anchor
Records the technology context that produced a finding or recommendation:
- system, service, product, model or tool identity and version;
- source inventory and data provenance;
- rule set, policy version and configuration assessed;
- findings, limitations, confidence and unresolved gaps;
- human review, modification, override and disposition.

The Model Anchor is relevant to AI-assisted governance workflows. It does not imply that an AI model is a cryptographic authority or can authorise cryptographic changes.

## Proposed control components

| Component | Proposed purpose | Boundary |
|---|---|---|
| Cryptographic Asset Inventory / CBOM | Discover and classify cryptographic assets, dependencies, algorithms, keys, certificates and suppliers | Inventory quality must be validated; discovery is not proof of completeness |
| CHARLIE | Identify configuration drift, unsupported cryptography and inventory gaps | Proposed monitoring capability; not represented as implemented |
| DELTA | Reconcile inventory, approvals, deployment state, tests, exceptions and closure evidence | Proposed independent reconciliation; not a certification |
| Trace-ID | Correlate governance events and evidence across systems | Event correlation only; SHA-256 linkage is not claimed to be quantum-proof |
| HAT-ID | Reference the accountable human decision-maker or authorisation record | Not a cryptographic key, digital signature, authentication credential or IAM substitute |
| Shadow Sentinel | Provide deterministic fallback checks for explicitly defined governance controls | Does not provide PQC or replace security engineering |
| Scoped Kill-Switch | Support approved, narrowly scoped containment of a defined unsafe service or change | Must not indiscriminately disable encryption, authentication or critical services |

## Enterprise use cases

1. **Cryptographic discovery:** Build and validate an inventory across applications, infrastructure, data flows, APIs, identity, certificates, devices and third parties.
2. **Risk prioritisation:** Assess confidentiality lifetime, system criticality, exposure, dependency complexity and migration lead time.
3. **PQC migration governance:** Establish accountable programme ownership, approved standards, architecture decisions, milestones, testing and exceptions.
4. **Supplier and cloud assurance:** Obtain evidence of cryptographic dependencies, product roadmaps, upgrade paths, support commitments and contractual responsibilities.
5. **Operational assurance:** Reconcile approved design with deployed configuration, test results, incidents, exceptions and closure.
6. **Workforce capability:** Develop role-specific awareness and practitioner training for technology, risk, operations, procurement, legal and governance teams.

## Stakeholder map

The framework is intended to support cross-functional discussion among:
- Board Risk, Technology and Audit Committees;
- Company Secretaries, General Counsel and Chief Legal Officers;
- CRO, CCO, Operational Risk and Regulatory Compliance;
- CIO, CTO, CISO, Chief Information Risk Officer and enterprise architects;
- cryptography, PKI, infrastructure, cloud and application-security specialists;
- AI governance, data, model-risk and technology-risk leaders;
- banking, payments, transaction banking, treasury, capital markets and insurance operations;
- GCC, shared-services and BPM/BPS leaders responsible for delivery, transformation, controls, quality and workforce capability;
- procurement, vendor-risk, third-party-risk, contract and commercial-governance teams;
- regulators, cybersecurity authorities, standards bodies, industry associations, research institutions and universities.

See [Stakeholder and Enterprise Engagement Map](docs/stakeholder-and-enterprise-engagement.md).

## Target enterprise ecosystem

Illustrative prospective organisations and ecosystems for research and potential engagement—not verified clients, partners, adopters, sponsors or contacts:

- **Indian financial institutions:** SBI, HDFC Bank, ICICI Bank, Axis Bank, Kotak Mahindra Bank and other scheduled commercial banks, insurers and regulated entities.
- **International financial institutions:** HSBC, Citi, JPMorgan Chase, BNY, State Street, Deutsche Bank, Barclays, Standard Chartered, Wells Fargo, Goldman Sachs, Morgan Stanley and Northern Trust.
- **Financial infrastructure and payments:** NPCI, SWIFT, Visa, Mastercard, payment processors and financial market infrastructures.
- **GCC / captive operations:** global banks and financial institutions with technology, risk, operations and shared-services centres in India.
- **BPM/BPS and professional services:** Genpact, WNS, EXL, Accenture, Capgemini, Concentrix, Teleperformance, Infosys BPM, TCS, Wipro and HCLTech.
- **Cloud, cyber and cryptographic technology:** Microsoft, AWS, Google Cloud, IBM, Thales, Entrust and DigiCert.
- **Advisory and assurance:** Deloitte, EY, KPMG, PwC, Accenture and specialist cyber-risk and cryptographic-assurance firms.

No relationship, mandate or endorsement is implied by inclusion in this illustrative landscape.

## Enterprise engagement

NeelkanthSphuta.Ai welcomes exploratory discussions on:
- enterprise quantum-readiness and cryptographic-governance assessments;
- PQC migration governance and programme-control design;
- cryptographic inventory, supplier visibility and operational assurance;
- human-authorised AI-assisted governance workflows;
- practitioner and corporate training;
- research, institutional and ecosystem collaboration.

**Founder:** Dipankar Kundu  
Freelance BFSI Trainer | Fractional Operations & Governance Advisor | Founder, NeelkanthSphuta.Ai

- 🌐 Website: https://neelkanthsphuta.lovable.app/
- 💼 LinkedIn: https://www.linkedin.com/in/dipankar2026p/
- 🧭 Primary invitation: **Let's make quantum readiness accountable, operationally practical and evidence-led.**

## Related Neelkanth project ecosystem

These repositories provide related governance and operational context. Their existence does not establish that the proposed V5 quantum components are implemented.

- [Neelkanth Enterprise Pilot](https://github.com/dipankar1055-sketch/neelkanth-enterprise-pilot)
- [Neelkanth Enterprise Edition](https://github.com/dipankar1055-sketch/neelkanth-enterprise-edition)
- [Logic Drift Sentinel](https://github.com/dipankar1055-sketch/neelkanth-logic-drift-sentinel)
- [NeelkanthSphuta](https://github.com/dipankar1055-sketch/neelkanthsphuta)
- [NeelkanthSphuta Website repository](https://github.com/dipankar1055-sketch/neelkanthsphuta-website)

## Roadmap

| Stage | Intended work | Evidence required before claiming completion |
|---|---|---|
| 1. Governance baseline | Define scope, roles, policy hierarchy, risk taxonomy and evidence model | Approved versioned governance specification |
| 2. Inventory model | Define cryptographic asset / CBOM schema and discovery coverage | Schema, sample records, validation rules and coverage statement |
| 3. Risk and migration | Define prioritisation, dependency mapping, milestones and exception handling | Reproducible risk method and documented migration plan |
| 4. Control prototypes | Prototype CHARLIE / DELTA checks and event correlation | Source code, test cases, test results and known limitations |
| 5. Assurance | Validate against recognised standards and independent review | Test evidence, findings, remediation and reviewer scope |
| 6. Operational adoption | Pilot with authorised participants and defined boundaries | Written pilot scope, approvals, metrics and outcome report |

## Claims discipline

- Distinguish proposed design, prototype, tested capability and production deployment.
- Distinguish inventory coverage from verified completeness.
- Distinguish monitoring from authorisation.
- Distinguish AI recommendation from an authorised decision.
- Distinguish capacity released from cost saved.
- Record evidence, limitations, exceptions, residual risk and accountable owner.
- Do not claim “quantum-safe”, “PQC compliant”, “certified” or “regulator approved” without a precise, independently supportable basis.

## Version history

- **V5.0.0 — December 2026:** Establishes the enterprise quantum-readiness and PQC migration governance framework, stakeholder map, proposed control architecture, claims boundaries and staged roadmap.
