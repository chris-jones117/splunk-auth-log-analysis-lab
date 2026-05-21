# Lessons Learned

## What I Learned

This lab helped me understand how a SOC analyst can use Splunk to investigate authentication activity and identify suspicious login behavior.

I practiced searching log data, extracting useful fields, grouping failed login attempts by source IP, identifying repeated login failures, and reviewing privilege change events.

## Key Takeaways

- Repeated failed logins from the same source IP can indicate brute-force or password guessing activity.
- A successful login after multiple failed attempts should be investigated because it may indicate account compromise.
- Privilege changes after suspicious login activity increase the severity of an incident.
- Source IPs, usernames, timestamps, and event types are important details when documenting evidence.
- Incident reports should include a summary, evidence, severity, and recommended response steps.
- MFA, least privilege, and monitoring privileged accounts can reduce the risk of account takeover.

## Skills Practiced

- Splunk searching
- SPL query writing
- Authentication log analysis
- Brute-force detection
- Incident documentation
- Security investigation workflow
- Remediation planning

## Challenges

One challenge was making sure the log data was formatted clearly so Splunk could read each event correctly. I also had to practice using SPL commands such as `rex`, `stats`, `sort`, `where`, and `table` to turn raw logs into useful findings.

## How This Applies to Security Work

In a real SOC environment, analysts review authentication logs to detect suspicious behavior such as brute-force attempts, account lockouts, successful logins from unusual locations, and unauthorized privilege changes. This lab simulates that process and shows how log evidence can support an incident investigation.

## Next Improvements

- Add more log events with different attack scenarios.
- Create a Splunk dashboard for failed logins and suspicious IPs.
- Add alerts for brute-force thresholds.
- Compare activity across multiple users and source IPs.
- Rebuild the lab later using Microsoft Sentinel or Wazuh.