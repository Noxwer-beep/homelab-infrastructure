# SOC lab

A small SOC inside the homelab: endpoints and network devices send events to Wazuh, a
forwarder sends the relevant alerts to Splunk, and a honeypot provides a target that is
supposed to be attacked. The point is not a production SIEM. The point is to build the
chain end to end, break it, and document what the detection actually saw.

Addresses, credentials and the VLAN port map are redacted. Roles and data flows are
shown instead.

## Data flow

```text
Wazuh agents (splunk, parrot, kali, ubuntu-target)
Cowrie JSON (honeypot)
OPNsense filterlog + Suricata (syslog)
FRITZ!Box events (TR-064 poller)
                    |
                    v
              Wazuh manager
              decoders + local rules
                    |
                 alerts.json
                    |
          wazuh2hec.py (level >= 5, every 30 s)
                    |
                    v
          Splunk index=wazuh_alerts
          dashboard "lab_soc"
```

The Wazuh integration daemon could not run the forwarding script in this version, so the
forwarder is a small deterministic Python service with a position file. It reads
`alerts.json`, sends events over the Splunk HTTP Event Collector (TLS only), and runs from
a systemd timer every 30 seconds. The position file makes a restart repeatable instead of
re-sending the whole file.

## Components

| Component | Role |
|---|---|
| Proxmox VE | Hypervisor for the SOC VMs and containers |
| OPNsense | Routing, firewall zones, DHCP and DNS; sends filterlog and Suricata events |
| Wazuh 4.14 | Agents, decoders, local rules, alert file |
| Splunk Enterprise 10.6 | Alert index, SPL searches, `lab_soc` dashboard |
| Cowrie | SSH honeypot in an isolated VLAN, no egress |
| FRITZ!Box poller | Turns router events into syslog for new/absent hosts and WAN changes |

The Splunk licence is the free tier: 500 MB per day, no alerting. That is why only
curated alerts from level 5 upward are forwarded, not raw logs. Wazuh keeps the full
alert file.

## Local rules

The rules below are local additions, not upstream Wazuh rules. They exist because the
default ruleset does not know Cowrie's JSON format or the router's syslog lines.

| Rule | Level | Source | What it matches |
|---|---|---|---|
| 100200 | 0 | Cowrie | Base rule for `cowrie.*` events |
| 100201 | 7 | Cowrie | Failed SSH login on the honeypot |
| 100202 | 10 | Cowrie | Successful login on the honeypot |
| 100203 | 8 | Cowrie | Command executed on the honeypot |
| 100310 | 3 | FRITZ!Box | Base router event |
| 100311 | 8 | FRITZ!Box | New device on the network |
| 100312 | 6 | FRITZ!Box | WAN status change |

The honeypot accepts every password by design. A successful login is therefore not a
compromise; it is the event the lab wants to see. The container has no route to the
internet and no access to the management zone.

## Detection tests

| Test | Action | Detection |
|---|---|---|
| SSH brute force | `hydra` against the Ubuntu target with a short wordlist | Wazuh 5710, 5760 and 5763 (`sshd: brute force`) |
| Command injection | Request to the target's legacy endpoint with `;id` | Command output shows the web-server user; the request is visible in the target log |
| Honeypot interaction | SSH to the Cowrie container on its forwarded port | Wazuh 100202 (successful login) and 100203 (command) |
| New device | A host joins the home network | FRITZ!Box rule 100311 |
| WAN change | Router reconnects | FRITZ!Box rule 100312 |

The SSH test used a deliberately weak password on a disposable target. The point was to
confirm the full path from attack to Wazuh rule to Splunk alert, not to test password
strength.

## Isolation tests

| From | To | Expected | Result |
|---|---|---|---|
| Lab target | Internet DNS | blocked | pass |
| Lab target | Splunk web/REST | blocked | pass |
| Lab target | Wazuh agent ports | allowed | pass |
| Attack VLAN | Home LAN SSH/HTTP | allowed for the exercise | pass |

## Limits

- This is a lab, not a managed SOC. There is no 24/7 shift and no on-call path.
- Splunk free does not alert. Wazuh is the alerting layer; Splunk is the search and
  dashboard layer.
- The honeypot is deliberately weak and must never be reachable from the internet.
- The router poller is read-only and does not capture traffic.
- The public documentation describes the design. Exact addresses, credentials and the
  port map stay in the private vault.

## What I would change next

- Add a second Wazuh agent on the NAS and ship its logs through the same forwarder.
- Replace the position-file forwarder with a proper queue and retry/backoff.
- Add a small detection-as-code test that replays a fixed alert file and asserts the
  expected Wazuh rule IDs.
- Add a dashboard for the honeypot that separates failed logins, successful logins and
  commands without mixing them into one count.
