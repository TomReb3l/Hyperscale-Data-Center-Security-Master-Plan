# DATA CENTER SECURITY MASTER PLAN
## Project Northstar — Integrated Physical Security, Cyber-Physical Governance and Operational Resilience

**Document ID:** DNSMP-001  
**Version:** 1.0  
**Date:** 27 November 2026  
**Prepared by:** Thomas Marinidis  
**Reference environment:** Fictional hyperscale data center campus, Greece  
**Document status:** Public portfolio reference design  
**Review cycle:** Annual, and after material changes, incidents or regulatory updates

---

## Executive Summary

This Master Plan defines a risk-based security-management model for a fictional hyperscale data center campus. Its purpose is to protect people, facilities, information, customer services and supporting infrastructure while preserving safe and reliable operations.

The plan integrates six mutually dependent disciplines:

1. **Physical protection:** layered perimeter and building protection, security zoning, access control, intrusion detection, video surveillance, visitor and material control.
2. **Security operations:** 24/7 monitoring, alarm assessment, guard-force coordination, incident logging, escalation and evidence preservation.
3. **People and third parties:** identity and access lifecycle, contractor controls, supplier assurance, security awareness and insider-risk governance.
4. **Cyber-physical security:** management controls for PACS, VMS, IDS, BMS, EPMS, DCIM and vendor access, with technical engineering retained by competent IT/OT and facilities teams.
5. **Incident and crisis management:** coordinated response to physical, cyber, environmental and availability incidents.
6. **Resilience and assurance:** business-impact dependencies, exercises, audits, metrics, corrective actions and continuous improvement.

The design follows defence-in-depth and risk-based access principles. It does not treat physical security, cybersecurity, safety and availability as separate silos. A physical intrusion may become a cyber incident; a cyber compromise may affect building controls; and an over-aggressive containment action may create an outage or safety hazard.

The plan is a conceptual portfolio design. It is not a site-specific engineering design, legal opinion, certification or evidence of operational deployment.

## 1. Purpose, Objectives and Outcomes

### 1.1 Purpose

To establish the security-management requirements, operating principles, responsibilities and assurance activities needed to protect a high-criticality data center environment throughout its operating lifecycle.

### 1.2 Security objectives

- Prevent, deter, detect, delay and respond to unauthorised access and malicious activity.
- Protect personnel, visitors, contractors and emergency responders.
- Protect data halls, network rooms, critical plant, security systems and sensitive information.
- Ensure access is authorised, limited, time-bound, attributable and periodically reviewed.
- Reduce insider, contractor, supplier and social-engineering risks.
- Protect security and facility-control systems from unauthorised access or disruption.
- Coordinate security response with Facilities, IT/OT, HSE, Legal, Privacy and business owners.
- Preserve service availability and life safety during security incidents.
- Maintain evidence sufficient for investigation, internal review and applicable regulatory reporting.
- Demonstrate control effectiveness through testing, exercises, audit and measurable outcomes.

### 1.3 Intended outcomes

The facility should be able to demonstrate that:
- Critical areas have defined owners, access rules and protection objectives.
- Access rights are approved, recorded, reviewed and removed when no longer justified.
- Security alarms are assessed and acted upon through documented procedures.
- Contractor and supplier access is controlled throughout the work lifecycle.
- Security incidents have clear command, escalation and reporting paths.
- Security systems and their supporting networks are managed as critical assets.
- Risks and exceptions have accountable owners and review dates.
- Recovery decisions are coordinated with service and engineering owners.

## 2. Reference Facility and Design Basis

### 2.1 Reference facility

The model is a fictional multi-building hyperscale campus in Greece. It is assumed to operate continuously and support critical digital services. The campus contains data halls, network/meet-me rooms, office and support spaces, loading and staging areas, electrical and mechanical plant, fuel and utility interfaces, security control facilities and external service areas.

### 2.2 Critical dependencies

