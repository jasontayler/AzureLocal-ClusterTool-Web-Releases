# High-Level Release Notes - Azure Local Cluster Tool (Web)

This file is the source for published GitHub Release bodies.
Each release body is generated from exactly one matching section (latest-only, non-cumulative).

## v1.1.1-preview - 2026-12-31

### Highlights
- Live AKS Kubernetes data now works when Identity Routing is Strict. Pods, nodes, workloads, volumes, logs, describe views and Flux status use the subscription's read identity; workload changes (restart, scale, roll back, delete pod, Flux sync) use its action identity. Each identity has its own Kubernetes token per cluster, so subscriptions that contain clusters with the same name never share a token. This has been tested with automated tests only and still needs a trial against a real AKS Arc cluster in Strict mode.
- Added ready-made custom Azure roles in docs/azure-roles: ALM Reader (read identity, Azure Local, Arc, AKS and live read-only Kubernetes), ALM Operator (optional action identity) and ALM Insights Reader, with scripts/Install-AlmAzureRoles.ps1 to create them (supports -WhatIf; it never assigns roles). Operation names were checked against Azure's provider catalog; the roles have not yet been exercised end to end on real service principals.
- Direct control-plane kubeconfig access is not used in Strict mode; AKS live data uses Arc cluster connect only.
- Getting a Kubernetes credential for a workload action no longer lists every namespace and pod first.

## v1.1.0-preview - 2026-12-31

### Highlights
- Added Boot from network (PXE), Boot from ISO and a boot order editor for Generation 2 VMs, from the VM page and the API, so a VM can be redeployed without opening Hyper-V Manager. ISOs must be local to the Hyper-V host (for example a Cluster Shared Volume) and inside folders an administrator allows under Admin > Settings; every change is audited.
- RDP and VMConnect from the VM and Node pages now use fully qualified names: RDP to VM targets the guest FQDN reported by Hyper-V, with fallbacks to a cluster DNS suffix, guest IP and VM name. New optional DNS Suffix setting per cluster (Admin > Clusters).
- Added VM Console (RDP): opens a VM's console through the Hyper-V host on TCP 2179 with no Hyper-V tools needed on the client (Ctrl+Alt+End sends Ctrl+Alt+Delete).
- Added optional per-subscription Azure identities (Admin > Azure Identities): map each subscription to its own read service principal and an optional, narrower action service principal, with encrypted write-only secrets, audited changes and a per-mapping Test button.
- Added an Identity Routing Mode setting (Off by default). In Strict mode every Azure Resource Manager, Resource Graph and Log Analytics call uses only the identity mapped to its subscription and is denied if none exists; there is no fallback to the global service principal. Live AKS Kubernetes data is unavailable in Strict mode.
- Added Strict-mode safeguards: a readiness table of the subscriptions your clusters depend on (Strict cannot be enabled until each is mapped), a recent-denials panel, and a mode setting that both IIS app pools pick up within seconds.
- Patched two vulnerable transitive dependencies (Microsoft.Bcl.Cryptography, YamlDotNet). Rebuild and redeploy to apply.

## v1.0.1-preview - 2026-10-30

### New — MCP endpoint (Private Preview)

This release introduces optional AI-agent operations support for Azure Local, via a Model
Context Protocol (MCP) endpoint that lets approved agents (for example Azure SRE Agent) query
cluster health, diagnostics, and update readiness, and carry out guarded operational actions
with confirmation and full audit logging.

**This capability is disabled by default** and ships as a private preview — it is not
self-service and is not enabled automatically by upgrading. Please reach out to the team to
discuss eligibility and understand the use cases that make sense for your environment before
enabling it. Guardrails available once enabled include per-key tool profiles, rate limits,
confirm-gated actions, and full audit logging.

No other behavior changes in this release — see v1.0.0 below for the full platform changelog.

## v1.0.0 - 2026-10-30

