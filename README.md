<div align="center">

# 🏭 SCCM OSD Deployment Kit

**User-driven Windows 11 deployment for SCCM/MECM — interactive wizards, pre-staging, post-OSD enrollment, and reporting in one toolkit.**

[![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-blue?style=flat-square&logo=powershell&logoColor=white)](https://learn.microsoft.com/en-us/powershell/)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-lightgrey?style=flat-square)](#%EF%B8%8F-requirements)
[![SCCM](https://img.shields.io/badge/SCCM-MECM%20CB%201902%2B-orange?style=flat-square)](#-overview)
[![CI](https://github.com/mabdulkadr/SCCM-OSD-Deployment-Kit/actions/workflows/ci.yml/badge.svg)](https://github.com/mabdulkadr/SCCM-OSD-Deployment-Kit/actions)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

</div>

---

## 📋 Overview

The SCCM OSD Deployment Kit adds WPF wizards and deployment automation to a Microsoft Configuration Manager (SCCM/MECM) Windows 11 task sequence. It is a folder of PowerShell scripts and needs no extra binaries or XML configuration files.

The toolkit covers on-site installs, remote deployments where a device is pre-staged, and in-place upgrades. Compared with UI++ and TsGui, it needs no compiled executable or XML config, includes pre-staging and post-OSD enrollment, and ships an RBAC (role-based access control) role for helpdesk staff.

### Toolkit comparison

| Feature | This Toolkit | UI++ | TsGui |
|---------|--------------|------|-------|
| **Setup** | Copy folder | Compiled EXE + XML | Module + XML |
| **Configuration** | CLI parameters | XML-based | XML-based |
| **WinPE Support** | Native .NET LDAP (no ADSI) | Requires components | Requires components |
| **Pre-Staging** | ✅ Built-in (REST API) | ❌ Not included | ❌ Not included |
| **Post-OSD Enrollment** | ✅ Built-in (Entra, MDM, Co-mgmt) | ❌ Not included | ❌ Not included |
| **RBAC Role Included** | ✅ Yes | ❌ Manual | ❌ Manual |

---

## ✨ Features

* Interactive WPF wizards for user-driven Windows 11 deployment in WinPE
* Remote device pre-staging through the SCCM AdminService REST API
* Silent post-OSD enrollment and HTML reporting

---

## 📸 Screenshots

![Deployment Wizard — interactive OSD wizard running in WinPE](images/DeploymentWizard.png)

*Deployment Wizard: domain sign-in, computer name, OU selection, software picks, and language, all collected before the task sequence continues.*

![SCCM OSD Pre-Staging Tool — helpdesk GUI for remote device registration](images/SCCM-OSD-PreStaging.png)

*Pre-Staging Tool: registers bare-metal devices in the SCCM database before they ever arrive on-site, via the AdminService REST API.*

---

## 🎯 Deployment Scenarios

The toolkit supports three scenarios:

| Scenario | When to Use | What Happens |
|----------|-------------|--------------|
| 🖥️ **On-Site Installation** | Empty device, technician at the machine | Tech boots device → wizard collects info → auto installs |
| 📡 **Remote Deployment** | Tech at office, employee at remote location | Tech pre-stages device → employee boots from network → full auto deploy |
| ⬆️ **In-Place Upgrade** | Existing OS needs upgrade to 25H2 | Auto-detects language → preserves files/apps → silent upgrade |

### Scenario 1: On-Site Installation

```text
1. Device boots from PXE/network media
2. WinPE loads → Deployment Wizard appears
3. Technician:
   - Signs in with domain credentials
   - Enters computer name, selects OU, picks software
   - Selects language (English or Arabic)
   - Clicks Deploy
4. From this point → everything is automatic:
   - Partition disk → Apply OS → Install drivers
   - Domain join → SCCM client → Applications
   - Post-OSD: Time sync → IPv6 → Entra ID → Intune → Co-management
5. Device ready for the end user
```

### Scenario 2: Remote Deployment

```text
1. Helpdesk tech runs the Pre-Staging Tool from the office:
   - Enters MAC address, computer name, OU, software, language
   - Clicks Pre-Stage → device registered in the SCCM database
2. Instructs the employee to PXE boot the device
3. From the employee's perspective:
   - Selects the deployment option
   - Everything else is automatic (same as Scenario 1)
```

### Scenario 3: In-Place Upgrade

```text
1. User opens Software Center on their device
2. Selects "Upgrade to Win11 25H2" → clicks Install
3. The Task Sequence:
   - Auto-detects current UI language
   - Pulls matching upgrade files
   - Runs silent upgrade in background
4. Files, applications, and settings preserved
```

---

## ⚙️ Requirements

| Requirement | Minimum | Notes |
|-------------|---------|-------|
| PowerShell | 5.1+ | Built into Windows 10/11 |
| .NET Framework | 4.6.2+ | WPF, AD auth, LDAP |
| SCCM/MECM | CB 1902+ | `Microsoft.SMS.TSEnvironment` COM interface |
| WinPE | 10.0.17763+ | With WinPE-NetFx + WinPE-PowerShell |
| AD Domain | Connectivity to DC | Ports 389, 88, 445 |
| SCCM AdminService | HTTPS | Required only for the Pre-Staging Tool |

---

## 🚀 Installation

### 1. Upload to SCCM

Create a package containing the entire `SCCM-OSD-Deployment-Kit` folder, then distribute it to your Distribution Points.

| Property | Value |
|----------|-------|
| Package Name | `SCCM-OSD-Deployment-Kit` |
| Package ID | `QU100100` (example) |
| Version | `1.0` |

### 2. Configure the Boot Image

In **SCCM Console → Software Library → Boot Images → Properties → Optional Components**, add:

| Component | Size | Why Needed |
|-----------|------|------------|
| **WinPE-NetFx** | ~195 MB | WPF UI, AD authentication, LDAP |
| **WinPE-PowerShell** | ~45 MB | Script execution |

Then **Update Distribution Points**.

---

## 💻 Usage

### Add to your task sequence

Add these steps in order:

| Step | Type | Script |
|------|------|--------|
| 1 | Run PowerShell Script | `Start-DeploymentWizard.ps1` |
| 2 | Run PowerShell Script | `Remove-StaleADComputer.ps1` |
| 3 | Run PowerShell Script | `Schedule-PostOSD-Enrollment.ps1` |
| 4 | Run PowerShell Script | `Invoke-PostOSDEnrollment.ps1` |

Fill in each step's parameters with your organization values (see Configuration below).

### Configuration

Replace the default placeholders in every script's parameter block. The two most important:

* `-DomainName`: your AD domain (for example `contoso.com`)
* `-SearchBase`: your LDAP search base (for example `OU=Workstations,DC=contoso,DC=com`)

See each module's documentation for the full list.

#### Required placeholders

Replace these in every script's parameter block:

| Placeholder | What to Put |
|-------------|-------------|
| `<your-domain>` | Your AD domain FQDN |
| `OU=YourOU,DC=your-domain,DC=com` | Your LDAP search base DN |
| `dc01.<your-domain>` | Your domain controller FQDN |
| `sccm.<your-domain>` | Your SCCM Management Point FQDN |
| `SCCM.<your-domain>` | Your SCCM AdminService FQDN |
| `ABC` (3 chars) | Your SCCM site code |
| `<YOUR_TENANT_ID>` | Azure AD tenant GUID (for reports) |
| `<YOUR_CLIENT_ID>` | Azure AD app client ID (for reports) |
| `<YOUR_CLIENT_SECRET>` | Azure AD app secret (for reports) |

#### Where to configure

* For task sequence steps: right-click the step in the SCCM Console → Properties → fill in the **Parameters** field
* For the Pre-Staging Tool: pass values as script parameters or edit the defaults in the script header

### Running the GUI and building an EXE

This repository ships source scripts only. Run `Run-GUI.bat` from File Explorer, or start the `.ps1` file from an elevated PowerShell session. If you need a standalone executable, convert the script with [PSWrap](https://github.com/mabdulkadr/PSWrap) and re-sign the result on your own machine. Prebuilt EXEs are no longer committed.

---

## 📚 Index

### Project structure

```text
SCCM-OSD-Deployment-Kit/
│
├── README.md                              # Project overview (this file)
├── autounattend.xml                       # Windows OOBE bypass answer file
├── autounattend.md                        # Answer file documentation
├── Remove-StaleADComputer.ps1             # WinPE: cleans stale AD computer objects
│
├── DeploymentWizard/                      # Phase 1: Interactive OSD wizard
│   ├── Start-DeploymentWizard.ps1         #   TS entry point (validates + launches + verifies)
│   ├── Invoke-DeploymentWizardUI.ps1               #   WPF wizard application
│   └── *.md                               #   Documentation
│
├── Post-OSD-Enrollment/                   # Phase 2: Silent post-deployment
│   ├── Schedule-PostOSD-Enrollment.ps1    #   Retry + cleanup scheduler
│   ├── Invoke-PostOSDEnrollment.ps1 #  6-section provisioning engine
│   └── *.md
│
├── SCCM-OSD-PreStaging/                   # Phase 0: Remote device registration
│   ├── SCCM-OSD-PreStaging.ps1            #   WPF GUI for helpdesk (AdminService REST API)
│   ├── SCCM-OSD-PreStaging.exe            #   Pre-built binary
│   ├── Helpdesk OSD Pre-Staging Operator.xml  #   RBAC role (import into SCCM)
│   └── *.md
│
├── Report/                                # Deployment reporting
│   ├── Get-OSDDeploymentReport.ps1        #   HTML executive reports from SCCM WMI
│   ├── Send-QUExchangeMail.psm1           #   Graph API email module (OAuth 2.0)
│   └── *.md
│
└── images/                                # Screenshots and console captures
```

### Components in detail

#### 🖥️ Deployment Wizard

Interactive WPF wizard that runs in WinPE during OSD. It collects everything the task sequence needs (computer name, OU, credentials, software, and language) and writes it as Task Sequence variables.

Task sequence step: `Start-DeploymentWizard.ps1` (the wrapper that validates, launches, monitors, and verifies)

> 📖 [Read full documentation →](DeploymentWizard/DeploymentWizard.md)

#### 📡 Pre-Staging Tool

WPF GUI for helpdesk operators to register bare-metal devices in SCCM **before they arrive on-site**. It uses the SCCM AdminService REST API over HTTPS, so no SCCM console is required on the operator's workstation. It ships with a compiled `.exe` and a ready-made RBAC role (`Helpdesk OSD Pre-Staging Operator.xml`).

> 📖 [Read full documentation →](SCCM-OSD-PreStaging/SCCM-OSD-PreStaging.md)

#### ⚙️ Post-OSD Enrollment

Silent SYSTEM-context provisioning that runs at the end of the task sequence. Six dependency-ordered steps:

1. Time Service: sync from PDC, configure time zone
2. IPv6 Disable: adapter and registry, with a single reboot guard
3. SCCM Actions: trigger 8 standard actions and a Windows Update refresh
4. Entra ID Join: Hybrid Azure AD join
5. MDM Enrollment: Intune auto-enrollment
6. Co-Management: verify SCCM and Intune co-management

A built-in scheduler retries every 5 min × 30 min, then self-cleans everything.

> 📖 [Read full documentation →](Post-OSD-Enrollment/Post-OSD-Enrollment-Accelerator.md)

#### 📄 autounattend.xml

Minimal Windows Setup answer file that hides OOBE screens and bypasses the Windows 11 network requirement. Linked in the **Apply Operating System Image** task sequence step.

> 📖 [Read full documentation →](autounattend.md)

#### 📊 Reporting

* `Get-OSDDeploymentReport.ps1`: generates HTML executive reports from SCCM WMI
* `Send-QUExchangeMail.psm1`: sends email via Microsoft Graph API (OAuth 2.0)

> 📖 [Report documentation →](Report/Get-OSDDeploymentReport.md)

See also the [technical architecture notes](technical-architecture.md).

---

## 🛡️ Safety

* Test in staging first: run the full task sequence on a pilot device before fleet-wide rollout
* RBAC least privilege: the Pre-Staging operator role limits helpdesk to device registration only; import the provided XML instead of granting broader rights
* Secrets handling: report email uses OAuth 2.0 client credentials; keep the app secret in a protected variable or secrets manager, never hardcoded
* Boot image hygiene: keep WinPE components minimal (NetFx and PowerShell only); update DPs after any change
* Stale objects: schedule `Remove-StaleADComputer.ps1` in every deployment to prevent duplicate account conflicts
* Upgrade exclusions: add `_SMSTaskSequence` to antivirus exclusions to avoid slow in-place upgrades

---

## 📊 Logging & Exit Codes

Each module documents its own logging and exit behaviour in its module documentation (see the Index). The post-OSD accelerator can exit `3010` when a reboot is needed for the IPv6 change; the scheduler wrapper handles that code with a one-reboot guard flag so a deployment never loops.

---

## 🔍 Troubleshooting

| Problem | Likely Cause | Fix |
|---------|--------------|-----|
| Wizard doesn't appear | Scripts in different folders | Both `.ps1` files must be in the same `DeploymentWizard/` folder |
| Wizard blank in WinPE | Missing WinPE-NetFx | Add WinPE-NetFx to the boot image, update DPs |
| OU list empty | Anonymous LDAP failed (WinPE) | Sign in — credentials are reused for the LDAP bind |
| "Cannot reach domain" | DC unreachable | `Test-NetConnection dc01.<your-domain> -Port 389` |
| Sign-in disabled | 5 failed attempts | Restart the wizard (intentional security behavior) |
| Pre-Staging: 403 error | Missing RBAC role | Import `Helpdesk OSD Pre-Staging Operator.xml` in SCCM |
| Co-management "Not Detected" | Cloud Attach not configured | Set up Cloud Attach in the SCCM console |
| Upgrade is very slow | Antivirus scanning files | Add `_SMSTaskSequence` folder to the AV exclusion list |
| Upgrade fails | Leftover files from a previous attempt | Delete `C:\$WINDOWS.~BT` before retrying |

---

## 📜 Changelog

See [CHANGELOG.md](CHANGELOG.md) for the version history of this repository.

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Please open an issue before large changes.

---

## 👤 Author

**Mohammad Abdelkader Omar**

GitHub: [@mabdulkadr](https://github.com/mabdulkadr)

Website: [momar.tech](https://momar.tech)

Tool page: [SCCM OSD Deployment Kit on momar.tech](https://www.momar.tech/p/sccm-osd-deployment-kit-tool.html)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## ⚠️ Disclaimer

These scripts are provided "as is", without warranty of any kind. Test every script in a staging environment before production use. The author accepts no liability for damage or data loss caused by their use.

---

<div align="center">

⭐ **If this toolkit saves you time, star the repo — it helps others find it.**

[Report an Issue](https://github.com/mabdulkadr/SCCM-OSD-Deployment-Kit/issues) · [momar.tech](https://momar.tech)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/mabdulkadrx)

</div>