| Dependency | Security and resilience concern | Accountable technical owner |
|---|---|---|
| Utility power and backup power | Disruption, sabotage, unauthorised switching or access | Facilities / Electrical Engineering |
| Cooling and environmental control | Overheating, leakage, control-system disruption | Facilities / Mechanical Engineering |
| Telecommunications | Loss of carrier paths or control-room communications | Network / Telecom |
| Water and drainage | Leak, flooding, water quality or supply disruption | Facilities |
| Fire detection and suppression | Detection, alarm, evacuation and suppression reliability | Fire / HSE Engineering |
| PACS, VMS and IDS | Loss of detection, access assurance or audit evidence | Security Technology / IT |
| BMS, EPMS and DCIM | Loss or manipulation of facility monitoring/control | OT / Facilities Engineering |
| Fuel and specialist maintenance | Supply interruption, unauthorised delivery or unsafe work | Facilities / Procurement |
| Personnel and service providers | Insider, competence, access and supply-chain risk | HR / Security / Procurement |

### 2.3 Availability and security classification

The facility owner must define the required availability and security classifications through engineering and business-impact processes. This plan does not assign an Uptime Institute Tier or claim an ISO/IEC 22237 availability or security class. Availability classifications are not substitutes for a security risk assessment.

## 3. Scope and Boundaries

### 3.1 Included

- Site boundary, gates, perimeter, vehicle and pedestrian entry.
- Building entrances, reception, loading docks and service entrances.
- Internal controlled areas, data halls, cages/suites, network rooms and critical plant.
- Physical access, visitor, contractor, escort and material-movement processes.
- Guard force, security control room, alarm monitoring and incident coordination.
- PACS, VMS, IDS and supporting security technology at governance level.
- Security interfaces with BMS, EPMS, DCIM, fire systems and IT infrastructure.
- Personnel security, supplier governance, evidence management and privacy.
- Incident response, crisis coordination, business continuity interface and assurance.

### 3.2 Excluded

Detailed construction design, structural or electrical engineering, fire-system design, life-safety calculations, OT programming, network configuration, legal opinions, formal certification and site-specific tactical procedures are outside this portfolio design.

### 3.3 Authority boundary

The Data Center Security Manager owns the security programme and its operational governance. The role does not independently own:
- Electrical switching, UPS or generator engineering.
- Cooling plant or BMS/EPMS engineering.
- Fire strategy, evacuation engineering or life-safety certification.
- Customer service restoration decisions.
- Legal determinations, privacy decisions or regulatory reporting without the designated accountable functions.

## 4. Governance and Accountability

### 4.1 Governance model

The security programme is governed through a facility-level Security Governance Board or equivalent management forum. It reviews material risks, incidents, exceptions, performance, supplier assurance, exercises and investment priorities.

### 4.2 Key roles

| Role | Primary accountability |
|---|---|
| Facility Director / Data Center Manager | Overall facility risk, service delivery and management approval |
| Data Center Security Manager | Security strategy, standards, risk, operations, suppliers, incidents and assurance |
| Security Operations Supervisor | Daily security service, shift handover, alarm quality and guard-force coordination |
| Security Control Room / GSOC | Monitoring, alarm triage, logging, notification and dispatch |
| Facilities Manager | Plant availability, engineering controls, maintenance and safe restoration |
| IT/OT Security Lead | Cybersecurity architecture, monitoring, access and incident response for IT/OT |
| HR | Employment lifecycle, personnel processes and authorised screening |
| Procurement / Vendor Manager | Supplier selection, contract clauses, service levels and subcontractor governance |
| Legal / Compliance | Legal interpretation, contractual obligations and regulatory advice |
| Data Protection Officer | Independent privacy advice and GDPR oversight |
| HSE / Fire Safety Lead | Occupational safety, emergency planning and fire/life-safety coordination |
| Incident Commander | Incident objectives, coordination, priorities and escalation within delegated authority |

### 4.3 Decision principles

- Life safety takes priority over asset protection.
- Security actions must be proportionate to threat, confidence and operational impact.
- Only authorised engineering personnel operate or modify facility plant.
- Isolation, shutdown, evacuation and customer-impacting actions follow approved authority matrices.
- Evidence preservation and containment should proceed in parallel where safe and practicable.
- Risk acceptance requires a named owner, rationale, compensating controls and expiry/review date.
- Regulatory notifications are coordinated by the legally designated accountable function.

### 4.4 Security governance cadence

