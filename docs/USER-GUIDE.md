# Azure Local Management (ALM) — User Guide

> **Audience:** Cluster operators and administrators.  
> **App URL:** Set by your administrator during IIS setup - typically
> `https://azlmgmt.<your-domain>/`  
> **Authentication:** Microsoft Entra ID (Azure AD) single sign-on - no
> username/password prompt inside the app.

---

## Contents

1. [Signing In](#1-signing-in)
2. [Cluster Selection — Home Page](#2-cluster-selection--home-page)
3. [Navigation](#3-navigation)
4. [Status Indicators](#4-status-indicators)
5. [Virtual Machines](#5-virtual-machines)
   - [5a. VM Performance](#5a-vm-performance)
   - [5b. Virtual Switches](#5b-virtual-switches)
   - [5c. VM Storage Alignment](#5c-vm-storage-alignment)
6. [Cluster Nodes](#6-cluster-nodes)
7. [Cluster Roles](#7-cluster-roles)
8. [AKS on Azure Local](#8-aks-on-azure-local)
9. [Cluster Info](#9-cluster-info)
   - [9a. Health Settings](#9a-health-settings)
   - [9b. Security & Compliance](#9b-security--compliance)
10. [Storage](#10-storage)
11. [Storage QoS](#11-storage-qos)
    - [11a. Node Performance](#11a-node-performance)
12. [Network](#12-network)
13. [Events](#13-events)
14. [Remote Log Viewer](#14-remote-log-viewer)
    - [14a. Diagnostic Logs](#14a-diagnostic-logs)
15. [Solution Updates](#15-solution-updates)
16. [Azure Arc](#16-azure-arc)
17. [Arc Resource Bridge](#17-arc-resource-bridge)
18. [Custom Locations](#18-custom-locations)
    - [18a. Platform Topology](#18a-platform-topology)
19. [Agent Services](#19-agent-services)
20. [Admin — Clusters](#20-admin--clusters)
21. [Admin — Audit Log](#21-admin--audit-log)
22. [Admin — Settings](#22-admin--settings)
    - [22a. Admin — SIEM Integration](#22a-admin--siem-integration)
    - [22b. Admin - Direct Alerting (Splunk / Log Analytics)](#22b-admin--direct-alerting-splunk--log-analytics)
    - [22c. Admin — API Access](#22c-admin--api-access)
23. [Admin — Custom Roles (RBAC)](#23-admin--custom-roles-rbac)
24. [Access Levels](#24-access-levels)
25. [Frequently Asked Questions](#25-frequently-asked-questions)
26. [Windows Authentication Deployment](#26-windows-authentication-deployment)
27. [Admin - Diagnostics & Background Collector](#27-admin--diagnostics--background-collector)
28. [All Clusters — Dashboard](#28-all-clusters--dashboard)
    - [28a. VM Status](#28a-fleet-vm-status)
    - [28b. Update Status](#28b-fleet-update-status)
    - [28c. Update Schedules](#28c-update-schedules)
29. [Admin — Alerts](#29-admin--alerts)
30. [Reports](#30-reports)
31. [Reports](#30-reports)

---

## 1. Signing In

Navigate to the app URL in any modern browser. You will be redirected to the
**Microsoft Entra ID** sign-in page automatically. Use your normal domain or
Microsoft 365 credentials.

After sign-in you are returned to the app home page. No separate app password
is required.

**If access is denied:** Your account is not a member of a permitted Entra
security group. Contact your administrator to be added to the appropriate
group (see [Access Levels](#24-access-levels)).

**Sign out:** Click your name in the top-right corner and select **Sign out**,
or navigate directly to `/signout`.

**Your role badge:** After signing in, your assigned custom RBAC role name
(e.g. `VM Admin`) is displayed as a small badge next to your name in the top
bar. HciAdmin members see an `Admin` badge. In pass-through mode (no custom
roles configured) no badge is shown.

---

## 2. Cluster Selection — Home Page

The home page lists every cluster you have access to. Click any cluster card
to connect and begin managing it. The selected cluster name appears in the left
navigation bar for the rest of your session.

Use the **Filter clusters...** search box to narrow the list by cluster name
or address - useful when many clusters are registered.

If no clusters are listed, either no clusters are registered (an
Administrator must add them via [Admin -> Clusters](#20-admin--clusters)) or
your custom RBAC role does not include **View** access to any clusters -
contact your administrator to update your role's `Clusters` permissions.

---

## 3. Navigation

The left sidebar organises pages into collapsible groups. All groups are
expanded by default. Click any group header to collapse or expand it.

**Global links** (always visible at the top)

| Link | Page |
| --- | --- |
| All Clusters | Home page — cluster picker |
| &nbsp;&nbsp;↳ VM Status | All VMs across all clusters - snapshot data |
| &nbsp;&nbsp;↳ Update Status | Solution update state for all clusters |
| &nbsp;&nbsp;↳ Update Schedules | Manage scheduled update windows |

**Cluster section** (appears after you select a cluster)

Links are organised into named collapsible groups within the cluster section:

| Link | Group | Page |
| --- | --- | --- |
| Overview | — | VM count, role health, and Azure Arc status |
| Cluster Info | **Cluster** | Quorum, S2D, volumes, health faults |
| &nbsp;&nbsp;↳ Nodes | Cluster | Node health, CPU/memory, drain/resume |
| &nbsp;&nbsp;↳ Roles | Cluster | Resource groups - start, stop, move |
| &nbsp;&nbsp;↳ Events | Cluster | Windows cluster event log |
| &nbsp;&nbsp;↳ Node Performance | Cluster | Per-node CPU/memory/network charts |
| &nbsp;&nbsp;↳ Security & Compliance | Cluster | Security and WDAC status per node |
| &nbsp;&nbsp;↳ Health Settings | Cluster | Fault-detection thresholds |
| Storage | — | Disks, cluster volumes, storage QoS |
| Network | — | Adapters, ATC, networks, SMB, logical |
| Virtual Machines | **Workloads** | VM list - start, stop, migrate, console |
| AKS | Workloads | AKS on Azure Local - ARM overview |
| Alerts | **Monitoring** *(HciAdmin only)* | Alert rules and history |
| Maintenance | Monitoring *(HciAdmin only)* | Schedule maintenance windows |
| Remote Logs | **Tools** | Browse and read log files |
| Agent Services | Tools | HCI agent service status |
| Diagnostic Logs | Tools | Submit cluster logs to Support |
| Solution Updates | **Platform** | Available updates and run history |
| Azure Arc | Platform | Arc registration, machines, extensions |
| Arc Resource Bridge | Platform | Arc appliance health and sites |
| Custom Locations | Platform | Azure Arc custom locations |
| Platform Topology | Platform | ARM topology view of Arc resources |

**Sub-navigation strips**

Several page groups share a tab strip below the page heading, so you can
switch between related pages without going back to the sidebar:

- **Virtual Machines group:** Virtual Machines, VM Performance, Virtual Switches
- **Cluster group:** Cluster Info, Nodes, Roles, Events, Node Performance
- **Storage group:** Disks, Cluster Volumes, Performance
- **Network group:** Adapters, ATC Intents, Cluster Networks, SMB Networks,
    Logical Networks
- **Azure Arc group:** Registration, Arc Machines, Arc Extensions, Cluster
    Extensions

Arc Resource Bridge, Custom Locations, and Platform Topology are dedicated
sidebar entries in the **Platform** group, not tabs.

**Admin section** (HciAdmin group only)

| Link | Page |
| --- | --- |
| Clusters | Add / edit / delete registered clusters |
| Settings | Encrypted application settings |
| Audit Log | Complete history of operator actions |
| Custom Roles | Fine-grained RBAC role management |
| Debug | PS/WinRM log, collector health, perf diagnostics |

**Monitoring section** (HciAdmin group only — appears before Reports)

| Link | Page |
| --- | --- |
| 🔔 Alerts | Alert history - fired, sent, suppressed |
| 🛠️ Maintenance | Schedule maintenance windows |

**Reports section** (any authenticated user with Reports access)

- **📊 Activity:** Unified audit activity report. Filter by cluster, resource
  type, action, outcome, and date range. Covers VM, Node, Role, and Cluster
  events. Export to CSV.
- **❤️ Health Faults:** Historical record of health faults across all
  clusters
- **🕒 Snapshot Freshness:** Background-collector freshness. Shows how
  recently each data type was collected

**Custom role nav visibility**

If your account is subject to [Custom Roles (RBAC)](#23-admin--custom-roles-rbac),
RBAC controls access at two levels:

1. **Cluster visibility** - which clusters appear in the home page picker
   and in the left navigation bar. Controlled by your role's `Clusters`
   permission. If a cluster does not appear in your picker, your role's
   `Clusters` pattern does not match it.
2. **Within a cluster** - which resource type links (VMs, Nodes, Storage,
   etc.) are shown. Controlled by the corresponding resource type permission
   on your role.

Collapsible group headers (*Cluster*, *Workloads*, *Tools*, *Platform*) are
hidden when all links within them are hidden.

If you navigate directly to a URL for a cluster or page you cannot access,
you will see an access-denied message rather than data.

The **Overview** page respects the same rules: summary cards for Virtual
Machines, Cluster Roles, and Azure Arc status are only shown if your role
includes View access to those resource types. Items within each card are
additionally filtered by any name patterns in your role (e.g. `PROD-*`).

The **Cluster Health** card also includes an **Insights** row that shows:

- effective status (`Bound`, `Pending`, `Unavailable`, or `Disabled`)
- workspace/error details
- explicit read path summary (`Source: Insights` or `Source: WinRM fallback`)

> In pass-through mode (no custom role assignments configured), the full
> navigation is always shown and all clusters are visible.

---

## 4. Status Indicators

All pages use coloured dots to indicate health or state at a glance.

| Colour | Meaning |
| --- | --- |
| 🟢 Green | Running / Healthy / Up / Succeeded / Connected |
| 🟠 Orange | Paused / Warning / InProgress / Pending / Degraded |
| 🔴 Red | Off / Failed / Critical / Disconnected |
| ⚫ Grey | Unknown / Other |

Hover over any dot to see the full status text as a tooltip.

---

## 5. Virtual Machines

**Route:** `/clusters/{name}/vms`  
**Access required:** HciAccess (actions depend on your custom RBAC role)

> The **Virtual Machines · VM Performance · Virtual Switches** tab strip at the
> top lets you switch between all three pages without returning to the sidebar.

> **Custom role filtering:** If your role includes a name pattern (e.g.
> `PROD-*`), only matching VMs are shown. VMs outside the pattern are hidden.
> If your role does not include View access to VMs at all, this page shows an
> access-denied message and the sidebar link is hidden.

Displays all VMs across every node in the cluster.

### Columns

| Column | Description |
| --- | --- |
| Name | VM name — click the row to expand network adapter details |
| State | Running / Off / Paused / Saved (with status dot) |
| CPU % | Current processor utilisation |
| Memory | Assigned / demand in MB or GB |
| Uptime | Time since last power-on |
| Host | The cluster node the VM is currently running on |
| Actions | Context-sensitive operation buttons |

### Viewing Network Adapters (inline flyout)

Click any VM row to expand an inline panel showing all virtual network adapters
for that VM:

- **Adapter name**, connection status (dot + text)
- **MAC address**, virtual switch, VLAN mode/ID
- **IP addresses** (IPv4 summary)

Click the row again to collapse. Adapter data is fetched on first expand and
cached for the duration of the page session.

### VM Actions

Action buttons appear based on the VM's current state and your permissions:

| Button | Available when | Effect |
| --- | --- | --- |
| ▶ Start | VM is Off or Saved | Powers on the VM |
| ↺ Restart | VM is Running or Paused | Sends a restart command |
| ⏸ Suspend | VM is Running | Saves VM state (pauses without power-off) |
| ⏹ Stop | VM is Running, Paused, or Saved | Graceful shutdown |
| ⇒ Live Migrate | VM is Running, cluster has >1 node | Opens node picker |

After an action the page automatically polls the cluster for 15 seconds
(every 3 seconds) to pick up state transitions - you do not need to refresh.

### Live Migration

Click **⇒ Live Migrate** on a running VM. A modal dialog lists all other
nodes. Select the target node and click **Migrate**. The VM moves online with
no guest disruption.

> Actions that fail will show a red error banner above the table. Check the
> [Audit Log](#21-admin--audit-log) for detail.

### Connect Shortcuts

> **Note:** All actions are recorded in the [Audit Log](#21-admin--audit-log)
> with the acting user, outcome, and duration.

Click any VM row to expand it, then scroll to the **Connect** section at the
bottom of the flyout:

| Button | What it does |
| --- | --- |
| **RDP to VM** | Downloads a pre-filled `.rdp` file for `mstsc.exe`. Windows auto-opens it - click **Connect** in the RDP dialog. The target is the guest **FQDN** reported by Hyper-V data exchange (VM must be running with the *Data Exchange* integration service). If unavailable it falls back to the guest/VM name plus the cluster DNS suffix, then the guest IPv4 address, then the VM name. The tooltip and hint under the buttons show the exact address and where it came from. |
| **VM Console (RDP)** | Downloads an `.rdp` file that opens the VM **console** (like VMConnect) through the Hyper-V host's FQDN on TCP 2179. No Hyper-V tools are needed on your PC. Requires port 2179 reachable on the host and Hyper-V administrator rights; shown once the VM details have loaded. Sign in with your Hyper-V host credentials. Send Ctrl+Alt+Delete to the VM with **Ctrl+Alt+End**. |
| **VMConnect** | Downloads a `.ps1` script. Run it in PowerShell to open the Hyper-V VM console (requires Hyper-V management tools and `vmconnect.exe`). It now uses the host FQDN, so it no longer depends on resolving the short node name. |

**DNS suffix:** the suffix appended to bare VM and node names is taken from the cluster's
**DNS Suffix** field (Admin > Clusters). When blank, the suffix of the cluster **Address** is used
(none when the address is an IP).

> **Why a script for VMConnect?** Browsers can auto-open `.rdp` files
> because Windows has a built-in file association for them. `vmconnect.exe`
> has no equivalent, so Windows cannot launch it directly from a browser
> download. **VM Console (RDP)** is the one-click alternative.

### Boot from network or ISO (redeploy a VM)

For **Generation 2** VMs, the expanded VM row has **Boot from network** and **Boot from ISO**
buttons (shown to users with VM *Configure* permission). They set the VM's first UEFI boot device,
for example to PXE-boot or reinstall a VM.

- The change can be made while the VM is **running**; the new boot device is used the next time the VM
  boots. For a running VM the dialog's *After applying* choice is *Do nothing* (takes effect at the next
  restart), *Restart the VM now* (graceful, via the guest) or *Force restart now* (hard power-cycle,
  unsaved work is lost). For a VM that is off, tick *Start the VM afterwards*.
- **Boot from network** makes the chosen network adapter the first boot device.
- **Boot from ISO** mounts an ISO in the VM's DVD drive (one is added if missing) and makes it the first
  boot device. The ISO path is a path **on the Hyper-V host running the VM**, not on your PC, and must be
  a **local** path (for example a Cluster Shared Volume such as `C:\ClusterStorage\Volume1\ISO\x.iso`, or
  `D:\LocalApp\ISO\x.iso`). UNC/SMB paths are not allowed. Use a CSV folder for clustered VMs so every
  node can read the ISO. The dialog lists the `.iso` files found directly in the allowed folders and also
  accepts a path typed under them.
- An administrator sets the allowed folders in **Admin > Settings > General > Cluster Management >
  VM ISO Library Folders** (semicolon-separated, e.g. `C:\ClusterStorage\Volume1\ISO;D:\LocalApp\ISO`).
  Only `.iso` files inside those folders can be mounted. Leave blank to disable Boot from ISO.
- The boot order is **not** reverted automatically; UEFI manages boot entries after the guest installs.
  Use *Eject* in the Boot from ISO dialog to remove the media afterwards.
- Windows installer ISOs show *Press any key to boot from DVD* on the console. Linux ISOs may need the
  matching Secure Boot template. Generation 1 VMs are not supported.
- Audit actions: `BootFromNetwork`, `BootFromIso`, `EjectIso`, `SetBootOrder`. The REST equivalents are
  `GET /api/v1/ops/clusters/{name}/vms/{vmName}/boot` and
  `POST .../vms/{vmName}/boot/network|iso|order|eject` (see the API guide).

**Boot order:** the **Boot order** button lists the VM's UEFI boot entries (for example *Windows Boot
Manager*, *Network Adapter*, *SCSI Disk*) in the order they boot. Use the arrows (or *move to top*) to
reorder, for instance to put **Windows Boot Manager** first again after a PXE or ISO install, then
**Apply**. This works on a running VM too (use *After applying* to restart it now, or leave it to take
effect at the next restart). If the order
was changed by someone else between loading and applying, the change is refused and you reload.

---

## 5a. VM Performance

**Route:** `/clusters/{name}/vms/perf`  
**Access required:** HciAccess

> Part of the **Virtual Machines, VM Performance, Virtual Switches** tab group.

Displays performance charts per virtual machine gathered directly from the
Hyper-V host. Select a VM from the table on the left to view its charts on the
right.

| Chart | Description |
| --- | --- |
| CPU % | Processor utilisation over time |
| Memory MB | Assigned memory and demand |
| Disk IOPS | Read and write operations per second |
| Network throughput | Bytes in/out per second across all virtual adapters |

---

## 5b. Virtual Switches

**Route:** `/clusters/{name}/virtual-switches`  
**Access required:** HciAccess

> Part of the **Virtual Machines, VM Performance, Virtual Switches** tab group.

Lists all Hyper-V virtual switches across every node in the cluster.

### Columns

| Column | Description |
| --- | --- |
| Name | Virtual switch name |
| Type | External / Internal / Private |
| Node | The cluster node that hosts this switch |
| SET | Whether Switch Embedded Teaming is enabled (blue badge when yes) |
| Management OS | Whether the host management OS shares this switch (Yes / No) |
| Adapters | Physical network adapters the switch is bound to |
| Notes | Additional switch notes or description |

> Use this page to verify switch names and teaming configuration before
> troubleshooting VM network issues.

---

## 5c. VM Storage Alignment

**Route:** `/clusters/{name}/vm-storage-alignment`  
**Access required:** HciAccess

> Part of the same tab group as Virtual Machines, VM Performance, Virtual
> Switches, and VM Checkpoints.

Analyzes VM compute placement against Cluster Shared Volume (CSV) ownership to
identify VMs that could benefit from running on the same node that owns their
storage.

Like VM Checkpoints, this data is **not loaded automatically**. Click
**Fetch Data** to run the analysis - it combines VM inventory, CSV ownership,
node capacity, and Windows Failover Cluster Manager (WFCM) preferred owner
data, so it can take longer than other VM tabs on large clusters.

### Understanding the Alignment column

In a healthy Storage Spaces Direct cluster, misalignment between a VM and its
storage is usually **low-impact** - Direct I/O lets any node read/write
straight to the disks holding the data over the storage network, regardless of
which node "owns" the CSV. Misalignment only becomes a likely real performance
concern when the CSV has fallen into **Redirected** mode, which forces all I/O
for that volume through the owner node.

| Status | Meaning |
| --- | --- |
| Aligned | VM is running on the same node that owns its primary CSV |
| Misaligned (Low Impact) | Different node, but the CSV is Online (Direct I/O) - overhead is usually minimal |
| Misaligned (High Impact) | Different node, and the CSV is in Redirected mode - a real performance penalty is likely |
| Unknown | The VM's disk could not be attributed to a tracked CSV |

### Columns

| Column | Description |
| --- | --- |
| VM | VM name — click to jump to it on the Virtual Machines tab |
| VM Owner | Node currently running the VM |
| Primary CSV | The Cluster Shared Volume hosting the VM's first virtual disk |
| CSV Owner | Node that currently owns that CSV |
| Alignment | See table above |
| Capacity Check | Whether the CSV owner node has enough CPU/memory headroom |
| Preferred Owners | Any WFCM Preferred Owners, or "None" |
| Notes | Plain-language explanation of the status |

> Only the VM's first virtual disk is used for CSV attribution. VMs with disks
> spread across multiple CSVs are not specially flagged.

---

## 6. Cluster Nodes

**Route:** `/clusters/{name}/nodes`  
**Access required:** HciAccess (actions depend on your custom RBAC role)

> The **Cluster Info, Nodes, Roles, Events, Node Performance** tab strip at the
> top lets you move between all cluster sub-pages without returning to the
> sidebar.

> **Custom role filtering:** Name patterns apply to node names. If your role
> does not include View access to Nodes, this page shows an access-denied
> message and the sidebar link is hidden.

Shows live statistics for every node: CPU %, memory usage, uptime, OS version,
and combined State/DrainStatus.

### Node Actions

| Action | Description |
| --- | --- |
| Pause (drain) | Moves roles and VMs off the node before pausing. Use before maintenance. |
| Pause (no drain) | Pauses immediately without migrating workloads. Quicker but disrupts running VMs. |
| Resume | Brings the node back online and allows workloads to return. |
| Failback | Moves workloads back to this node after a drain. |

> Never pause more than one node at a time in a two-node cluster - the cluster
> will lose quorum.

### Connect (RDP)

The **Connect** column shows an **RDP** button for each node. Clicking it
downloads a pre-filled `.rdp` file that opens a Remote Desktop connection to
the node (node short name plus the cluster DNS suffix). Windows auto-launches `mstsc.exe` on download - click **Connect** in
the RDP prompt.

### Process Insights (opt-in)

Expanding a node row shows a **Top Processes** section with the top 10
CPU-consuming and top 10 memory-consuming processes on that host (process
name, PID, CPU %, Private Bytes, Working Set).

This is **disabled by default** and must be enabled per cluster in **Admin ->
Clusters -> Enabled Features (opt-in) -> Process Insights**. It is opt-in
because process data is collected via a low-overhead WMI performance counter
(`Win32_PerfFormattedData_PerfProc_Process` - the same mechanism Task
Manager/Perfmon use) on every node; no PowerShell process is spawned and no
additional load is placed on hosts that have not opted in.

**Collection frequency:** every ~20 minutes by default (Slow tier - shared
with other low-churn background collector types). If a cluster shows
"Process Insights not enabled for this cluster", enable the feature and wait
for the next poll cycle for data to appear.

---

## 7. Cluster Roles

**Route:** `/clusters/{name}/roles`  
**Access required:** HciAccess (actions available depend on your custom RBAC role permissions)

> The **Cluster Info, Nodes, Roles, Events, Node Performance** tab strip at
> the top lets you move between all cluster sub-pages without returning to the
> sidebar.

> **Custom role filtering:** Name patterns apply to role/group names. If your role does not include View access to Roles, this page shows an access-denied message and the sidebar link is hidden.

Lists all cluster resource groups (roles): VMs, file servers, generic services, etc.

### Columns

| Column | Description |
| --- | --- |
| Name | Role/group name |
| State | Online / Offline / Partially Online / Failed (with dot) |
| Owner Node | The node currently hosting this role |
| Resource Type | Type of cluster group |
| Actions | Start / Stop / Move buttons |

### Moving a Role (Failover)

Click **Move** to relocate a running role to another node. A dropdown showing available nodes appears inline. Select the target and confirm. This is equivalent to a manual failover.

---

## 8. AKS on Azure Local

**Route:** `/clusters/{name}/aks`  
**Access required:** HciAccess  
**ARM required:** Yes — data is sourced from Azure Resource Manager

> **Custom role filtering:** If your role does not include View access to AKS, this page shows an access-denied message and the sidebar link is hidden.

Shows AKS (Azure Kubernetes Service) clusters deployed on this Azure Local cluster. Data is read from Azure Resource Manager (`microsoft.kubernetes/connectedClusters` + `Microsoft.HybridContainerService/provisionedClusterInstances`). If no AKS clusters are deployed, the page shows an informational message.

### Per-cluster information

Each AKS cluster is displayed as an expandable card showing:

| Field | Description |
| --- | --- |
| Provisioning State | Current ARM provisioning state (dot + text) |
| Arc Connectivity | Whether the AKS cluster is connected to Azure Arc |
| Kubernetes Version | Kubernetes release version running in the cluster |
| Latest Available | Highest non-preview version available to upgrade to (from upgrade profile) |
| Arc Agent Version | Version of the Arc connectivity agent |
| Last Heartbeat | Most recent connectivity timestamp with Azure |
| Region | Azure region the cluster is registered to |
| Total Nodes | Sum of all nodes across all node pools |
| Azure Monitor | Whether the Azure Monitor extension is installed |
| RBAC | Whether Azure RBAC is enabled on the cluster |
| OIDC Issuer | OIDC issuer URL (if enabled) |

The **🔗 Portal** link opens the AKS cluster resource in the Azure Portal.

### Extensions

Lists Kubernetes extensions installed on the cluster (from
`Microsoft.KubernetesConfiguration/extensions`). Each row shows the extension
name, type, version, auto-upgrade state, and provisioning state.

### Node Pools

A table listing all node pools:

| Column | Description |
| --- | --- |
| Pool Name | Node pool identifier |
| Nodes | Number of nodes in the pool |
| VM Size | Virtual machine size used for the pool |
| OS | Operating system type |
| State | Provisioning state (dot + text) |

### Kubernetes live data

Namespace and pod data is **not available** via ARM for `ProvisionedCluster`
kind on Azure Local.
All ARM resource paths (`/proxy/api/v1/namespaces`, `/namespaces`) return
`ResourceTypeRegistrationNotFound` for this cluster type.
The AKS page shows ARM-sourced data only: cluster state, node pools,
network/security config, upgrade availability, and installed extensions.

---

## 9. Cluster Info

**Route:** `/clusters/{name}/info`  
**Access required:** HciAccess

> The **Cluster Info, Nodes, Roles, Events, Node Performance** tab strip at
> the top lets you move between all cluster sub-pages without returning to the
> sidebar.

> If your custom role does not include View access to this resource type, this
> page shows an access-denied message and the sidebar link is hidden.

A summary page showing:

- **Quorum** — current quorum type, witness type, and voting status
- **Nodes** — count of Up/Down nodes
- **S2D (Storage Spaces Direct)** — storage health state
- **Health Faults** - active health faults reported by the cluster, with fault
    source, description, and affected object. Quorum witness issues are also
    surfaced here when storage fault providers return no rows.

---

## 9a. Health Settings

**Route:** `/clusters/{name}/health-settings`  
**Access required:** HciAccess (view) · Storage Configure permission
(edit settings)

A sub-link inside the **Cluster** collapsible group in the sidebar. Use it to
view and adjust the thresholds that control when the Health Service raises
faults.

> **Caution:** The default values are appropriate for most environments.
> Incorrect thresholds can suppress real problems or generate false alarms.
> Changes take effect only after restarting the **SDDC Management** cluster
> role - the page will prompt you to restart after saving.

### Configurable thresholds

| Setting | Default | Description |
| --- | --- | --- |
| Volume Warning threshold | 80% | Raises a Warning when volume is this full |
| Volume Critical threshold | 90% | Raises a Critical when volume is this full |
| Storage fault counts | varies | Per-type storage degradation thresholds |
| Memory counters | varies | Per-node memory pressure fault thresholds |

Users without the `Configure` operation on the `Storage` resource type see the
current values in read-only mode with no save buttons.

### Warnings about unsafe values

As you type, the page compares the volume and memory values with the defaults
and lists what they mean, including any volume that would immediately raise a
Warning or Critical fault. Values far from the defaults (for example a Critical
threshold of 2% against the 90% default) are shown as **Not recommended**, and
the save button changes to **Confirm - save anyway**; nothing is saved until you
click it a second time. Saves are recorded in the audit log, noting when the
warning was acknowledged.

The same settings are available to AI agents through the API and MCP
(`get_health_service_settings`, `evaluate_health_service_thresholds`,
`set_health_service_thresholds`). Agents cannot apply extreme values at all and
must be told by you to acknowledge risky ones; see `docs/API.md`.

---

## 9b. Security & Compliance

**Route:** `/clusters/{name}/security`  
**Access required:** HciAccess  
**ARM required:** Optional - ARM supplemental data enhances the view but is not
required

A sub-link inside the **Cluster** collapsible group in the sidebar. Shows the
status of security features across all cluster nodes.

> **Azure Local 24H2+ only:** The `Get-AzsSecurity` cmdlet used to populate
> this page requires Azure Local builds from November 2024 onwards. On older
> clusters the page shows an informational notice and returns no data.

### Security Features

A matrix showing the enabled/disabled state of key security features per node:

| Feature | Description |
| --- | --- |
| Secure Boot | UEFI Secure Boot state |
| HVCI (Memory Integrity) | Hypervisor-protected code integrity |
| BitLocker OS | OS drive encryption status |
| BitLocker Data | Cluster data volume encryption status |
| Credential Guard | Windows Credential Guard |
| DRTM | Dynamic Root of Trust for Measurement |
| Side Channel Mitigation | Spectre/Meltdown mitigation state |
| SMB Signing | Server Message Block signing enforcement |
| SMB Encryption | SMB network encryption |
| WDAC | Windows Defender Application Control policy status |

Colour coding: green = enabled/compliant, orange = partial or degraded, red =
disabled/non-compliant.

---

## 10. Storage

**Route:** `/clusters/{name}/storage`  
**Access required:** HciAccess

Three sections are shown on the page. Use the **Disks, Cluster Volumes,
Performance** tab strip at the top to switch between the physical disk view,
the cluster volumes view, and the storage performance (QoS) view.

### Storage Pools

| Column | Description |
| --- | --- |
| Name | Pool name |
| Health | Healthy / Warning / Unhealthy / Critical (with dot) |
| Operational Status | Operational / Degraded etc. |
| Total Size | Total raw capacity |
| Allocated Size | Space currently allocated to virtual disks |
| Usage | Percentage of pool allocated |

### Virtual Disks

| Column | Description |
| --- | --- |
| Name | Virtual disk name |
| Health | Health status (dot) |
| Provisioning | Thin / Fixed |
| Size | Logical size |
| Used | Space consumed |
| Resiliency | Mirror / Parity etc. |

### Physical Disks

| Column | Description |
| --- | --- |
| Friendly Name | Disk model or label |
| Serial Number | Manufacturer serial |
| Health | Health status (dot) |
| Usage | Auto-Select / Hot Spare / Journal / Retired etc. |
| Size | Raw capacity |
| Bus Type | SAS / SATA / NVMe etc. |
| Media Type | SSD / HDD |

---

## 11. Storage QoS

**Route:** `/clusters/{name}/cluster-performance`  
**Access required:** HciAccess

Accessible via the **Performance** tab in the **Storage** tab strip (Disks,
Cluster Volumes, Performance).

Displays Storage QoS volumes with current performance metrics. Each row shows:

- **Volume name** (derived from the VHD file path)
- **Min/Max IOPS** policy values
- **Current IOPS** and **current throughput (MB/s)**
- **Latency (ms)**

Use this page to identify volumes that are hitting their IOPS limit or high
latency.

---

## 11a. Node Performance

**Route:** `/clusters/{name}/node-performance`  
**Access required:** HciAccess

Accessible via:

- The **Node Performance** sub-link inside the **Cluster** collapsible group
    in the sidebar
- The **Node Performance** tab in the **Cluster Info, Nodes, Roles, Events,
    Node Performance** tab strip

Shows per-node performance metrics sourced from `Get-ClusterPerf`, with a
timeframe selector for the most recent sample or averaged historical data.

### Timeframe selector

| Option | Approximate load time | Description |
| --- | --- | --- |
| Most Recent | Instant | Latest sample - only a few seconds of history |
| Last Hour | ~1–2 min | Averaged samples over the last 60 minutes |
| Last Day | ~1–2 min | Averaged samples over the last 24 hours |
| Last Week | ~2–3 min | Averaged samples over the last 7 days |
| Last Month | ~2–3 min | Averaged samples over the last 30 days |

Click **Load Performance** to fetch data for the selected timeframe. Data is
not loaded automatically on page open.

> **Historical timeframes:** An amber warning is shown when a timeframe other
> than *Most Recent* is selected, indicating the query may take a few minutes
> to complete.

### Metrics shown per node

| Metric | Description |
| --- | --- |
| CPU % | Processor utilisation |
| Memory Used (GB) | Physical memory in use |
| Memory Total (GB) | Total installed physical memory |
| Network In (Kbps) | Inbound network throughput |
| Network Out (Kbps) | Outbound network throughput |

---

## 12. Network

**Route:** `/clusters/{name}/network`  
**Access required:** HciAccess

The Network section spans five pages, switchable via the **Adapters, ATC
Intents, Cluster Networks, SMB Networks, Logical Networks** tab strip shown at
the top of each page.

### Network Adapters (`/network`)

Physical adapters on each node, showing status, speed, MAC address, IP
address, and RDMA state.

The **Host** column shows which node the adapter belongs to. Adapters are
sorted by node, then by name.

### Network ATC Intents (`/network/intents`)

Azure Network Adapter (ATC) intents define which adapters are used for each
traffic type (Management, Compute, Storage).

Click any intent row to **expand** a detail panel showing:

- Override settings: adapter overrides, cluster overrides, storage overrides
- VLAN configuration
- Adapter members
- Provisioning / health status

The dot colour reflects the intent's current provisioning health.

### Cluster Networks (`/network/cluster-networks`)

Lists the internal cluster network segments with their role (Cluster-only,
Client + Cluster, Client-only) and state.

### SMB Networks (`/network/smb`)

Per-node expandable cards showing RDMA, Jumbo Frames, Flow Control, QoS, PFC,
policies, traffic classes, and SMB bandwidth limits. Use this page to verify
storage network health across all nodes.

### Logical Networks (`/network/logical-networks`)

**ARM required:** Yes

Lists Azure Local logical networks (`Microsoft.AzureStackHCI/logicalNetworks`)
sourced from Azure Resource Manager. Logical networks are used by Arc VMs to
connect to the physical underlay network.

Each logical network is displayed as a card showing provisioning state, the
Hyper-V virtual switch backing the network, and region. A **Subnets** table
shows the per-subnet configuration:

| Column | Description |
| --- | --- |
| Name | Subnet identifier |
| Address Prefix | CIDR notation (e.g. `192.168.1.0/24`) |
| VLAN | VLAN ID |
| DNS Servers | Configured DNS server addresses |
| IP Pool Start | Start of the IP allocation range |
| IP Pool End | End of the IP allocation range |

If ARM is not configured, the tab shows a message indicating ARM credentials
are required in [Admin -> Settings](#22-admin--settings).

---

## 13. Events

**Route:** `/clusters/{name}/events`  
**Access required:** HciAccess

> The **Cluster Info · Nodes · Roles · Events · Node Performance** tab strip at the top lets you move between all cluster sub-pages without returning to the sidebar.

Shows the cluster event log - by default the 200 most recent entries. Each
entry shows:

| Column | Description |
| --- | --- |
| Time | Event timestamp |
| Level | Critical / Error / Warning / Information |
| Source | Event log source (e.g. `Microsoft-Windows-FailoverClustering`) |
| Event ID | Numeric event identifier |
| Message | Truncated event message (hover to read full text) |
| Node | The cluster node that generated the event |

### Filtering

Use the **Level** checkboxes in the toolbar to show/hide specific severity
levels. The count updates live.

### Export

Click **Export CSV** to download the currently visible events as a CSV file.

---

## 14. Remote Log Viewer

**Route:** `/clusters/{name}/logs`  
**Access required:** HciAccess

Allows browsing and reading log files directly from cluster nodes without
needing RDP or PowerShell access.

### How to use

1. **Select a node** from the dropdown on the left sidebar.
2. The default log directory (`C:\ProgramData\...`) is listed. Type a
    different path in the text box and click **Browse** to navigate to it.
3. Click any file in the list to read its contents on the right.
4. Use the **Tail** selector to limit output to the last N lines
    (100 / 500 / 1000 / All).
5. Click **Reload** to refresh the file content (useful for live log tailing).

The file list shows each file's size and last modified time to help identify
the most recent logs.

---

## 14a. Diagnostic Logs

**Route:** `/clusters/{name}/diagnostics`  
**Access required:** HciAccess

Accessible via **Diagnostic Logs** under the **Tools** group in the sidebar.

Submits cluster diagnostic logs to Microsoft Support using the
`Send-DiagnosticData` cmdlet, which runs directly on the cluster over WinRM.
No log data passes through this portal - the portal acts only as a remote
trigger.

### How to use

1. Set the **log window** - specify a start and end date/time for the
    collection window. The maximum range is 24 hours. The default covers the
    last 24 hours.
2. Click **Send Diagnostic Logs**.
3. Wait for the command to complete - this may take several minutes while logs
    are collected and uploaded.
4. A **Correlation ID** is returned. Provide this ID to Microsoft Support when
    opening or updating a case - it lets the engineering team locate your
    uploaded data.

> If the cluster is unreachable over WinRM the command will fail with a
> connection error. Check the cluster connection from [Admin ->
> Diagnostics](#27-admin--diagnostics--background-collector) if needed.

---

## 15. Solution Updates

**Route:** `/clusters/{name}/updates`  
**Access required:** HciAccess (start update requires the Updates / Start
custom RBAC permission)

### Available Updates

Lists solution updates available for the cluster. Each row shows:

| Column | Description |
| --- | --- |
| Display Name | Update package name |
| Version | Package version string |
| State | Ready / Downloading / Installing etc. (with dot) |
| Publisher | Source publisher |
| Release Notes | Link to external documentation (if available) |

Click a row to expand the **detail panel** showing the full description,
category, prerequisites, and package ID.

Click **▶ Start Update** to begin installation. You will be prompted to
confirm before proceeding.

> Starting an update requires the Updates / Start custom RBAC permission and
> is recorded in the audit log.

The result includes a correlation ID that can be matched with **Admin > Perf
Debug** and
the audit log:

| Outcome | Meaning | Operator action |
| --- | --- | --- |
| Accepted | A follow-up read proved a new run or state change | Monitor the update state |
| Rejected | The cluster rejected the request or the update was ambiguous | Fix the issue before retrying |
| Indeterminate | Transport ended without a definitive response | Do not click Start again; check runs and correlation ID first |

The application never automatically retries an indeterminate update start. This
prevents
a transport interruption from causing a duplicate mutation.

### Update Readiness summary

The page surfaces a compact readiness summary above the update list. It reads the
same health-check data used for the pre-update validation and reports one of three
states:

- **Ready** — no blocker-level checks failed.
- **Ready with warnings** — warnings are present but the cluster is still eligible
  to continue with the update.
- **Blocked** — critical health or remediation items must be fixed before update
  start is appropriate.

This summary is designed to be a fast decision aid for operators: it makes the
update gate obvious without forcing a full read of every low-level check result.

### Update Runs

The lower section lists previous update run history with start time, duration,
state, and result summary.

Click **📋 View Progress** on any run to open the **Live Monitor** page.

### Live Update Monitor

**Route:** `/clusters/{name}/updates/monitor/{planId}`

Streams live output from the update action plan as it executes. Each line is
appended in real time. The stream ends when the plan completes (success or
failure). The output is scrollable and colour-coded (errors appear in red).

---

## 16. Azure Arc

The Azure Arc section spans four pages, switchable via the **Registration, Arc
Machines, Arc Extensions, Cluster Extensions** tab strip shown at the top of
each page. Click **Azure Arc** in the sidebar to land on Registration; use the
tabs to move between the sub-pages.

**Arc Resource Bridge** and **Custom Locations** are separate dedicated pages
accessible via the indented sub-links below Azure Arc in the sidebar - see
[Arc Resource Bridge](#17-arc-resource-bridge) and [Custom Locations](#18-custom-locations).

### Arc Registration (`/arc`)

**Access required:** HciAccess + Azure sign-in for ARM data

Shows the cluster's Azure Arc registration status:

| Field | Description |
| --- | --- |
| Connection State | Connected / Disconnected / Expired |
| Region | Azure region the cluster is registered to |
| Resource Group | Azure resource group |
| Subscription | Azure subscription name/ID |
| Last Sync | When the cluster last synced with Azure |
| Billing Model | Trial / PayAsYouGo / GovernmentTrial etc. |

The **Azure Portal** link opens the cluster resource directly in the Azure
Portal.

If ARM data isn't loading, the page indicates whether Azure sign-in is
required. Click **Load Azure Data** to trigger the sign-in flow (OBO mode) or
check Settings if SPN mode is configured.

### Arc Machines (`/arc-machines`)

Lists all machines registered as `Microsoft.HybridCompute/machines` in the
Azure resource group. Shows:

- Machine name, OS type, OS version
- Agent version, provisioning state, connectivity status
- Location, last status change

### Arc Extensions (`/arc-extensions`)

**Access required:** HciAccess (Arc extension upgrade requires the appropriate custom RBAC permission)

Shows extensions installed on each Arc-enabled machine (e.g. AzureMonitorWindowsAgent, MDE). Columns include:

- Machine name, extension name
- Publisher, type
- Installed version
- **Available** — version reported by ARM as available for upgrade, with an orange indicator when it differs from the installed version. Shows `—` when ARM does not report a newer version (auto-upgrade extensions are managed by the platform and typically show `—` here).
- Provisioning state (dot + label, e.g. `Succeeded`, `Updating`)
- **Health** — shows an error label (with tooltip containing the ARM message) only when ARM reports a problem. Normal/healthy extensions show `—`.
- **Upgrade Mode** — **Auto** (platform-managed) or **Manual** (highlighted in orange; must be upgraded explicitly)

#### Upgrading extensions

1. Tick one or more rows (or use the header checkbox to select all).
2. Click **⇡ Upgrade Selected (N)** in the toolbar.
3. Extensions on the same machine are batched into a single ARM call. ARM responds with `202 Accepted` immediately — the actual rollout takes several minutes per machine.
4. Refresh the page after a few minutes to see updated provisioning states.

> **Auto-upgrade extensions** are upgraded automatically by the platform whenever a new version is available. Manual-upgrade extensions stay at their installed version indefinitely unless you trigger an upgrade here.

#### Required ARM permissions (Arc machine extensions)

The SPN (or OBO user) must have **one** of the following assigned on the resource group or subscription:

| Role | Notes |
| --- | --- |
| **Azure Connected Machine Resource Manager** | Purpose-built for Arc machine operations. Recommended for least-privilege SPNs. |
| **Contributor** | Broader write access — acceptable if granularity is not required. |

The specific ARM action required is:

```
Microsoft.HybridCompute/machines/upgradeExtensions/action
```

Reader alone is **not** sufficient for upgrades. It only permits the GET calls
used to list extensions.

If an upgrade fails with `AuthorizationFailed`, the red banner includes the
exact ARM error code and the denied action.

### Cluster Extensions (`/cluster-extensions`)

**Access required:** HciAccess (cluster extension upgrade requires the
appropriate custom RBAC permission)

Shows extensions installed at the cluster level via
`Microsoft.AzureStackHCI/clusters/arcSettings/extensions`. This covers
cluster-wide Arc extensions like billing, monitoring, and diagnostics.

Columns include name, publisher, extension type, version, aggregate state,
upgrade mode, and per-node state summary.

#### Upgrading cluster extensions

1. Tick one or more extension rows.
2. Click **⇡ Upgrade Selected (N)**.
3. Each selected extension triggers one ARM POST call. ARM responds with
    `202 Accepted`; rollout is asynchronous and may take several minutes per
    node.
4. Refresh after a few minutes to see updated aggregate state.

#### Required ARM permissions (cluster extensions)

| Role | Notes |
| --- | --- |
| **Azure Stack HCI Administrator** | Purpose-built for HCI cluster operations. |
| **Contributor** | Broader write access if granularity is not required. |

The specific ARM action required is:

```
Microsoft.AzureStackHCI/clusters/arcSettings/extensions/upgrade/action
```

Reader alone is **not** sufficient.

---

## 17. Arc Resource Bridge

**Route:** `/clusters/{name}/arc-bridge`  
**Access required:** HciAccess  
**ARM required:** Yes — data is sourced from Azure Resource Manager

> **Custom role filtering:** If your role does not include View access to Arc
> Resource Bridge, this page shows an access-denied message and the sidebar
> link is hidden.

Shows the Arc Resource Bridge appliance (`Microsoft.ResourceBridge/appliances`)
deployed as part of this Azure Local cluster, along with Azure Local Sites.

### Arc Resource Bridge Appliance

Each appliance is displayed as a card:

| Field | Description |
| --- | --- |
| Status | Current operational status (dot + text) |
| Provisioning State | ARM provisioning state (dot + text) |
| Version | Arc Resource Bridge software version |
| Distro Version | Appliance distribution version |
| Region | Azure region |
| Resource Group | Azure resource group |

The **🔗 Portal** link opens the appliance directly in the Azure Portal.

If no appliance is found, the page notes that it is automatically deployed
when the cluster is Arc-registered using the Azure Local portal or CLI.

### Azure Local Sites

If Azure Local sites are configured, they appear below the appliance section.
Each site card shows:

| Field | Description |
| --- | --- |
| Provisioning State | ARM provisioning state (dot + text) |
| Address | Physical address summary |
| Contact | Site contact name and email address |
| Region | Azure region |

---

## 18. Custom Locations

**Route:** `/clusters/{name}/custom-locations`  
**Access required:** HciAccess  
**ARM required:** Yes — data is sourced from Azure Resource Manager

> **Custom role filtering:** If your role does not include View access to
> Custom Locations, this page shows an access-denied message and the sidebar
> link is hidden.

Shows Azure Arc Custom Locations (`Microsoft.ExtendedLocation/customLocations`)
associated with this cluster. Custom locations are created when the Arc
Resource Bridge is deployed and configured, enabling Azure services such as
Arc VMs and AKS to run on-premises.

Each custom location is displayed as a card:

| Field | Description |
| --- | --- |
| Provisioning State | ARM provisioning state (dot + text) |
| Host Cluster | The Arc-enabled Kubernetes cluster associated with this location |
| Namespace | Kubernetes namespace within the host cluster |
| Cluster Extensions | Extensions enabled at this custom location |
| Region | Azure region |
| Resource Group | Azure resource group |

The **🔗 Portal** link opens the custom location resource in the Azure Portal.

If no custom locations are found, the page notes that they are created when
the Arc Resource Bridge is deployed and linked to the cluster.

---

## 18a. Platform Topology

**Route:** `/clusters/{name}/topology`  
**Access required:** HciAccess  
**ARM required:** Yes — data is sourced from Azure Resource Manager

Accessible via **Platform Topology** in the **Platform** group in the sidebar.

Provides a visual topology of the Azure Arc-registered resources associated
with this cluster, sourced from ARM. Resource types displayed include:

- Cluster nodes
- Logical networks
- Marketplace VM images
- Arc virtual machines
- Storage containers

Each entry shows its ARM provisioning state, resource ID, Azure region, and a
direct link to the Azure Portal resource.

> **Prerequisite:** Visit the [Azure Arc](#16-azure-arc) page first so that
> ARM enrichment can run. Until registration data is available, Platform
> Topology shows an informational notice and no resources.

If ARM is not configured, the page shows a message directing you to [Admin >
Settings](#22-admin--settings).

---

## 19. Agent Services

**Route:** `/clusters/{name}/services`  
**Access required:** HciAccess (Start/Stop/Restart require the Services custom
RBAC permission)

Shows the status of the HCI infrastructure agent services on each cluster node:

- `wssdagent` — MOC (Management of Cloud) agent
- `mochostagent` — MOC host agent
- Any other Windows services matching the configured filter

### Columns

| Column | Description |
| --- | --- |
| Service Name | Windows service name |
| Display Name | Human-readable name |
| Status | Running / Stopped / StartPending etc. (with dot) |
| Start Type | Automatic / Manual / Disabled |
| Node | Cluster node |

### Actions

| Button | Effect |
| --- | --- |
| ▶ Start | Starts a stopped service |
| ⏹ Stop | Stops a running service |
| ↺ Restart | Restarts a running service |

Actions are recorded in the audit log.

---

## 20. Admin — Clusters

**Route:** `/admin/clusters`  
**Access required:** HciAdmin only

Manage the list of clusters registered in the application.

### Adding a cluster

Click **+ Add Cluster** and fill in:

| Field | Description |
| --- | --- |
| Name | Friendly display name used in the UI and URLs |
| Address | Hostname or IP address of the cluster, or a node for standalone Hyper-V |
| Username | Service account username; leave blank to use gMSA / Kerberos pass-through |
| Password | Service account password (stored encrypted) |
| Credential Source | `gMSA` (use app pool identity; works for gMSA and standard service accounts) or `KeyVault` (fetch from Azure Key Vault) |
| Key Vault Secret Name | Secret name in Key Vault (required only when Credential Source = KeyVault) |

If the cluster name is already registered, the form shows a clear validation
message instead of a raw database error.

Changes take effect immediately - no restart required. The connection pool is
evicted and reconnected with the new configuration on the next page access.

### Editing and deleting

Click **Edit** on any cluster row to update its configuration. Click **Delete**
to remove it. All changes are written to the audit log.

### Disabling a cluster

If a cluster is temporarily offline or decommissioned but you do not want to
delete its registration, click **Disable** on the cluster row. A disabled
cluster:

- Is hidden from the home page cluster picker
- Is excluded from the background collector (no WinRM connections are attempted)
- Blocks any direct page access - a clear error is shown if a URL pointing to
    the cluster is visited
- Remains in the database so configuration is preserved

The **Status** column shows **✔ Enabled** (green) or **⛔ Disabled** (red) for
each cluster. Click **Enable** to re-activate a disabled cluster immediately.
All enable/disable actions are written to the audit log.

### Per-cluster Insights read-source override

In the cluster edit dialog under **Enabled Features**, the **Azure Insights
Read Source** selector controls whether this cluster should prefer
Insights-backed snapshot reads:

- **Inherit global default** - uses the tenant-wide setting from **Admin ->
    Settings -> General -> Insights Read Source**.
- **Force enabled for this cluster** - always enable Insights read source for
    this cluster.
- **Force disabled for this cluster** - disable Insights read source for this
    cluster even if the global default is enabled.

Use this when a specific cluster should behave differently from the global
policy during phased rollout or troubleshooting.

---

## 21. Admin — Audit Log

**Route:** `/admin/audit`  
**Access required:** HciAdmin only

An immutable record of every mutating action taken through the app. Examples
include Start VM, Stop VM, Drain Node, and Start Update. Read-only page loads
are never logged.

This also includes maintenance-window cleanup activity, such as background auto-prune runs and manual **Run prune now** actions, with item counts and cutoff details recorded in the entry detail.

### Columns

| Column | Description |
| --- | --- |
| Timestamp | UTC date/time of the action |
| User | UPN of the signed-in user |
| Cluster | Target cluster |
| Resource | Specific resource affected (VM name, node name, etc.) |
| Action | Verb (Start, Stop, Restart, AddCluster, etc.) |
| Outcome | Success / Failure |
| Duration | How long the operation took in milliseconds |
| Detail | Error message or additional context (failures only) |

### Filtering

Use the dropdowns and date pickers at the top to filter by:

- Action type (Start, Stop, PauseNode, etc.)
- Outcome (Success / Failure / All)
- Date range

### Export

Click **Export CSV** to download the filtered entries as a CSV file.

### Purge

Click **Purge entries older than...** to delete historical records. Purge
actions are themselves logged so there is a permanent record that a purge
occurred.

---

## 22. Admin — Settings

**Route:** `/admin/settings`  
**Access required:** HciAdmin only

Stores encrypted application-level configuration in the database. Values
survive every deployment and take effect immediately without restarting the app
pool, except where noted.

### ARM Authentication Mode

Controls how the Azure Arc pages authenticate to Azure Resource Manager.

| Mode | Description |
| --- | --- |
| **OBO** (On-Behalf-Of) | Calls ARM on behalf of the signed-in user. Requires the `AzureAd:ClientSecret` setting and the `Azure Service Management / user_impersonation` delegated permission in the Entra app registration. |
| **SPN** (Service Principal) | Uses dedicated service principal credentials. Requires SPN Tenant ID, Client ID, and Client Secret below. The SPN must have at least Reader RBAC on the target subscriptions. |

> **OBO note:** After saving the client secret, the IIS app pool must be
> recycled once for the secret to be picked up by the MSAL client. All other
> settings take effect immediately.

### Settings reference

| Setting | Group | Description |
| --- | --- | --- |
| ARM Auth Mode | Azure ARM Authentication | `OBO` or `SPN` |
| OBO Client Secret | Azure ARM Authentication | `AzureAd:ClientSecret` - the Entra app registration client secret for OBO token acquisition |
| SPN Tenant ID | Azure ARM Authentication (SPN mode) | The Entra tenant ID for SPN authentication |
| SPN Client ID | Azure ARM Authentication (SPN mode) | The service principal application (client) ID |
| SPN Client Secret | Azure ARM Authentication (SPN mode) | The service principal client secret (encrypted at rest) |
| Enable Action SPN | Azure ARM Authentication (Action SPN) | `false` (default) or `true` - enables the dual-SPN mode described below |
| Action SPN Tenant ID | Azure ARM Authentication (Action SPN) | Entra tenant ID for the action SPN (usually the same as the read SPN tenant) |
| Action SPN Client ID | Azure ARM Authentication (Action SPN) | Application (client) ID for the action SPN |
| Action SPN Client Secret | Azure ARM Authentication (Action SPN) | Client secret for the action SPN (encrypted at rest) |
| Licence Key | Licence | Current licence key. Leave blank or use the `PREVIEW-2026-FREE` default during the preview period. |
| Unclustered VM Grace (minutes) | Cluster Management | Global grace window (1-60, default 15) before unclustered VM alerts are eligible to fire. |
| Expired Window Auto-Delete | Maintenance Windows | Auto-delete retention for one-time windows: `never`, `5m`, `1h`, `1d`, `3d`, `1w`, `2w`, `3w`, `4w`. |
| Check for Updates | Update Check | `true` (default) or `false` - enables the background check for a newer stable release |
| Check Interval (Hours) | Update Check | How often to poll GitHub for the latest release. Default: 24. |

### Action SPN (optional dual-SPN mode)

By default a single SPN (or OBO user) is used for all ARM calls. When
**Enable Action SPN** is set to `true` and the three Action SPN credentials
are filled in, **all ARM write operations** (POST, PUT, PATCH, DELETE - any
call that modifies Azure resources) are routed through the action SPN instead.
The read SPN continues to handle all GET calls.

This allows a least-privilege split:

- **Read SPN** — Reader on the resource group only (no write permissions).
- **Action SPN** - a custom role with only the specific write actions needed
    for the operations you want to permit.

Current write operations the app performs and the ARM actions they require:

| Operation | Page | ARM action |
| --- | --- | --- |
| Upgrade Arc machine extensions | Arc Extensions | `Microsoft.HybridCompute/machines/upgradeExtensions/action` |
| Upgrade cluster extensions | Cluster Extensions | `Microsoft.AzureStackHCI/clusters/arcSettings/extensions/upgrade/action` |

Future write operations added to the app will also automatically use the
action SPN - no configuration change is required.

Assign the action SPN a custom role containing only the actions for the
operations you want it to perform, scoped to the resource group. No Reader or
Contributor assignment is required on the action SPN.

---

### SPN permissions reference

The following list covers every ARM action the app may invoke. All roles are
assignable at subscription or resource group scope.

- Read clusters: Arc Registration, **Reader**, `Microsoft.AzureStackHCI/clusters/read`
- Read Arc machines: Arc Machines, **Reader**, `Microsoft.HybridCompute/machines/read`
- Read Arc ext.: Arc Extensions, **Reader**, `Microsoft.HybridCompute/machines/extensions/read`
- Read cluster ext.: Cluster Extensions, **Reader**, `Microsoft.AzureStackHCI/clusters/arcSettings/extensions/read`
- Upgrade Arc ext.: Arc Extensions, **Azure Connected Machine Resource Manager**, `Microsoft.HybridCompute/machines/upgradeExtensions/action`
- Upgrade cluster ext.: Cluster Extensions, **Azure Stack HCI Administrator**, `Microsoft.AzureStackHCI/clusters/arcSettings/extensions/upgrade/action`

> A SPN configured only for **read** operations needs the **Reader** role
> only. A SPN that also needs to **trigger upgrades** needs one of the write
> roles above in addition to Reader, or can use **Contributor** which covers
> everything.

#### Recommended SPN setup for least privilege

```
Subscription or resource group scope:
  Reader
  Azure Connected Machine Resource Manager   ← for Arc machine extension upgrades
  Azure Stack HCI Administrator              ← for cluster extension upgrades
```

If your organisation separates read and write access, configure the optional
**Action SPN** in `Admin → Settings → Azure ARM Authentication (Action SPN)`.
See the FAQ for full details.

### Per-subscription identities (optional)

By default one global SPN is used for every subscription. To give each
subscription (or customer) its **own** service principal, so no SPN can see
another subscription:

1. In Entra, create one app registration (SPN) per subscription (or per
   read/action split) and assign it roles **only on that subscription**.
2. Open `Admin > Azure Identities` and create an **identity profile** for each
   SPN (name, tenant ID, client ID, client secret). Secrets are encrypted and
   are never shown again; leave the secret blank when editing to keep it.
3. Add a **subscription mapping** for each subscription: choose the tenant,
   enter the subscription ID, pick the **read** profile and, optionally, an
   **action** profile. Without an action profile, all write operations on that
   subscription are denied.
4. Click **Test** on each mapping. It acquires a real token for the read (and
   action) identity and reports the profile used or the Entra error.
5. Only when every subscription you use is mapped and tested, set
   `Admin > Settings > Azure & ARM > Azure Identity Routing > Identity Routing Mode`
   to `Strict`.

In **Strict** mode every Azure call (ARM, Resource Graph, Log Analytics) uses
the identity mapped to the target subscription. A subscription with no usable
mapping is denied; the global SPN, OBO and the read identity are never used as
a fallback. Setting the mode back to `Off` restores the previous behaviour
immediately.

> **Strict mode and AKS:** live Kubernetes data on the AKS pages (pods, nodes,
> workloads, logs, Flux status) and workload actions use the same profiles.
> Queries, including fetching the kubeconfig, use the subscription's **read**
> profile; workload changes (restart, scale, roll back, delete pod, Flux sync)
> use its **action** profile. Each identity gets its own Kubernetes token,
> cached per cluster, so two subscriptions that both have a cluster named
> `aks1` never share one. Direct control-plane access (`listUserKubeconfig`) is
> not used in Strict; only Arc cluster connect is. SIEM and alert-sender
> credentials are configured separately and are not part of this feature.

**Before Strict can be enabled:** `Admin > Azure Identities` shows a readiness
table listing every subscription your enabled clusters depend on (the cluster
resource, and the Insights workspace or DCR if they live in another
subscription). Enabling Strict in Settings is refused until each one has a
mapping with an enabled read profile. A cluster whose Azure subscription has not
been discovered yet is listed as "not yet checked"; map it once the poller has
found it. The same page lists recent Strict-mode denials (subscription, request
and reason) so a missing mapping or a wrong secret is visible even where a page
hides the error. The mode is re-read from the database every few seconds, so
both IIS app pools follow a change without a recycle.

#### Permissions to grant each identity

**Ready-made roles:** `docs/azure-roles/` contains two custom roles that cover
Azure Local and AKS, including live Kubernetes access: **ALM Reader** for the
read profile and **ALM Operator** for the (optional) action profile, plus an
optional **ALM Insights Reader**. `scripts/Install-AlmAzureRoles.ps1` creates
them in your subscriptions (use `-WhatIf` first). Operation names are checked
against the Azure provider catalog; the role files are v2 and have not yet been
exercised against a real cluster in Strict mode, so confirm them in your own
environment. The table below lists built-in-role alternatives and the reasoning.

Grant each service principal permissions **only on its own subscription** (or
the resource groups holding the clusters). This is a starting point taken from
the code review in `docs/Azure-Identity-RBAC-Inventory.md`; confirm with the
Test button and the clusters you actually have, and report anything that needs
more or less.

| Identity | Feature | Grant (scope: subscription or the cluster resource groups) |
| --- | --- | --- |
| **Read** | Cluster, Arc machines/extensions, gateways, resource bridge, logical networks, custom locations, security settings, update summaries and runs, AKS inventory, topology (Resource Graph) | Built-in **Reader**. Covers `Microsoft.AzureStackHCI/Clusters/Read`, `Microsoft.HybridCompute/machines/read` and `.../extensions/read`, `Microsoft.ResourceConnector/appliances/read`, `Microsoft.KubernetesConfiguration/*/read` and the other read operations listed in the inventory. |
| **Read** | Extension version catalog | The data action `Microsoft.HybridCompute/locations/publishers/extensionTypes/versions/read`, which Reader does not include (add it to a small custom role). Without it the upgrade-available column is empty. |
| **Read** | Insights (health summary and faults) | On the workspace's subscription: **Log Analytics Reader** on the workspace (`Microsoft.OperationalInsights/workspaces/query/read`), and Reader on the data collection rules and associations used for discovery. If the workspace is in a different subscription, that subscription needs its own mapping and read identity. |
| **Action** (optional) | Upgrade Arc machine extensions | `Microsoft.HybridCompute/machines/UpgradeExtensions/action` (built-in **Azure Connected Machine Resource Manager**). |
| **Action** (optional) | Upgrade cluster extensions | `Microsoft.AzureStackHCI/Clusters/ArcSettings/Extensions/Upgrade/Action` (built-in **Azure Stack HCI Administrator**). |
| **Action** (optional) | Flux force sync, suspend and resume | `Microsoft.KubernetesConfiguration/fluxConfigurations/write`. |

The action identity does not need Reader. A subscription with no action profile
denies every write operation, which is the safest default for a read-only test.
Not covered by these identities: cluster/host access (WinRM, uses the gMSA or
Key Vault credential), SIEM and alert senders, and Key Vault. Live AKS
Kubernetes access is authorized by Azure RBAC data actions on the connected
cluster: the read identity needs the Kubernetes read data actions and the
kubeconfig action in **ALM Reader**, and the action identity needs **ALM
Operator** for workload changes. There is no separate per-workload identity.

### Update Check

The app periodically checks the public releases repo on GitHub
(`AzureLocal-ClusterTool-Web-Releases`) for the latest **stable** release.
Pre-release tags (`-preview`/`-beta`/`-rc`) are never reported as available
updates. No data leaves the app beyond this single read-only lookup, and it
runs only once per configured interval (default every 24 hours).

When a newer stable version is found, HciAdmins see a small **⬆ Update
available** badge under the app title in the nav bar, linking to the release
on GitHub. Regular users never see this badge.

Use `Admin → Settings → Update Check → Check Now` to check immediately without
waiting for the next scheduled poll. This is useful right after deploying or
to confirm connectivity to GitHub. The panel also shows the current version,
the latest known version, and the time of the last check attempt.

> **Note:** if the app runs as two IIS app pools (main + WinAuth site, see
> Deployment Guide), each process checks independently and keeps its own
> status. The badge and panel reflect whichever process handled your request.

## 22a. Admin — SIEM Integration

**Route:** `/admin/settings` (SIEM tab)  
**Access required:** HciAdmin only

Forwards the audit log - and, optionally, alert history - to an external SIEM
for long-term retention, correlation, and compliance reporting. Delivery is a
periodic background poll (default every 120 seconds, configurable) rather than
real-time streaming. Each destination is called a **sink**, and the app ships
with two built in:

| Sink | Protocol | Notes |
| --- | --- | --- |
| **Splunk** | HTTP Event Collector (HEC) | Works with Splunk Enterprise, Splunk Cloud, and any HEC-compatible collector |
| **Microsoft Sentinel** | Logs Ingestion API (Data Collection Rule) | The modern, Microsoft-recommended replacement for the deprecated HTTP Data Collector API |

Both sinks can be enabled at the same time. The same audit/alert data is
forwarded to each independently. Delivery is **per-sink and per-stream**: if
one sink is down or misconfigured, the other keeps receiving events, and the
down sink automatically catches up once it is fixed.

### Global settings

| Setting | Description |
| --- | --- |
| SIEM Forwarding Enabled | Master switch. When `false`, no outbound calls are made. |
| Include Alert History | When `true`, alert fires/suppressions are forwarded too. Default: `false`. |
| Poll Interval (seconds) | How often new rows are checked. Default: 120. |
| Batch Size | Maximum events sent per sink per poll cycle. Default: 500. |

### Splunk setup

1. In Splunk Web: **Settings → Data Inputs → HTTP Event Collector → New Token**.
    Note the token value and the HEC base URL (for example,
    `https://splunk.example.com:8088`).
2. In `Admin → Settings → SIEM` → **SIEM Integration (Splunk)**: set **Splunk
    Enabled** to `true`, paste the **HEC URL** and **HEC Token**, and optionally
    set a custom **Source**, **Source Type**, or **Index**.
3. Only enable **Skip TLS Certificate Validation** against a lab or test HEC
    endpoint with a self-signed certificate. Never use it in production.
4. If **Send Test Event** fails with `HttpClient.Timeout ... elapsing`, the
    issue is usually the HEC URL/port, the `http://` vs `https://` scheme, or
    simple network reachability. Verify reachability from the app server first
    before raising **Request Timeout (seconds)**.

### Microsoft Sentinel setup

Sentinel ingestion uses the modern **Logs Ingestion API**. It requires a
one-time setup in the Azure portal before the app can send data; the app does
not provision these resources itself:

1. **Create a Log Analytics custom table** with columns matching the forwarded
    event shape: `TimeGenerated` (datetime), `SourceId` (long), `StreamType`
    (string), `ClusterName` (string), `UserUpn` (string), `UserDisplayName`
    (string), `ResourceType` (string), `ResourceName` (string), `Action`
    (string), `Outcome` (string), `Detail` (string), `Severity` (string). The
    easiest path is **Tables → Create → New custom log (DCR-based)**. On the
    *Sample logs* step, upload [`siem-sentinel-sample-events.json`](siem-sentinel-sample-events.json).
2. **Create a Data Collection Endpoint (DCE)** and note its logs ingestion URL.
3. **Create a Data Collection Rule (DCR)** with a stream pointing at the custom
    table. Add a second stream if you also plan to forward alert history. Note
    the DCR immutable ID and the exact **stream name**; it is not the table
    name. A DCR stream name always has a literal `Custom-` prefix in front of
    the table name, for example `AZLSEIM_CL` becomes `Custom-AZLSEIM_CL`.
4. **Create a dedicated Entra app registration** (client credentials) and
    grant it the **Monitoring Metrics Publisher** role scoped to the DCR only.
5. In `Admin → Settings → SIEM` → **SIEM Integration (Sentinel)**: set
    **Sentinel Enabled** to `true` and fill in the DCE endpoint, DCR immutable
    ID, audit and optional alert stream names, and the Entra tenant/client ID
    and client secret from step 4.
6. If **Send Test Event** fails with a 403 saying the identity cannot ingest
    data, this is always an Azure RBAC problem, never an app bug. Check:
    - **Monitoring Metrics Publisher** must be assigned on the DCR resource or
      its containing resource group.
    - Subscription-level **Reader** or **Contributor** does not grant ingestion.
    - `Siem:Sentinel:TenantId` and `ClientId` must match the app registration.
    - The assignment must target the app registration's Enterprise Application.
    - Propagation can take several minutes; retry after about 10 minutes.
7. If **Send Test Event** instead fails with `InvalidStream`, the audit or alert
    stream name is missing the `Custom-` prefix.

### Delivery health and testing

The **Delivery Health** panel shows, per sink and stream, enabled status, last
success, last error, consecutive failures, and current backlog. Use
**Send Test Event** to verify connectivity end-to-end without waiting for real
audit activity. Test sends are recorded in the [Audit Log](#21-admin--audit-log)
as a `SiemSendTest` action.

> **New activity is always forwarded first.** The first time a sink polls,
> its watermark starts at the current newest row rather than 0. If a sink falls
> behind later, a **Skip Backlog** button appears once its backlog is non-zero.
> Clicking it permanently discards the queued backlog for that sink/stream.

## 22b. Admin — Direct Alerting (Splunk / Log Analytics)

**Route:** `/admin/settings` (Alerting tab)  
**Access required:** HciAdmin only

Pushes each fired alert (from [Alert Rules](#alert-rules)) to Splunk and/or a
Log Analytics workspace **the instant it fires**. This is a real-time channel
alongside Teams and Email, not a periodic batch job. It is deliberately
separate from [SIEM Integration](#22a-admin--siem-integration) above:

| | SIEM Integration (22a) | Direct Alerting (this section) |
| --- | --- | --- |
| Delivery | Periodic poll (default every 120s), only if **Include Alert History** is on | Instant, the moment `AlertEngine` fires a notification |
| Scope | Full audit log + optional alert history, for compliance/retention | Fired alerts only, for real-time ops monitoring/paging |
| Config | `SIEM Integration (Splunk)` / `(Sentinel)` groups | `Alerting (Splunk)` / `Alerting (Log Analytics)` groups - separate HEC token/index and DCE/DCR/stream |
| Audience | SOC / compliance | Ops teams (dashboards, workbooks, paging rules) |

Both destinations can be enabled at the same time as Teams/Email. Every
configured channel receives the same alert in parallel. Each destination has
its own **Minimum Severity** filter (`Warning` or `Critical`).

### Splunk setup

1. In Splunk Web: **Settings → Data Inputs → HTTP Event Collector → New
    Token**. Note the token value and the HEC base URL.
2. In `Admin → Settings → Alerting` → **Alerting (Splunk)**: set **Splunk
    Alert Delivery Enabled** to `true`, paste the **HEC URL** and **HEC Token**,
    and optionally set **Source**, **Source Type**, **Index**, or **Minimum
    Severity**.
3. Click **Send Test Alert** to verify connectivity. It sends a synthetic
    `Critical` test alert immediately and reports genuine success or failure.
4. The same timeout/TLS troubleshooting guidance applies as the SIEM Splunk
    sink (22a).

### Log Analytics setup

Uses the same Logs Ingestion API (Data Collection Rule based) mechanism as
SIEM Integration (Sentinel), but configured separately so it can point at a
different workspace/table for ops alerting:

1. **Create a Log Analytics custom table** with columns `TimeGenerated`
    (datetime), `ClusterName` (string), `RuleType` (string), `Severity`
    (string), `Title` (string), `Message` (string). The easiest path is
    **Tables → Create → New custom log (DCR-based)**. Upload
    [`alerting-log-analytics-sample-events.json`](alerting-log-analytics-sample-events.json)
    on the *Sample logs* step.
    > **Naming gotcha:** the wizard appends its own `_CL` suffix to whatever
    > table name you type. If you type `AZLALERT_CL`, the real table becomes
    > `AZLALERT_CL_CL`. Check the table name under **Tables** before configuring
    > the stream name.
2. **Create a Data Collection Endpoint (DCE)** and a **Data Collection Rule
    (DCR)** with a stream pointing at that table. The stream name is always
    `Custom-` plus the table's real name.
3. **Create a dedicated Entra app registration** (client credentials) and grant it **Monitoring Metrics Publisher** scoped to the DCR only.
4. In `Admin → Settings → Alerting` → **Alerting (Log Analytics)**: set **Log Analytics Alert Delivery Enabled** to `true` and fill in the DCE endpoint, DCR immutable ID, stream name, tenant/client ID/client secret, and optionally **Minimum Severity**.
5. Click **Send Test Alert** to verify. The same RBAC (403) and
    `InvalidStream` (400) guidance from the Sentinel SIEM sink (22a) applies
    here.
6. **If "Send Test Alert" still fails after confirming steps 1-5 and waiting
    15+ minutes for RBAC propagation**, isolate the problem from the app before
    assuming it's a code bug:
    - **List every role actually assigned** to the app registration's service
      principal across all scopes, with Azure CLI:

     ```powershell
     az role assignment list --assignee <ClientId> --all -o table
     ```

         Confirm `Monitoring Metrics Publisher` appears with a scope that covers
         the DCR. If it is missing or scoped somewhere unrelated, that is the fix.
     - **Test ingestion directly with PowerShell**, bypassing the app entirely,
         using the exact same DCE/DCR/stream/credentials configured in Admin >
         Settings. If this also fails with the same error, it is conclusively an
         Azure-side RBAC/config issue, not an app bug:

     ```powershell
     $tenantId     = '<TenantId>'
     $clientId     = '<ClientId>'
     $clientSecret = Read-Host -AsSecureString 'Client secret'
     $cred = New-Object System.Management.Automation.PSCredential($clientId, $clientSecret)
     Connect-AzAccount -ServicePrincipal -TenantId $tenantId -Credential $cred | Out-Null

    # Get-AzAccessToken returns .Token as a SecureString on recent
    # Az.Accounts versions. Interpolating it directly produces a literal
    # SecureString string instead of a real JWT and causes a misleading 401.
     $tokenObj = Get-AzAccessToken -ResourceUrl 'https://monitor.azure.com/'
     if ($tokenObj.Token -is [System.Security.SecureString]) {
         $bstr  = [System.Runtime.InteropServices.Marshal]::SecureStringToBSTR($tokenObj.Token)
         $token = [System.Runtime.InteropServices.Marshal]::PtrToStringAuto($bstr)
         [System.Runtime.InteropServices.Marshal]::ZeroFreeBSTR($bstr)
     } else { $token = $tokenObj.Token }

     $dceEndpoint = '<DceEndpoint>'
     $dcrId       = '<DcrImmutableId>'
    $streamName  = '<StreamName>'   # e.g. Custom-AZLALERT_CL_CL
     $uri = "$dceEndpoint/dataCollectionRules/$dcrId/streams/$streamName`?api-version=2023-01-01"

      $events = @(@{
          TimeGenerated = (Get-Date).ToUniversalTime().ToString('o')
          ClusterName   = '(manual-test)'; RuleType = 'Test'; Severity = 'Critical'
          Title         = 'Manual REST Test'
          Message       = 'Direct REST ingestion test, bypassing the app.'
      })
     # Force a JSON array even for one element.
     $body = '[' + (($events | ForEach-Object { $_ | ConvertTo-Json -Compress }) -join ',') + ']'

     Invoke-RestMethod -Method Post -Uri $uri -Headers @{ Authorization = "Bearer $token" } -Body $body -ContentType 'application/json'
     ```

     - **Real-world note:** in one troubleshooting session, `Monitoring Metrics
         Publisher` alone still returned a 403 well past the normal propagation
         window, and only granting `Log Analytics Contributor` made it work. This
         may have been timing rather than a real permission gap.

## 22c. Admin — API Access

The **API Access** settings group manages a set of named API keys. Each key has:

- **Name** - for example `App Team`, `Infra Runbook`, or `CI Pipeline`
- **Access level** - `Read` or `Admin`
- **Description** - optional free text for ownership or purpose

Both keys use the same request header format:

```text
Authorization: ApiKey <token>
```

Read-level keys can call the standard REST API and read-only Ops API endpoints.
Admin-level keys can also call privileged Ops API actions such as forcing an
immediate collector poll or resetting a collector circuit breaker.

Admin-level keys are also required for VM mutation endpoints:

- `POST /api/ops/clusters/{name}/nodes/{nodeName}/pause`
- `POST /api/ops/clusters/{name}/nodes/{nodeName}/drain`
- `POST /api/ops/clusters/{name}/nodes/{nodeName}/resume`
- `POST /api/ops/clusters/{name}/nodes/{nodeName}/failback`
- `POST /api/ops/clusters/{name}/roles/{roleName}/start`
- `POST /api/ops/clusters/{name}/roles/{roleName}/stop`
- `POST /api/ops/clusters/{name}/roles/{roleName}/move?targetNode={nodeName}`

- `POST /api/ops/clusters/{name}/vms/{vmName}/start`
- `POST /api/ops/clusters/{name}/vms/{vmName}/stop`
- `POST /api/ops/clusters/{name}/vms/{vmName}/restart`
- `POST /api/ops/clusters/{name}/vms/{vmName}/suspend`
- `POST /api/ops/clusters/{name}/vms/{vmName}/turn-off`

Current read-only Ops endpoints include:

- `/api/ops/clusters/{name}/health`
- `/api/ops/clusters/{name}/status`
- `/api/ops/clusters/{name}/nodes`
- `/api/ops/clusters/{name}/nodes/{nodeName}/actions`
- `/api/ops/clusters/{name}/cluster-info`
- `/api/ops/clusters/{name}/roles`
- `/api/ops/clusters/{name}/roles/{roleName}/status?targetState=Online`
- `/api/ops/clusters/{name}/roles/{roleName}/wait?targetState=Online&timeoutSeconds=60&pollIntervalMs=2500`
- `/api/ops/clusters/{name}/roles/{roleName}/actions`
- `/api/ops/clusters/{name}/vms`
- `/api/ops/clusters/{name}/vms/{vmName}`
- `/api/ops/clusters/{name}/vms/{vmName}/status?targetState=Running`
- `/api/ops/clusters/{name}/vms/{vmName}/wait?targetState=Running&timeoutSeconds=60&pollIntervalMs=2500`
- `/api/ops/clusters/{name}/vms/{vmName}/actions`
- `/api/ops/clusters/{name}/vms/summary`
- `/api/ops/ps-calls`

For mutation endpoints, the API returns immediately with `requested: true` to
indicate the cluster command was accepted. For client-side wait loops, poll the
matching `/status` endpoint until `isConverged` becomes `true` or use the matching
`/wait` helper endpoint for a bounded, one-call convergence check.

For mutating API calls, audit rows now include the API key identity so you can
trace which named key performed an action (for example `API (CI Pipeline)` with
`UserUpn = api-key:CI Pipeline`).

The plaintext token is shown only once when generated or rotated. After that,
the app keeps only a hash of the token, so you cannot reveal it again later.

Recommended practice:

- create separate keys per team or automation system
- use `Read` for dashboards, inventory sync, and reporting
- reserve `Admin` for supervised runbooks and tightly controlled operational tooling
- revoke unused keys instead of sharing a single long-lived token

## 23. Admin — Custom Roles (RBAC)

**Route:** `/admin/roles`  
**Access required:** HciAdmin only

Fine-grained role-based access control layered on top of the base Entra group
policies. It lets you restrict which resources specific Entra groups can see
or operate, down to individual VM names or wildcard/regex patterns.

### Default roles

On first startup, the app automatically creates four built-in roles as a
starting point. You can rename, modify, or delete them at any time.

| Role | Description | Key permissions |
| --- | --- | --- |
| **Cluster Admin** | Full administrative access across all resources | VMs: Start/Stop/ForceStop/Migrate; Nodes: Drain/Resume; Roles: Start/Stop/Move; Services: Start/Stop/Restart; Updates: Start; Clusters: View; other types: View |
| **VM Admin** | Full VM lifecycle control, read-only elsewhere | VMs: Start/Stop/ForceStop/Migrate; Clusters: View; other types: View |
| **Solution Admin** | Can start and monitor solution updates, read-only elsewhere | Updates: View+Start; Clusters: View; other types: View |
| **Reader** | View-only access to all resources | All types: View only |

Default roles have **no group assignments** when created. They stay inactive
until you assign an Entra group Object ID (or AD group SID for Windows Auth
deployments) to them via the Group Assignments panel.

> The defaults are seeded by name - each role is added only if a role with
> that exact name does not already exist. Renaming a default role prevents it
> being re-created automatically.

> **Automatic backfill:** On every startup, the app checks whether existing
> default roles are missing any permission claims. Any missing claims are
> automatically added with the correct default permissions. This only applies
> to the four named default roles; admin-created custom roles are never
> automatically modified.

### How it works

The app has three base access tiers (see [Access Levels](#24-access-levels)).
Custom roles add a further layer:

- A **Custom Role** groups a set of permissions and the groups they apply to.
- Each role has **Permission claims** defining the resource types and names a
    member can access, plus the operations they can perform.
- Each role has **Group Assignments** linking it to one or more Entra security
    group Object IDs.
- Users inherit permissions from every role their groups are assigned to.

**Pass-through mode:** When no group assignments exist, custom RBAC is fully
inactive and access is controlled only by the base Entra group policies. You
can run the app indefinitely without ever configuring custom roles.

**HciAdmin bypass:** Admins always have unrestricted access regardless of any
custom role definitions.

### Creating a role

1. Click **+ New Role**.
2. Enter a name, for example `Prod VM Operators`, and an optional description.
3. Click **Create**.

### Adding permissions to a role

Expand the role row. In the **Permissions** panel:

1. Choose the **Resource type** (VMs, Nodes, Storage, Network, **Clusters**,
   and so on).
2. Choose a **Name filter**:
     - **All resources** - the permission applies to every resource of this type.
     - **Wildcard** - use `*` for any characters and `?` for a single
         character. Example: `PROD-*` matches `PROD-VM01` and `PROD-SQL`.
     - **Regex** - a full .NET regular expression, case-insensitive. Example:
         `^(PROD|DR)-` matches any name starting with `PROD-` or `DR-`.
3. Check the **operations** you want to permit:

| Operation | Effect |
| --- | --- |
| View | Resource appears in list views and controls page access |
| Start | Start / power-on (includes Restart) |
| Stop | Graceful stop / suspend |
| ForceStop | Hard / forced power-off |
| Migrate | Live migrate (VMs) / Move (cluster roles) |
| Drain | Pause + drain (cluster nodes) |
| Resume | Resume / failback (cluster nodes) |
| Delete | Reserved for future UI actions |

1. Click **+ Add Permission**.

> A user with `View` on `PROD-*` VMs but not `ALL` sees only VMs whose names
> match `PROD-*`. Other VMs are hidden from their view.
>
> **Clusters resource type:** Adding a permission on `Clusters` with a name
> pattern controls which clusters the user sees in the home page picker and in
> the left navigation. For example, `PROD-*` shows only clusters whose names
> start with `PROD-`. Users who navigate directly to a cluster URL they do not
> have View access to will see an access-denied message.
>
> **View also controls four other access points:**
>
> - **Cluster picker** - the home page only shows clusters for which the user
>   has `Clusters` View access.
> - **Sidebar link** - the navigation link for that resource type is hidden
>   when the user has no View permission for it.
> - **Page access** - navigating directly to the URL shows an access-denied
>   message instead of data.
> - **Overview card** - the VM and Roles summary cards on the Overview page are
>   hidden when the user lacks View access to those resource types.

### Assigning a group to a role

Expand the role row. In the **Group Assignments** panel:

1. Paste the Entra group **Object ID** (GUID).
   - Find it in Entra Portal -> **Groups** -> select the group -> **Overview**
     -> **Object ID**.
2. Enter an optional display name to make the assignment readable in the UI.
3. Click **+ Assign Group**.

All users in that group now inherit the permissions defined on the role.

### Removing permissions / groups

Click the **✕** button on any permission row or assignment row to remove it
immediately. Changes take effect within 5 minutes (cache TTL) or instantly if
the app pool is recycled.

### Example: give the Helpdesk group view-only access to Prod VMs

1. Create a role: **Helpdesk ReadOnly**
2. Add permission: Resource = `Clusters`, Filter = `Wildcard: PROD-*`, Operations = `View` only
3. Add permission: Resource = `VMs`, Filter = `Wildcard: PROD-*`, Operations = `View` only
4. Assign group: paste the Object ID of your Helpdesk Entra group

Result: Helpdesk members only see clusters matching `PROD-*` in the picker and
can only see VMs matching `PROD-*`, with no action buttons visible. They
cannot navigate to clusters or resource types not covered by their permissions.

### Example: two teams, two cluster sets

| Role | Clusters pattern | Resource permissions | Entra group |
| --- | --- | --- | --- |
| **Team A — Operator** | `Wildcard: PROD-*` | All resource types: View; VMs: Start/Stop | `sg-team-a` OID |
| **Team B — Operator** | `Wildcard: DEV-*` | All resource types: View; VMs: Start/Stop | `sg-team-b` OID |

Team A members see only `PROD-*` clusters in the picker and nav; Team B sees
only `DEV-*`. If a Team A member tries to navigate directly to a `DEV-*`
cluster URL, they see an access-denied message.

---

## 24. Access Levels

The app enforces two base access tiers via Entra security group membership.

| Level | Description | What you can do |
| --- | --- | --- |
| **HciAccess** | Standard access | View all pages; perform operations permitted by your assigned custom RBAC role. |
| **HciAdmin** | Administrative access | All of the above + access to Admin pages (Clusters, Audit Log, Settings, Custom Roles). Bypasses all custom RBAC checks. Always sees the full navigation and all data. |

These groups are configured in `appsettings.json` on the server. Both can point to the same Entra group if a single access tier is sufficient.

**Group membership takes effect at sign-in.** If you are added to a group mid-session, sign out and back in to receive the updated claims.

**Custom Roles layer on top** of the base tiers. They define which specific
resource types and named resources an HciAccess member can View or operate on.
Without any custom roles configured (pass-through mode), all HciAccess members
can view and act on everything.

**What custom role View restrictions control:**

When a custom role limits which resource types you can see, the restriction is enforced at three levels simultaneously:

| Where | Behaviour |
| --- | --- |
| Sidebar navigation | Links for resource types you cannot View are hidden automatically. Section headers are hidden when all links within them are hidden. |
| Page access | Navigating directly to a restricted page shows an access-denied message rather than data. |
| Overview cards | The VM and Cluster Roles summary cards on the Overview page are hidden when you lack View access to those resource types. |

> **HciAdmin users** are exempt from all custom role restrictions. They always
> see the full navigation and all data.

---

## 25. Frequently Asked Questions

**Q: I signed in but see "Access Denied" on every page.**  
A: Your account is not in any of the configured Entra groups. Contact your administrator to be added to the HciAccess group (or higher).

**Q: I can see VMs but the action buttons aren't visible.**  
A: Your account is in the HciAccess group but does not have the required
custom RBAC operation permissions. The action requires a custom role that
includes the corresponding `Op` flag. Contact your administrator to update
your role in [Admin -> Custom Roles](#23-admin--custom-roles-rbac).

**Q: The VM list is empty but I know there are VMs on the cluster.**  
A: A custom RBAC role with a name pattern may be filtering your view. Contact
your administrator to check `/admin/roles` for any roles whose pattern doesn't
match the VMs you expect to see.

**Q: I started an action but the VM state didn't update.**  
A: The page automatically polls for 15 seconds after an action. If the state
still hasn't changed, click **↻ Refresh** manually. If the action failed, a
red banner message will explain why.

**Q: The network adapter flyout shows "No network adapters found".**  
A: This can happen if the VM is off and doesn't have any configured adapters,
or if WinRM connectivity to the host node is unavailable. Check the debug log
for any PowerShell errors.

**Q: The Azure Arc page says "ARM not configured".**  
A: The ARM authentication mode needs to be set in [Admin ->
Settings](#22-admin--settings). Choose OBO or SPN and provide the required
credentials.

**Q: Solution Update progress isn't streaming.**  
A: The live monitor requires an active cluster connection. Refresh the page.
If the update run has already completed, a static summary is shown instead of
a live stream.

**Q: How do I add a new cluster to the app?**

**Q: Can I use separate SPNs for read and write/action operations?**  
A: Yes - the *Action SPN* feature lets you configure a second, lower-privilege
service principal used exclusively for **all ARM write operations** (POST, PUT,
PATCH, DELETE). The read SPN continues to handle all GET calls. Any write
operation added to the app in future releases will also automatically use the
action SPN.

To enable it, go to **Admin -> Settings -> Azure ARM Authentication (Action
SPN)**:

1. Set **Enable Action SPN** to `true`.
2. Fill in **Action SPN Tenant ID**, **Client ID**, and **Client Secret**.
3. Assign the action SPN a custom Azure role on the resource group with only
   these two actions:
   - `Microsoft.HybridCompute/machines/upgradeExtensions/action`
   - `Microsoft.AzureStackHCI/clusters/arcSettings/extensions/write`

No Reader or Contributor assignment is needed for the action SPN. It only
needs those two actions. The read SPN still requires **Reader** on the resource
group (plus **Azure Connected Machine Resource Manager** and **Azure Stack HCI
Administrator** if it also performs upgrades in any scenario).

**Q: The upgrade request succeeded but the extension state hasn't changed after
10 minutes.**  
A: ARM extension upgrades are asynchronous. The `202 Accepted` response means
the request was accepted, not that it has completed. Check the **Provisioning**
and **State** columns. `Updating` or `Upgrading` indicates the rollout is in
progress. If the state remains `Failed`, check the Azure Portal for error
information.  
A: Go to [Admin → Clusters](#20-admin--clusters) (HciAdmin required) and click **+ Add Cluster**.

**Q: Custom role changes aren't taking effect immediately.**  
A: Role changes are cached for up to 5 minutes. For instant effect, ask an administrator to recycle the IIS app pool (`AZLManagementPool`) on the server.

**Q: Is there an option for users on domain-joined machines who can't use MFA?**  
A: Yes - a second Windows Authentication site can be deployed alongside the
primary Entra ID site. Domain-joined browsers receive silent Kerberos SSO with
no login prompt. See [Windows Authentication Deployment](#26-windows-authentication-deployment)
for details.

**Q: I'm on the Windows Auth URL but I'm still getting a sign-in prompt.**  
A: Work through this checklist in order:

1. **HTTP SPNs missing** - most common cause. Run `setspn -L DOMAIN\azlmgmt-svc$` on
   the server; you should see `HTTP/azlmgmt-win.yourdomain.com` and
   `HTTP/azlmgmt-win`. If missing, run `Setup-IIS-WinAuth.ps1` again (step 5b
   now auto-registers them).
2. **Machine not domain-joined** - NTLM fallback will prompt once; enter
   `DOMAIN\username` + password.
3. **Browser not passing Kerberos automatically** - for Edge/IE add
   `azlmgmt-win.yourdomain.com` to the Local Intranet zone. For Chrome it
   inherits IE zone settings. For Firefox add the URL to
   `network.negotiate-auth.trusted-uris` in `about:config`.
4. **`useAppPoolCredentials` not set** - run `Deploy-ToIIS.ps1` which applies
   this setting in step 8 on every deploy.

**Q: My group was given a custom role but I still can't see anything.**  
A: Ensure the role has at least one permission with `View` checked. Without a
`View` claim, the resource filter returns nothing. Also confirm the Entra group
Object ID in the assignment exactly matches what Entra is issuing in your token
groups claim.

**Q: A yellow banner says "Data may be outdated" on a page. What does that mean?**  
A: The **background collector** did not successfully sync data for this cluster
within the expected time window. The data shown is from the last successful poll
and may not reflect recent changes. Click **Refresh live data** in the banner (or
**↻ Refresh** in the toolbar) to force an immediate live data fetch directly from
the cluster over WinRM. The stale flag clears once the fresh fetch completes.

**Q: How often does the background collector update the data?**  
A: By default, VM state is refreshed approximately every 2 minutes, cluster
nodes every 4 minutes, cluster info and roles every 10 minutes, storage
pools/virtual disks every 20 minutes, and solution updates/physical disks every
40 minutes (all approximate; intervals are auto-scaled with cluster count). These
intervals are configurable in **Admin -> Settings** under *Background
Collector*. In auto mode the interval scales up automatically when multiple
clusters are registered so total WinRM load stays constant.

**Q: The background collector shows a red "Circuit open" status in Admin ->
Diagnostics. What should I do?**  
A: The circuit breaker trips after 3 consecutive poll failures to prevent the
poller from hammering an unreachable cluster. Common causes: WinRM not reachable
(firewall, cluster down), gMSA Kerberos ticket invalid, or credentials changed.
Check network connectivity and WinRM access from the app server, then click the
**Reset** button that appears next to the circuit-open row in **Admin ->
Diagnostics** to reset the circuit immediately without an IIS recycle.

---

## 26. Windows Authentication Deployment

The app supports a **second IIS site** running Windows Authentication (Kerberos/NTLM) alongside the primary Entra ID site. Both sites share the same database, same cluster registry, and the same app binaries.

| Site | URL | Authentication | Typical users |
| --- | --- | --- | --- |
| Primary | `https://azlmgmt.yourdomain.com` | Entra ID (SSO) | Cloud/external users, MFA required |
| Windows Auth | `http://azlmgmt-win.yourdomain.com` (HTTP by default) | Kerberos/NTLM | Domain-joined machines, no MFA prompt |

> **HTTPS on the Windows Auth site:** HTTP is the default. Run
> `Add-HttpsBinding.ps1 -SiteName AZLManagementWinAuth` once a certificate is
> available to enable HTTPS.

### How sign-in works

When you browse to the Windows Auth URL from a **domain-joined machine**, your
browser automatically supplies your Kerberos ticket — no sign-in prompt appears.
On a non-domain machine the browser will show an NTLM username/password prompt.

### Access control

The Windows Auth site uses **AD Security Group SIDs** (not Entra Object IDs) to
define the three access levels:

| Level | AD group SID set in `appsettings.WinAuth.json` | Access |
| --- | --- | --- |
| HciRead | `Groups:HciRead` SID | Read-only cluster data |
| HciOperate | `Groups:HciOperate` SID | Read + VM/node operations |
| HciAdmin | `Groups:HciAdmin` SID | Full access including admin pages |

To get an AD group's SID, run on any domain controller:

```powershell
(Get-ADGroup "YourGroupName").SID.Value
# Returns: S-1-5-21-...-xxxx
```

Then paste the SID into `C:\apps\azlmgmt\appsettings.WinAuth.json` on the app
server.

### Fine-grained RBAC

The Windows Auth site runs with **RBAC pass-through** enabled
(`Rbac:ForcePassThrough = true`). This means the custom roles and patterns
configured in [Admin - Custom Roles](#23-admin--custom-roles-rbac) do **not**
apply on the Windows Auth site. Access is controlled solely by the three flat
group policies above.

This is intentional — the custom RBAC `RoleAssignments` table uses Entra group
OIDs. If you need per-resource or pattern-based RBAC on the Windows Auth site,
see the developer documentation (BACKLOG-9, Option B) for the upgrade path.

### Limitations on the Windows Auth site

| Feature | Availability |
| --- | --- |
| All WinRM-based pages (VMs, Nodes, Storage, Network, Events, etc.) | Fully functional |
| Arc Registration status | Functional (WinRM data only) |
| Azure Arc ARM enrichment (Arc Machines, Extensions, Cluster Extensions) | Not available. Requires an Entra token. |
| Custom RBAC roles and name-pattern filtering | Bypassed. Flat group policies only. |
| Audit log | Shared with Entra site — all actions logged normally |

Users who need the full Arc ARM data (extension upgrade buttons, Arc machine
status) should use the primary Entra ID site.

### Setup (administrator)

The Windows Auth site is set up by running `Setup-IIS-WinAuth.ps1` on the app
server **after** `Setup-IIS.ps1` and the first `Deploy-ToIIS.ps1` deploy have
already been completed.

```powershell
# On the app server, run as Domain Admin
.\scripts\Setup-IIS-WinAuth.ps1
```

The script:

1. Creates the `AZLManagementWinPool` app pool (same gMSA identity as the Entra site)
2. Sets `ASPNETCORE_ENVIRONMENT = WinAuth` on the pool so the overlay config is loaded
3. Creates the `AZLManagementWinAuth` IIS site on **port 80** (HTTP) pointing at `C:\apps\azlmgmt`
4. Disables Anonymous Authentication and enables Windows Authentication on the site
5. Registers `HTTP/azlmgmt-win.yourdomain.com` and `HTTP/azlmgmt-win` SPNs on
   the gMSA (required for Kerberos)

After running the script:

1. Populate AD group SIDs in `C:\apps\azlmgmt\appsettings.WinAuth.json`  
   *(Leave all three values empty to allow any authenticated domain user.
   Safest starting point)*
2. Verify `AllowedHosts` in `C:\apps\azlmgmt\appsettings.json` includes
   `azlmgmt-win.yourdomain.com`. Both hostnames must be listed or the app
   returns HTTP 400
3. Add a DNS A record: `azlmgmt-win.yourdomain.com` → server IP
4. Run `scripts\Install.ps1` once to deploy the app binaries if not done already
   (or `Install.ps1 -Upgrade` if you already have a previous version installed)
5. Test from a domain-joined machine: `http://azlmgmt-win.yourdomain.com/`
6. *(Optional)* Run `Add-HttpsBinding.ps1 -SiteName AZLManagementWinAuth` for HTTPS

### Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `ERR_CONNECTION_REFUSED` | Site bound to wrong port, or Default Web Site competing on port 80 | Check IIS bindings. Site must be on port 80 (or 443 for HTTPS). Stop Default Web Site if needed. |
| Credential prompt loops — never accepts password | Missing HTTP SPNs on gMSA (`SEC_E_NO_CREDENTIALS`) | Run `setspn -S HTTP/azlmgmt-win.yourdomain.com DOMAIN\azlmgmt-svc$` and `setspn -S HTTP/azlmgmt-win DOMAIN\azlmgmt-svc$`. Then recycle `AZLManagementWinPool`. |
| `HTTP 400 Bad Request - Invalid Hostname` | `AllowedHosts` in `appsettings.json` does not include the WinAuth hostname | Add `azlmgmt-win.yourdomain.com` to `AllowedHosts` in `appsettings.json`. `Deploy-ToIIS.ps1` will keep it in sync. |
| Prompt loop only on HTTPS (not HTTP) | `UseHttpsRedirection()` redirects HTTP→HTTPS; IIS re-challenges on the redirected HTTPS connection | Already fixed in code. Ensure you are running the latest deployed version. |
| `401.2 Unauthorized` with no prompt | `useAppPoolCredentials` not set. IIS tries the machine account key, not the gMSA. | Run `Deploy-ToIIS.ps1` (step 8 re-applies this setting) or set manually in IIS Manager. |

---

## 27. Admin — Diagnostics & Background Collector

**Route:** `/admin/debug-perf`  
**Access required:** HciAdmin only

The Diagnostics page has three panels.

---

### Background Collector Health

Shows the current state of the **background poller** — the in-process service that
periodically connects to each registered cluster over WinRM/CIM and writes VM
state, node health, cluster info, cluster roles, solution updates, storage
pools, virtual disks, physical disks, and Arc registration data (9 data types)
to the local SQLite database. Pages load instantly from this cache rather than
waiting for a live WinRM call on every visit.

| Column | Description |
| --- | --- |
| Cluster | Cluster name |
| Status | Green = OK · Orange = recent failures · Red = circuit open |
| Last Success | Time of the last successful poll, with age (e.g. `14:32:01 (48s ago)`) |
| Failures | Consecutive failure count since the last success |
| Last Message | Error text when in a failure state; green *"Collected successfully (N
ms, N calls)"* when the last poll was clean. Clears automatically after the
next successful poll. |

**Status values:**

| Status | Meaning |
| --- | --- |
| 🟢 OK | Last poll succeeded; no consecutive failures |
| 🟠 Degraded (N fails) | Polls are partially failing; circuit still closed |
| 🔴 Circuit open until HH:mm:ss | Too many consecutive failures — poller is skipping this cluster until the retry time |
| ⚫ Never polled | App just started; first poll hasn't run yet (~15 s after startup) |

**Circuit breaker reset:** Click the **Reset** button next to the circuit-open
row in the health table. This resets the poller retry state immediately and
allows it to reconnect without an IIS recycle. Recycling `AZLManagementPool` in
IIS Manager also resets the circuit but causes all in-flight requests to
restart.

**Collector settings** are configurable in **Admin -> Settings** under the
*Background Collector* group:

| Setting | Default | Description |
| --- | --- | --- |
| Enabled | `true` | Master on/off switch |
| Min Poll Interval (s) | `120` | Minimum time between polls for any data type |
| Auto Interval | `true` | Scales interval up with cluster count to keep WinRM load constant. |
| Max Concurrent Polls | `3` | Maximum clusters polled simultaneously |
| VM Interval Multiplier | `1` | VMs polled every 1x min interval (~2 min) |
| Node Interval Multiplier | `2` | Nodes polled every 2x min interval (~4 min) |
| Info/Roles Multiplier | `5` | Cluster info and roles polled every 5x min interval (~10 min). |
| Updates Multiplier | `20` | Solution updates polled every 20x min interval (~40 min). |
| Storage Pool Multiplier | `10` | Storage pools polled every 10x min interval (~20 min; uses CIM). |
| Physical Disk Multiplier | `20` | Physical disks polled every 20x min interval (~40 min; uses CIM). |
| Arc Info Multiplier | `30` | Arc registration data polled every 30x min interval (~60 min). |
| History Retention (days) | `3` | How long snapshot history rows are kept before pruning |
| Circuit Breaker Threshold | `3` | Consecutive failures before the circuit opens |
| Circuit Breaker Timeout (s) | `300` | How long the circuit stays open before auto-retry |

---

### PS / WinRM Call Log

A rolling buffer of the last 500 PowerShell/WinRM calls made by the app.
Includes both background collector calls and live page calls. Useful for
diagnosing slow pages, credential failures, or unexpected empty results.

| Column | Description |
| --- | --- |
| Time | Timestamp to millisecond precision |
| Cluster | Cluster the call was made against |
| Method | Service method called (green = success, red = had PS errors) |
| Duration | End-to-end time in ms — amber ≥ 2 s, orange ≥ 5 s |
| Rows | Result row count returned |
| Error | First PS error stream message, if any |

Rows with PS errors are highlighted with a dark red background. The log
auto-refreshes every 5 seconds while the page is open. Method and Error columns
now wrap full text instead of truncating to a single line, and the grid scrolls
horizontally if needed on smaller screens. Click **Clear** to flush the buffer.

---

### Raw Get-ClusterPerf Diagnostic

Runs a raw `Get-ClusterPerf` PowerShell script against a selected cluster and
dumps all returned series names, values, and unit enums. Used by developers and
administrators to diagnose missing or unexpected performance metrics on the
Storage QoS / VM Performance pages.

Select a cluster and target type (ClusterNode / Volume / VM), then click **▶ Run Diagnostic**.

---

### Database schema migration (existing installations)

If you are upgrading from a version that did not include the background
collector, the three collector tables must be added to the existing `app.db`
manually. `EnsureCreated` only runs against an empty database and will not
modify an existing file.

**Step 1 — Install sqlite3.exe on the IIS server**

Download from **<https://www.sqlite.org/download.html>** - *Precompiled Binaries
for Windows* - `sqlite-tools-win-x64-*.zip`. Extract and copy `sqlite3.exe` to
`C:\Windows\System32` (or anywhere on the server PATH).

```powershell
# Alternative: winget
winget install SQLite.SQLite

# Alternative: Chocolatey
choco install sqlite
```

**Step 2 — Run the migration SQL**

```powershell
$db = "C:\apps\azlmgmt-data\app.db"
sqlite3.exe $db @"
CREATE TABLE IF NOT EXISTS LatestSnapshots (
    Id INTEGER PRIMARY KEY AUTOINCREMENT,
    ClusterName TEXT NOT NULL,
    DataType TEXT NOT NULL,
    JsonData TEXT NOT NULL,
    CollectedAt TEXT NOT NULL,
    CollectDurationMs INTEGER NOT NULL DEFAULT 0,
    UNIQUE(ClusterName, DataType)
);
CREATE TABLE IF NOT EXISTS SnapshotHistories (
    Id INTEGER PRIMARY KEY AUTOINCREMENT,
    ClusterName TEXT NOT NULL,
    DataType TEXT NOT NULL,
    JsonData TEXT NOT NULL,
    CollectedAt TEXT NOT NULL,
    CollectDurationMs INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX IF NOT EXISTS IX_SnapshotHistories_Cluster
    ON SnapshotHistories (ClusterName, DataType, CollectedAt);
CREATE TABLE IF NOT EXISTS CollectorHealths (
    Id INTEGER PRIMARY KEY AUTOINCREMENT,
    ClusterName TEXT NOT NULL,
    LastSuccessAt TEXT,
    LastFailureAt TEXT,
    LastError TEXT,
    LastPollDurationMs INTEGER NOT NULL DEFAULT 0,
    LastPollCallCount INTEGER NOT NULL DEFAULT 0,
    ConsecutiveFails INTEGER NOT NULL DEFAULT 0,
    IsCircuitOpen INTEGER NOT NULL DEFAULT 0,
    CircuitOpenUntil TEXT,
    UNIQUE(ClusterName)
);
"@
```

**Step 2b — Add IsDisabled column to Clusters table**

If you are upgrading from a version before cluster disable was added, add the
new column. The command is safe to run on any install. It is silently ignored if
the column already exists.

```powershell
sqlite3.exe $db "ALTER TABLE Clusters ADD COLUMN IsDisabled INTEGER NOT NULL
DEFAULT 0;" 2>&1 | Out-Null
```

**Step 3 — Verify**

```powershell
sqlite3.exe $db ".tables"
# Output should include: CollectorHealths  LatestSnapshots  SnapshotHistories

sqlite3.exe $db ".indexes"
# Output should include: IX_SnapshotHistories_Cluster
```

**Step 4 — Recycle the app pool**

Recycle `AZLManagementPool` in IIS Manager, or:

```powershell
Invoke-Command -ComputerName azlmgmt.yourdomain.com -ScriptBlock {
    Import-Module WebAdministration
    Restart-WebAppPool AZLManagementPool
}
```

The background collector starts ~15 seconds after startup. Confirm data is flowing after 30 seconds:

```powershell
sqlite3.exe $db "SELECT ClusterName, DataType, CollectedAt FROM LatestSnapshots;"
sqlite3.exe $db "SELECT ClusterName, ConsecutiveFails, IsCircuitOpen FROM CollectorHealths;"
```

---

*For deployment and infrastructure documentation, see [IIS-Deployment.md](IIS-Deployment.md).*  
*For developer and architecture documentation, see [../.github/copilot-instructions.md](../.github/copilot-instructions.md).*

> **Maintainers:** when adding a new page or feature, update both this file
> (`docs/USER-GUIDE.md`) and `.github/copilot-instructions.md` as part of the
> same commit. The new-page checklist in `copilot-instructions.md` lists both
> as required steps.

---

## 28. All Clusters — Dashboard

**Route:** `/status`  
**Access required:** HciAccess (or higher)

The **All Clusters** page provides a **zero-WinRM, read-only overview of all
registered clusters** in a single page. All data comes from the background
collector's database snapshots. No live WinRM connections are made when the page
loads.

---

### Summary Pills

A row of coloured pills at the top of the page shows totals across all clusters:

| Pill | What it counts |
| --- | --- |
| VMs Running | Total VMs in Running state across all clusters |
| VMs Off | Total VMs in Off state |
| Nodes Up | Total cluster nodes reported Up |
| Health Faults | Total active health faults (red if > 0) |
| Updates Available | Total clusters with at least one pending solution update |
| Clusters | Total registered clusters included in the view |

---

### Cluster Table

One row per cluster. Columns:

| Column | Description |
| --- | --- |
| Cluster | Cluster name, hyperlinked to its `/clusters/{name}/overview` page |
| VMs | Running / Off / Paused counts |
| Nodes | Nodes Up / Total (coloured dot: green = all up, orange = some down,
        red = majority down) |
| Health | Fault summary: Critical / Warning count with traffic-light dot; green
        if no faults |
| Updates | Failed / In-progress / Available count / Current (all-green) |
| Collector | Status dot from the background collector health record |
| Last Poll | Time since the last successful collector run (full timestamp on
            hover tooltip) |

Click a cluster name to navigate directly to its Overview page.

---

### Snapshot Freshness Grid

A collapsible section (collapsed by default) showing a grid of **9 data types× all clusters**. Each cell shows a coloured dot and age label for that
cluster's most recent snapshot of that type.

| Dot colour | Meaning |
| --- | --- |
| 🟢 Green | Fresh — age is less than 50% of the stale threshold |
| 🟠 Orange | Ageing — age is between 50% and 100% of the threshold |
| 🔴 Red | Stale — age exceeds the stale threshold |
| ⚫ Grey | No snapshot exists yet |

**Stale thresholds per data type:**

| Type | Threshold |
| --- | --- |
| VMs | 10 minutes |
| Nodes | 15 minutes |
| Cluster Info | 30 minutes |
| Cluster Roles | 30 minutes |
| Storage Pools | 1 hour |
| Virtual Disks | 1 hour |
| Physical Disks | 2 hours |
| Solution Updates | 2 hours |
| Arc Registration | 4 hours |

Click **▼ Snapshot Freshness** / **▶ Snapshot Freshness** to expand or collapse the grid.

---

### Use Cases

- **Morning health check:** Open the All Clusters page before starting work to see at a glance if any cluster has faults, stale data, or collector problems.
- **Collector monitoring:** The Collector column and freshness grid immediately
  show which clusters have polling problems without navigating to each cluster
  individually.
- **Pre-maintenance scan:** Confirm all nodes are Up and no updates are failing
  before scheduling a maintenance window.
- **Alternative to individual cluster browsing:** For read-only stakeholders who
  need a high-level view, the All Clusters page may be sufficient without ever
  visiting a per-cluster page.

> **Note:** The All Clusters page only reflects data already collected by the
> background collector. If a cluster was added recently and has not been polled
> yet, it will show no data in the table until the first successful poll
> completes.

---

## 28a. Fleet VM Status

**Route:** `/status/vms`  
**Access required:** HciAccess

Accessible via **VM Status** in the **Monitoring** group in the sidebar (or from the All Clusters Dashboard).

Provides a **cross-cluster VM table** drawn entirely from background-collector
snapshots. No live WinRM is used. Shows every virtual machine across all
registered clusters on a single page.

### Summary pills

| Pill | Meaning |
| --- | --- |
| Running | VMs currently in Running state |
| Off | VMs currently powered off |
| Other | VMs in any other state (Saved, Paused, etc.) |
| Total | All VMs across all clusters |

Click a pill to filter the table to that state.

### VM table columns

| Column | Description |
| --- | --- |
| Name | VM display name |
| State | Current power state with a traffic-light dot |
| Cluster | Cluster the VM belongs to (links to cluster Overview) |
| Node | Current host node |
| CPU% | Last-sampled CPU usage percentage |
| Memory (GB) | Assigned memory in GB |

The table supports client-side search (Name / Cluster / Node) and is sortable by any column.

---

## 28b. Fleet Update Status

**Route:** `/status/updates`  
**Access required:** HciAccess

Accessible via **Update Status** in the **Monitoring** group in the sidebar.

Summarises the solution-update state for every registered cluster. Prefers a
live Azure Resource Manager (ARM) read per cluster (fast, not a WinRM call);
falls back to the background collector's last snapshot when ARM isn't configured
or the cluster has no Azure Arc info yet.

### New layout (simplified triage view)

The page now uses a cleaner triage-first layout:

- A single global filter band (search plus installed-version filter)
- Optional **Show advanced** controls for update scope, run-state bucket, and rows per page
- Compact status pills for quick filtering
- A single primary cluster table
- Optional **Show update run details** panel for run-level metrics and run-detail rows

This keeps all prior filtering and drilldown capability while reducing default visual density.

### Saved Views

The same **All Clusters / My Favourites / personal / shared views** bar from the All Clusters
Dashboard is available here too. Views are shared between the two pages, so a view you (or an
administrator) create on one page is immediately available on the other. Click a view pill to
narrow the table to just those clusters. It combines with the state pills and filters, rather
than replacing them. Dynamic query views (built from the condition builder on the All Clusters
page) are All-Clusters-only and appear disabled here.

### Summary pills

| Pill | Meaning |
| --- | --- |
| All Clusters | Every registered cluster you have access to |
| Failed | Clusters where the last update attempt failed |
| In Progress | Clusters currently downloading, health-checking, or installing an update |
| Available | Clusters with one or more updates ready to install |
| Current | Clusters with no pending action — up to date |
| No Data | Clusters with no snapshot collected yet |

Click a pill to filter the table to that state. The search box filters by cluster name, SBE
version, or update name/version.

### Run-level summary filters

Below the main state pills, the page shows compact run-level summary filters:

| Overview item | Meaning |
| --- | --- |
| Feature Ready | Clusters with a Feature Update ready to install |
| Cumulative Ready | Clusters with a Cumulative Update ready to install |
| Needs SBE First | Clusters whose visible Feature or Cumulative path requires a higher SBE version before it can proceed |

These pills are clickable and act as additional filters.

The page also shows current installed solution-bundle versions in the version filter. Selecting
one narrows the table to clusters currently on that version.

### Update run details panel (optional)

Use **Show update run details** to open the optional run-details panel. It includes:

- Run-state metric tiles (In Progress, Ready, Completed, Failed, Blocked, Needs SBE first)
- Success-rate percentage for the current filter scope
- A run-details table with current step, elapsed step time, run started time, and error/context details

Hide this panel when you only need high-level triage from the main cluster table.

### Cluster table

One row per cluster showing:

| Column | Description |
| --- | --- |
| Cluster | Cluster name (links to that cluster's Solution Updates page) |
| SBE Version | Currently installed Solution Builder Extension (OEM hardware update package) version, with vendor/model as subtext. Shows a dash when ARM isn't configured or the cluster has no Arc info. |
| Feature Update | The most relevant Feature Update for this cluster — a pending one (Ready/In Progress/Failed) if it exists, otherwise the most recently installed Feature Update. A ⚠ icon appears when the update needs a prerequisite (e.g. an SBE update) installed first — hover for details. |
| Cumulative Update | Same pattern as Feature Update, scoped to Cumulative Update releases. |
| Scheduled Start | Next pending scheduled install time for this cluster, if one has been scheduled |

Feature and Cumulative updates are shown side by side because a cluster can have both available at
the same time — some environments choose to stay on the Cumulative path and skip Feature Updates,
or vice versa. Expand the row (▶) to see quality/SBE updates and older installed versions.

---

## 28c. Update Schedules

**Route:** `/schedules`  
**Access required:** HciAccess (view) · HciAdmin (create/cancel)

Accessible via **Update Schedules** in the **Monitoring** group in the sidebar.

Allows operators and administrators to plan and track scheduled solution-update windows.

### Schedule table

| Column | Description |
| --- | --- |
| Cluster | Target cluster name |
| Update package | The update selected for this schedule |
| Scheduled for | Date and time the update is planned to start (local time) |
| Status | Pending / In Progress / Completed / Cancelled / Failed |
| Created by | UPN of the user who created the schedule |

### Creating a schedule

1. Click **+ New Schedule**.
2. In the modal: select the target **Cluster**, choose the **Update package**, and pick the **Date / Time**.
3. Click **Create**. The schedule is saved to the database and appears in the table.

The background collector will trigger the update run at the scheduled time. The status column updates automatically as the run progresses.

### Cancelling a schedule

Click **Cancel** on any schedule in Pending state. The action is audit-logged.

> **Note:** Schedules in In Progress, Completed, Failed, or already-Cancelled states cannot be cancelled.

---

## 29. Admin — Alerts

**Route:** `/admin/alerts`  
**Access required:** HciAdmin (view and manage rules) · `Op.Acknowledge` to acknowledge fired alerts

The Alerts page has two sections: **Alert Rules** (top) and **Alert History** (bottom).

---

### Alert Rules

Lists every configured alert rule. Click **+ New Rule** to create one, or the **Edit** / **Delete** buttons on any row to modify or remove an existing rule.

#### Rule fields

| Field | Description |
| --- | --- |
| **Name** | Display name shown in the history table and in email/Teams notifications |
| **Cluster** | Cluster this rule applies to, or `*` to apply to all clusters |
| **Rule Type** | One of the available rule types — see below |
| **Severity** | `Critical` (red) or `Warning` (orange). Reflected in notification
              colour. |
| **Threshold** | Type-specific. For most rules: minimum count. For **Node RDP Enabled Too Long**: maximum allowed enabled hours before firing. |
| **Cooldown (mins)** | Minimum minutes between repeated notifications for
                      the same rule and cluster. Prevents alert floods.
                      **Acknowledging an alert resets the cooldown**. The next
                      firing sends a fresh notification. |
| **Webhook URL** | Optional - Teams incoming webhook URL for this rule only.
                  Overrides the global webhook URL in Settings. Leave blank to
                  use the global URL. |
| **Email To** | Optional - email recipient(s) for this rule only
             (comma-separated). Overrides the global `Smtp:ToAddress` in
             Settings. Leave blank to use the global address. |
| **VM Name Pattern** | **VMUnexpectedStop / Unclustered VMs / Replication
                      Unhealthy** - glob filter on VM names. Supports `*` (any
                      sequence) and `?` (single character), case-insensitive.
                      Leave blank to alert on all matching VMs. Examples:
                      `PROD-*`, `*-SQL-*`. Shown as a hint in the Cluster column
                      when set. |
| **Enabled** | Toggle a rule on/off without deleting it |

#### Rule types

| Type | What triggers it |
| --- | --- |
| **Health Fault** | One or more active health faults on the cluster (from
                 `Get-HealthFault`). Threshold controls how many faults are
                 required before firing. |
| **Node Offline** | Any cluster node moves to a state other than `Up`. Fires
               independently for each affected node. |
| **Cluster Unreachable** | The background poller's circuit breaker trips. The
                        cluster is unreachable for consecutive poll cycles. |
| **VM Stop** | One or more VMs transition to the `Off` state unexpectedly
           (not triggered by a user action through the app). Use the
           `VmNamePattern` field to limit which VMs trigger the rule. |
| **High Memory Process Per Host** | A single process on any cluster host is
                                   using more Private Bytes than the configured
                                   threshold (entered in GB in the rule editor).
                                   Requires the **Process Insights** feature to be
                                   enabled for the cluster (Admin -> Clusters). The
                                   **Process Exclude Pattern** field (reuses the VM
                                   Name Pattern input) excludes matching process
                                   names from firing the alert. Defaults to
                                   `vmwp.exe` so large-VM worker processes, already
                                   visible on the Virtual Machines page, don't
                                   create noise. |
| **CSV Save-VM Space Risk** | A Cluster Shared Volume would fall below a
                            safety-margin percentage of free space (Threshold,
                            default 10%) if every VM hosted on it were saved
                            (Save-VM) at the same time. E.g. a UPS-triggered
                            shutdown or planned maintenance. Required space per VM
                            is its current memory usage (or Maximum/Startup when
                            not running) plus a 10% overhead estimate. |
| **Node RDP Enabled** | One or more nodes currently have Remote Desktop
                      enabled. The background collector reads the real RDP
                      setting from every node (about every 10 minutes), so RDP
                      switched on outside this app (console, GPO, scripts) is
                      detected too. Alert text names who enabled it when it was
                      done through this app (Nodes page, API or MCP) and says
                      "outside this app" otherwise. |
| **Node RDP Enabled Too Long** | A node has had RDP enabled longer than the
                               configured threshold in hours (default 4),
                               measured from when it was enabled through this app
                               or, for out-of-band changes, from when the
                               collector first saw it enabled. Use this to
                               enforce temporary-only RDP access. |

> **Unclustered VM grace:** The Unclustered VMs rule uses a global grace timer
> from `Admin -> Settings -> Cluster Management -> Unclustered VM Grace
> (minutes)` (default 15). A VM must remain unclustered for at least that many
> minutes before it counts toward the alert threshold.

> **Health Fault threshold:** Setting threshold to `1` (default) fires on any
> fault. Setting it to `3` requires at least 3 simultaneous faults. Use a
> threshold of `1` for production clusters where any fault is actionable.

#### Channels — how alerts are delivered

Each rule fires through **both** channels simultaneously if both are configured. If a specific rule overrides a channel setting, the override takes precedence over the global setting.

| Channel | Global setting location | Per-rule override field |
| --- | --- | --- |
| Teams webhook | Admin → Settings → `Alerting:TeamsWebhookUrl` | Rule **Webhook URL** field |
| Email (SMTP) | Admin → Settings → `Smtp:ToAddress` | Rule **Email To** field |
| Splunk (real-time) | Admin -> Settings -> `Alerting (Splunk)`. See
                     [22b](#22b-admin--direct-alerting-splunk--log-analytics) | None (global only) |
| Log Analytics (real-time) | Admin -> Settings -> `Alerting (Log Analytics)`.
                           See [22b](#22b-admin--direct-alerting-splunk--log-analytics) | None (global only) |

The Splunk and Log Analytics channels additionally respect their own **Minimum
Severity** setting. A rule's alert is only forwarded to that channel if its
Severity meets or exceeds the channel's configured minimum.

Each channel can also be turned off independently without losing its
configuration: **Enable Teams Delivery** (Alerting group), **Enable Email
Delivery** (Email Alerting (SMTP) group), and the **Splunk/Log Analytics Alert
Delivery Enabled** toggles under their own groups. Flipping one of these to
`false` stops that channel's live alert delivery while leaving its webhook URL,
SMTP credentials, HEC token, etc. untouched. Flip it back to `true` to resume
with the exact same settings. (Email's **Send Test Email** button always attempts
delivery regardless of this toggle, so you can still verify SMTP credentials
while email alerting is temporarily disabled.)

If neither a per-rule override nor the global setting is configured, that channel
is silently skipped for the rule. No error is shown. Configure at least one
channel in Admin -> Settings before creating rules.

---

### Alert History

Shows the last 200 fired alert events. Use the filter dropdowns to narrow by cluster, rule type, or outcome.

#### History columns

| Column | Description |
| --- | --- |
| Time | UTC timestamp when the alert fired |
| Cluster | Cluster that triggered the alert |
| Rule | Rule name |
| Type | Rule type badge |
| Severity | Critical / Warning |
| Message | Short description of what triggered the alert |
| Outcome | `Sent` — at least one channel delivered successfully · `Failed` — all channels failed · `Suppressed` — within cooldown window |
| Ack | Acknowledgement status — see below |

#### Filtering

Three dropdowns in the toolbar filter by Cluster, Rule Type, and Outcome. Click **Refresh** to re-query.

---

### Acknowledging Alerts

Users with the `Op.Acknowledge` permission on the `AlertRules` resource type can acknowledge fired alerts directly from the history table.

**To acknowledge an alert:**

1. Locate the entry in the Alert History table. Unacknowledged `Sent` entries show an **Ack** button in the Ack column.
2. Click **Ack** — a modal appears with an optional free-text note field.
3. Enter a note (e.g. `"Investigated — storage rebalancing, expected"`) and click **Acknowledge**.

Acknowledged entries show a green check mark in the Ack column. Hover over the check to read the note.

**Effect on cooldown:** Acknowledging an alert resets the cooldown timer for that rule on that cluster. The next occurrence of the same alert condition will trigger a fresh notification immediately, rather than being suppressed by the previous event's cooldown. This is intentional — it prevents an operator from dismissing an alert and then missing a recurrence.

#### Who can acknowledge

By default, the `Cluster Admin` role includes `Op.Acknowledge` on `AlertRules`. To grant acknowledgement to other roles, add the `Acknowledge` operation to the `AlertRules` resource type in Admin → Custom Roles.

---

### Maintenance Windows

> **Note:** Maintenance windows suppress alert notifications without requiring individual alert rules to be disabled.

Configured in **Admin → Maintenance** (accessible from the Admin menu). During a maintenance window:

- The background poller continues collecting data normally.
- `AlertEngine` evaluates rules normally.
- Notification delivery (Teams webhook + email) is suppressed for any cluster inside its maintenance window.
- Alert history entries are still written with outcome `Suppressed (maintenance)`.

This prevents alert floods during planned maintenance (node firmware updates, storage rebalancing, update runs) without needing to disable and re-enable rules.

Expired/inactive **one-time** maintenance windows can be automatically deleted by the nightly cleanup job using `Admin -> Settings -> Maintenance Windows -> Expired Window Auto-Delete`. Recurring schedule occurrences are managed separately.

Nightly auto-delete runs and manual **Run prune now** actions are written to the audit log. The entry includes the purge action name, outcome, item count removed, and the retention/cutoff context used for that run.

**Actions available on each row:**

| Button | When shown | Effect |
| --- | --- | --- |
| **Deactivate** | Active/running windows and scheduled-future windows only | Immediately marks the window inactive — no further notifications are suppressed |
| **Edit** | All active windows (running or scheduled) | Opens a modal pre-populated with the current cluster, start/end times, and reason — save to apply changes |
| **Delete** | Always | Permanently removes the row from the database |

---

### RBAC for Alerts

| Permission | What it controls |
| --- | --- |
| `AlertRules → View` | Can see the Alerts page, rules list, and history |
| `AlertRules → Configure` | Can create, edit, and delete alert rules |
| `AlertRules → Acknowledge` | Can acknowledge fired alert history entries |

HciAdmin users always have all three permissions. Non-admin users need a custom role with the appropriate operations assigned on the `AlertRules` resource type.

---

## 30. Reports

The **Reports** section in the left navigation (visible when no cluster is selected) provides cross-cluster reporting from the audit log and background collector. It contains three pages:

---

### 30a. Activity Report (`/reports/activity`)

The Activity report consolidates **all audited cluster and VM operations** into a single, filterable view. Instead of separate reports per resource type, you have one page and pick what you want to see via the filter bar.

**Filters available:**

| Filter | Options |
| --- | --- |
| Cluster | All clusters or a specific registered cluster |
| Resource Type | All / Virtual Machines / Cluster Nodes / Cluster Roles / Cluster Administration |
| Resource Name | Free-text filter — matches VM names, node names, role names, etc. |
| Action | Context-sensitive — selecting a Resource Type narrows the action list to that type's actions only |
| Outcome | All / Success only / Failures only |
| From / To | Date range (UTC) |

**Selecting a Resource Type automatically filters the Action dropdown** — e.g. choosing *Virtual Machines* shows only VM actions (Start, Stop, Restart, etc.); choosing *Cluster Nodes* shows Pause/Resume/Failback.

**Actions covered per resource type:**

| Resource Type | Actions |
| --- | --- |
| Virtual Machines | Start, Stop, Restart, Suspend, Live Migrate, Configure CPU, Configure Memory, Resize Disk |
| Cluster Nodes | Pause/Drain, Resume, Failback |
| Cluster Roles | Start Role, Stop Role, Move Role |
| Cluster Administration | Add Cluster, Update Cluster, Delete Cluster, Enable (Online), Disable (Offline) |

Click **Search** to run the query (up to 1,000 rows). Click **CSV** to export the current result set.

> **Tip:** Leave all filters blank and click Search to see all recent activity across every cluster. Use the Resource Type and date range filters to build a targeted audit trail.

---

### 30b. Health Faults (`/reports/cluster-health`)

Historical record of health faults detected across all clusters. Each row represents a point in time where the background collector recorded a non-empty fault state.

The report includes a **Source** column so you can quickly see whether captured faults were sourced from WinRM data paths (and, when available in future snapshots, Insights-backed paths).

Use the cluster dropdown and severity filter to narrow the view, and export to CSV for incident records.

---

### 30c. Snapshot Freshness (`/reports/snapshot-freshness`)

Shows how recently each data type (VMs, Nodes, Arc, Storage, etc.) was collected by the background poller for every cluster. Colour coding indicates freshness relative to the expected collection interval:

- Green — fresh (collected within the expected window)
- Orange — slightly stale (1–2x the expected interval)
- Red — very stale (2x or more)
- Grey — never collected

Use this page to diagnose collector problems before investigating WinRM connectivity.
