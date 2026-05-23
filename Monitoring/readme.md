![Security Copilot Overview](https://raw.githubusercontent.com/Azure/Security-Copilot/main/Images/ic_fluent_copilot_64_64%402x.png)
# Microsoft Security Copilot Monitoring

This folder contains resources for monitoring Microsoft Security Copilot itself
— ingesting its audit logs into Microsoft Sentinel, and KQL queries that help
administrators track tenant-level configuration changes.

Documentation:
- [Audit logs in Microsoft Security Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/security/audit-logs)
- [Manage usage of Microsoft Security Copilot | Microsoft Learn](https://learn.microsoft.com/en-us/copilot/security/manage-usage)

## Contents

| Resource | Description |
|---|---|
| [Ingest Security Copilot Audit logs](./IngestSecurityCopilotAuditlogs/) | ARM templates and step-by-step guide to ingest Security Copilot audit data into Microsoft Sentinel, plus a deployable workbook that surfaces user activity, prompt volume, and admin-action trends. |
| [KQL: who enabled Security Copilot](./KQL%20query%20to%20see%20who%20enabled%20CFS/) | KQL query against `AzureActivity` that identifies the user (`Caller`) who provisioned a Security Copilot capacity in the last 30 days. |
| [KQL: who deleted Security Copilot](./KQL%20to%20see%20who%20deleted%20CFS/) | KQL query that surfaces capacity-deletion events from `AzureActivity`, useful for change auditing and incident reconstruction. |

## What you can monitor

- **User activity**: who is using Security Copilot, how often, and which skills they invoke.
- **Admin actions**: configuration changes such as plugin enable/disable, capacity provisioning, and role assignments.
- **System events**: prompt evaluations, session creation, and error responses surfaced through the audit pipeline.

## Contributing

To add a new monitoring resource (KQL query, workbook, Sentinel analytics rule,
or ingestion pipeline), follow the contribution flow in the
[repository README](../README.md). Place files in a descriptive subfolder under
`Monitoring/` and include a short `README.md` explaining the query intent,
required data sources, and expected output columns.