| Forum / activity | Suggested cadence | Required output |
|---|---|---|
| Shift handover | Every shift | Open alarms, incidents, permits, access exceptions and system status |
| Security operations review | Weekly | Trends, unresolved events, supplier issues and corrective actions |
| Security risk review | Monthly | Risk register, overdue actions and accepted risks |
| Security Governance Board | Quarterly | Decisions, investment, risk appetite and performance |
| Access-rights review | At defined risk-based intervals | Approved access recertification and removals |
| Supplier assurance review | At contract/risk-based intervals | Supplier performance, incidents and corrective actions |
| Programme review | Annually and after major change | Plan revision and maturity assessment |

## 5. Security Risk Management

### 5.1 Method

The facility maintains a living risk register covering threats to people, physical assets, information, services and supporting utilities. Risk assessments consider asset criticality, threat capability and intent, exposure, vulnerability, existing controls, dependencies and operational consequences.

### 5.2 5×5 scoring

Likelihood and impact are each rated from 1 to 5. The initial score is Likelihood × Impact.

| Score | Rating | Management response |
|---:|---|---|
| 1–4 | Low | Manage through routine controls and monitoring |
| 5–9 | Moderate | Assign owner and planned treatment |
| 10–16 | High | Prioritised treatment and management oversight |
| 17–25 | Critical | Immediate escalation and explicit senior management decision |

Impact is the highest credible impact across life safety, service availability, data confidentiality/integrity, legal obligations, financial loss and reputation. Scores are illustrative until validated against the facility's risk appetite and operating data.

### 5.3 Risk treatment

Each risk is treated by avoiding, reducing, transferring or accepting it. Acceptance is not a way to close an unresolved finding. It requires:
- Risk owner and approving authority.
- Clear rationale and business context.
- Residual-risk statement.
- Compensating controls.
- Review/expiry date.
- Evidence of approval.

### 5.4 Illustrative priority risks

The supporting `registers/RISK_REGISTER.csv` contains the working register. Key scenarios include unauthorised entry, tailgating, insider misuse, contractor compromise, vehicle intrusion, media theft, security-system outage, OT compromise, power/cooling disruption, fire/water events and loss of security communications.

## 6. Physical Security Architecture

### 6.1 Design principles

- Defence in depth: no single barrier or technology is treated as sufficient.
- Security zones: access is granted by role, task, location and duration.
- Least privilege: no broad or permanent access without business justification.
- Detection and response: alarms must be monitored, assessed and linked to an accountable response.
- Resilience: critical security functions need documented degraded-mode procedures.
- Safety: access controls must not obstruct lawful emergency egress or conflict with fire strategy.
- Privacy: surveillance and identity technologies must be necessary, proportionate and governed.
- Maintainability: systems must be tested, supported, documented and monitored for failure.

### 6.2 Conceptual security zones

| Zone | Example spaces | Core security objective |
|---|---|---|
| Z0 — Public approach | Public roads and external approach | Monitor external context; no assumption of control over public space |
| Z1 — Site boundary | Perimeter and controlled entry points | Deter, detect and delay unauthorised approach |
| Z2 — Controlled campus | Internal roads, parking and external service areas | Validate persons, vehicles, deliveries and work authorisations |
| Z3 — Controlled building | Reception, offices and support areas | Establish identity, purpose and permitted access |
| Z4 — Critical operations | Electrical/mechanical rooms, MMR, security control room and restricted support spaces | Restrict access to trained, authorised personnel |
| Z5 — Data hall / customer area | Data halls, cages and customer-specific spaces | Enforce customer/tenant-specific authorisation, escort and audit |
| Z6 — High-criticality assets | Selected control, network, key-management or other designated critical spaces | Enhanced approval, monitoring and separation of duties |

Zone definitions must be mapped to actual building design and service requirements. The table is a conceptual model, not a floor plan.

### 6.3 Perimeter and site protection

The security design should assess:
- Site boundary integrity and maintenance.
- Vehicle and pedestrian separation.
- Controlled vehicle entry and delivery validation.
- Lighting and surveillance objectives.
- Intrusion detection and alarm verification.
- Gatehouse and reception procedures.
- Emergency-service access and safe egress.
- External threat context, neighbouring land use and environmental hazards.

Physical barriers, vehicle measures, fencing and screening must be selected by qualified designers based on site survey, threat assessment, local planning and safety requirements.

