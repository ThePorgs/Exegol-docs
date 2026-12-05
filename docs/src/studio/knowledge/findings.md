# Findings and reports <Badge type="new"/>

A finding is the durable record of one security observation: claim, scope, severity, reproduction, impact and remediation, with evidence that supports it. Reports turn selected findings into a deliverable with print preview and PDF export.

Findings are **off by default**. Enable them under Settings → **Findings**, or run **Exegol Studio: Open Findings** and choose **Enable and open**. Enabling also lets Studio AI tools work with shared findings and reports.

Kill chains and campaigns stay separate. You can link a finding to a Kill chain node, and campaigns can reference findings, without mixing their stores.

## Capture evidence

With Findings enabled:

1. Select text in an editor or a terminal.
2. Use **Add Selection to Finding** or **Add Terminal Output to Finding** from the context menu.
3. Attach the capture to an existing project finding, or create one.

In the Findings tab, **Attach image** adds a PNG, JPEG or WebP screenshot. Evidence opens in a regular editor tab.

## Project findings and the library

| Store | What it is for |
| ----- | -------------- |
| **This project** | Client observations for the active engagement. Default storage is a **private vault** on the host; choose **Share in project container** when Studio AI and container processes should read the source. |
| **My library** | Reusable observations without client details. Studio AI can search library findings across projects. |

New findings use profiles (pentest, bug bounty, CTF, and others). Templates fill the Markdown fields each profile expects.

## Reports

From a finding, **Add to report** opens the project's reports. Or turn on **Select findings**, pick several (up to 200), then **Create report from selection**.

In **Reports**, choose which findings and screenshot evidence to include, review the print preview, then export. A report that includes a private finding stays in the private vault.

## Settings

Settings → **Findings** lists every project finding, counts by severity, and opens **Findings Editor**. Turn the feature off from the same page when you do not need it.
