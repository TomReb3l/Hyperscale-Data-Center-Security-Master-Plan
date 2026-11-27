# Physical Security Architecture

## 1. Architecture objective

Provide layered, risk-based protection for people, site, buildings, critical plant, data halls, customer spaces and security infrastructure. The architecture must support detection, assessment, response and evidence while respecting safety and privacy.

## 2. Conceptual layers

1. **External context:** understand neighbouring land use, local threat environment, access roads, emergency-service interfaces and environmental hazards.
2. **Site boundary:** maintain boundary integrity, controlled entry points, appropriate lighting, detection and safe emergency access.
3. **Campus control:** validate people, vehicles, deliveries and maintenance activity; manage parking and internal service areas.
4. **Building access:** establish identity, purpose, authorisation and visitor status before entry to controlled buildings.
5. **Critical operations:** restrict access to plant rooms, MMR, control rooms and other critical spaces based on role and task.
6. **Data hall/customer areas:** apply customer-specific approvals, escort rules, tool/media controls and auditable access.
7. **High-criticality assets:** apply enhanced approval, monitoring and separation of duties to selected systems and spaces.

## 3. Control domains

| Domain | Required management controls |
|---|---|
| Perimeter | Ownership, inspection, maintenance, alarm monitoring, response procedures |
| Vehicle access | Authorised lists, delivery scheduling, driver/vehicle identity, exception handling |
| Pedestrian access | Unique credentials, approval, zone permissions, anti-tailgating measures where justified |
| Visitor access | Sponsor, identity validation, purpose, briefing, escort, check-out |
| Contractor access | Contract/work order, competence, permit, time window, escort and tool reconciliation |
| Data hall access | Customer/area approval, time-bounded permissions, logging, emergency access review |
| PACS | Identity lifecycle, role separation, audit, system health and recovery |
| VMS | Purpose limitation, authorised access, retention, evidence export and audit |
| IDS | Alarm validation, dispatch, sensor health, false-alarm management |
| Security control room | 24/7 operating model where required, handover, comms resilience and procedures |
| Key and media control | Secure storage, authorisation, issue/return records, secure disposal |
| Material movement | Approved removal/return process, asset owner approval and reconciliation |

## 4. PACS lifecycle

**Request → Sponsor validation → Area-owner approval → Identity validation → Credential issue → Time/zone limitation → Monitoring → Review → Modify/revoke → Audit**

Emergency access must be pre-defined, attributable, time-limited where feasible and reconciled after use.

## 5. Video surveillance governance

- Define a specific security purpose for each surveillance use case.
- Use a documented lawful basis and proportionality assessment.
- Restrict live and recorded footage access.
- Log footage viewing, export and disclosure.
- Set retention based on law, purpose, risk and DPO/legal advice.
- Avoid audio recording and biometric analytics unless separately justified and approved.
- Protect the VMS, storage, administrator accounts and time synchronisation.

## 6. Degraded mode

Each critical security system must have:
- Named technical owner and support path.
- Alarm for loss of system health where supported.
- Documented manual or alternate process.
- Risk-based compensating measures.
- Defined service restoration and acceptance owner.
- Post-event review and reconciliation of manual records.

## 7. Safety interface

Access-control locks, emergency release, evacuation, fire alarm interfaces and emergency responder access must be designed by competent specialists in accordance with applicable law and engineering requirements. Security requirements must never obstruct lawful emergency egress.