### 6.4 Building and internal access

Access to buildings and controlled spaces should use a documented combination of identity verification, authorisation, access-control technology, escort rules and alarm monitoring. Anti-tailgating controls, interlocks or mantrap arrangements may be considered where justified by the risk assessment and life-safety design.

No access-control configuration may compromise emergency egress. Fire alarm release, emergency override and fail-safe/fail-secure behaviour must be designed and approved by competent fire, life-safety and facilities engineers.

### 6.5 Data hall and customer access

- Customer access is limited to named, authorised persons and agreed areas.
- Access requests are validated against customer agreements and internal approval records.
- Temporary access has an explicit start and expiry.
- Visitors and contractors are escorted where required by the zone and task.
- Tool, equipment and media movement is recorded under approved procedures.
- Photography, recording and removable-media use are controlled by policy and contract.
- Access events are retained and reviewed in accordance with legal, privacy and contractual requirements.
- Emergency access is logged, reviewed and reconciled after the event.

## 7. Physical Security Systems

### 7.1 Physical Access Control System (PACS)

The PACS programme must provide:
- Unique identity and credential assignment.
- Approval by an accountable sponsor and area owner.
- Role- and zone-based access.
- Time-limited contractor and visitor permissions.
- Immediate or policy-defined removal after termination, role change or contract end.
- Periodic access recertification.
- Logging of approvals, changes, revocations and exceptions.
- Alarm handling for invalid, repeated, forced or otherwise anomalous access events.
- Documented emergency and degraded-mode procedures.

Shared credentials and untraceable generic access are prohibited except for explicitly controlled emergency mechanisms with compensating accountability.

### 7.2 Video Management System (VMS)

The VMS should support risk-based surveillance objectives, event verification, evidence export, system-health monitoring, access logging and controlled retention. Camera placement, image quality and retention must be determined by site-specific design and privacy review.

Footage access is restricted to authorised personnel and documented purposes. Exported evidence must be protected against unauthorised alteration and accompanied by an evidence record. Audio recording and biometric analytics are not default requirements.

### 7.3 Intrusion Detection System (IDS)

The IDS should monitor defined perimeter and internal intrusion conditions. Alarm handling must include:
- Event receipt and time synchronisation.
- Initial validation and correlation with other available sources.
- Dispatch decision and escalation.
- Recording of false alarms and technical faults.
- Sensor health and tamper monitoring.
- Periodic functional testing and maintenance.

### 7.4 Security control room

The security control function should maintain:
- Continuous monitoring appropriate to the facility risk.
- Alarm triage and event logging.
- Reliable communications and escalation paths.
- Shift handover and open-incident tracking.
- Access to approved procedures and contact lists.
- Role-based access to security platforms.
- A documented continuity procedure if the control room or a core security platform becomes unavailable.

Staffing numbers and shift patterns must be set by workload, coverage, legal obligations, service levels and risk—not assumed by this reference plan.

## 8. Personnel, Visitors, Contractors and Suppliers

### 8.1 Personnel lifecycle

Security requirements should be integrated with HR processes:
- Identity and employment validation.
- Role-based security induction.
- Screening only where lawful, necessary and proportionate.
- Access aligned to job function.
- Periodic training and acknowledgement of security rules.
- Immediate notification of role changes and termination.
- Return of credentials, keys, devices and controlled materials.
- Review of access logs where a credible concern or investigation exists.

### 8.2 Visitor management

A visitor process should include:
1. Named internal sponsor.
2. Business purpose and destination.
3. Identity validation at arrival.
4. Visitor credential with visible status.
5. Safety and security briefing.
6. Escort requirement based on zone and activity.
7. Check-in/check-out and credential return.
8. Incident and exception logging.

### 8.3 Contractor and maintenance access

Before work begins:
- Validate contract, work order, sponsor and work location.
- Confirm personnel authorisation and relevant competence.
- Verify work permit, safety controls and maintenance window.
- Define escort, tool, equipment and media rules.
- Confirm approved remote-access method where applicable.
- Identify systems or spaces that must not be changed without engineering approval.

After work:
- Reconcile personnel, tools, parts and temporary credentials.
- Confirm work completion and system status with the technical owner.
- Close access and remote sessions.
- Record deviations, incidents and lessons learned.

