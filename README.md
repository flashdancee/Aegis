# Aegis SOAR

**[Launch the live demo ↗](https://flashdancee.github.io/Aegis/)** · [Investigate an alert](#investigate-an-alert) · [Test a playbook](#test-a-playbook) · [Run locally](#run-locally)

Aegis is a browser-based simulator for security orchestration, automation, and response (SOAR). Investigate an alert, compare evidence across security tools, and decide whether to contain a threat. The demo opens with a populated incident queue and requires no account, API keys, or installation.

[![Aegis Operations dashboard showing incident volume by severity, automation outcomes, priority incidents, and pending responses](docs/screenshots/operations.png)](https://flashdancee.github.io/Aegis/)

## Investigate an alert

Microsoft Word launched PowerShell on a finance workstation. The device is compliant, and the user passed MFA. Should you isolate it?

1. Open the [demo](https://flashdancee.github.io/Aegis/#incidents/INC-1042) (or select **#1042 · Suspicious PowerShell Execution** under **Priority incidents**).
2. Follow the execution path from `WINWORD.EXE` to `powershell.exe`. Compare the Defender XDR process details with the FortiGate connections and VirusTotal verdict for `203.0.113.42`.
3. Check **Enrichment** for the user's Entra ID sign-ins, Intune compliance, and asset criticality. Open a finding and choose **Pin evidence** to keep a snapshot in the **Workbook**.
4. Return to **Overview** and select **Review isolation**. Record your reasoning, choose **Approve simulation** or **Reject**, then check the **Timeline** for the decision.

![Incident 1042 showing the process chain, evidence from six sources, and a pending isolation request for FIN-WS-042](docs/screenshots/investigation.png)

## Test a playbook

Open the [playbook canvas](https://flashdancee.github.io/Aegis/#playbooks/demo) (**Playbooks → Open canvas**), select **INC-1024**, and choose **Test run**. The incident scores **83/100**, above the default threshold of **80**. The playbook pauses for analyst approval before isolation.

Raise **Minimum risk** to **90** and run the test again. The same alert now follows the **Otherwise** branch, which pins evidence and adds a review task. Use the **Step inspector** to compare inputs and simulated outputs. Test runs leave the case unchanged.

![Playbook editor showing parallel Defender XDR, Entra ID, and VirusTotal checks, a risk condition, and a pause for approval](docs/screenshots/playbook.png)

## Features

| Workspace | What you can do |
| --- | --- |
| **Operations** | Choose from 14 metrics and 11 charts and lists. Drag and resize widgets, track response deadlines, and explore MITRE ATT&CK coverage. |
| **Incidents and approvals** | Assign cases, pin findings, work through tasks, and review requests to isolate endpoints, revoke sessions, pause containers, or block indicators. |
| **Playbooks** | Build branches by source and risk score, rearrange actions, and test the workflow against an open case. |
| **Integrations** | Explore 66 simulated integrations across 14 categories, including Wazuh, Splunk, Microsoft Sentinel, CrowdStrike Falcon, Okta, Amazon GuardDuty, Docker, and Proxmox VE. |
| **Directory** | Review identities, sign-ins, MFA status, and related incidents before deciding whether to revoke sessions. |
| **Reports and audit log** | Trace analyst decisions, generate investigation summaries, print an executive report, or export metrics as JSON. |

| Customize the dashboard | Try a sample integration |
| --- | --- |
| [![Widget picker with incident, response, and automation metrics](docs/screenshots/customize.png)](docs/screenshots/customize.png) | [![Integration catalog with the IBM QRadar SIEM sample event and linked playbooks](docs/screenshots/integrations.png)](docs/screenshots/integrations.png) |
| In **Operations → Customize**, open **Widgets & metrics**. Apply your choices, arrange the panels, then select **Save layout**. | In [Integrations](https://flashdancee.github.io/Aegis/#integrations/qradar), select **IBM QRadar SIEM → Try sample → Review import → Import 1 alert** to investigate a new case. |

## Practice scenarios

Choose **Operations → Run scenario** to investigate ransomware, a compromised identity, a suspicious Docker deployment, or an insider threat. To see how a playbook handles missing evidence, simulate an Okta authentication failure, a Wazuh agent outage, or an API rate limit.

## Demo data and privacy

The demo uses synthetic incidents. All integrations and response actions run in simulation. Aegis never contacts security providers or changes real devices or accounts.

- A strict Content Security Policy (`default-src 'none'`, `connect-src 'none'`, SHA-256 inline script hash) and bundled fonts keep the app completely offline with zero external network or CDN requests.
- With browser storage enabled, Aegis saves your layout, demo case edits, notes, approvals, and custom playbooks locally in plain text. Use the profile menu's **Reset demo cases** to restore the original queue.
- Imported alerts and inventory disappear on reload. Use only synthetic or sanitized JSON or JSON Lines. Keep credentials, raw logs, and sensitive information out of the demo.

## Run locally

The application, styles, scripts, and fonts are bundled in [`index.html`](index.html). Clone the repository and open that file in a modern browser. No package installation, server, or build step is required.

```sh
git clone https://github.com/flashdancee/Aegis.git
```

GitHub Pages publishes the repository root from `main`. Changes to `index.html` on that branch update the [live demo](https://flashdancee.github.io/Aegis/).
