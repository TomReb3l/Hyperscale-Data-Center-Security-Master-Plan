# Project Northstar — Hyperscale Data Center Security Master Plan

**Project type:** Independent professional portfolio / reference design  
**Domain:** Hyperscale data center physical security, security operations, cyber-physical governance and operational resilience  
**Version:** 1.0  
**Date:** 27 November 2026  
**Author:** Thomas Marinidis  
**Status:** Portfolio reference design — not an implemented site security plan

## Executive overview

Project Northstar is a fictional, vendor-neutral security management plan for a hypothetical hyperscale data center campus in Greece. It demonstrates how a Data Center Security Manager could structure an integrated security programme across physical protection, personnel and contractor controls, security technology, IT/OT interfaces, incident management, resilience, compliance assurance and continuous improvement.

The project is intentionally distinct from the author's HDIIA Critical Infrastructure Security Assessment:

- **HDIIA** demonstrates a risk-based assessment lifecycle for a fictional critical infrastructure organisation.
- **Project Northstar** demonstrates the translation of data center-specific risks into a security operating model, layered physical security concept, procedures, decision rights, assurance activities and implementation roadmap.

## What this project contains

| Area | Main evidence |
|---|---|
| Security governance | Roles, decision rights, RACI and policy structure |
| Physical security | Layered defence, security zones, access governance, CCTV, intrusion detection and guard operations |
| Data center operations | Security control room, alarm handling, visitor/contractor management and incident command |
| Cyber-physical interface | Governance controls for PACS, VMS, IDS, BMS, EPMS, DCIM and vendor remote access |
| Resilience | Business impact dependencies, crisis coordination, continuity and recovery acceptance |
| Assurance | Control matrix, risk register, KPIs/KRIs, audit and exercise programme |
| Implementation | Phased 0–24 month roadmap and reusable operational templates |

## Repository map

```text
.
├── README.md
├── MASTER_PLAN.md
├── PROJECT_SHOWCASE.md
├── ASSUMPTIONS_AND_LIMITATIONS.md
├── DOCUMENT_CONTROL.md
├── deliverables/
│   ├── Project_Northstar_Data_Center_Security_Master_Plan.pdf
│   └── Project_Northstar_Data_Center_Security_Master_Plan.docx
├── architecture/
│   ├── physical_security_architecture.md
│   └── cyber_ot_interface.md
├── governance/
│   └── roles_and_decision_authority.md
├── operations/
│   └── security_operations_model.md
├── playbooks/
│   ├── unauthorized_access.md
│   ├── physical_access_control_outage.md
│   ├── ot_bms_compromise.md
│   └── major_site_emergency.md
├── assurance/
│   └── testing_and_metrics.md
├── roadmap/
│   └── implementation_roadmap.md
├── registers/
│   ├── RISK_REGISTER.csv
│   ├── CONTROL_MATRIX.csv
│   ├── RACI.csv
│   ├── KPI_REGISTER.csv
│   └── LEGAL_APPLICABILITY.csv
├── diagrams/
│   ├── security_defence_in_depth.mmd
│   ├── security_operations_and_incident_command.mmd
│   └── ot_security_boundary.mmd
└── references/
    └── standards_and_regulatory_register.md
```

## Downloadable deliverables

- [Master Plan — PDF](deliverables/Project_Northstar_Data_Center_Security_Master_Plan.pdf)
- [Editable Master Plan — DOCX](deliverables/Project_Northstar_Data_Center_Security_Master_Plan.docx)

## Method and reference basis

The design uses ISO/IEC 22237-6:2024 as its principal data-center physical-security reference; ISO/IEC 27001/27002 for information-security governance; ISO 22301 for business continuity; ISO 31000 for risk management; NIST SP 800-53 Rev. 5, SP 800-82 Rev. 3 and SP 800-61 Rev. 3 for control, OT and incident-response guidance; and the applicable EU/Greek legal framework as a compliance design input.

**Revision note:** At the document date, NIST SP 800-82 Rev. 3 is the final published edition. NIST SP 800-82 Rev. 4 was available as an Initial Public Draft on 21 September 2026 and is treated as draft input only, not as a final replacement.

The legal applicability of NIS2 and CER must be determined for the actual legal entity and service model. This project does not make that determination.

## Important limitations

This is a fictional reference design, not a site-specific security plan, engineering design, legal opinion, certification, audit attestation or evidence of operational deployment. It does not disclose sensitive facility layouts, camera locations, response routes, detailed alarm configurations, access credentials or exploitable site information. Implementation requires a site survey, threat assessment, engineering review, privacy assessment, legal review, consultation with relevant authorities and approval by the facility owner.

## Author's positioning

The project is designed to demonstrate transferable capabilities in security leadership, critical-facility assessment, operational risk management, multi-stakeholder coordination, access governance, incident coordination, procedure development and IT operations. It does **not** claim that the author has operated or commissioned a hyperscale data center or engineered BMS/EPMS/OT systems.

## Suggested interview description

> I developed a vendor-neutral security master plan for a fictional hyperscale data center in Greece. The work translates data-center-specific risks into a layered physical-security concept, an operating model for security operations, access and contractor governance, cyber-physical security interfaces, incident and crisis procedures, assurance metrics and a phased implementation roadmap. I treated the project as a reference design, clearly separating security-management responsibilities from specialist facilities engineering, OT engineering, legal and privacy responsibilities.