### 8.4 Supplier governance

Contracts and service levels should address security requirements, personnel screening where lawful, subcontracting, incident notification, access control, audit rights, vulnerability handling, evidence preservation, data return/disposal and secure termination of services.

Supplier access is a managed risk, not an administrative convenience.

## 9. Cybersecurity and OT Governance Interface

### 9.1 Systems in scope

The security programme should maintain an ownership and dependency view of:
- PACS and badge-management systems.
- VMS and camera infrastructure.
- IDS and perimeter-security systems.
- Visitor-management and intercom systems.
- BMS and EPMS.
- DCIM and environmental monitoring.
- Fire detection and life-safety interfaces.
- Network, identity, logging and remote-maintenance services supporting these systems.

### 9.2 Governance requirements

- Maintain an authoritative inventory, owner, criticality and support status for each system.
- Separate administrative roles and apply least privilege.
- Use individual accounts and MFA where supported and appropriate.
- Restrict vendor remote access to approved, time-bound sessions.
- Record authorisation, start/end time, scope and responsible sponsor.
- Use approved remote-access gateways and monitored paths.
- Maintain configuration backups and tested restoration procedures.
- Apply change control and maintenance windows.
- Monitor system health, privileged actions and security events.
- Review supplier access and support arrangements.
- Ensure security platforms have resilient power, communications and recovery arrangements.

### 9.3 OT-specific constraints

BMS, EPMS and other facility-control systems have safety, reliability and deterministic-operation requirements. Security actions must be coordinated with the OT/facilities owner. Security staff must not independently scan, patch, isolate, reboot or reconfigure operational systems.

Network segmentation, zones/conduits, passive monitoring, controlled engineering workstations and vendor-access controls should be designed and validated by competent OT/network engineers using the applicable engineering standards and operational constraints.

### 9.4 Incident coordination

A suspected compromise of a facility-control system is treated as a joint Security–IT/OT–Facilities incident. The response team must distinguish:
- Confirmed facts.
- Working hypotheses.
- Unknowns and telemetry gaps.
- Immediate safety and service impact.
- Approved containment actions.
- Restoration and acceptance authority.

## 10. Security Operations Model

### 10.1 Operating cycle

The security operation follows:

**Prevent → Monitor → Verify → Respond → Record → Investigate → Recover → Review**

### 10.2 Event classification

| Category | Examples | Primary coordination |
|---|---|---|
| Physical security | Intrusion, tailgating, theft, suspicious person | Security Operations |
| Personnel / insider | Misuse of access, policy breach, credible insider concern | Security + HR + Legal |
| Cyber / OT | PACS/VMS/BMS/EPMS compromise, ransomware | IT/OT Security + Facilities |
| Safety / emergency | Fire, smoke, injury, hazardous condition | HSE / Emergency Lead |
| Availability | Power, cooling, telecom or facility service disruption | Facilities / Service Owner |
| Privacy / evidence | Unauthorised footage access or disclosure | DPO + Legal + Security |

### 10.3 Incident command

The incident commander coordinates objectives, priorities, resources, communications and escalation within delegated authority. The commander does not replace the technical authority of Facilities or IT/OT, the statutory responsibilities of HSE, or the legal/privacy responsibilities of designated functions.

### 10.4 Minimum incident record

Each incident record should include:
- Unique incident ID and classification.
- UTC timestamps and source time zone.
- Reporter, receiving operator and incident lead.
- Location/asset/service affected.
- Verified facts, hypotheses and unknowns.
- Initial risk and life-safety assessment.
- Actions, approvals and decision rationale.
- Notifications and communications.
- Evidence references and chain-of-custody record.
- Recovery criteria, owner and acceptance.
- Lessons learned and corrective actions.

## 11. Incident Response and Playbooks

The repository includes four detailed playbooks. The following minimum workflow applies to all incidents:

1. **Receive and record:** capture the alert, source, timestamp and initial facts.
2. **Protect life:** assess immediate danger and activate emergency procedures.
3. **Verify and classify:** correlate available evidence without overstating certainty.
4. **Establish command:** identify incident lead, technical owners and decision authority.
5. **Contain proportionately:** act within pre-approved authority and consider service impact.
6. **Preserve evidence:** protect relevant video, access, alarm, system and witness records.
7. **Coordinate notifications:** follow internal, contractual and applicable legal reporting requirements.
8. **Recover safely:** technical owners validate system/service health before return to normal operation.
9. **Review:** conduct lessons learned and track corrective actions to closure.