### Highlights
- Added a VM Storage Alignment tab that flags VMs whose compute placement doesn't match the Cluster Shared Volume hosting their disks, with a capacity check and preferred-owner context.
- Added an opt-in Per-Host Process Insights view on the Nodes page (top CPU/memory processes) with a matching alert rule.
- Added VM footprint tracking (config/checkpoints/disk/Save-VM estimate), a Save-VM CSV space warning, a CSV Save-VM Space Risk alert rule, and RAM-headroom warnings for Live Migration and node Drain.
- Added real-time direct alerting to Splunk and Microsoft Log Analytics, alongside the existing Teams and Email channels.
- Added an in-app update check with a nav bar badge and an Admin > Settings panel.
- Added configurable Health Service thresholds (storage volume capacity warning/critical, minimum free node memory) with built-in safety checks that flag values far from the defaults before they're applied.
- Redesigned the Fleet Update Status page into a cleaner triage-first layout, with optional advanced filters and an optional update-run-details panel.
- Added a configurable retention policy for maintenance windows, plus an on-demand "Run prune now" admin action.
- Added a configurable grace period for new/unclustered VM alerting to reduce noise during VM provisioning.
- Teams and Email alert delivery can now each be disabled independently without losing configuration.
- The Admin > Clusters Add/Edit form now opens as a modal dialog instead of an inline block.
- Cluster health faults now show their real source (live cluster data vs. Log Analytics) and are corroborated across sources when available, including explicit visibility for quorum/witness degradation.
- Added versioned REST API routes (`/api/v1/...`); existing routes continue to work as deprecated aliases.

### Reliability
- Fixed the Disk Replacement Wizard potentially targeting the wrong physical disk when multiple disks share the same drive model, including fixes for a stale-cached-data edge case and a PowerShell parameter error on the final Remove step.
- Fixed the Live Update Monitor reporting a silent "complete" when no real output was produced.
- Fixed a misleading "System health OK" banner that could appear on the Solution Updates page even when the cluster's update health state showed a real issue.
- Fixed column-header tooltips not appearing for browsers that had cached older site assets.
- Fixed Settings page dropdowns occasionally showing a stale value right after a save.
- Clearer troubleshooting guidance for Splunk/Sentinel/Log Analytics setup errors.

### Security
- Hardened action-discovery API responses so a caller's permission level can never be served from another caller's cached result.
- API rate limiting now partitions by API key identity instead of relying solely on source IP, improving fairness for automation clients behind shared network egress.
- Tightened cluster registration address validation to reject malformed URLs and unsafe targets (loopback, unspecified, multicast).
- Added endpoint validation for admin-configurable SIEM/Alerting URLs, with explicit warnings when TLS validation is disabled.
- Error messages shown in the admin UI no longer include raw GUIDs or Azure resource paths.

## v0.13.0 - 2026-09-24

### Highlights
- Added SIEM integration for the audit log — forward audit (and optionally alert) activity to Splunk (HTTP Event Collector) and/or Microsoft Sentinel (Logs Ingestion API), with a pluggable design for future targets.
- New Admin > Settings > SIEM tab with a Delivery Health panel (per-sink status, last success/error, backlog count) and a one-click Send Test Event action.
- Added a Skip Backlog admin action to fast-forward a lagging sink past a large accrued backlog.

### Reliability
- A newly enabled SIEM sink now starts forwarding from "now" instead of replaying an entire pre-existing audit history, so new activity is never stuck behind a large backlog.
- Fixed Admin Settings showing stale SIEM toggle values and delivery health after a refresh on deployments running both the main and Windows Authentication IIS sites.
- Added clear, actionable error messages for the most common Splunk HEC (timeout/connectivity) and Sentinel (RBAC 403, stream-name 400) setup mistakes.

## v0.12.16 - 2026-09-22

### Reliability
- Failed and actively-running update steps on both the Fleet Update Status page and the per-cluster Solution Updates page now show the real Azure Resource Manager task error (e.g. the actual failing update task) instead of falling back to older, unrelated pre-update health-check warnings.
- Fixed a case where an older, already-superseded update run could be shown instead of the actual current one, causing mismatched step/error combinations and wildly incorrect elapsed times.

## v0.12.15 - 2026-09-21

### Highlights
- Saved views (All Clusters / My Favourites / personal / shared) from the All Clusters dashboard are now also available on the Fleet Update Status page, and are shared between the two.

