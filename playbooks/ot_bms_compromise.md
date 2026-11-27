# Playbook — Suspected BMS / EPMS / Facility OT Compromise

**Incident type:** Cyber-physical / operational technology  
**Incident lead:** Designated Incident Commander  
**Technical authority:** OT / Facilities Engineering  
**Supporting roles:** IT/OT Security, Security Manager, service owner, HSE and Legal

## Trigger examples

- Unauthorised privileged access or configuration change.
- Unexpected control behaviour or anomalous remote vendor session.
- Loss of monitoring, integrity or availability of facility-control services.
- Security alert correlated with an operational anomaly.

## Response principles

- Protect life and maintain safe operation.
- Treat technical indicators as evidence requiring validation, not automatic proof of compromise.
- Preserve logs and relevant system state where safe.
- Do not disconnect, reboot, patch or reconfigure OT without OT engineering approval.
- Coordinate containment with Facilities and the service owner.
- Keep a decision log and distinguish facts, hypotheses and unknowns.

## Workflow

1. Open a joint Security–IT/OT–Facilities incident.
2. Identify affected systems, assets, zones, suppliers and service dependencies.
3. Confirm safety and availability status with Facilities.
4. Preserve relevant identity, remote-access, network, system and change records.
5. Validate whether a vendor session, approved maintenance or legitimate control event explains the activity.
6. Agree a proportionate containment action with the OT technical authority.
7. Maintain required monitoring and manual operating arrangements where approved.
8. Investigate root cause and scope, including credential, supplier and configuration exposure.
9. Restore from trusted configurations using approved engineering change control.
10. Validate safety, operational performance, monitoring and security controls before service acceptance.
11. Complete legal/regulatory/customer notifications through designated functions where applicable.
12. Conduct lessons learned and track corrective actions.

## Return-to-service criteria

- OT owner confirms safe and stable operation.
- Unauthorised access path is addressed.
- Credentials and remote access are reviewed and rotated where necessary.
- Trusted configuration and backup integrity are verified.
- Monitoring and logging are restored.
- Service owner accepts operational risk and restoration.