### 11.1 Priority scenarios

- Unauthorised access or tailgating.
- Insider misuse or suspected malicious activity.
- Physical Access Control System outage.
- VMS/IDS degradation or compromise.
- Theft or unauthorised removal of equipment/media.
- Suspicious vehicle, package or delivery.
- Suspected BMS/EPMS compromise.
- Fire, smoke, water leak, environmental event or utility disruption.
- Security control-room or communications outage.
- Cyber incident affecting the delivery of data center services.

### 11.2 Evidence management

Evidence must be collected by authorised personnel using approved methods. Maintain an evidence register with item ID, source, collector, UTC acquisition time, method, hash where applicable, storage location, access history, transfer history and analysis-copy references. Preserve originals and document any conversion or export.

## 12. Business Continuity and Operational Resilience

### 12.1 Security contribution to resilience

The security function supports resilience by protecting access to critical plant, maintaining reliable security operations, coordinating response and preserving evidence. It does not own engineering recovery of power, cooling, network or customer workloads.

### 12.2 Business-impact analysis

The facility owner and service owners should identify:
- Critical services and service commitments.
- Dependencies on power, cooling, telecom, water, fuel, people and suppliers.
- Maximum tolerable downtime, RTO and RPO where applicable.
- Minimum staffing and specialist skills.
- Single points of failure and common-cause risks.
- Manual/degraded operating modes.
- Required recovery resources and external support.

RTO/RPO values must be established by business and engineering owners; this plan does not invent them.

### 12.3 Security continuity

The facility should plan for:
- Loss of the primary security control room.
- PACS/VMS/IDS platform degradation.
- Loss of primary communications.
- Shortage or loss of contracted guard-force coverage.
- Restricted access during a facility emergency.
- Emergency credential issuance and reconciliation.
- Alternate monitoring and incident coordination.

### 12.4 Exercises

Conduct a risk-based programme of tabletop exercises, alarm-response tests, access-control failure tests, contractor scenarios, emergency drills, crisis communications tests and joint IT/OT/Facilities scenarios. Exercise results must produce assigned corrective actions and retesting.

## 13. Compliance and Standards Alignment

### 13.1 Legal applicability

The legal register must be maintained by the organisation's Legal/Compliance function. The following are design inputs, not a legal opinion:

- **NIS2 Directive (EU) 2022/2555:** data center service providers are included in the digital infrastructure sector. Actual applicability depends on the legal entity, service model, size, jurisdiction and applicable designation rules.
- **Greek Law 5160/2024:** transposes NIS2. Articles 3–4 address scope and entity classification; Article 15 covers cybersecurity risk-management measures; Article 16 sets incident-notification requirements for entities in scope.
- **Commission Implementing Regulation (EU) 2024/2690:** establishes technical/methodological cybersecurity risk-management requirements for covered digital infrastructure providers. Article 8 identifies data-center-specific significant incident cases, including complete unavailability of a data-center service, service availability limited for more than one hour, malicious compromise of the confidentiality/integrity/authenticity of related data, and compromised physical access. Annex 11 requires documented logical and physical access-control policies addressing staff, visitors, suppliers and service providers.
- **Greek Law 5160/2024, Article 16:** for entities within scope, the reporting sequence includes an early warning within 24 hours, an incident notification within 72 hours and a final report within one month after the incident notification. The responsible legal/compliance function must validate applicability, trigger conditions, current authority procedures and any sector-specific requirements before operational use.
- **CER Directive (EU) 2022/2557 and Greek Law 5236/2025:** relevant to critical-entity resilience governance. Digital-infrastructure applicability and the specific CER/NIS2 interaction require legal review; do not assume every data center is automatically designated or subject to every CER obligation.
- **GDPR and Greek Law 4624/2019:** relevant to personal data processed through access logs, visitor records and video surveillance. EDPB Guidelines 3/2019 provide guidance on video devices.

### 13.2 Standards alignment

