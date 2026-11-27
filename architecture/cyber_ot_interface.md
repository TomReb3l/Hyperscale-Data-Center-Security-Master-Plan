# Cybersecurity and OT Interface

## 1. Purpose

Define security-management requirements for systems that support physical security and facility operations without claiming ownership of OT engineering or live system configuration.

## 2. System families

- PACS and badge-management.
- VMS and camera infrastructure.
- IDS and perimeter sensors.
- Visitor management and intercom.
- BMS and environmental controls.
- EPMS, UPS/generator monitoring and electrical monitoring.
- DCIM and capacity/environmental monitoring.
- Fire detection and life-safety interfaces.
- Supporting identity, network, logging, backup and remote-access services.

## 3. Minimum governance controls

1. Maintain system inventory, criticality, owner, supplier, support status and dependencies.
2. Define separate operator, administrator and vendor roles.
3. Use individual accounts; prohibit unmanaged shared accounts.
4. Apply MFA where supported and appropriate.
5. Approve remote access by named sponsor, system owner, task, time window and scope.
6. Use controlled remote-access paths and record sessions where lawful and technically appropriate.
7. Maintain configuration backups and test restoration.
8. Apply documented change and emergency-change procedures.
9. Monitor privileged activity, system health and security events.
10. Review supplier support, subcontracting, vulnerability notices and end-of-life exposure.
11. Coordinate security testing with OT engineering and operational risk owners.
12. Do not perform intrusive scans or unapproved changes against live control systems.

## 4. OT safety and availability boundary

BMS/EPMS and other OT systems may directly affect the physical environment. Security containment must therefore be coordinated with Facilities and the designated OT engineering authority. A security operator must not independently reboot, patch, isolate or modify a facility-control system.

## 5. Remote vendor access lifecycle

**Business need → Risk review → Named approval → Time-bound enablement → Monitored session → Change verification → Disable access → Evidence and review**

The access record should include vendor, named engineer, sponsor, system, purpose, approved time window, change/work order, connection method, session reference and closure confirmation.

## 6. Incident interface

For suspected compromise:
- Preserve available logs and system state.
- Determine safety and service impact with Facilities.
- Confirm which systems and dependencies are affected.
- Select containment with the OT owner.
- Avoid actions that could destabilise control processes.
- Restore from trusted configuration only after technical validation.
- Record decisions and lessons learned.
