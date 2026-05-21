# Splunk Authentication Log Analysis & Incident Response Lab

## Project Overview

This project uses Splunk to analyze simulated authentication logs for suspicious login behavior. The lab focuses on identifying failed login patterns, possible brute-force attempts, successful logins after repeated failures, account lockout events, password reset activity, and privilege changes.

The goal of this lab is to practice beginner SOC analyst skills: searching logs, identifying suspicious activity, documenting evidence, and recommending remediation steps.

## Tools Used

- Splunk Enterprise
- Custom authentication log file
- SPL searches
- Markdown documentation
- GitHub

## Lab Scenario

A simulated organization is reviewing authentication activity after suspicious login behavior was reported. The log file includes normal user logins, failed login attempts, account lockouts, password resets, a successful admin login after repeated failures, and a privilege change event.

## Detection Objectives

- Identify failed login attempts
- Count failed logins by source IP
- Detect possible brute-force attempts
- Identify successful logins after repeated failures
- Detect privilege change events
- Document findings in an incident report

## Files in This Repository

| Path | Description |
|---|---|
| `logs/auth_events.log` | Simulated authentication log file |
| `searches/failed-logins-by-ip.spl` | SPL search for counting failed logins by source IP |
| `searches/brute-force-detection.spl` | SPL search for detecting possible brute-force activity |
| `searches/success-after-failures.spl` | SPL search for successful logins after repeated failures |
| `searches/privilege-change-events.spl` | SPL search for privilege change activity |
| `reports/incident-report.md` | Mock incident report with findings and recommendations |
| `screenshots/` | Screenshots showing Splunk search results |
| `docs/lessons-learned.md` | Reflection on what was learned during the lab |

## Key Findings

- The `admin` account had multiple failed login attempts from source IP `185.22.44.10`.
- The same source IP later had a successful login for the `admin` account.
- A privilege change event occurred shortly after the successful admin login.
- The `root` account had repeated failed login attempts from source IP `45.155.205.233`.
- The `emma.security` account experienced failed login attempts and an account lockout event.

## Screenshots

| Screenshot | Description |
|---|---|
| `all-events-loaded.png` | Confirms authentication logs were uploaded into Splunk |
| `failed-logins-search.png` | Shows failed login events |
| `failed-logins-by-ip.png` | Shows failed login counts grouped by source IP |
| `brute-force-detection.png` | Shows possible brute-force detection results |
| `success-after-failures.png` | Shows successful login after repeated failed attempts |
| `privilege-change-events.png` | Shows privilege change activity |

## Security Concepts Practiced

- SIEM log analysis
- Authentication monitoring
- Brute-force detection
- Source IP investigation
- Account lockout review
- Privilege escalation monitoring
- Incident response documentation
- Remediation planning

## Recommended Remediation

- Reset the affected admin account password.
- Review and remove unauthorized privileged access.
- Block suspicious source IPs.
- Enable MFA for privileged accounts.
- Review logs for additional activity from suspicious IPs.
- Escalate confirmed suspicious activity to the security team.

## Project Outcome

This lab demonstrates the ability to use Splunk to search authentication logs, detect suspicious login behavior, identify possible account compromise, and document findings in a structured incident report.