| Reference | Use in this plan | Limitation |
|---|---|---|
| ISO/IEC 22237-6:2024 | Data-center physical-security systems and protection objectives | Does not replace site engineering, safety or legal requirements |
| ISO/IEC 22237-1:2021 | Data-center concepts and classification context | No facility class is claimed |
| ISO/IEC 27001:2022 | ISMS governance and continual improvement | No certification claim |
| ISO/IEC 27002:2022 | Information-security control guidance | Guidance, not a certification standard |
| ISO 22301:2019 | Business continuity management | No BCMS certification claim |
| ISO 31000:2018 | Risk-management principles | Tailoring to owner risk appetite is required |
| NIST SP 800-53 Rev. 5 | Security/privacy control catalogue | Select and tailor controls; do not apply wholesale without context |
| NIST SP 800-82 Rev. 3 | OT security and operational constraints | Engineering-specific tailoring is required |
| NIST SP 800-61 Rev. 3 | Incident-response integration | Align with current local reporting requirements |
| ISA/IEC 62443 | Industrial automation/control system security | Apply to relevant IACS/OT scope through competent engineers |

NIST SP 800-82 Rev. 4 was an initial public draft as of 21 November 2026; Rev. 3 is used as the stable published reference in this version. The draft should be monitored, not treated as final.

### 13.3 Surveillance and privacy

Video surveillance must have a defined purpose, lawful basis, necessity and proportionality assessment, restricted access, controlled retention and documented disclosure procedures. Retention periods must be determined by the actual purpose, applicable law, authority guidance and DPO/legal advice. Biometrics or advanced analytics require separate necessity, proportionality and legal review; they are not default design assumptions.

## 14. Assurance, Testing and Performance

### 14.1 Assurance model

The programme uses:
- Design and policy review.
- Physical-security inspections.
- Access-rights recertification.
- PACS/VMS/IDS functional tests.
- Alarm and dispatch exercises.
- Contractor and supplier audits.
- OT remote-access reviews.
- Incident tabletop exercises.
- Business-continuity and crisis exercises.
- Corrective-action verification.
- Independent review where required.

Testing must be authorised, scoped and coordinated with facility operations. No intrusive test is performed against live OT or life-safety systems without explicit engineering approval and a safe test plan.

### 14.2 Performance measures

The KPI/KRI register contains proposed measures for:
- Access governance and revocation.
- Visitor/contractor compliance.
- Alarm acknowledgement, verification and dispatch.
- Security-system availability and faults.
- Supplier and maintenance access.
- High-risk finding remediation.
- Incident reporting and evidence quality.
- Exercise completion and corrective-action closure.

Targets are initial management proposals, not published industry benchmarks. They must be baselined and approved by the facility.

## 15. Implementation Roadmap

### Phase 1 — Establish control (0–90 days)

- Appoint security programme owner and governance forum.
- Confirm facility scope, service owners and critical areas.
- Establish security policy, access rules and incident escalation.
- Create asset, supplier, access and risk registers.
- Review existing PACS/VMS/IDS coverage and ownership.
- Define contractor, visitor and emergency access processes.
- Confirm legal applicability workstream and privacy review.

### Phase 2 — Standardise operations (3–6 months)

- Formalise security control-room procedures and shift handover.
- Implement access recertification and contractor lifecycle controls.
- Approve core incident playbooks and decision authority matrix.
- Establish security-system health monitoring and maintenance evidence.
- Define OT/IT security interface and vendor remote-access governance.
- Baseline KPIs and create corrective-action tracking.

### Phase 3 — Integrate and test (6–12 months)

- Test physical-security system integration and degraded modes.
- Run physical intrusion, insider and OT/Facilities tabletop scenarios.
- Complete supplier assurance and high-risk access reviews.
- Validate evidence preservation and incident communications.
- Conduct business-impact and dependency workshops with service owners.
- Close high-priority control gaps or obtain formal risk decisions.

### Phase 4 — Optimise and assure (12–24 months)

- Perform independent programme review.
- Mature threat-informed risk assessments and assurance coverage.
- Test cross-functional crisis and continuity arrangements.
- Improve analytics and alarm quality based on validated operational data.
- Reassess standards, legal obligations and supplier risks.
- Publish annual security performance and improvement report.