### Reliability
- Fixed SBE prerequisite detection to match the real ARM data — updates now correctly show every acceptable SBE baseline version instead of relying on a field ARM doesn't actually return.

## v0.12.14 - 2026-09-20

### Highlights
- Fleet Update Status search box now supports wildcards and multi-cluster search, e.g. `AZL-*` or `AZ-NUC-CL01, AZL-NUC-CL02`.
- The Solution Version filter now covers every installed version across the fleet instead of just the top 5.
- Both fleet tables are now paginated (25/50/100 rows) so the page stays responsive on fleets of 100-300+ clusters.
- Actively-installing clusters now show the exact ARM run step and elapsed time in the fleet view, matching the per-cluster Solution Updates page.

### Reliability
- Failed update runs now show the real ARM error message instead of a generic "Failed" label.
- Fixed `NotifyMessage` never being populated from ARM due to an incorrect nested-property assumption.
- ARM/ARG call volume is now capped and targeted to reduce throttling risk on large fleets.

## v0.12.13 - 2026-09-18

### Reliability
- Fixed misleading Solution Update diagnostics by separating the read-only ID lookup from the actual start command and removing an early pipeline-stop trigger.
- All update-start returns are now verified against cluster state and reported as Accepted, Rejected, or Indeterminate instead of a clean PowerShell return being assumed successful.
- Added correlation IDs and duplicate-submission guards for manual and scheduled update actions.

## v0.12.12 - 2026-09-17

### Highlights
- Redesigned the fleet Update Status page to show Feature Update and Cumulative Update side by side per cluster, instead of hiding one behind a collapsed history row.
- Added a live SBE Version column and an SBE Family column to both the fleet and per-cluster update views, replacing a misleading OEM Version column.
- Updates that are actually ready to install now stand out with a distinct orange "READY TO INSTALL" badge, instead of sharing the same color as already-installed updates.
- Updates that require a minimum SBE version first now show a clear warning badge explaining the requirement.

### Reliability
- Fixed SBE Version showing as blank in cases where the value was already available elsewhere in the update data.
- Cleaned up the expandable update history into a proper table for easier scanning.

## v0.12.11 - 2026-09-17

### Highlights
- Added a "Force Poll Now" admin action to immediately refresh a cluster's background data during an outage or right after fixing connectivity, instead of waiting for the next scheduled poll.

### Reliability
- Fixed the fleet Update Status page showing "No snapshot yet" for clusters that had actually been checked but had nothing new to report.
- Fixed a case where a transient background polling failure could show stale or empty update data on the fleet Update Status page even though the per-cluster page was correct; the fleet page now prefers a live, direct read for this data.

## v0.12.10 - 2026-09-17

### Highlights
- Improved Admin cluster onboarding UX by replacing raw save exceptions with a clear duplicate-name message.
- Standardized duplicate cluster behavior so API and UI return consistent conflict outcomes.

### Reliability and Upgrade Safety
- Added startup schema compatibility guards for legacy `Clusters` columns (`AksApiEndpoint`, `AksApiToken`) in drifted customer databases.
- Prevented insert failures in upgraded environments where legacy AKS columns remain `NOT NULL` without defaults.

### Support and Operations
- Added explicit support runbook guidance for schema drift verification and remediation in IIS deployment documentation.

## v0.12.9 - 2026-07-14

### Highlights
- AKS workload operations were expanded with scale and rollback, plus inline per-row actions.
- A workload browse-and-select picker was added to reduce manual entry errors during AKS actions.
- AKS pages received performance and security-focused refinements for better responsiveness.
- Fleet-level AKS visibility and action flows were refined for more consistent cross-cluster operations.

### Platform and Access
- RBAC handling for AKS and related action surfaces was tightened to align view and operate behavior.
- GitOps and AKS action paths were improved for clearer operator control and safer execution.

### Internal and Operational
- Instruction and optimization guidance files were refreshed to match current implementation patterns.

## v0.12.8 - 2026-06-01

### Highlights
- Added AKS cross-cluster workload restart actions from a global operations page.
- Added WinAuth support for multiple HciAccess group SIDs.
- Added a WinAuth cross-domain role-assignment policy gate to reduce false 403 outcomes.
