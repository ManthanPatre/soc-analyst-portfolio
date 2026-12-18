# Project 1: SSH Logs Dashboard in Splunk

## Objective
Build a Splunk dashboard that helps a SOC analyst quickly see authentication activity on a Linux server's SSH service and spot possible brute-force attacks.

## Environment and data
- **Tool:** Splunk Enterprise
- **Data:** `ssh_logs_new.json` (JSON, sourcetype `_json`), host `LinuxServer`
- **Note:** this is a sample/lab dataset used for learning, not logs from a production system. The four event types add up to the 1,200 total events.

## Dashboard overview
![Dashboard overview](screenshots/dashboard-overview.png)
![](screenshots/geolocation-map.png)
A shared **Time Range** filter drives every panel.

## Panels

| Panel | What it shows | Result |
|-------|---------------|--------|
| Total SSH Events | All SSH events in the dataset | 1,200 |
| Successful Logins | `event_type="Successful SSH Login"` | 306 |
| Failed Login | `event_type="Failed SSH Login"` | 305 |
| Connection without Authentication | `event_type="Connection Without Authentication"` | 286 |
| Multiple Failed Authentication Attempts | `event_type="Multiple Failed Authentication Attempts"` | 303 |
| Failed Logins by Username | Most-targeted usernames (`top username`) | see below |
| Possible Brute Force Attack | Source IPs behind repeated failures (`top id.orig_h`) | see below |
| Brute Force with Geolocation | Choropleth map of attacking IPs by country | see below |

All SPL queries are in [searches.md](searches.md), with a screenshot of each in [screenshots/](screenshots/).

## Findings
- **Targeted accounts:** `root` was the most targeted username (27 failed logins), followed by `backup` and `alice` (23 each) and `admin` (22). Attackers go for privileged and default-style names first.
- **Top source IPs:** `83.195.24.226` and `25.47.52.197` had the most multiple-failed-authentication events (13 each), followed by `191.47.156.160` (11).
- **Geography:** the map shows the United States with the highest concentration of source IPs, with other activity from countries such as Brazil and China. Geolocation of IPs is only a hint, since attackers often use proxies and VPNs.
- **Unauthenticated connections:** 286 connections without authentication is worth investigating on a real server, since it can indicate scanning.

## MITRE ATT&CK mapping
| Technique | ID |
|-----------|----|
| Brute Force: Password Guessing | T1110.001 |
| Valid Accounts (if a guess succeeds) | T1078 |
| Network Service Discovery (scanning) | T1046 |

## Recommended response
1. Block or rate-limit the top offending IPs at the firewall.
2. Disable SSH password authentication and use key-based login.
3. Install fail2ban (or similar) to lock out repeated failures automatically.
4. Disable or rename default accounts such as `root` login, `test` and `admin`.
5. Enable MFA where possible.

## Limitations and next steps
- The brute-force panel ranks IPs but has no threshold or time window. Next step: a saved alert that fires on 5+ failures from one IP within 5 minutes.
- Add a search that detects many failures followed by a success from the same IP, which suggests a compromised account.
- Repeat the analysis on real-world logs.

## What I learned
- Writing SPL (`stats`, `top`, `table`, `iplocation`, `geom`)
- Building dashboard panels, a shared time filter and a choropleth map
- Turning raw authentication logs into signals a SOC analyst can act on