## 16. Management Review and Continuous Improvement

The Data Center Security Manager should provide management with a concise quarterly report covering:
- Top security risks and changes in exposure.
- Significant incidents and lessons learned.
- Access governance and contractor compliance.
- Security-system availability and unresolved faults.
- Supplier assurance and contractual exceptions.
- Audit, test and exercise results.
- Overdue corrective actions and accepted risks.
- Resource and investment decisions required.

The plan is reviewed at least annually and after major facility changes, material incidents, regulatory updates or significant changes in threat exposure.

## 17. Final Design Position

A mature data-center security programme is not measured by the number of cameras, guards or certificates. It is measured by whether the organisation can demonstrate that:
- Risks are understood and owned.
- Access is controlled and attributable.
- Critical areas and systems are protected.
- Alarms produce timely, proportionate action.
- Security and engineering teams work within clear authority.
- Incidents are investigated and reported correctly.
- Recovery is validated by the relevant service and engineering owners.
- Controls are tested and improved using evidence.

Project Northstar provides a management-level reference model for those outcomes. It is designed to support discussion and demonstrate structured security-programme thinking, not to replace a real facility assessment or specialist engineering design.

---

# Appendix A — Illustrative Risk Register

See `registers/RISK_REGISTER.csv`. Ratings are hypothetical and must be recalibrated for a real site.

# Appendix B — Control Matrix

See `registers/CONTROL_MATRIX.csv` for a control-to-objective-to-evidence register.

# Appendix C — RACI

See `registers/RACI.csv` and `governance/roles_and_decision_authority.md`.

# Appendix D — KPI/KRI Register

See `registers/KPI_REGISTER.csv`. Targets are proposed starting points only.

# Appendix E — Operational Playbooks

- `playbooks/unauthorized_access.md`
- `playbooks/physical_access_control_outage.md`
- `playbooks/ot_bms_compromise.md`
- `playbooks/major_site_emergency.md`

# Appendix F — Key References

The full reference register, applicability notes and official links are maintained in `references/standards_and_regulatory_register.md`.

1. ISO/IEC 22237-6:2024 — Data centre facilities and infrastructures, Part 6: Security systems. https://www.iso.org/standard/82250.html
2. ISO/IEC 22237-1:2021 — Data centre general concepts. https://www.iso.org/standard/78550.html
3. ISO/IEC 27001:2022 — Information security management systems. https://www.iso.org/standard/27001
4. ISO/IEC 27002:2022 — Information security controls. https://www.iso.org/standard/75652.html
5. ISO 22301:2019 — Business continuity management systems. https://www.iso.org/standard/75106.html
6. ISO 31000:2018 — Risk management guidelines. https://www.iso.org/standard/31000
7. NIST SP 800-53 Rev. 5 — Security and Privacy Controls. https://csrc.nist.gov/pubs/sp/800/53/r5/final
8. NIST SP 800-82 Rev. 3 — Guide to Operational Technology Security. https://csrc.nist.gov/pubs/sp/800/82/r3/final
9. NIST SP 800-82 Rev. 4 — Initial Public Draft, 21 September 2026; not final at this document's research cut-off. https://csrc.nist.gov/pubs/sp/800/82/r4/ipd
10. NIST SP 800-61 Rev. 3 — Incident Response Recommendations. https://csrc.nist.gov/pubs/sp/800/61/r3/final
11. Directive (EU) 2022/2555 — NIS2. https://eur-lex.europa.eu/eli/dir/2022/2555/en
12. Greek Law 5160/2024 — NIS2 transposition. https://adae.gov.gr/images/nomothetiko-plaisio/N.5160-2024.pdf
13. Commission Implementing Regulation (EU) 2024/2690 — Requirements for covered digital infrastructure providers. https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj
14. Directive (EU) 2022/2557 — CER. https://eur-lex.europa.eu/eli/dir/2022/2557/oj
15. Greek Law 5236/2025 — CER transposition. https://www.minocp.gov.gr/geniki-grammateia-prostasias-krisimon-ontotiton/nomothesia/
16. EDPB Guidelines 3/2019 — Video devices and personal data. https://www.edpb.europa.eu/documents/guideline/guidelines-32019-on-processing-of-personal-data-through-video-devices_en
