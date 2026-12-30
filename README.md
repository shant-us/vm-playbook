# Vulnerability Management Playbook

A practical, tool-neutral process for running a vulnerability management programme. It is a general reference and contains no employer or client information.

## 1. Onboard

- [ ] Agree scope: IP ranges, cloud accounts, web applications and exclusions
- [ ] Name an owner and a criticality for every asset group
- [ ] Deploy scanner appliances and confirm they can reach each target network
- [ ] Deploy agents to laptops, remote devices and servers
- [ ] Set up credentials for authenticated scans, stored in a vault
- [ ] Agree scan windows and an emergency contact
- [ ] Run a baseline scan and compare the results with the asset inventory

## 2. Scan

| Scan | Suggested frequency |
| --- | --- |
| Agent-based | Continuous |
| Authenticated internal network | Weekly |
| External perimeter | Weekly |
| Web application | Monthly and after major releases |
| Policy compliance | Monthly |
| PCI external (ASV) | At least every three months |

Check scan health every time: authentication failures, missing hosts and agents that have stopped reporting. A failed login can look like a clean result.

## 3. Prioritise

| Priority | Criteria | Target |
| --- | --- | --- |
| P1 | Known exploited, or high severity and likely to be exploited | 7 days |
| P2 | Critical severity, or elevated likelihood of exploitation | 14 days |
| P3 | High severity | 30 days |
| P4 | Everything else | 90 days |

Raise P2 and P3 findings one level on critical assets. [vuln-prioritizer](https://github.com/shant-us/vuln-prioritizer) automates these rules. Adjust the targets to your own policy and regulations.

## 4. Remediate

1. Group findings by fix, because one patch often closes many vulnerabilities.
2. Send a pre-patch report listing affected assets, patches and reboot needs.
3. Test on a pilot group and confirm there is a rollback plan.
4. Deploy in the agreed window, starting with the highest priority.
5. Follow up on failed installs and pending reboots.

If no patch exists, reduce exposure: disable the feature, restrict network access or apply the vendor's workaround.

## 5. Verify

- Rescan before closing a ticket. A successful patch job alone is not proof.
- For a suspected false positive, record the evidence, get a second review and set a date to check it again.

## 6. Handle exceptions

When a fix cannot meet its target, use the [exception request](templates/exception-request.md). Every exception needs a business reason, a compensating control, a risk owner's approval and an expiry date.

## 7. Report

| Metric | What it shows |
| --- | --- |
| Remediation within target (%) | Whether deadlines are being met |
| Mean time to remediate, by priority | How quickly risk is reduced |
| Open known exploited vulnerabilities | The most urgent exposure |
| Overdue findings by owner | Where help or escalation is needed |
| Scan coverage and authentication success (%) | Whether the data can be trusted |

Use the [monthly report template](templates/monthly-report.md).
