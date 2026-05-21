# Incident Report: Possible Brute-Force Login and Privilege Escalation

## Summary

Splunk analysis showed repeated failed login attempts against the `admin` account from source IP `185.22.44.10`, followed by a successful login and a privilege change event. Repeated failed login attempts were also observed against the `root` account from source IP `45.155.205.233`.

## Evidence

| Finding | Details |
|---|---|
| Targeted account | admin |
| Suspicious IP | 185.22.44.10 |
| Failed attempts | 5 |
| Successful login after failures | Yes |
| Privilege change | admin added to IT_Admin |
| Additional targeted account | root |
| Additional suspicious IP | 45.155.205.233 |

## Severity

High

## Recommended Response

1. Reset the admin account password.
2. Review and reverse unauthorized privilege changes.
3. Block suspicious source IPs.
4. Enable MFA for privileged accounts.
5. Review logs for additional activity.
6. Escalate to the security team.