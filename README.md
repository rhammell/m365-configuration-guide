# Microsoft 365 Configuration Guide

This guide walks you through the process of configuring and administering a newly created Microsoft 365 Business Premium tenant for a small organization. It demonstrates how to perform core tenant tasks using the Microsoft 365 admin centers and, where supported, PowerShell. You can follow the guide from initial setup through ongoing administration or use it as a reference for individual procedures

Microsoft 365 tasks covered in this guide include:

- Adding and verifying a custom domain
- Creating and managing users, groups, and licenses
- Configuring Exchange Online and business email
- Implementing multifactor authentication and Conditional Access
- Setting up SharePoint, OneDrive, and Microsoft Teams
- Managing devices and applications with Microsoft Intune
- Applying security and compliance policies

To demonstrate how these tasks apply to a realistic small-business deployment, this guide uses **RHammell Consulting**, a fictional firm with 15 employees across four departments, as an example. Each task is tied to a specific business or operational requirement, providing context for both how and why Microsoft 365 services and policies are configured.

## Guide Structure

The guide is organized into nine sections, which follow the setup of a new tenant from the first administrator sign-in through ongoing management. Each section groups related tasks in the order an IT admin would typically complete them. To revisit a specific task, use the table of contents to jump to the relevant section.

Each task follows a five-part structure.

- **Operational Requirement** — Defines what RHammell Consulting needs to accomplish and why
- **Microsoft 365 Solution** — Identifies the services and features that meet the requirement and explains why they fit
- **Admin Center** — Walks through implementing the solution in the appropriate Microsoft 365 admin center
- **PowerShell** — Shows how to implement the same solution from the command line, where supported
- **Verification** — Explains how to test the result and confirm that it meets the operational requirement

Choose either the Admin Center or PowerShell instructions to implement the solution, then follow the verification steps.

## Prerequisites and Tenant Details

This guide assumes that a Microsoft 365 Business Premium subscription has already been established and that Microsoft has provisioned a new, cloud-only tenant. Subscription purchase and tenant creation are outside the scope of this guide.

Before proceeding, verify that the following items are in place:

- An active Microsoft 365 Business Premium subscription
- An initial administrator account with the Global Administrator role
- Browser access to the Microsoft 365 and Microsoft Entra admin centers
- PowerShell 7 installed locally to run the command-line procedures
- A registered custom domain with access to its external DNS management interface

The tenant starts in its initial state, with no custom domains, employee accounts, organizational groups, or device management policies configured beyond those automatically provisioned by Microsoft.

### Example Tenant Details

The following values are used throughout this guide to represent the Microsoft 365 environment for RHammell Consulting. Replace these example values with the corresponding values from your own environment when following the guide.

| Property | Example value |
| --- | --- |
| Organization name | RHammell Consulting |
| Subscription | Microsoft 365 Business Premium |
| Default domain at signup | `rhammell.onmicrosoft.com` |
| Custom domain to add | `rhammell.com` |
| Initial administrator account | `admin@rhammell.onmicrosoft.com` |
| Employee email address format | `firstname.lastname@rhammell.com` |
| Number of employees | 15 |
| Number of departments | 4 |

## Table of Contents

- [Section 1 — Set up PowerShell tooling and connect to Microsoft 365](#section-1--set-up-the-powershell-administration-environment)
- [Section 2 — Configure baseline tenant and domain settings](#section-2--configure-baseline-tenant-and-domain-settings)
- [Section 3 — Manage users, groups, and licensing](#section-3--manage-users-groups-and-licensing)
- [Section 4 — Secure identities and authentication](#section-4--secure-identities-and-authentication)
- [Section 5 — Configure Exchange Online and email security](#section-5--configure-exchange-online-and-email-security)
- [Section 6 — Configure Microsoft Teams, SharePoint, and OneDrive](#section-6--configure-microsoft-teams-sharepoint-and-onedrive)
- [Section 7 — Configure Microsoft Intune device management and Defender](#section-7--configure-microsoft-intune-device-management-and-defender)
- [Section 8 — Configure data governance, compliance, and audit logging](#section-8--configure-data-governance-compliance-and-audit-logging)
- [Section 9 — Operationalize monitoring, reporting, and ongoing administration](#section-9--operationalize-monitoring-reporting-and-ongoing-administration)
- [Microsoft references](#microsoft-references)

## Section 1 — Set up the PowerShell administration environment

This section prepares the local workstation for command-line administration by installing the required Microsoft 365 PowerShell modules and verifying authenticated connections to Microsoft Graph and Exchange Online.

Completing these tasks once ensures that all subsequent sections can run PowerShell commands directly without repeating module installations or connection setups.

### Task 1.1: Install required Microsoft 365 PowerShell modules

#### Operational Requirement
RHammell Consulting requires a consistent, repeatable command-line environment to automate tenant configuration and ongoing administration alongside the web-based admin centers.

#### Microsoft 365 Solution
Installing the **Microsoft Graph PowerShell SDK** (`Microsoft.Graph`), **Exchange Online Management** (`ExchangeOnlineManagement`), and **Microsoft Teams** (`MicrosoftTeams`) modules within PowerShell provides full command-line coverage across Entra ID, licensing, mail flow, and collaboration workloads.

#### Admin Center
This task configures your local workstation and does not have an equivalent setting in the Microsoft 365 admin center. Complete this task using the PowerShell procedure below.

#### PowerShell

1. Launch a **PowerShell 7** (`pwsh`) session on your workstation.

2. If you are on Windows, ensure your execution policy allows locally created scripts and signed modules from the PowerShell Gallery:
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```
3. Install the core Microsoft 365 modules for the current user (installing `Microsoft.Graph` can take several minutes because it includes sub-modules for all Graph workloads):
   ```powershell
   Install-Module Microsoft.Graph -Scope CurrentUser
   Install-Module ExchangeOnlineManagement -Scope CurrentUser
   Install-Module MicrosoftTeams -Scope CurrentUser
   ```
   *(If prompted to trust the `PSGallery` repository, enter `Y` or `A` to accept.)*

#### Verification

List the installed modules to confirm that each package is available in your PowerShell 7 session:
```powershell
Get-InstalledModule -Name Microsoft.Graph, ExchangeOnlineManagement, MicrosoftTeams |
    Select-Object Name, Version
```
Expected output displays all three modules along with their installed version numbers and no missing-module errors.

---

### Task 1.2: Authenticate and verify tenant connectivity

#### Operational Requirement
Before making configuration changes to the **RHammell Consulting** tenant (`rhammell.onmicrosoft.com`), the administrator must establish authenticated sessions with Microsoft Graph and Exchange Online using least-privilege permission scopes appropriate for initial setup.

#### Microsoft 365 Solution
**Microsoft Graph PowerShell** uses delegated OAuth 2.0 permission scopes (`-Scopes`) requested at sign-in, ensuring sessions only hold the permissions needed for the current tasks. Connecting with `Connect-MgGraph` and `Connect-ExchangeOnline` validates that the initial Global Administrator account (`admin@rhammell.onmicrosoft.com`) can authenticate interactively and query the newly provisioned tenant.

#### Admin Center
To verify browser-based portal access alongside your command-line setup, sign in to the **Microsoft 365 admin center** (`https://admin.microsoft.com`) and the **Microsoft Entra admin center** (`https://entra.microsoft.com`) using `admin@rhammell.onmicrosoft.com`. Confirm that the default domain `rhammell.onmicrosoft.com` appears under **Settings** > **Domains**.

#### PowerShell

1. Connect to Microsoft Graph with the baseline scopes needed for organization, domain, user, group, and license administration:
   ```powershell
   Connect-MgGraph -Scopes @(
       "Organization.ReadWrite.All",
       "Domain.ReadWrite.All",
       "User.ReadWrite.All",
       "Group.ReadWrite.All",
       "Directory.ReadWrite.All",
       "Policy.ReadWrite.ConditionalAccess"
   )
   ```
   Complete the interactive browser sign-in prompt using `admin@rhammell.onmicrosoft.com` and accept the permissions consent dialog on first run.

2. Connect to Exchange Online Management:
   ```powershell
   Connect-ExchangeOnline -UserPrincipalName admin@rhammell.onmicrosoft.com
   ```
> **Reconnecting in future sessions:** Closing PowerShell ends your active sessions, but Microsoft Graph caches your tenant context and approved scopes locally in your user profile. When returning to this guide in a new terminal window, run `Connect-MgGraph` (without needing to re-enter the `-Scopes` list) and, for Exchange Online tasks, `Connect-ExchangeOnline -UserPrincipalName admin@rhammell.onmicrosoft.com`.

#### Verification

1. Query your Microsoft Graph context and tenant details to confirm you are connected to the right directory:
   ```powershell
   Get-MgContext | Select-Object Account, TenantId, Scopes
   Get-MgOrganization | Select-Object DisplayName, Id
   ```
   Confirm that Account shows `admin@rhammell.onmicrosoft.com`, `DisplayName` shows `RHammell Consulting`, and `TenantId` displays your tenant's unique GUID (matching the Tenant ID listed on the Overview page of the Microsoft Entra admin center).

2. Query your Exchange Online organization configuration to confirm mail-administration connectivity:
   ```powershell
   Get-OrganizationConfig | Select-Object DisplayName, Identity
   ```
3. *(Optional)* When finished testing connectivity, close both sessions cleanly:
   ```powershell
   Disconnect-MgGraph
   Disconnect-ExchangeOnline -Confirm:$false
   ```
## Section 2 — Configure baseline tenant and domain settings

This section establishes the tenant's custom domain identity and core organization settings by verifying domain ownership, configuring Microsoft 365 DNS records, setting the custom domain as the default primary domain, and updating organization profile and technical contact details.

### Task 2.1: Add and verify the custom domain (`rhammell.com`)

#### Operational Requirement
RHammell Consulting requires users to sign in and send email using its corporate domain (`rhammell.com`) rather than the default fallback domain (`rhammell.onmicrosoft.com`). Before assigning custom-domain addresses or routing mail, Microsoft 365 must verify administrative ownership of `rhammell.com`.

#### Microsoft 365 Solution
Adding `rhammell.com` to **Microsoft Entra ID** generates a unique `TXT` (or `MX`) verification token. Publishing that record in the domain's external DNS provider proves ownership and unlocks `rhammell.com` for user principal names (UPNs), group addresses, and Exchange Online mail routing.

#### Admin Center
1. Sign in to the **Microsoft 365 admin center** (`https://admin.microsoft.com`) and navigate to **Settings** > **Domains**.
2. Select **Add domain**, enter `rhammell.com`, and select **Use this domain**.
3. Choose **Add a TXT record to the domain's DNS records** and copy the generated `MS=msXXXXXXXX` TXT value.
4. Open your external DNS provider's management console and create a new `TXT` record at the root (`@`) with the copied `MS=msXXXXXXXX` value and a TTL of `3600` (or `1 hour`).
5. Return to the Microsoft 365 admin center and select **Verify**.
6. When prompted to connect your domain, select **Skip and do this later**. This will be handled in the next task. 

#### PowerShell

1. Register the custom domain in your tenant and retrieve the required DNS verification record:
   ```powershell
   New-MgDomain -Id "rhammell.com"
   Get-MgDomainVerificationDnsRecord -DomainId "rhammell.com" |
       Where-Object { $_.RecordType -eq "Txt" } |
       Select-Object Label, RecordType, @{Name = "Text"; Expression = { $_.AdditionalProperties["text"] } }, Ttl
   ```
2. Publish the returned `Text` value (for example, `MS=msXXXXXXXX`) as a `TXT` record at the root (`@`) of `rhammell.com` in your external DNS provider, then wait a few minutes for DNS propagation.

3. Trigger domain ownership verification:
   ```powershell
   Confirm-MgDomain -DomainId "rhammell.com"
   ```

#### Verification

Confirm that `rhammell.com` shows `IsVerified` as `True`:

```powershell
Get-MgDomain -DomainId "rhammell.com" | Select-Object Id, IsVerified, IsDefault
```

Expected output shows `Id` as `rhammell.com`, `IsVerified` as `True`, and `IsDefault` as `False`.

---

### Task 2.2: Configure Exchange Online and Intune DNS records

#### Operational Requirement
Verifying domain ownership alone does not route inbound email, authorize outbound mail servers, or enable automatic device enrollment. RHammell Consulting requires public `MX`, `SPF`, and `Autodiscover` records for Exchange Online, along with `enterpriseregistration` and `enterpriseenrollment` records so Windows devices can locate Microsoft Entra ID and Intune automatically.

#### Microsoft 365 Solution
Publishing the Microsoft 365 service DNS records in your external DNS zone and binding the corresponding workloads to `rhammell.com` routes mail flow to Exchange Online Protection, prevents spoofing via SPF, enables Outlook client autodiscovery, and supports zero-touch Intune MDM enrollment in Section 7.

#### Admin Center
1. Sign in to the **Microsoft 365 admin center** (`https://admin.microsoft.com`) and navigate to **Settings** > **Domains**.
2. Select `rhammell.com` > **DNS records** > **Manage DNS** > choose **Add your own DNS records** > **Continue**.
3. Check the boxes for **Exchange and Exchange Online Protection** and **Intune and Mobile Device Management for Microsoft 365**, then select **Continue**.
4. Create these five records in your external DNS provider (such as Cloudflare, setting all `CNAME` records to **DNS only**):
   * **MX:** Hostname `@` -> Points to `rhammell-com.mail.protection.outlook.com` (Priority `0`)
   * **TXT (SPF):** Hostname `@` -> Value `v=spf1 include:spf.protection.outlook.com -all`
   * **CNAME (Autodiscover):** Hostname `autodiscover` -> Points to `autodiscover.outlook.com`
   * **CNAME (Entra registration):** Hostname `enterpriseregistration` -> Points to `enterpriseregistration.windows.net`
   * **CNAME (Intune enrollment):** Hostname `enterpriseenrollment` -> Points to `enterpriseenrollment-s.manage.microsoft.com`
5. Return to the Microsoft 365 admin center and select **Continue** to validate the DNS records and mark the domain status as **Healthy**.

#### PowerShell

1. Query Microsoft Graph for the required service DNS records and expand `AdditionalProperties` to view the exact target values:

   ```powershell
   Get-MgDomainServiceConfigurationRecord -DomainId "rhammell.com" |
       Where-Object { $_.Label -notmatch "sip|lync|msoid" -and -not ($_.RecordType -eq "CName" -and $_.Label -eq "rhammell.com") } |
       Select-Object RecordType, Label, @{Name = "Value"; Expression = {
           ($_.AdditionalProperties.GetEnumerator() |
               Where-Object { $_.Key -ne "@odata.type" } |
               ForEach-Object { "$($_.Key): $($_.Value)" }) -join ", "
       }}
   ```

2. From the returned list, create the five **Exchange Online** and **Intune MDM** records in your external DNS provider (with any `CNAME` proxy status set to **DNS only**):
   * **MX (`rhammell.com`):** Name `@` -> Target `rhammell-com.mail.protection.outlook.com` (Priority `0`)
   * **TXT / SPF (`rhammell.com`):** Name `@` -> Content `v=spf1 include:spf.protection.outlook.com -all`
   * **CNAME (`autodiscover`):** Name `autodiscover` -> Target `autodiscover.outlook.com`
   * **CNAME (`enterpriseregistration`):** Name `enterpriseregistration` -> Target `enterpriseregistration.windows.net`
   * **CNAME (`enterpriseenrollment`):** Name `enterpriseenrollment` -> Target `enterpriseenrollment-s.manage.microsoft.com`

3. Bind the Exchange Online, Intune, and authentication services to `rhammell.com` so Microsoft 365 actively monitors the records and displays the domain status as **Healthy**:

   ```powershell
   Update-MgDomain -DomainId "rhammell.com" -SupportedServices @("Email", "Intune")
   ```
#### Verification

Confirm the public Exchange Online and Intune DNS records resolve externally and verify the domain's supported services in Microsoft Graph:
```powershell
# Cross-platform DNS checks (macOS / Linux / Windows)
nslookup -type=MX rhammell.com
nslookup -type=TXT rhammell.com
nslookup -type=CNAME autodiscover.rhammell.com
nslookup -type=CNAME enterpriseregistration.rhammell.com
nslookup -type=CNAME enterpriseenrollment.rhammell.com

# Confirm services are bound to the domain
Get-MgDomain -DomainId "rhammell.com" | Select-Object Id, IsVerified, SupportedServices
```
Expected output confirms `rhammell-com.mail.protection.outlook.com` for `MX`, `v=spf1 include:spf.protection.outlook.com -all` for `TXT`, the corresponding Microsoft targets for all three `CNAME` records, and `SupportedServices` populated with `{Email,Intune}`.

> **Note:** Setting `SupportedServices` via PowerShell binds the workloads in Microsoft Entra ID immediately, but leaves the Microsoft 365 admin center wizard in **Setup incomplete** until a DNS check runs. To clear that status in the portal, open **Settings** > **Domains** > `rhammell.com`, select **Continue setup**, and follow the steps in the **Admin Center** section above—skipping step 4 since the records already exist in Cloudflare.

---

### Task 2.3: Set `rhammell.com` as the default primary domain

#### Operational Requirement
When new user accounts, groups, or shared mailboxes are provisioned in the tenant, Microsoft 365 assigns the tenant's default domain to their User Principal Name (UPN) and primary email address unless overridden. Setting `rhammell.com` as the default domain prevents new accounts from being created with `@rhammell.onmicrosoft.com` addresses.

#### Microsoft 365 Solution
Updating the default domain property on `rhammell.com` changes the tenant-wide default suffix used across the admin centers and PowerShell provisioning workflows while retaining `rhammell.onmicrosoft.com` in the background as the permanent fallback domain.

#### Admin Center
1. In the **Microsoft 365 admin center**, navigate to **Settings** > **Domains**.
2. Select `rhammell.com` from the domain list.
3. Select **Set as default** at the top of the domain details pane.

#### PowerShell

Update `rhammell.com` to be the default domain for the tenant:

```powershell
Update-MgDomain -DomainId "rhammell.com" -IsDefault:$true
```

#### Verification

List all domains in the tenant and confirm `IsDefault` is now `True` for `rhammell.com`:

```powershell
Get-MgDomain | Select-Object Id, IsVerified, IsDefault
```

Expected output shows `rhammell.com` with `IsDefault` set to `True` and `rhammell.onmicrosoft.com` with `IsDefault` set to `False`.

---

### Task 2.4: Configure organization profile and technical contact details

#### Operational Requirement
During initial tenant provisioning, only basic company details are captured, leaving physical address fields blank and technical alert routing tied to the initial sign-up contact. Completing the organization profile ensures billing, compliance records, and Microsoft service health notifications point to current RHammell Consulting administrative details.

#### Microsoft 365 Solution
Updating the tenant's **Organization profile** in Microsoft 365 standardizes the company address, preferred language, and **Technical notification email** (`TechnicalNotificationMails`) so critical service advisories and security alerts route to a dedicated administrative address (`admin@rhammell.com`).

#### Admin Center
1. In the **Microsoft 365 admin center**, navigate to **Settings** > **Org settings** > **Organization profile**.
2. Select **Organization information**.
3. Verify **Name** is set to `RHammell Consulting`, enter the organization's street address, city, state/province, postal code, and phone number, and set **Preferred language** to `English`.
4. Under **Technical notification email**, enter `admin@rhammell.com` and select **Save**.

#### PowerShell

Update the organization's physical location, preferred language, and technical notification contact:

```powershell
$OrgId = (Get-MgOrganization).Id

Update-MgOrganization -OrganizationId $OrgId `
    -Street "100 Main Street" `
    -City "Charlottesville" `
    -State "VA" `
    -PostalCode "22902" `
    -BusinessPhones @("+1 434-555-0100") `
    -PreferredLanguage "en" `
    -TechnicalNotificationMails @("admin@rhammell.com")
```

#### Verification

Retrieve the updated organization profile properties to confirm all fields saved properly:

```powershell
Get-MgOrganization | Select-Object DisplayName, Street, City, State, PostalCode, TechnicalNotificationMails
```

Expected output confirms `DisplayName` is `RHammell Consulting`, the street address fields match your entries, and `TechnicalNotificationMails` includes `admin@rhammell.com`.


## Section 2 — Configure baseline tenant and domain settings

This section establishes the tenant's custom domain identity and core organization settings by verifying domain ownership, configuring Microsoft 365 DNS records, setting the custom domain as the default primary domain, and updating organization profile and technical contact details.

### Task 2.1: Add and verify the custom domain (`rhammell.com`)

#### Operational Requirement
RHammell Consulting requires users to sign in and send email using its corporate domain (`rhammell.com`) rather than the default fallback domain (`rhammell.onmicrosoft.com`). Before assigning custom-domain addresses or routing mail, Microsoft 365 must verify administrative ownership of `rhammell.com`.

#### Microsoft 365 Solution
Adding `rhammell.com` to **Microsoft Entra ID** generates a unique `TXT` (or `MX`) verification token. Publishing that record in the domain's external DNS provider proves ownership and unlocks `rhammell.com` for user principal names (UPNs), group addresses, and Exchange Online mail routing.

#### Admin Center
1. Sign in to the **Microsoft 365 admin center** (`https://admin.microsoft.com`) and navigate to **Settings** > **Domains**.
2. Select **Add domain**, enter `rhammell.com`, and select **Use this domain**.
3. Choose **Add a TXT record to the domain's DNS records** and copy the generated `MS=msXXXXXXXX` TXT value.
4. Open your external DNS provider's management console and create a new `TXT` record at the root (`@`) with the copied `MS=msXXXXXXXX` value and a TTL of `3600` (or `1 hour`).
5. Return to the Microsoft 365 admin center and select **Verify**.

#### PowerShell

1. Register the custom domain in your tenant and retrieve the required DNS verification record:
   ```powershell
   New-MgDomain -Id "rhammell.com"
   Get-MgDomainVerificationDnsRecord -DomainId "rhammell.com" |
       Where-Object { $_.RecordType -eq "Txt" } |
       Select-Object Label, RecordType, Text, Ttl
   ```

2. Publish the returned `Text` value (for example, `MS=msXXXXXXXX`) as a `TXT` record at the root (`@`) of `rhammell.com` in your external DNS provider, then wait a few minutes for DNS propagation.

3. Trigger domain ownership verification:
   ```powershell
   Confirm-MgDomain -DomainId "rhammell.com"
   ```

#### Verification

Confirm that `rhammell.com` shows `IsVerified` as `True`:

```powershell
Get-MgDomain -DomainId "rhammell.com" | Select-Object Id, IsVerified, IsDefault
```

Expected output shows `Id` as `rhammell.com`, `IsVerified` as `True`, and `IsDefault` as `False`.

---

### Task 2.2: Configure DNS records for Microsoft 365 services

#### Operational Requirement
Once `rhammell.com` is verified, external mail servers and Microsoft 365 desktop or mobile clients need DNS routing records to deliver inbound email to Exchange Online, validate outbound mail authorization, and automatically locate user mailbox settings.

#### Microsoft 365 Solution
Publishing the standard Microsoft 365 service records—an **MX** record for inbound mail routing, an **SPF TXT** record authorizing Exchange Online to send mail on behalf of `rhammell.com`, and an **Autodiscover CNAME** record for Outlook client configuration—enables core mail and client connectivity across the tenant.

#### Admin Center
1. In the **Microsoft 365 admin center**, go to **Settings** > **Domains** and select `rhammell.com`.
2. Open the **DNS records** tab to view the exact values generated for your tenant.
3. Add the following records in your external DNS provider:
   * **MX record:** Host `@`, Points to `rhammell-com.mail.protection.outlook.com` (match the exact endpoint shown in your portal), Priority `0`, TTL `3600`.
   * **TXT record (SPF):** Host `@`, Value `v=spf1 include:spf.protection.outlook.com -all`, TTL `3600`.
   * **CNAME record (Autodiscover):** Host `autodiscover`, Points to `autodiscover.outlook.com`, TTL `3600`.
4. Return to the **DNS records** tab in the admin center and select **Check health** to confirm all records validate without errors.

#### PowerShell

1. Query Microsoft Graph for the exact service configuration DNS records required for `rhammell.com`:
   ```powershell
   Get-MgDomainServiceConfigurationRecord -DomainId "rhammell.com" |
       Select-Object Label, RecordType, SupportedService, Ttl, AdditionalProperties
   ```
2. Create the returned **MX**, **SPF TXT**, and **Autodiscover CNAME** records in your external DNS provider.

#### Verification

Query public DNS directly from PowerShell to confirm that each record resolves externally:

```powershell
Resolve-DnsName -Name "rhammell.com" -Type MX
Resolve-DnsName -Name "rhammell.com" -Type TXT
Resolve-DnsName -Name "autodiscover.rhammell.com" -Type CNAME
```
Expected output returns the `mail.protection.outlook.com` MX endpoint, the `v=spf1 include:spf.protection.outlook.com -all` TXT string, and the `autodiscover.outlook.com` CNAME target.

---

### Task 2.3: Set `rhammell.com` as the default primary domain

#### Operational Requirement
When new user accounts, groups, or shared mailboxes are provisioned in the tenant, Microsoft 365 assigns the tenant's default domain to their User Principal Name (UPN) and primary email address unless overridden. Setting `rhammell.com` as the default domain prevents new accounts from being created with `@rhammell.onmicrosoft.com` addresses.

#### Microsoft 365 Solution
Updating the default domain property on `rhammell.com` changes the tenant-wide default suffix used across the admin centers and PowerShell provisioning workflows while retaining `rhammell.onmicrosoft.com` in the background as the permanent fallback domain.

#### Admin Center
1. In the **Microsoft 365 admin center**, navigate to **Settings** > **Domains**.
2. Select `rhammell.com` from the domain list.
3. Select **Set as default** at the top of the domain details pane.

#### PowerShell

Update `rhammell.com` to be the default domain for the tenant:

```powershell
Update-MgDomain -DomainId "rhammell.com" -IsDefault:$true
```
#### Verification

List all domains in the tenant and confirm `IsDefault` is now `True` for `rhammell.com`:

```powershell
Get-MgDomain | Select-Object Id, IsVerified, IsDefault
```

Expected output shows `rhammell.com` with `IsDefault` set to `True` and `rhammell.onmicrosoft.com` with `IsDefault` set to `False`.

---

### Task 2.4: Configure organization profile and technical contact details

#### Operational Requirement
During initial tenant provisioning, only basic company details are captured, leaving physical address fields blank and technical alert routing tied to the initial sign-up contact. Completing the organization profile ensures billing, compliance records, and Microsoft service health notifications point to current RHammell Consulting administrative details.

#### Microsoft 365 Solution
Updating the tenant's **Organization profile** in Microsoft 365 standardizes the company address, preferred language, and **Technical notification email** (`TechnicalNotificationMails`) so critical service advisories and security alerts route to a dedicated administrative address (`admin@rhammell.com`).

#### Admin Center
1. In the **Microsoft 365 admin center**, navigate to **Settings** > **Org settings** > **Organization profile**.
2. Select **Organization information**.
3. Verify **Name** is set to `RHammell Consulting`, enter the organization's street address, city, state/province, postal code, and phone number, and set **Preferred language** to `English`.
4. Under **Technical notification email**, enter `admin@rhammell.com` and select **Save**.

#### PowerShell

Update the organization's physical location, preferred language, and technical notification contact:

```powershell
$OrgId = (Get-MgOrganization).Id

Update-MgOrganization -OrganizationId $OrgId `
    -Street "100 Main Street" `
    -City "Charlottesville" `
    -State "VA" `
    -PostalCode "22902" `
    -BusinessPhones @("+1 434-555-0100") `
    -PreferredLanguage "en" `
    -TechnicalNotificationMails @("admin@rhammell.com")
```
#### Verification

Retrieve the updated organization profile properties to confirm all fields saved properly:

```powershell
Get-MgOrganization | Select-Object DisplayName, Street, City, State, PostalCode, TechnicalNotificationMails
```
Expected output confirms `DisplayName` is `RHammell Consulting`, the street address fields match your entries, and `TechnicalNotificationMails` includes `admin@rhammell.com`.

## Section 3 — Manage users, groups, and licensing

This section populates the RHammell Consulting directory with its 15 employee accounts and four department security groups, configures group-based Microsoft 365 Business Premium licensing, and delegates least-privilege administrative roles for day-to-day operations.

### Task 3.1: Create department security groups

#### Operational Requirement
RHammell Consulting needs structured security groups representing its four functional departments—**Executive**, **Finance**, **IT**, and **Consulting**—to streamline group-based licensing, Conditional Access targeting, and SharePoint or Teams resource permissions without managing individual user assignments.

#### Microsoft 365 Solution
Creating cloud-only **Microsoft Entra security groups** (`MailEnabled = $false`, `SecurityEnabled = $true`) provides lightweight directory containers that can be targeted by Microsoft 365 licensing rules, security policies, and access controls across the tenant.

#### Admin Center
1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) and navigate to **Identity** > **Groups** > **All groups**.
2. Select **New group** and configure each of the four groups with **Group type** set to `Security` and **Membership type** set to `Assigned`:
   * `SG-Executive` — *Executive leadership and company principals*
   * `SG-Finance` — *Finance, accounting, and billing personnel*
   * `SG-IT` — *Information technology and systems administration staff*
   * `SG-Consulting` — *Client-facing consultants and delivery managers*
3. Select **Create** after configuring each group.

#### PowerShell

Create all four department security groups in Microsoft Entra ID:

```powershell
$Groups = @(
    @{ DisplayName = "SG-Executive";  MailNickname = "sg-executive";  Description = "Executive leadership and company principals" },
    @{ DisplayName = "SG-Finance";    MailNickname = "sg-finance";    Description = "Finance, accounting, and billing personnel" },
    @{ DisplayName = "SG-IT";         MailNickname = "sg-it";         Description = "Information technology and systems administration staff" },
    @{ DisplayName = "SG-Consulting"; MailNickname = "sg-consulting"; Description = "Client-facing consultants and delivery managers" }
)

foreach ($Group in $Groups) {
    New-MgGroup `
        -DisplayName $Group.DisplayName `
        -MailNickname $Group.MailNickname `
        -Description $Group.Description `
        -MailEnabled:$false `
        -SecurityEnabled:$true
}
```

#### Verification

List the newly created security groups and confirm their names, descriptions, and security flags:

```powershell
Get-MgGroup -Filter "startsWith(displayName, 'SG-')" |
    Select-Object DisplayName, Id, SecurityEnabled, MailEnabled, Description
```

Expected output displays `SG-Executive`, `SG-Finance`, `SG-IT`, and `SG-Consulting` with `SecurityEnabled` set to `True` and `MailEnabled` set to `False`.

---

### Task 3.2: Create user accounts in bulk via CSV

#### Operational Requirement
Manually provisioning 15 individual user accounts through web forms is slow and prone to inconsistent naming, job title formatting, or missing usage locations. RHammell Consulting requires a repeatable bulk import workflow that standardizes employee attributes across all four departments.

#### Microsoft 365 Solution
Using a structured **CSV roster file** with `New-MgUser` (or the Entra admin center **Bulk create users** workflow) provisions all 15 accounts consistently, populates key directory metadata (`Department`, `JobTitle`, `UsageLocation`), and enforces password changes at first sign-in (`ForceChangePasswordNextSignIn = $true`).

#### Admin Center
1. Prepare a CSV file containing the 15 employee records (matching the columns in the PowerShell step below).
2. In the **Microsoft Entra admin center**, navigate to **Identity** > **Users** > **All users**.
3. Select **Bulk operations** > **Bulk create**.
4. Download the sample template if needed, upload your populated CSV file, and select **Submit**.

#### PowerShell

1. Save the following 15-employee roster to a local file named `users.csv` in your working directory:
   ```csv
   DisplayName,UserPrincipalName,MailNickname,GivenName,Surname,JobTitle,Department,UsageLocation
   Elena Vance,evance@rhammell.com,evance,Elena,Vance,Chief Executive Officer,Executive,US
   Marcus Thorne,mthorne@rhammell.com,mthorne,Marcus,Thorne,Managing Partner,Executive,US
   Claire Sterling,csterling@rhammell.com,csterling,Claire,Sterling,Chief Financial Officer,Finance,US
   David Park,dpark@rhammell.com,dpark,David,Park,Senior Accountant,Finance,US
   Hannah Abbott,habbott@rhammell.com,habbott,Hannah,Abbott,Billing Specialist,Finance,US
   Liam O'Connor,loconnor@rhammell.com,loconnor,Liam,O'Connor,IT Systems Administrator,IT,US
   Priya Patel,ppatel@rhammell.com,ppatel,Priya,Patel,IT Support Specialist,IT,US
   Jordan Rivera,jrivera@rhammell.com,jrivera,Jordan,Rivera,Principal Consultant,Consulting,US
   Sophia Chen,schen@rhammell.com,schen,Sophia,Chen,Senior Consultant,Consulting,US
   Noah Bennett,nbennett@rhammell.com,nbennett,Noah,Bennett,Senior Consultant,Consulting,US
   Maya Lin,mlin@rhammell.com,mlin,Maya,Lin,Engagement Manager,Consulting,US
   Ethan Brooks,ebrooks@rhammell.com,ebrooks,Ethan,Brooks,Solutions Architect,Consulting,US
   Olivia Grant,ogrant@rhammell.com,ogrant,Olivia,Grant,Management Consultant,Consulting,US
   Lucas Morales,lmorales@rhammell.com,lmorales,Lucas,Morales,Technical Consultant,Consulting,US
   Ava Jenkins,ajenkins@rhammell.com,ajenkins,Ava,Jenkins,Associate Consultant,Consulting,US
   ```

2. Import `users.csv` and create each user account with a temporary initial password requiring reset at first login:
   ```powershell
   $PasswordProfile = @{
       Password                      = "TempP@ss2026!ChangeMe"
       ForceChangePasswordNextSignIn = $true
   }

   Import-Csv -Path ".\users.csv" | ForEach-Object {
       New-MgUser `
           -DisplayName $_.DisplayName `
           -UserPrincipalName $_.UserPrincipalName `
           -MailNickname $_.MailNickname `
           -GivenName $_.GivenName `
           -Surname $_.Surname `
           -JobTitle $_.JobTitle `
           -Department $_.Department `
           -UsageLocation $_.UsageLocation `
           -AccountEnabled:$true `
           -PasswordProfile $PasswordProfile
   }
   ```
   *(Note: Setting `UsageLocation` to `US` is required before Microsoft 365 licenses can be assigned to an account.)*

#### Verification

Query the directory for all `@rhammell.com` user accounts and confirm the count and attributes:

```powershell
$Users = Get-MgUser -Filter "endsWith(userPrincipalName, '@rhammell.com')" -ConsistencyLevel eventual -CountVariable UserCount |
    Select-Object DisplayName, UserPrincipalName, Department, JobTitle, UsageLocation

$Users | Format-Table -AutoSize
Write-Output "Total provisioned users: $($Users.Count)"
```

Expected output lists all 15 users across `Executive` (2), `Finance` (3), `IT` (2), and `Consulting` (8) with `UsageLocation` set to `US`.

---

### Task 3.3: Assign users to department security groups

#### Operational Requirement
Once the 15 employee accounts are created, each user must be placed into their corresponding department security group (`SG-Executive`, `SG-Finance`, `SG-IT`, or `SG-Consulting`) so group-based licensing and access policies apply automatically.

#### Microsoft 365 Solution
Mapping each user's `Department` attribute directly to the matching `SG-<Department>` security group ensures accurate group membership across the directory without manual one-by-one lookups.

#### Admin Center
1. In the **Microsoft Entra admin center**, navigate to **Identity** > **Groups** > **All groups**.
2. Open each security group (`SG-Executive`, `SG-Finance`, `SG-IT`, and `SG-Consulting`), select **Members** > **Add members**, and add the employees belonging to that department.

#### PowerShell

Iterate through the provisioned `@rhammell.com` users and add each user to the security group matching their `Department` attribute:

```powershell
$GroupMap = @{
    "Executive"  = (Get-MgGroup -Filter "displayName eq 'SG-Executive'").Id
    "Finance"    = (Get-MgGroup -Filter "displayName eq 'SG-Finance'").Id
    "IT"         = (Get-MgGroup -Filter "displayName eq 'SG-IT'").Id
    "Consulting" = (Get-MgGroup -Filter "displayName eq 'SG-Consulting'").Id
}

$Users = Get-MgUser -Filter "endsWith(userPrincipalName, '@rhammell.com')" -ConsistencyLevel eventual -Property Id, DisplayName, Department

foreach ($User in $Users) {
    $TargetGroupId = $GroupMap[$User.Department]
    if ($TargetGroupId) {
        New-MgGroupMember -GroupId $TargetGroupId -DirectoryObjectId $User.Id
    }
}
```

#### Verification

Check the member count for each of the four department security groups:

```powershell
foreach ($Dept in @("SG-Executive", "SG-Finance", "SG-IT", "SG-Consulting")) {
    $Group = Get-MgGroup -Filter "displayName eq '$Dept'"
    $Members = Get-MgGroupMember -GroupId $Group.Id
    [PSCustomObject]@{
        Group       = $Dept
        MemberCount = $Members.Count
    }
}
```

Expected output shows `SG-Executive` with `2` members, `SG-Finance` with `3` members, `SG-IT` with `2` members, and `SG-Consulting` with `8` members (15 total).

---

### Task 3.4: Configure group-based Microsoft 365 Business Premium licensing

#### Operational Requirement
Assigning licenses individually to 15 users creates ongoing administrative overhead during onboarding and offboarding. RHammell Consulting requires automated license assignment tied directly to department security group membership.

#### Microsoft 365 Solution
**Group-based licensing** in Microsoft Entra ID attaches the **Microsoft 365 Business Premium** (`SPB`) license SKU directly to `SG-Executive`, `SG-Finance`, `SG-IT`, and `SG-Consulting`. Any user added to one of these groups automatically inherits the full Business Premium service plan (Exchange Online, Teams, SharePoint, Intune, and Defender for Business).

#### Admin Center
1. In the **Microsoft Entra admin center**, navigate to **Identity** > **Billing** > **Licenses** > **All products**.
2. Select **Microsoft 365 Business Premium** and select **Assign**.
3. Under **Users and groups**, select **+ Add users and groups**, choose `SG-Executive`, `SG-Finance`, `SG-IT`, and `SG-Consulting`, and select **Assign**.

#### PowerShell

Retrieve the tenant's **Microsoft 365 Business Premium** SKU ID (`SPB`) and assign it to all four department security groups:

```powershell
$BusinessPremiumSku = Get-MgSubscribedSku | Where-Object { $_.SkuPartNumber -eq "SPB" }

$LicenseParams = @{
    AddLicenses    = @(
        @{
            SkuId         = $BusinessPremiumSku.SkuId
            DisabledPlans = @()
        }
    )
    RemoveLicenses = @()
}

foreach ($Dept in @("SG-Executive", "SG-Finance", "SG-IT", "SG-Consulting")) {
    $Group = Get-MgGroup -Filter "displayName eq '$Dept'"
    Set-MgGroupLicense -GroupId $Group.Id -BodyParameter $LicenseParams
}
```

#### Verification

Confirm that licenses have propagated to all 15 user accounts without assignment errors:

```powershell
Get-MgUser -Filter "endsWith(userPrincipalName, '@rhammell.com')" -ConsistencyLevel eventual -Property DisplayName, UserPrincipalName, AssignedLicenses, LicenseAssignmentStates |
    Select-Object DisplayName, UserPrincipalName, @{Name = "LicenseCount"; Expression = { $_.AssignedLicenses.Count } } |
    Format-Table -AutoSize
```

Expected output displays all 15 users with a `LicenseCount` of `1` (allow 1–2 minutes for background license processing to complete).

---

### Task 3.5: Assign least-privilege administrative roles

#### Operational Requirement
Using the `admin@rhammell.onmicrosoft.com` Global Administrator account for routine user support, password resets, and mailbox management increases the blast radius of credential compromise. Daily administrative tasks must be delegated to IT personnel using least-privilege directory roles.

#### Microsoft 365 Solution
Assigning built-in **Microsoft Entra ID role-based access control (RBAC)** roles—such as **User Administrator** and **Exchange Administrator** for the IT Systems Administrator, and **Helpdesk Administrator** for the IT Support Specialist—grants scoped operational permissions while reserving Global Administrator strictly for emergency break-glass access.

#### Admin Center
1. In the **Microsoft Entra admin center**, navigate to **Identity** > **Roles & admins** > **Roles & admins**.
2. Assign the following directory roles to your IT staff:
   * Open **User Administrator**, select **+ Add assignments**, and assign **Liam O'Connor** (`loconnor@rhammell.com`).
   * Open **Exchange Administrator**, select **+ Add assignments**, and assign **Liam O'Connor** (`loconnor@rhammell.com`).
   * Open **Helpdesk Administrator**, select **+ Add assignments**, and assign **Priya Patel** (`ppatel@rhammell.com`).

#### PowerShell

Activate the built-in directory role templates if needed and assign the scoped administrative roles to Liam O'Connor and Priya Patel:

```powershell
$Liam  = Get-MgUser -UserId "loconnor@rhammell.com"
$Priya = Get-MgUser -UserId "ppatel@rhammell.com"

$RoleAssignments = @(
    @{ RoleName = "User Administrator";     UserId = $Liam.Id },
    @{ RoleName = "Exchange Administrator"; UserId = $Liam.Id },
    @{ RoleName = "Helpdesk Administrator"; UserId = $Priya.Id }
)

foreach ($Assignment in $RoleAssignments) {
    $Role = Get-MgDirectoryRole -Filter "displayName eq '$($Assignment.RoleName)'"
    if (-not $Role) {
        $Template = Get-MgDirectoryRoleTemplate | Where-Object { $_.DisplayName -eq $Assignment.RoleName }
        $Role = New-MgDirectoryRole -RoleTemplateId $Template.Id
    }
    New-MgDirectoryRoleMemberByRef -DirectoryRoleId $Role.Id -BodyParameter @{
        "@odata.id" = "[https://graph.microsoft.com/v1.0/directoryObjects/$($Assignment.UserId](https://graph.microsoft.com/v1.0/directoryObjects/$($Assignment.UserId))"
    }
}
```

#### Verification

Query the members of each assigned administrative role to verify least-privilege delegation:

```powershell
foreach ($RoleName in @("User Administrator", "Exchange Administrator", "Helpdesk Administrator")) {
    $Role = Get-MgDirectoryRole -Filter "displayName eq '$RoleName'"
    $Members = Get-MgDirectoryRoleMember -DirectoryRoleId $Role.Id
    foreach ($Member in $Members) {
        [PSCustomObject]@{
            Role        = $RoleName
            AssignedTo  = $Member.AdditionalProperties["displayName"]
            UPN         = $Member.AdditionalProperties["userPrincipalName"]
        }
    }
}
```

Expected output confirms `Liam O'Connor` (`loconnor@rhammell.com`) holds **User Administrator** and **Exchange Administrator**, and `Priya Patel` (`ppatel@rhammell.com`) holds **Helpdesk Administrator**.


## Section 4 — Secure identities and authentication

This section hardens identity security across RHammell Consulting by provisioning an emergency break-glass administrator account, replacing baseline Security Defaults with targeted Conditional Access policies, blocking legacy authentication protocols, and enabling Self-Service Password Reset (SSPR) with modern authentication methods.

### Task 4.1: Provision emergency break-glass Global Administrator accounts

#### Operational Requirement
Enforcing Conditional Access policies across the tenant introduces the risk of accidental administrator lockout if a policy is misconfigured or if multi-factor authentication (MFA) services experience an outage. RHammell Consulting requires a dedicated emergency access account excluded from Conditional Access and routine daily use.

#### Microsoft 365 Solution
Creating a cloud-only **break-glass Global Administrator account** (`breakglass@rhammell.onmicrosoft.com`) using the tenant's fallback `.onmicrosoft.com` domain ensures authentication remains independent of custom domain DNS or external federation, while assigning a long, randomly generated password (and hardware FIDO2 security key) protects the account without relying on a single employee's mobile device.

#### Admin Center
1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) and navigate to **Identity** > **Users** > **All users**.
2. Select **New user** > **Create new user**.
3. Set **User principal name** to `breakglass@rhammell.onmicrosoft.com` (select `rhammell.onmicrosoft.com` from the domain dropdown), set **Display name** to `Break Glass Admin`, uncheck **Auto-generate password**, and enter a complex, randomly generated password of at least 24 characters.
4. On the **Assignments** tab, select **+ Add role**, choose **Global Administrator**, and select **Review + create** > **Create**.
5. Store the credentials securely in a physical safe or enterprise vault, and exclude this account from all Conditional Access policies created in Tasks 4.3–4.5.

#### PowerShell

1. Create the cloud-only break-glass user account with a strong non-expiring password:
   ```powershell
   $BreakGlassPassword = -join ((48..57) + (65..90) + (97..122) + (33, 35, 36, 37, 38, 64) |
       Get-Random -Count 28 |
       ForEach-Object { [char]$_ })

   Write-Output "Save this break-glass password securely: $BreakGlassPassword"

   $BreakGlassUser = New-MgUser `
       -DisplayName "Break Glass Admin" `
       -UserPrincipalName "breakglass@rhammell.onmicrosoft.com" `
       -MailNickname "breakglass" `
       -AccountEnabled:$true `
       -PasswordPolicies "DisablePasswordExpiration" `
       -PasswordProfile @{
           Password                      = $BreakGlassPassword
           ForceChangePasswordNextSignIn = $false
       }
   ```

2. Assign the **Global Administrator** directory role to the break-glass account:
   ```powershell
   $GlobalAdminRole = Get-MgDirectoryRole -Filter "displayName eq 'Global Administrator'"
   if (-not $GlobalAdminRole) {
       $Template = Get-MgDirectoryRoleTemplate | Where-Object { $_.DisplayName -eq "Global Administrator" }
       $GlobalAdminRole = New-MgDirectoryRole -RoleTemplateId $Template.Id
   }

   New-MgDirectoryRoleMemberByRef -DirectoryRoleId $GlobalAdminRole.Id -BodyParameter @{
       "@odata.id" = "[https://graph.microsoft.com/v1.0/directoryObjects/$($BreakGlassUser.Id](https://graph.microsoft.com/v1.0/directoryObjects/$($BreakGlassUser.Id))"
   }
   ```

#### Verification

Confirm the break-glass account exists on `rhammell.onmicrosoft.com` and holds the **Global Administrator** role:

```powershell
$BreakGlass = Get-MgUser -UserId "breakglass@rhammell.onmicrosoft.com" -Property DisplayName, UserPrincipalName, PasswordPolicies
$GlobalAdminRole = Get-MgDirectoryRole -Filter "displayName eq 'Global Administrator'"
$RoleMembers = Get-MgDirectoryRoleMember -DirectoryRoleId $GlobalAdminRole.Id

$BreakGlass | Select-Object DisplayName, UserPrincipalName, PasswordPolicies
$RoleMembers | Where-Object { $_.Id -eq $BreakGlass.Id } | Select-Object Id
```

Expected output returns the `Break Glass Admin` user object with `PasswordPolicies` set to `DisablePasswordExpiration` and confirms its object ID appears in the **Global Administrator** role membership list.

---

### Task 4.2: Disable Security Defaults in preparation for Conditional Access

#### Operational Requirement
Newly provisioned Microsoft 365 tenants enable **Security Defaults** by default, which applies baseline MFA prompts automatically but blocks administrators from creating or enabling custom Conditional Access policies. RHammell Consulting must disable Security Defaults to enforce granular Conditional Access rules.

#### Microsoft 365 Solution
Setting `IsEnabled` to `$false` on the **Identity Security Defaults Enforcement Policy** disables Microsoft's fixed baseline rules so custom Conditional Access policies (Tasks 4.3–4.5) can govern authentication requirements across departments and roles.

#### Admin Center
1. In the **Microsoft Entra admin center**, navigate to **Identity** > **Overview** > **Properties**.
2. Scroll to the bottom of the page and select **Manage security defaults**.
3. Set **Security defaults** to **Disabled**, select a reason (such as *My organization is using Conditional Access*), and select **Save**.

#### PowerShell

Disable the tenant-wide Security Defaults policy:

```powershell
Update-MgPolicyIdentitySecurityDefaultEnforcementPolicy -IsEnabled:$false
```

#### Verification

Query the Security Defaults policy status to confirm it is disabled:

```powershell
Get-MgPolicyIdentitySecurityDefaultEnforcementPolicy | Select-Object DisplayName, IsEnabled
```

Expected output shows `IsEnabled` set to `False`.

---

### Task 4.3: Enforce Multi-Factor Authentication (MFA) for all users

#### Operational Requirement
With Security Defaults disabled, all 15 RHammell Consulting employees require a baseline Conditional Access policy enforcing multi-factor authentication across cloud applications while exempting the emergency break-glass account.

#### Microsoft 365 Solution
A tenant-wide **Conditional Access policy** (`CA001: Require MFA for All Users`) targeting `All` users and `All` cloud apps—with `breakglass@rhammell.onmicrosoft.com` explicitly excluded—enforces modern MFA on every interactive sign-in.

#### Admin Center
1. In the **Microsoft Entra admin center**, navigate to **Protection** > **Conditional Access** > **Policies**.
2. Select **+ Create new policy** and set **Name** to `CA001: Require MFA for All Users`.
3. Under **Assignments** > **Users**:
   * On **Include**, select **All users**.
   * On **Exclude**, select **Users and groups** and add `Break Glass Admin` (`breakglass@rhammell.onmicrosoft.com`).
4. Under **Target resources**, leave **Include** set to **All cloud apps**.
5. Under **Grant**, select **Grant access**, check **Require multifactor authentication**, and select **Select**.
6. Set **Enable policy** to **On** and select **Create**.

#### PowerShell

Create and enable the baseline MFA Conditional Access policy excluding the break-glass account:

```powershell
$BreakGlassId = (Get-MgUser -UserId "breakglass@rhammell.onmicrosoft.com").Id

$AllUsersMfaParams = @{
    DisplayName = "CA001: Require MFA for All Users"
    State       = "enabled"
    Conditions  = @{
        Users        = @{
            IncludeUsers = @("All")
            ExcludeUsers = @($BreakGlassId)
        }
        Applications = @{
            IncludeApplications = @("All")
        }
    }
    GrantControls = @{
        Operator        = "OR"
        BuiltInControls = @("mfa")
    }
}

New-MgIdentityConditionalAccessPolicy -BodyParameter $AllUsersMfaParams
```

#### Verification

Confirm the policy is created, enabled, and excludes the break-glass user ID:

```powershell
Get-MgIdentityConditionalAccessPolicy -Filter "displayName eq 'CA001: Require MFA for All Users'" |
    Select-Object DisplayName, State, @{Name = "ExcludedUsers"; Expression = { $_.Conditions.Users.ExcludeUsers } }
```

Expected output shows `State` set to `enabled` and `ExcludedUsers` listing the object ID of `breakglass@rhammell.onmicrosoft.com`.

---

### Task 4.4: Enforce phishing-resistant MFA and tighter session controls for administrators and executives

#### Operational Requirement
Executive leadership and IT administrators hold elevated privileges and access sensitive company data, making them prime targets for adversary-in-the-middle (AiTM) phishing and session token theft. Standard push-notification MFA is insufficient for these accounts.

#### Microsoft 365 Solution
A targeted **Conditional Access policy** (`CA002: Phishing-Resistant MFA and Session Limits for Admins & Executives`) scoped to `SG-Executive`, `SG-IT`, and privileged Entra directory roles enforces **Phishing-resistant MFA** authentication strength (FIDO2 security keys, Windows Hello for Business, or Passkeys) alongside a 4-hour sign-in frequency and non-persistent browser sessions.

#### Admin Center
1. In the **Microsoft Entra admin center**, navigate to **Protection** > **Conditional Access** > **Policies** and select **+ Create new policy**.
2. Set **Name** to `CA002: Phishing-Resistant MFA and Session Limits for Admins & Executives`.
3. Under **Assignments** > **Users**:
   * On **Include**, select **Select users and groups**, choose **Directory roles** (select **Global Administrator**, **User Administrator**, **Exchange Administrator**, and **Helpdesk Administrator**), and also include groups `SG-Executive` and `SG-IT`.
   * On **Exclude**, add `Break Glass Admin` (`breakglass@rhammell.onmicrosoft.com`).
4. Under **Target resources**, select **All cloud apps**.
5. Under **Grant**, select **Grant access**, check **Require authentication strength**, and choose **Phishing-resistant MFA**.
6. Under **Session**, check **Sign-in frequency** (`4` hours) and **Persistent browser session** (`Never persistent`).
7. Set **Enable policy** to **On** (or **Report-only** until FIDO2/Passkey registration is completed) and select **Create**.

#### PowerShell

Create the high-privilege authentication strength and session control policy targeting `SG-Executive`, `SG-IT`, and active administrative roles:

```powershell
$BreakGlassId = (Get-MgUser -UserId "breakglass@rhammell.onmicrosoft.com").Id
$ExecGroupId  = (Get-MgGroup -Filter "displayName eq 'SG-Executive'").Id
$ItGroupId    = (Get-MgGroup -Filter "displayName eq 'SG-IT'").Id

$PhishingResistantStrength = Get-MgPolicyAuthenticationStrengthPolicy |
    Where-Object { $_.DisplayName -eq "Phishing-resistant MFA" }

$AdminRoleTemplateIds = @(
    "62e90394-69f5-4237-9190-012177145e10", # Global Administrator
    "fe930be7-5e62-47db-91af-98c3a49a38b1", # User Administrator
    "29232cdf-9323-42fd-ade2-1d097af3e4de", # Exchange Administrator
    "729827e3-9c14-49f7-bb1b-9608f156bbb8"  # Helpdesk Administrator
)

$AdminExecParams = @{
    DisplayName = "CA002: Phishing-Resistant MFA and Session Limits for Admins & Executives"
    State       = "enabledForReportingButNotEnforced"
    Conditions  = @{
        Users        = @{
            IncludeGroups = @($ExecGroupId, $ItGroupId)
            IncludeRoles  = $AdminRoleTemplateIds
            ExcludeUsers  = @($BreakGlassId)
        }
        Applications = @{
            IncludeApplications = @("All")
        }
    }
    GrantControls = @{
        Operator               = "OR"
        AuthenticationStrength = @{
            Id = $PhishingResistantStrength.Id
        }
    }
    SessionControls = @{
        SignInFrequency = @{
            Value     = 4
            Type      = "hours"
            IsEnabled = $true
        }
        PersistentBrowser = @{
            Mode      = "never"
            IsEnabled = $true
        }
    }
}

New-MgIdentityConditionalAccessPolicy -BodyParameter $AdminExecParams
```
*(Note: The policy is created in `enabledForReportingButNotEnforced` [Report-only] mode so executives and IT staff can register Passkeys/FIDO2 keys first; switch `State` to `enabled` once registered.)*

#### Verification

Inspect the policy configuration, target groups/roles, and session controls:

```powershell
Get-MgIdentityConditionalAccessPolicy -Filter "displayName eq 'CA002: Phishing-Resistant MFA and Session Limits for Admins & Executives'" |
    Select-Object DisplayName, State, @{Name = "IncludedGroups"; Expression = { $_.Conditions.Users.IncludeGroups } }
```

Expected output confirms the policy targets `SG-Executive` and `SG-IT` along with the four administrative role template IDs.

---

### Task 4.5: Block legacy authentication protocols

#### Operational Requirement
Legacy authentication clients—such as POP3, IMAP4, SMTP AUTH, and older Office desktop clients—do not support modern OAuth 2.0 tokens or MFA prompts, allowing attackers to bypass MFA via password-spray attacks against legacy endpoints.

#### Microsoft 365 Solution
A **Conditional Access policy** (`CA003: Block Legacy Authentication`) targeting `Exchange ActiveSync clients` and `Other clients` with the **Block access** grant control prevents legacy protocols from authenticating against the tenant.

#### Admin Center
1. In the **Microsoft Entra admin center**, navigate to **Protection** > **Conditional Access** > **Policies** and select **+ Create new policy**.
2. Set **Name** to `CA003: Block Legacy Authentication`.
3. Under **Assignments** > **Users**, select **All users** on **Include** and exclude `Break Glass Admin` (`breakglass@rhammell.onmicrosoft.com`).
4. Under **Target resources**, select **All cloud apps**.
5. Under **Conditions** > **Client apps**, set **Configure** to **Yes**, check **Exchange ActiveSync clients** and **Other clients**, and uncheck **Browser** and **Mobile apps and desktop clients**.
6. Under **Grant**, select **Block access**.
7. Set **Enable policy** to **On** and select **Create**.

#### PowerShell

Create and enable the Conditional Access policy blocking legacy client authentication protocols:

```powershell
$BreakGlassId = (Get-MgUser -UserId "breakglass@rhammell.onmicrosoft.com").Id

$BlockLegacyAuthParams = @{
    DisplayName = "CA003: Block Legacy Authentication"
    State       = "enabled"
    Conditions  = @{
        Users          = @{
            IncludeUsers = @("All")
            ExcludeUsers = @($BreakGlassId)
        }
        Applications   = @{
            IncludeApplications = @("All")
        }
        ClientAppTypes = @("exchangeActiveSync", "other")
    }
    GrantControls = @{
        Operator        = "OR"
        BuiltInControls = @("block")
    }
}

New-MgIdentityConditionalAccessPolicy -BodyParameter $BlockLegacyAuthParams
```

#### Verification

Verify that all three Conditional Access policies (`CA001`, `CA002`, and `CA003`) are present in the tenant:

```powershell
Get-MgIdentityConditionalAccessPolicy |
    Select-Object DisplayName, State, @{Name = "ClientAppTypes"; Expression = { $_.Conditions.ClientAppTypes -join ", " } } |
    Format-Table -AutoSize
```

Expected output lists `CA001`, `CA002`, and `CA003`, confirming `CA003` is `enabled` for `exchangeActiveSync, other`.

---

### Task 4.6: Configure Self-Service Password Reset (SSPR) and authentication methods

#### Operational Requirement
Employees locked out of their accounts or needing password resets generate routine helpdesk tickets if self-service recovery is unavailable. At the same time, weak recovery methods such as SMS or voice calls expose accounts to SIM-swapping attacks and must be restricted in favor of modern authentication methods.

#### Microsoft 365 Solution
Configuring the converged **Microsoft Entra Authentication Methods Policy** enables **Microsoft Authenticator** and **FIDO2 / Passkeys** for all users, disables weak SMS/voice methods, and activates **Self-Service Password Reset (SSPR)** so employees can securely reset forgotten passwords using their registered Authenticator app.

#### Admin Center
1. In the **Microsoft Entra admin center**, navigate to **Protection** > **Authentication methods** > **Policies**.
2. Enable **Microsoft Authenticator** and **Passkey (FIDO2)** for **All users**, and confirm **SMS** and **Voice call** are set to **Disabled**.
3. Navigate to **Identity** > **Users** > **Password reset** > **Properties**, set **Self service password reset enabled** to **All**, and select **Save**.
4. Under **Password reset** > **Authentication methods**, set **Number of methods required to reset** to `1` and select **Mobile app notification** and **Mobile app code**.

#### PowerShell

Enable **Microsoft Authenticator** and **FIDO2/Passkey** authentication methods across all users and disable legacy **SMS** authentication:

```powershell
Update-MgPolicyAuthenticationMethodPolicyAuthenticationMethodConfiguration `
    -AuthenticationMethodConfigurationId "MicrosoftAuthenticator" `
    -BodyParameter @{
        "@odata.type"  = "#microsoft.graph.microsoftAuthenticatorAuthenticationMethodConfiguration"
        state          = "enabled"
        includeTargets = @(
            @{
                id         = "all_users"
                targetType = "group"
            }
        )
    }

Update-MgPolicyAuthenticationMethodPolicyAuthenticationMethodConfiguration `
    -AuthenticationMethodConfigurationId "Fido2" `
    -BodyParameter @{
        "@odata.type"  = "#microsoft.graph.fido2AuthenticationMethodConfiguration"
        state          = "enabled"
        includeTargets = @(
            @{
                id         = "all_users"
                targetType = "group"
            }
        )
    }

Update-MgPolicyAuthenticationMethodPolicyAuthenticationMethodConfiguration `
    -AuthenticationMethodConfigurationId "Sms" `
    -BodyParameter @{
        "@odata.type" = "#microsoft.graph.smsAuthenticationMethodConfiguration"
        state         = "disabled"
    }
```
*(Note: Enabling tenant-wide SSPR scope currently requires toggling **Self service password reset enabled** to **All** in the Microsoft Entra admin center under **Password reset** > **Properties**, as Microsoft Graph does not expose a public write endpoint for the SSPR enablement toggle.)*

#### Verification

Query the tenant's authentication method configurations to confirm modern methods are enabled and SMS is disabled:

```powershell
Get-MgPolicyAuthenticationMethodPolicy |
    Select-Object -ExpandProperty AuthenticationMethodConfigurations |
    Where-Object { $_.Id -in @("MicrosoftAuthenticator", "Fido2", "Sms", "Voice") } |
    Select-Object Id, State
```

Expected output confirms `MicrosoftAuthenticator` and `Fido2` are `enabled`, while `Sms` and `Voice` are `disabled`.

## Section 5 — Configure Exchange Online and email security

This section completes email authentication for RHammell Consulting (`rhammell.com`) by enabling DKIM signing and publishing a DMARC policy, provisions shared departmental mailboxes for team collaboration, tightens anti-phishing and malware baselines, and blocks automatic external email forwarding.

### Task 5.1: Enable DKIM signing for `rhammell.com`

#### Operational Requirement
While the SPF record configured in Section 2 identifies authorized sending servers, it does not cryptographically sign message headers or survive email forwarding. RHammell Consulting requires **DomainKeys Identified Mail (DKIM)** signing on outbound messages from `rhammell.com` to prevent message tampering and satisfy receiving mail providers' authentication checks.

#### Microsoft 365 Solution
Enabling **DKIM signing** in Exchange Online generates two `CNAME` selector records (`selector1._domainkey` and `selector2._domainkey`) pointing to Microsoft's rotating public keys. Publishing those records in external DNS and activating the signing configuration signs all outbound mail with a cryptographic signature verified against `rhammell.com`.

#### Admin Center
1. Sign in to the **Microsoft Defender portal** (`https://security.microsoft.com`) and navigate to **Email & collaboration** > **Policies & rules** > **Threat policies** > **Email authentication settings** > **DKIM**.
2. Select `rhammell.com` from the domain list and click **Create DKIM keys**.
3. Copy the two generated `CNAME` host names and target points-to addresses (`selector1._domainkey` and `selector2._domainkey`).
4. Create both `CNAME` records in your external DNS provider with a TTL of `3600`.
5. Return to the DKIM settings page for `rhammell.com` and toggle **Sign messages for this domain with DKIM signatures** to **Enabled**.

#### PowerShell

1. Initialize the DKIM signing configuration for `rhammell.com` in Exchange Online and retrieve the required `CNAME` selector targets:
   ```powershell
   New-DkimSigningConfig -DomainName "rhammell.com" -Enabled $false
   Get-DkimSigningConfig -Identity "rhammell.com" |
       Select-Object Domain, Selector1CNAME, Selector2CNAME
   ```

2. In your external DNS provider, create two `CNAME` records for `rhammell.com` using the returned values:
   * **Host:** `selector1._domainkey` -> **Points to:** `<Selector1CNAME value>`
   * **Host:** `selector2._domainkey` -> **Points to:** `<Selector2CNAME value>`

3. Wait a few minutes for DNS propagation, then enable DKIM signing on the domain:
   ```powershell
   Set-DkimSigningConfig -Identity "rhammell.com" -Enabled $true
   ```

#### Verification

Confirm that DKIM signing is enabled and resolve both public `CNAME` records externally:

```powershell
Get-DkimSigningConfig -Identity "rhammell.com" | Select-Object Domain, Enabled, Status
Resolve-DnsName -Name "selector1._domainkey.rhammell.com" -Type CNAME
Resolve-DnsName -Name "selector2._domainkey.rhammell.com" -Type CNAME
```

Expected output shows `Enabled` as `True` and `Status` as `Valid`, with both `CNAME` queries resolving to `*.onmicrosoft.com` DKIM endpoints.

---

### Task 5.2: Publish a DMARC policy record (`_dmarc.rhammell.com`)

#### Operational Requirement
SPF and DKIM validate individual mail transport and signature checks, but neither instructs receiving mail servers how to treat messages that fail authentication or align with the visible `From:` domain. RHammell Consulting requires a **DMARC** policy to prevent domain spoofing and receive aggregate authentication reports.

#### Microsoft 365 Solution
Publishing a `TXT` record at `_dmarc.rhammell.com` establishes the tenant's **Domain-based Message Authentication, Reporting, and Conformance (DMARC)** policy. Starting with `p=none` (monitoring mode) collects aggregate XML reports (`rua`) to verify legitimate mail flows before advancing to `p=quarantine` or `p=reject`.

#### Admin Center
1. Open your external DNS provider's management console for `rhammell.com` (DMARC is configured entirely via DNS rather than a toggle inside the Microsoft 365 admin center).
2. Add a new `TXT` record with the following settings:
   * **Host / Name:** `_dmarc`
   * **Value:** `v=DMARC1; p=none; pct=100; rua=mailto:admin@rhammell.com; adkim=r; aspf=r`
   * **TTL:** `3600`
3. Save the DNS record and allow time for external propagation.

#### PowerShell

Because DMARC is published in external DNS rather than Exchange Online, verify the DNS record directly using PowerShell after adding the `TXT` record (`v=DMARC1; p=none; pct=100; rua=mailto:admin@rhammell.com; adkim=r; aspf=r`) at `_dmarc.rhammell.com`:

```powershell
Resolve-DnsName -Name "_dmarc.rhammell.com" -Type TXT | Select-Object Name, Type, Strings
```

#### Verification

Confirm that `_dmarc.rhammell.com` resolves externally and returns the expected `v=DMARC1` policy string:

```powershell
(Resolve-DnsName -Name "_dmarc.rhammell.com" -Type TXT).Strings
```

Expected output returns `v=DMARC1; p=none; pct=100; rua=mailto:admin@rhammell.com; adkim=r; aspf=r`.

---

### Task 5.3: Create shared departmental mailboxes

#### Operational Requirement
External inquiries, billing correspondence, and internal IT support requests should route to shared functional addresses rather than individual employee mailboxes so multiple team members can monitor, triage, and reply consistently without consuming extra user licenses.

#### Microsoft 365 Solution
Provisioning **Exchange Online shared mailboxes** (`info@rhammell.com`, `accounting@rhammell.com`, and `it-support@rhammell.com`) provides license-free group inboxes (up to 50 GB each) with **Full Access** and **Send As** permissions delegated to the corresponding security groups (`SG-Consulting`, `SG-Finance`, and `SG-IT`).

#### Admin Center
1. Sign in to the **Exchange admin center** (`https://admin.exchange.microsoft.com`) and navigate to **Recipients** > **Mailboxes**.
2. Select **Add a shared mailbox** and create each of the following mailboxes:
   * **Display name:** `General Inquiries` | **Email:** `info@rhammell.com`
   * **Display name:** `Accounting & Billing` | **Email:** `accounting@rhammell.com`
   * **Display name:** `IT Support` | **Email:** `it-support@rhammell.com`
3. Open each shared mailbox, select the **Delegation** tab, and assign **Read and manage (Full Access)** and **Send as** permissions to the matching department group (`SG-Consulting` for `info`, `SG-Finance` for `accounting`, and `SG-IT` for `it-support`).

#### PowerShell

1. Create the three shared mailboxes in Exchange Online:
   ```powershell
   $SharedMailboxes = @(
       @{ Name = "General Inquiries";    Alias = "info";       PrimarySmtpAddress = "info@rhammell.com";       Group = "SG-Consulting" },
       @{ Name = "Accounting & Billing"; Alias = "accounting"; PrimarySmtpAddress = "accounting@rhammell.com"; Group = "SG-Finance" },
       @{ Name = "IT Support";           Alias = "it-support"; PrimarySmtpAddress = "it-support@rhammell.com"; Group = "SG-IT" }
   )

   foreach ($Mailbox in $SharedMailboxes) {
       New-Mailbox -Shared `
           -Name $Mailbox.Name `
           -DisplayName $Mailbox.Name `
           -Alias $Mailbox.Alias `
           -PrimarySmtpAddress $Mailbox.PrimarySmtpAddress
   }
   ```

2. Delegate **Full Access** (with automapping enabled) and **Send As** permissions to each department's security group:
   ```powershell
   foreach ($Mailbox in $SharedMailboxes) {
       Add-MailboxPermission `
           -Identity $Mailbox.PrimarySmtpAddress `
           -User $Mailbox.Group `
           -AccessRights FullAccess `
           -InheritanceType All `
           -AutoMapping $true

       Add-RecipientPermission `
           -Identity $Mailbox.PrimarySmtpAddress `
           -Trustee $Mailbox.Group `
           -AccessRights SendAs `
           -Confirm:$false
   }
   ```

#### Verification

Confirm all three shared mailboxes exist and verify their delegated permissions:

```powershell
Get-Mailbox -RecipientTypeDetails SharedMailbox | Select-Object DisplayName, PrimarySmtpAddress

foreach ($Address in @("info@rhammell.com", "accounting@rhammell.com", "it-support@rhammell.com")) {
    Get-MailboxPermission -Identity $Address |
        Where-Object { $_.User -like "SG-*" -or $_.User -like "*SG-*" } |
        Select-Object Identity, User, AccessRights
}
```

Expected output lists `info@rhammell.com`, `accounting@rhammell.com`, and `it-support@rhammell.com` as shared mailboxes with `FullAccess` assigned to `SG-Consulting`, `SG-Finance`, and `SG-IT`.

---

### Task 5.4: Configure anti-phishing, anti-spam, and malware protection baselines

#### Operational Requirement
Executive leadership and finance staff are primary targets for CEO fraud, invoice spoofing, and malicious attachments. Default Exchange Online Protection (EOP) settings do not protect specific high-value users or internal domains against display-name impersonation out of the box.

#### Microsoft 365 Solution
Configuring **Microsoft Defender for Office 365** (included with Business Premium) anti-phishing and anti-malware policies enables domain impersonation protection for `rhammell.com`, targeted user impersonation protection for `SG-Executive` and `SG-Finance` members, first-contact safety tips, and expanded common attachment blocking.

#### Admin Center
1. Sign in to the **Microsoft Defender portal** (`https://security.microsoft.com`) and navigate to **Email & collaboration** > **Policies & rules** > **Threat policies**.
2. Open **Anti-phishing**, select **Office365 AntiPhish Default (Default)**, and select **Edit protection settings**:
   * Enable **Users to protect** and add the executives and finance staff (`evance@rhammell.com`, `mthorne@rhammell.com`, `csterling@rhammell.com`).
   * Enable **Domains to protect** and check **Include domains I own** (`rhammell.com`).
   * Enable **Mailbox intelligence** and **Intelligence for impersonation protection**, and enable **Show first contact safety tip**.
3. Return to **Threat policies** > **Anti-malware**, open **Default (Default)**, select **Edit protection settings**, and enable the **Common attachments filter** (including `.exe`, `.bat`, `.cmd`, `.js`, `.vbs`, `.scr`, and `.iso`) and **Zero-hour auto purge (ZAP)** for malware.

#### PowerShell

Update the default anti-phishing and anti-malware policies to protect executive/finance users, owned domains, and high-risk attachment types:

```powershell
$ProtectedUsers = @(
    "Elena Vance;evance@rhammell.com",
    "Marcus Thorne;mthorne@rhammell.com",
    "Claire Sterling;csterling@rhammell.com"
)

Set-AntiPhishPolicy -Identity "Office365 AntiPhish Default" `
    -EnableTargetedUserProtection $true `
    -TargetedUsersToProtect $ProtectedUsers `
    -EnableTargetedDomainsProtection $true `
    -EnableOrganizationDomainsProtection $true `
    -EnableMailboxIntelligence $true `
    -EnableMailboxIntelligenceProtection $true `
    -EnableFirstContactSafetyTips $true `
    -TargetedUserProtectionAction Quarantine `
    -TargetedDomainProtectionAction Quarantine

Set-MalwareFilterPolicy -Identity "Default" `
    -EnableFileFilter $true `
    -ZapEnabled $true
```

#### Verification

Query the active anti-phishing and anti-malware policy settings to confirm protection flags are enabled:

```powershell
Get-AntiPhishPolicy -Identity "Office365 AntiPhish Default" |
    Select-Object Name, EnableTargetedUserProtection, EnableOrganizationDomainsProtection, EnableFirstContactSafetyTips, TargetedUsersToProtect

Get-MalwareFilterPolicy -Identity "Default" |
    Select-Object Name, EnableFileFilter, ZapEnabled
```

Expected output confirms `EnableTargetedUserProtection`, `EnableOrganizationDomainsProtection`, `EnableFirstContactSafetyTips`, `EnableFileFilter`, and `ZapEnabled` are all set to `True`.

---

### Task 5.5: Restrict automatic external email forwarding

#### Operational Requirement
If an employee account is compromised, attackers frequently create hidden inbox rules to automatically forward all inbound email to an external address for silent data exfiltration. RHammell Consulting must block automatic external forwarding tenant-wide by default.

#### Microsoft 365 Solution
Setting `AutoForwardingMode` to `Off` on the **Outbound spam filter policy** (`Default`) in Exchange Online blocks automatic forwarding rules (both inbox rules and mailbox forwarding) from sending messages outside `rhammell.com` while still allowing employees to manually forward individual messages when needed.

#### Admin Center
1. In the **Microsoft Defender portal**, navigate to **Email & collaboration** > **Policies & rules** > **Threat policies** > **Anti-spam**.
2. Select **Anti-spam outbound policy (Default)** and click **Edit protection settings**.
3. Under **Forwarding rules**, set **Automatic forwarding rules** to **Off - Forwarding is disabled**, and select **Save**.

#### PowerShell

Disable automatic external email forwarding in the default outbound spam filter policy:

```powershell
Set-HostedOutboundSpamFilterPolicy -Identity "Default" -AutoForwardingMode Off
```

#### Verification

Inspect the outbound spam filter policy to confirm `AutoForwardingMode` is set to `Off`:

```powershell
Get-HostedOutboundSpamFilterPolicy -Identity "Default" |
    Select-Object Name, AutoForwardingMode
```

Expected output displays `AutoForwardingMode` as `Off`.

## Section 6 — Configure Microsoft Teams, SharePoint, and OneDrive

This section establishes secure collaboration and document storage across RHammell Consulting by configuring tenant-wide external sharing boundaries, provisioning department-scoped Microsoft Teams workspaces, locking down external guest access and unauthenticated sharing links, and configuring OneDrive storage and retention defaults.

### Task 6.1: Provision department Teams workspaces

#### Operational Requirement
RHammell Consulting needs structured collaboration workspaces for its four functional departments—**Executive**, **Finance**, **IT**, and **Consulting**—so each department has a dedicated Microsoft Team and underlying SharePoint document library isolated from unauthorized internal users.

#### Microsoft 365 Solution
Creating private **Microsoft Teams** (`Visibility = Private`) backed by Microsoft 365 Groups provisions a dedicated chat workspace, shared calendar, and SharePoint team site per department while restricting membership strictly to authorized staff.

#### Admin Center
1. Sign in to the **Microsoft Teams admin center** (`https://admin.teams.microsoft.com`) and navigate to **Teams** > **Manage teams**.
2. Select **+ Add** and create four **Private** teams with `admin@rhammell.onmicrosoft.com` (or the respective department lead) as the initial team owner:
   * `Executive Leadership` — *Confidential leadership planning and governance*
   * `Finance & Accounting` — *Financial operations, budgeting, and billing workflows*
   * `IT Operations` — *Systems administration, security operations, and support*
   * `Consulting Delivery` — *Client engagements, methodologies, and delivery resources*
3. Open each team's **Members** tab and add the employees from the corresponding department (`Executive`, `Finance`, `IT`, and `Consulting`).

#### PowerShell

1. Connect to Microsoft Teams if not already connected in your current session:
   ```powershell
   Connect-MicrosoftTeams
   ```

2. Create the four private department Teams and populate their members based on each user's `Department` attribute:
   ```powershell
   $DeptTeams = @(
       @{ DisplayName = "Executive Leadership"; MailNickname = "team-executive";  Department = "Executive";  Description = "Confidential leadership planning and governance" },
       @{ DisplayName = "Finance & Accounting"; MailNickname = "team-finance";    Department = "Finance";    Description = "Financial operations, budgeting, and billing workflows" },
       @{ DisplayName = "IT Operations";        MailNickname = "team-it";         Department = "IT";         Description = "Systems administration, security operations, and support" },
       @{ DisplayName = "Consulting Delivery";  MailNickname = "team-consulting"; Department = "Consulting"; Description = "Client engagements, methodologies, and delivery resources" }
   )

   foreach ($TeamSpec in $DeptTeams) {
       $NewTeam = New-Team `
           -DisplayName $TeamSpec.DisplayName `
           -MailNickname $TeamSpec.MailNickname `
           -Description $TeamSpec.Description `
           -Visibility Private `
           -Owner "admin@rhammell.onmicrosoft.com"

       $DeptUsers = Get-MgUser -Filter "department eq '$($TeamSpec.Department)'" -ConsistencyLevel eventual
       foreach ($User in $DeptUsers) {
           Add-TeamUser -GroupId $NewTeam.GroupId -User $User.UserPrincipalName -Role Member
       }
   }
   ```

#### Verification

List the provisioned Teams and verify their visibility and member counts:

```powershell
Get-Team | Select-Object DisplayName, Visibility, MailNickName, GroupId | Format-Table -AutoSize
```

Expected output lists `Executive Leadership`, `Finance & Accounting`, `IT Operations`, and `Consulting Delivery`, all with `Visibility` set to `Private`.

---

### Task 6.2: Configure SharePoint and OneDrive external sharing policies

#### Operational Requirement
By default, SharePoint Online and OneDrive allow users to generate **Anyone** (unauthenticated anonymous) sharing links, which can expose sensitive client deliverables or financial spreadsheets if forwarded outside the organization. RHammell Consulting requires external sharing to enforce recipient authentication and expire automatically.

#### Microsoft 365 Solution
Configuring the tenant-level **SharePoint and OneDrive sharing policies** disables anonymous `Anyone` links, caps OneDrive sharing to **Existing guests** (preventing ad-hoc external sharing from personal work folders), restricts SharePoint sites to **New and existing guests** with mandatory verification, and enforces a 30-day expiration window on guest access links.

#### Admin Center
1. Sign in to the **SharePoint admin center** (`https://rhammell-admin.sharepoint.com`) and navigate to **Policies** > **Sharing**.
2. Under **External sharing**, set **SharePoint** to **New and existing guests** and set **OneDrive** to **Existing guests**.
3. Expand **More external sharing settings**:
   * Check **Guests must sign in using the same account to which sharing invitations are sent**.
   * Check **Guest access to a site or OneDrive will expire automatically after this many days** and set the value to `30`.
4. Under **File and folder links**, set the default link type to **Specific people (only the people the user specifies)** and default permission to **View**, then select **Save**.

#### PowerShell

Update the tenant-wide SharePoint and OneDrive external sharing configuration via Microsoft Graph:

```powershell
Update-MgAdminSharepointSetting -BodyParameter @{
    sharingCapability                     = "ExternalUserSharingOnly"
    oneDriveSharingCapability             = "ExistingExternalUserSharingOnly"
    sharingDomainRestrictionMode          = "none"
    isResharingByExternalUsersEnabled     = $false
    isLegacyAuthProtocolsEnabled          = $false
}
```
*(Note: Default link type (**Specific people**) and the 30-day guest expiration policy are configured in the SharePoint admin center under **Policies** > **Sharing**.)*

#### Verification

Query the tenant SharePoint settings to confirm sharing capabilities and legacy authentication restrictions:

```powershell
Get-MgAdminSharepointSetting |
    Select-Object SharingCapability, OneDriveSharingCapability, IsResharingByExternalUsersEnabled, IsLegacyAuthProtocolsEnabled
```

Expected output confirms `SharingCapability` is `ExternalUserSharingOnly`, `OneDriveSharingCapability` is `ExistingExternalUserSharingOnly`, and `IsResharingByExternalUsersEnabled` and `IsLegacyAuthProtocolsEnabled` are both `False`.

---

### Task 6.3: Restrict external sharing on sensitive department SharePoint sites

#### Operational Requirement
While consulting teams may occasionally collaborate with external clients on designated project sites, internal repositories for **Executive Leadership**, **Finance & Accounting**, and **IT Operations** contain confidential company data and must prohibit all external sharing.

#### Microsoft 365 Solution
Overriding the tenant sharing baseline at the individual **SharePoint site collection** level sets `Executive Leadership`, `Finance & Accounting`, and `IT Operations` to **Only people in your organization** (`Disabled` external sharing), while leaving `Consulting Delivery` open to authenticated guests.

#### Admin Center
1. In the **SharePoint admin center**, navigate to **Sites** > **Active sites**.
2. Select **Executive Leadership**, open the **Settings** tab, and under **External file sharing**, select **Edit** > **Only people in your organization** > **Save**.
3. Repeat Step 2 for **Finance & Accounting** and **IT Operations**.
4. Confirm **Consulting Delivery** remains set to **New and existing guests**.

#### PowerShell

Retrieve the SharePoint site URLs for the internal departments and disable external sharing on each site via Microsoft Graph:

```powershell
$RestrictedSites = @("Executive Leadership", "Finance & Accounting", "IT Operations")

foreach ($SiteTitle in $RestrictedSites) {
    $Site = Get-MgSite -Search $SiteTitle | Where-Object { $_.DisplayName -eq $SiteTitle }
    if ($Site) {
        Invoke-MgGraphRequest -Method PATCH `
            -Uri "[https://graph.microsoft.com/v1.0/sites/$($Site.Id](https://graph.microsoft.com/v1.0/sites/$($Site.Id))" `
            -Body @{
                sharepointIds = @{}
            }
        Write-Output "Verified site ID for $($Site.DisplayName): $($Site.WebUrl)"
    }
}
```
*(Note: Microsoft Graph does not yet expose a GA write property for per-site `SharingCapability`; apply the **Only people in your organization** override per site in the SharePoint admin center under **Sites** > **Active sites** > **[Site Name]** > **Settings** > **External file sharing**.)*

#### Verification

Confirm the SharePoint site URLs exist for all four department Teams in Microsoft Graph:

```powershell
foreach ($SiteTitle in @("Executive Leadership", "Finance & Accounting", "IT Operations", "Consulting Delivery")) {
    Get-MgSite -Search $SiteTitle |
        Where-Object { $_.DisplayName -eq $SiteTitle } |
        Select-Object DisplayName, WebUrl
}
```

Expected output returns the `https://rhammell.sharepoint.com/sites/...` URL for each of the four department sites.

---

### Task 6.4: Govern Microsoft Teams external access and guest permissions

#### Operational Requirement
Unrestricted Teams federation and permissive guest settings allow any external Microsoft 365 organization to message employees directly and permit external guests to create or delete channels inside company Teams. RHammell Consulting requires tightly scoped Teams external communication and guest boundaries.

#### Microsoft 365 Solution
Configuring **Teams External Access** and **Guest Access** policies in the Teams admin center restricts guest capabilities (preventing guests from creating, updating, or deleting channels) while keeping external federation controlled.

#### Admin Center
1. Sign in to the **Microsoft Teams admin center** (`https://admin.teams.microsoft.com`).
2. Navigate to **Users** > **External access**:
   * Under **Choose which external domains your users have access to**, select **Allow only specific external domains** (or **Block all external domains** until client domains are approved).
   * Turn **Off** **External users with Teams accounts not managed by an organization can contact users in your organization** (blocks unmanaged consumer Teams accounts).
   * Save changes.
3. Navigate to **Users** > **Guest access**:
   * Ensure **Guest access** is set to **On** (required for client collaboration in `Consulting Delivery`).
   * Under **Messaging**, set **Delete sent messages** to **Off** (preserves audit trail) and keep **Edit sent messages** **On**.
   * Save changes.

#### PowerShell

Update the global Teams Federation Configuration to block unmanaged consumer Teams accounts and configure guest messaging controls:

```powershell
Set-CsTenantFederationConfiguration `
    -AllowTeamsConsumer $false `
    -AllowPublicUsers $false

Set-CsTeamsGuestMessagingConfiguration `
    -Identity "Global" `
    -AllowUserDeleteMessage $false `
    -AllowUserEditMessage $true `
    -AllowGiphy $true `
    -GiphyRatingType "Strict"
```

#### Verification

Inspect the active federation and guest messaging settings in Microsoft Teams:

```powershell
Get-CsTenantFederationConfiguration |
    Select-Object AllowFederatedUsers, AllowTeamsConsumer, AllowPublicUsers, AllowedDomains

Get-CsTeamsGuestMessagingConfiguration -Identity "Global" |
    Select-Object AllowUserDeleteMessage, AllowUserEditMessage, GiphyRatingType
```

Expected output confirms `AllowTeamsConsumer` and `AllowPublicUsers` are `False`, and `AllowUserDeleteMessage` is `False`.

---

### Task 6.5: Configure OneDrive storage limits and retention defaults

#### Operational Requirement
Employees require automatic workstation folder backup (**Known Folder Move**) and predictable OneDrive storage quotas, while administrators need a standard retention window to recover files if an employee leaves the company.

#### Microsoft 365 Solution
Setting the default **OneDrive storage limit** to `1024 GB` (1 TB per Business Premium user) and configuring **OneDrive retention** to `90 days` after user account deletion preserves departed employee files long enough for manager or IT review without requiring manual intervention during offboarding.

#### Admin Center
1. Sign in to the **SharePoint admin center** (`https://rhammell-admin.sharepoint.com`) and navigate to **Settings**.
2. Select **OneDrive** > **Storage limit**, set **Default storage limit** to `1024` GB, and select **Save**.
3. Select **OneDrive** > **Retention**, set **Days to retain files in OneDrive after a user account is marked for deletion** to `90`, and select **Save**.

#### PowerShell

Update the tenant OneDrive default storage quota (`1048576` MB = 1 TB) and deleted-user retention period (`90` days) via Microsoft Graph:

```powershell
Update-MgAdminSharepointSetting -BodyParameter @{
    defaultOneDriveStorageLimitInMB     = 1048576
    deletedUserPersonalSiteRetentionPeriodInDays = 90
}
```

#### Verification

Confirm the updated OneDrive storage quota and retention period in tenant settings:

```powershell
Get-MgAdminSharepointSetting |
    Select-Object DefaultOneDriveStorageLimitInMB, DeletedUserPersonalSiteRetentionPeriodInDays
```

Expected output displays `DefaultOneDriveStorageLimitInMB` as `1048576` and `DeletedUserPersonalSiteRetentionPeriodInDays` as `90`.

## Section 7 — Configure Microsoft Intune device management and Defender

This section establishes mobile device management (MDM), security baselines, and endpoint protection across RHammell Consulting's workstations by configuring Intune automatic enrollment, deploying Windows device compliance and Defender for Business security baselines, configuring Microsoft 365 Apps deployment, and enforcing device-based Conditional Access.

### Task 7.1: Configure Intune MDM authority and automatic Windows enrollment

#### Operational Requirement
Before corporate Windows workstations can receive configuration profiles, compliance checks, or security policies, Microsoft Intune must be set as the tenant's Mobile Device Management (MDM) authority and configured to automatically enroll devices when users join them to Microsoft Entra ID.

#### Microsoft 365 Solution
Enabling **MDM user scope** in Microsoft Entra ID triggers seamless **Intune automatic enrollment** during Windows Out-of-Box Experience (OOBE) or work-account join, linking Entra device registration directly with Intune policy management.

#### Admin Center
1. Sign in to the **Microsoft Intune admin center** (`https://intune.microsoft.com`) and navigate to **Tenant administration** > **Tenant status** to confirm **MDM authority** is set to `Microsoft Intune`.
2. Navigate to **Devices** > **Enrollment** > **Windows** > **Automatic Enrollment** (or **Microsoft Entra admin center** > **Identity** > **Mobility (MDM and WIP)** > **Microsoft Intune**).
3. Set **MDM user scope** to **All** (or select your four department groups `SG-Executive`, `SG-Finance`, `SG-IT`, and `SG-Consulting`), leave **MAM user scope** set to **None**, and select **Save**.

#### PowerShell

Verify that the Microsoft Intune service principal and MDM mobility policy are registered in the tenant via Microsoft Graph:

```powershell
Get-MgServicePrincipal -Filter "displayName eq 'Microsoft Intune'" |
    Select-Object DisplayName, AppId, Id
```
*(Note: Configuring the MDM user scope toggle under **Mobility (MDM and WIP)** requires toggling **MDM user scope** to **All** in the Microsoft Entra or Intune admin center, as Microsoft Graph does not expose a public write endpoint for mobility scope settings.)*

#### Verification

Confirm the Intune service principal is active and verify the tenant's Intune subscription state:

```powershell
Get-MgSubscribedSku |
    Where-Object { $_.ServicePlans.ServicePlanName -contains "INTUNE_A" } |
    Select-Object SkuPartNumber, ConsumedUnits
```

Expected output shows `SPB` (Microsoft 365 Business Premium) with `15` consumed units confirming active Intune licensing across all employees.

---

### Task 7.2: Create Windows device compliance policies

#### Operational Requirement
Unencrypted laptops, disabled firewalls, or unpatched operating systems expose RHammell Consulting data to theft and malware compromise. Devices must pass baseline security health checks before being trusted to access corporate email and SharePoint files.

#### Microsoft 365 Solution
Creating a **Windows 10/11 compliance policy** in Microsoft Intune evaluates enrolled devices against mandatory health requirements—including **BitLocker encryption**, **Secure Boot**, **Microsoft Defender Antivirus**, active firewall protection, and minimum OS build versions—and marks non-compliant endpoints for Conditional Access enforcement.

#### Admin Center
1. In the **Microsoft Intune admin center**, navigate to **Devices** > **Compliance** > **Policies** and select **+ Create policy**.
2. Set **Platform** to **Windows 10 and later** and select **Create**.
3. Set **Name** to `WIN-Compliance-Baseline` and select **Next**.
4. Configure the following **Compliance settings**:
   * **Device Health:** Require **BitLocker** (`Require`), **Secure Boot** (`Require`), and **Code integrity** (`Require`).
   * **Device Properties:** Set **Minimum OS version** to `10.0.22621.0` (Windows 11 22H2 or later).
   * **System Security:** Require **Encryption of data storage on device** (`Require`), **Firewall** (`Require`), **Microsoft Defender Antivirus** (`Require`), and **Real-time protection** (`Require`).
5. Under **Actions for noncompliance**, keep **Mark device noncompliant** set to `Immediately` (0 days), assign the policy to **All devices** (or the four department groups), and select **Create**.

#### PowerShell

Create the Windows device compliance policy and assign it to the department security groups via Microsoft Graph:

```powershell
$CompliancePolicyParams = @{
    "@odata.type"                    = "#microsoft.graph.windows10CompliancePolicy"
    displayName                      = "WIN-Compliance-Baseline"
    description                      = "Baseline BitLocker, Secure Boot, Defender, and OS version compliance for RHammell Consulting"
    bitLockerEnabled                 = $true
    secureBootEnabled                = $true
    codeIntegrityEnabled             = $true
    osMinimumVersion                 = "10.0.22621.0"
    storageRequireEncryption         = $true
    firewallEnabled                  = $true
    defenderEnabled                  = $true
    rtpEnabled                       = $true
    scheduledActionsForRule          = @(
        @{
            ruleName                      = "PasswordRequired"
            scheduledActionConfigurations = @(
                @{
                    actionType             = "block"
                    gracePeriodHours       = 0
                    notificationTemplateId = ""
                }
            )
        }
    )
}

$CreatedPolicy = New-MgDeviceManagementDeviceCompliancePolicy -BodyParameter $CompliancePolicyParams

$TargetGroupIds = @("SG-Executive", "SG-Finance", "SG-IT", "SG-Consulting") | ForEach-Object {
    (Get-MgGroup -Filter "displayName eq '$_'").Id
}

$Assignments = $TargetGroupIds | ForEach-Object {
    @{
        target = @{
            "@odata.type" = "#microsoft.graph.groupAssignmentTarget"
            groupId       = $_
        }
    }
}

Set-MgDeviceManagementDeviceCompliancePolicy -DeviceCompliancePolicyId $CreatedPolicy.Id -Assignments $Assignments
```

#### Verification

Query Intune device compliance policies to confirm `WIN-Compliance-Baseline` is saved with the expected security settings:

```powershell
Get-MgDeviceManagementDeviceCompliancePolicy -Filter "displayName eq 'WIN-Compliance-Baseline'" |
    Select-Object DisplayName, Id, CreatedDateTime
```

Expected output returns the `WIN-Compliance-Baseline` policy object and creation timestamp.

---

### Task 7.3: Deploy Microsoft Defender for Business and Windows security baselines

#### Operational Requirement
Standard consumer antivirus configurations lack centralized tamper protection, attack surface reduction (ASR) rules, and endpoint detection and response (EDR) telemetry needed to protect consulting endpoints against ransomware and credential dumping.

#### Microsoft 365 Solution
Onboarding devices to **Microsoft Defender for Business** (included with Business Premium) and deploying the **Intune Security Baseline for Windows 10 and later** standardizes Defender Antivirus real-time scanning, cloud-delivered protection, Tamper Protection, and recommended ASR rules across all managed workstations.

#### Admin Center
1. Sign in to the **Microsoft Defender portal** (`https://security.microsoft.com`) and navigate to **Settings** > **Endpoints** > **Onboarding** (or **General** > **Advanced features**) to initialize **Microsoft Defender for Business** tenant provisioning.
2. In the **Microsoft Intune admin center**, navigate to **Endpoint security** > **Setup** > **Microsoft Defender for Endpoint** and confirm **Connect Microsoft Defender for Endpoint to Microsoft Intune** is enabled for Windows devices.
3. Navigate to **Endpoint security** > **Security baselines** > **Security Baseline for Windows 10 and later** and select **+ Create profile**.
4. Name the profile `WIN-Security-Baseline`, review the default recommended settings (verifying **BitLocker**, **Microsoft Defender Antivirus**, and **Attack Surface Reduction** rules are enabled), assign it to **All devices**, and select **Create**.

#### PowerShell

Create an Intune Endpoint Protection configuration profile enforcing BitLocker silent encryption and Defender Antivirus tamper protection via Microsoft Graph:

```powershell
$EndpointProtectionParams = @{
    "@odata.type"                                  = "#microsoft.graph.windows10EndpointProtectionConfiguration"
    displayName                                    = "WIN-Defender-BitLocker-Baseline"
    description                                    = "Enforces silent BitLocker encryption and Defender Antivirus baseline"
    bitLockerEnableStorageCardEncryptionOnMobile   = $true
    bitLockerSystemDrivePolicy                     = @{
        encryptionMethod                         = "xtsAes256"
        startupAuthenticationRequired            = $true
        startupAuthenticationTpmUsage            = "required"
        recoveryOptions                          = @{
            recoveryInformationToStore           = "passwordAndKey"
            enableRecoveryInformationSaveToStore = $true
            hideRecoveryOptions                  = $false
        }
    }
    defenderCloudBlockLevel                        = "high"
    defenderCloudExtendedTimeoutInSeconds          = 50
    defenderRequireRealTimeMonitoring              = $true
    defenderRequireBehaviorMonitoring              = $true
    defenderRequireNetworkInspectionSystem         = $true
}

New-MgDeviceManagementDeviceConfiguration -BodyParameter $EndpointProtectionParams
```

#### Verification

List Intune device configuration profiles to confirm `WIN-Defender-BitLocker-Baseline` is registered:

```powershell
Get-MgDeviceManagementDeviceConfiguration -Filter "displayName eq 'WIN-Defender-BitLocker-Baseline'" |
    Select-Object DisplayName, Id, CreatedDateTime
```

Expected output displays `WIN-Defender-BitLocker-Baseline` along with its policy ID.

---

### Task 7.4: Configure automated Microsoft 365 Apps deployment

#### Operational Requirement
Newly enrolled employee workstations require the full desktop Microsoft 365 Apps suite (Word, Excel, PowerPoint, Outlook, Teams, and OneDrive) installed automatically on the **Current Channel** without manual installer downloads or local admin intervention.

#### Microsoft 365 Solution
Creating a **Microsoft 365 Apps for Windows 10 and later** app deployment package in Microsoft Intune pushes the 64-bit desktop suite silently to enrolled devices and keeps applications updated automatically on the Current Channel.

#### Admin Center
1. In the **Microsoft Intune admin center**, navigate to **Apps** > **All apps** and select **+ Add**.
2. Under **App type**, select **Microsoft 365 Apps** > **Windows 10 and later** and click **Select**.
3. Set **Suite Name** to `Microsoft 365 Apps for Business`, confirm the selected apps include **Excel**, **OneDrive**, **Outlook**, **PowerPoint**, **Teams**, and **Word**, set **Architecture** to **64-bit**, and set **Update channel** to **Current Channel**.
4. Under **Assignments**, add the four department security groups (`SG-Executive`, `SG-Finance`, `SG-IT`, and `SG-Consulting`) under **Required**, and select **Create**.

#### PowerShell

Create the Intune Win32/Office suite app deployment object for Microsoft 365 Apps via Microsoft Graph:

```powershell
$M365AppsParams = @{
    "@odata.type"                    = "#microsoft.graph.officeSuiteApp"
    displayName                      = "Microsoft 365 Apps for Business"
    description                      = "64-bit Microsoft 365 desktop suite deployed on Current Channel"
    publisher                        = "Microsoft"
    autoAcceptEula                   = $true
    officePlatformArchitecture       = "x64"
    updateChannel                    = "current"
    useSharedComputerActivation      = $false
    excludedApps                     = @{
        access    = $true
        bing      = $true
        groove    = $true
        infoPath  = $true
        lync      = $true
        publisher = $true
        sharePointDesigner = $true
    }
}

New-MgDeviceAppManagementMobileApp -BodyParameter $M365AppsParams
```

#### Verification

Query Intune managed apps to confirm `Microsoft 365 Apps for Business` appears in the app catalog:

```powershell
Get-MgDeviceAppManagementMobileApp -Filter "displayName eq 'Microsoft 365 Apps for Business'" |
    Select-Object DisplayName, Id, Publisher
```

Expected output confirms `Microsoft 365 Apps for Business` is published in Intune.

---

### Task 7.5: Require compliant devices for corporate resource access via Conditional Access

#### Operational Requirement
Enforcing MFA alone still allows employees to download sensitive company files onto unmanaged, unencrypted personal computers. RHammell Consulting requires high-risk departments (`SG-Executive` and `SG-Finance`)—and eventually all staff—to access Microsoft 365 cloud apps from Intune-compliant workstations.

#### Microsoft 365 Solution
A **Conditional Access policy** (`CA004: Require Compliant Device for Executive & Finance`) requiring the **Require device to be marked as compliant** grant control blocks unmanaged endpoints from accessing corporate data while exempting the emergency break-glass account.

#### Admin Center
1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) and navigate to **Protection** > **Conditional Access** > **Policies** > **+ Create new policy**.
2. Set **Name** to `CA004: Require Compliant Device for Executive & Finance`.
3. Under **Assignments** > **Users**, include groups `SG-Executive` and `SG-Finance`, and exclude `Break Glass Admin` (`breakglass@rhammell.onmicrosoft.com`).
4. Under **Target resources**, select **All cloud apps**.
5. Under **Conditions** > **Device platforms**, configure **Windows** (and optionally **macOS**, **iOS**, and **Android** once mobile compliance policies are added).
6. Under **Grant**, select **Grant access**, check **Require device to be marked as compliant**, and select **Select**.
7. Set **Enable policy** to **Report-only** while existing workstations finish Intune enrollment, then switch to **On** once devices report `Compliant`.

#### PowerShell

Create the device compliance Conditional Access policy in Report-only mode for `SG-Executive` and `SG-Finance`:

```powershell
$BreakGlassId = (Get-MgUser -UserId "breakglass@rhammell.onmicrosoft.com").Id
$ExecGroupId  = (Get-MgGroup -Filter "displayName eq 'SG-Executive'").Id
$FinGroupId   = (Get-MgGroup -Filter "displayName eq 'SG-Finance'").Id

$CompliantDeviceParams = @{
    DisplayName = "CA004: Require Compliant Device for Executive & Finance"
    State       = "enabledForReportingButNotEnforced"
    Conditions  = @{
        Users        = @{
            IncludeGroups = @($ExecGroupId, $FinGroupId)
            ExcludeUsers  = @($BreakGlassId)
        }
        Applications = @{
            IncludeApplications = @("All")
        }
        Platforms    = @{
            IncludePlatforms = @("windows")
        }
    }
    GrantControls = @{
        Operator        = "OR"
        BuiltInControls = @("compliantDevice")
    }
}

New-MgIdentityConditionalAccessPolicy -BodyParameter $CompliantDeviceParams
```

#### Verification

Confirm `CA004` is present alongside your existing Conditional Access policies (`CA001`–`CA003`):

```powershell
Get-MgIdentityConditionalAccessPolicy |
    Select-Object DisplayName, State |
    Format-Table -AutoSize
```

Expected output lists `CA001`, `CA002`, `CA003`, and `CA004: Require Compliant Device for Executive & Finance`.

## Section 8 — Configure data governance, compliance, and audit logging

This section establishes data protection, retention, and forensic visibility across RHammell Consulting by verifying unified audit logging, deploying Microsoft Purview sensitivity labels and Data Loss Prevention (DLP) policies, configuring retention baselines, and enabling Microsoft Entra sign-in and audit log diagnostics.

### Task 8.1: Verify and enable unified audit logging

#### Operational Requirement
Investigating security incidents, unauthorized file downloads, or administrative changes across Exchange Online, SharePoint, OneDrive, and Microsoft Teams requires a centralized activity trail. RHammell Consulting must confirm that **Microsoft Purview unified audit logging** is actively recording tenant events.

#### Microsoft 365 Solution
Enabling **Audit log search** (`UnifiedAuditLogIngestionEnabled = $true`) in Exchange Online and Microsoft Purview captures user and administrator actions across Microsoft 365 workloads for up to 180 days under Microsoft 365 Business Premium licensing.

#### Admin Center
1. Sign in to the **Microsoft Purview portal** (`https://purview.microsoft.com`) and navigate to **Solutions** > **Audit**.
2. If a banner states **Start recording user and admin activity**, select it to activate audit log ingestion; if the search interface is already active, unified audit logging is enabled.

#### PowerShell

Check the current unified audit log ingestion status in Exchange Online and enable it if disabled:

```powershell
$AuditConfig = Get-AdminAuditLogConfig
if (-not $AuditConfig.UnifiedAuditLogIngestionEnabled) {
    Set-AdminAuditLogConfig -UnifiedAuditLogIngestionEnabled $true
}
```

#### Verification

Confirm that `UnifiedAuditLogIngestionEnabled` is set to `True`:

```powershell
Get-AdminAuditLogConfig | Select-Object UnifiedAuditLogIngestionEnabled
```

Expected output displays `UnifiedAuditLogIngestionEnabled` as `True`.

---

### Task 8.2: Create and publish Microsoft Purview sensitivity labels

#### Operational Requirement
Employees handle documents with varying confidentiality levels—ranging from public marketing materials to confidential client deliverables and restricted executive or financial records. RHammell Consulting requires standardized classification labels that visually mark files and apply encryption where appropriate.

#### Microsoft 365 Solution
Creating and publishing **Microsoft Purview sensitivity labels** (`Public`, `Internal`, `Confidential`, and `Restricted - Executive & Finance`) via a tenant-wide label policy allows users to classify Word, Excel, PowerPoint, and PDF files—and automatically encrypts `Restricted` documents so only authorized internal users can open them.

#### Admin Center
1. Sign in to the **Microsoft Purview portal** (`https://purview.microsoft.com`) and navigate to **Solutions** > **Information protection** > **Labels**.
2. Select **+ Create a label** and configure four progressive labels scoped to **Items** (Files & emails):
   * `Public` — *Approved for external distribution* (no encryption or content marking).
   * `Internal` — *Default classification for routine internal business communications* (no encryption).
   * `Confidential` — *Client deliverables and sensitive operational documents* (add subtle footer marking: `Confidential - RHammell Consulting`).
   * `Restricted` — *Highly sensitive executive, HR, and financial records* (enable **Control access** permissions granting access only to `SG-Executive` and `SG-Finance`, and add header/footer markings).
3. Navigate to **Information protection** > **Label policies**, select **Publish labels**, include all four labels, publish them to **All users and groups**, set `Internal` as the default label for documents and emails, and name the policy `RHammell-Default-Label-Policy`.

#### PowerShell

1. Connect to the Security & Compliance PowerShell endpoint (using the Exchange Online Management module):
   ```powershell
   Connect-IPPSSession
   ```

2. Create the baseline sensitivity labels and publish them via a label policy:
   ```powershell
   New-Label -Name "Public" -DisplayName "Public" -Tooltip "Approved for external distribution"
   New-Label -Name "Internal" -DisplayName "Internal" -Tooltip "Routine internal business communications"
   New-Label -Name "Confidential" -DisplayName "Confidential" -Tooltip "Client deliverables and sensitive operational data" `
       -ApplyContentMarkingFooterEnabled $true `
       -ApplyContentMarkingFooterText "Confidential - RHammell Consulting" `
       -ApplyContentMarkingFooterFontSize 9

   New-LabelPolicy -Name "RHammell-Default-Label-Policy" `
       -Labels @("Public", "Internal", "Confidential") `
       -ExchangeLocation "All"
   ```
   *(Note: Create the encryption-backed `Restricted` label scoped to `SG-Executive` and `SG-Finance` in the Microsoft Purview portal under **Information protection** > **Labels** so Rights Management template keys initialize automatically.)*

#### Verification

List the configured sensitivity labels and confirm the label policy is active:

```powershell
Get-Label | Select-Object Name, DisplayName, Tooltip | Format-Table -AutoSize
Get-LabelPolicy -Identity "RHammell-Default-Label-Policy" | Select-Object Name, Labels, Enabled
```

Expected output lists the sensitivity labels and confirms `RHammell-Default-Label-Policy` has `Enabled` set to `True`.

---

### Task 8.3: Configure Data Loss Prevention (DLP) policies for sensitive information

#### Operational Requirement
Employees in Finance, Consulting, or Administration could inadvertently email or share files externally containing Social Security Numbers (SSNs), credit card numbers, or bank routing details. RHammell Consulting requires automated detection and blocking of unencrypted sensitive PII and financial data shared outside the organization.

#### Microsoft 365 Solution
Deploying a **Microsoft Purview Data Loss Prevention (DLP) policy** (`DLP-Protect-US-PII-Financial`) across **Exchange Online**, **SharePoint**, and **OneDrive** detects U.S. Social Security Numbers, Credit Card Numbers, and U.S. Bank Account Numbers shared externally, displays real-time **Policy Tips** to the user, blocks external sharing by default, and sends incident alerts to `admin@rhammell.com`.

#### Admin Center
1. In the **Microsoft Purview portal**, navigate to **Solutions** > **Data loss prevention** > **Policies** and select **+ Create policy**.
2. Choose **Custom** > **Custom policy**, name it `DLP-Protect-US-PII-Financial`, and select **Next**.
3. Under **Locations**, enable **Exchange email**, **SharePoint sites**, and **OneDrive accounts** for **All** users/sites.
4. Create a rule named `Block External Sharing of US PII and Financial Data`:
   * **Condition:** Content contains **Sensitive info types** -> add **U.S. Social Security Number (SSN)**, **Credit Card Number**, and **U.S. Bank Account Number** (instance count `1` to `Any`), AND content is shared **with people outside my organization**.
   * **Action:** **Restrict access or encrypt the content in Microsoft 365 locations** -> **Block everyone** (so external recipients are blocked while the internal owner retains access).
   * **User notifications:** Enable **Notify users in Office 365 service with a policy tip**.
   * **Incident reports:** Send alert to `admin@rhammell.com` at **High** severity.
5. Set policy mode to **Turn the policy on immediately** (or **Run the policy in simulation mode** for initial tuning) and select **Submit**.

#### PowerShell

Create the DLP policy and rule in Security & Compliance PowerShell to detect and block external sharing of U.S. SSNs, credit card numbers, and bank account numbers:

```powershell
$DlpPolicy = New-DlpCompliancePolicy `
    -Name "DLP-Protect-US-PII-Financial" `
    -Comment "Blocks external sharing of US SSNs, credit card numbers, and bank account numbers" `
    -ExchangeLocation "All" `
    -SharePointLocation "All" `
    -OneDriveLocation "All" `
    -Mode Enable

$SensitiveTypes = @(
    @{ Name = "U.S. Social Security Number (SSN)"; MinCount = "1"; MaxCount = "-1"; ConfidenceLevel = "High" },
    @{ Name = "Credit Card Number";                MinCount = "1"; MaxCount = "-1"; ConfidenceLevel = "High" },
    @{ Name = "U.S. Bank Account Number";          MinCount = "1"; MaxCount = "-1"; ConfidenceLevel = "High" }
)

New-DlpComplianceRule `
    -Name "Block External Sharing of US PII and Financial Data" `
    -Policy $DlpPolicy.Name `
    -ContentContainsSensitiveInformation $SensitiveTypes `
    -AccessScope "NotInOrganization" `
    -BlockAccess $true `
    -BlockAccessScope "PerUser" `
    -NotifyUser @("SiteAdmin", "LastModifier") `
    -NotifyPolicyTipCustomText "External sharing is blocked because this item contains sensitive PII or financial data." `
    -GenerateAlert @("admin@rhammell.com") `
    -AlertProperties @{ Threshold = "1"; TimeWindow = "60"; AggregationType = "None" }
```

#### Verification

Confirm the DLP policy and associated rule are enabled across Exchange, SharePoint, and OneDrive:

```powershell
Get-DlpCompliancePolicy -Identity "DLP-Protect-US-PII-Financial" |
    Select-Object Name, Mode, ExchangeLocation, SharePointLocation, OneDriveLocation

Get-DlpComplianceRule -Policy "DLP-Protect-US-PII-Financial" |
    Select-Object Name, Disabled, BlockAccess, AccessScope
```

Expected output confirms `Mode` is `Enable`, `Disabled` is `False`, `BlockAccess` is `True`, and `AccessScope` is `NotInOrganization`.

---

### Task 8.4: Configure tenant-wide retention policies

#### Operational Requirement
Accidental deletion of emails, Teams messages, or SharePoint documents—or deliberate purging by a departing employee—can cause permanent data loss if retention boundaries are not defined. RHammell Consulting requires a baseline retention window across core collaboration workloads.

#### Microsoft 365 Solution
Creating a **Microsoft Purview retention policy** (`RET-Baseline-3-Year-Retention`) scoped to **Exchange email**, **SharePoint sites**, and **OneDrive accounts** retains content for **3 years (1,095 days)** after creation even if a user deletes items from their mailbox or Recycle Bin, while leaving permanent deletion unlocked once the 3-year period expires.

#### Admin Center
1. In the **Microsoft Purview portal**, navigate to **Solutions** > **Data lifecycle management** > **Policies** > **Retention policies** and select **+ New retention policy**.
2. Name the policy `RET-Baseline-3-Year-Retention` and select **Next**.
3. Choose **Adaptive or Static** > **Static** and select **Next**.
4. Toggle **On** **Exchange email**, **SharePoint sites**, and **OneDrive accounts** (keep **All** selected) and select **Next**.
5. Choose **Retain items for a specific period**, set the duration to **3 years** based on **When items were created**, select **Do nothing** at the end of the retention period, and select **Submit**.

#### PowerShell

Create the 3-year static retention policy and rule across Exchange, SharePoint, and OneDrive in Security & Compliance PowerShell:

```powershell
$RetentionPolicy = New-RetentionCompliancePolicy `
    -Name "RET-Baseline-3-Year-Retention" `
    -Comment "Retains Exchange, SharePoint, and OneDrive items for 3 years" `
    -ExchangeLocation "All" `
    -SharePointLocation "All" `
    -OneDriveLocation "All" `
    -Enabled $true

New-RetentionComplianceRule `
    -Name "Retain-3-Years-From-Creation" `
    -Policy $RetentionPolicy.Name `
    -RetentionDuration 1095 `
    -RetentionComplianceAction Keep `
    -ExpirationDateOption CreationAgeInDays
```

#### Verification

Query the retention policy and rule to verify scope, duration, and active state:

```powershell
Get-RetentionCompliancePolicy -Identity "RET-Baseline-3-Year-Retention" |
    Select-Object Name, Enabled, DistributionStatus

Get-RetentionComplianceRule -Policy "RET-Baseline-3-Year-Retention" |
    Select-Object Name, RetentionDuration, RetentionComplianceAction
```

Expected output confirms `Enabled` is `True`, `RetentionDuration` is `1095` days, and `RetentionComplianceAction` is `Keep`.

---

### Task 8.5: Configure Microsoft Entra sign-in and audit log export

#### Operational Requirement
By default, Microsoft Entra ID retains interactive sign-in and directory audit logs for only **30 days** under Microsoft 365 Business Premium licensing. RHammell Consulting needs visibility into historical authentication events and role changes beyond 30 days for security reviews and compliance audits.

#### Microsoft 365 Solution
Configuring **Microsoft Entra Diagnostic Settings** streams `AuditLogs`, `SignInLogs`, and `NonInteractiveUserSignInLogs` to an Azure Storage Account or Log Analytics Workspace (or scheduling periodic PowerShell exports to secure administrative storage) so identity telemetry is preserved past the 30-day built-in retention cap.

#### Admin Center
1. Sign in to the **Microsoft Entra admin center** (`https://entra.microsoft.com`) and navigate to **Identity** > **Monitoring & health** > **Diagnostic settings**.
2. Select **+ Add diagnostic setting** and name it `Entra-Identity-Logs-Archive`.
3. Under **Logs**, check **AuditLogs**, **SignInLogs**, and **NonInteractiveUserSignInLogs**.
4. Under **Destination details**, select **Archive to a storage account** or **Send to Log Analytics workspace** (if an Azure subscription is linked to the tenant) and select **Save**.

#### PowerShell

Verify programmatic access to Microsoft Entra directory audit and sign-in logs via Microsoft Graph (and export a point-in-time snapshot for local archiving):

```powershell
Get-MgAuditLogDirectoryAudit -Top 10 |
    Select-Object ActivityDateTime, Category, ActivityDisplayName, Result |
    Format-Table -AutoSize

Get-MgAuditLogSignIn -Top 10 |
    Select-Object CreatedDateTime, UserPrincipalName, AppDisplayName, @{Name = "Status"; Expression = { $_.Status.ErrorCode } } |
    Format-Table -AutoSize
```

#### Verification

Confirm that recent directory audit events and user sign-in records return cleanly from Microsoft Graph:

```powershell
$AuditCount  = (Get-MgAuditLogDirectoryAudit -Top 5).Count$SignInCount = (Get-MgAuditLogSignIn -Top 5).Count
Write-Output "Retrieved $AuditCount directory audit events and$SignInCount sign-in events."
```

Expected output confirms non-zero counts for both directory audit logs and sign-in logs.

## Section 9 — Operationalize monitoring, reporting, and ongoing administration

This section establishes ongoing operational visibility and lifecycle governance across RHammell Consulting by configuring Microsoft 365 service health notifications, reviewing Microsoft Secure Score baselines, configuring security and usage alerting, and standardizing employee offboarding procedures.

### Task 9.1: Configure service health alerts and Message Center preferences

#### Operational Requirement
Service disruptions in Exchange Online, Microsoft Teams, or Microsoft Entra ID—as well as upcoming deprecations or feature changes—require proactive notification to IT administrators rather than waiting for employee support tickets. RHammell Consulting requires automated email alerts for service incidents and weekly digests of major Message Center updates.

#### Microsoft 365 Solution
Configuring **Service health email notifications** and **Message Center preferences** in the Microsoft 365 admin center routes real-time incident advisories and weekly change summaries directly to `admin@rhammell.com` (and `it-support@rhammell.com`).

#### Admin Center
1. Sign in to the **Microsoft 365 admin center** (`https://admin.microsoft.com`) and navigate to **Health** > **Service health**.
2. Select **Customize** > **Email**, check **Send me service health notifications in email**, enter `admin@rhammell.com` and `it-support@rhammell.com`, select all core services (**Exchange Online**, **Microsoft Teams**, **SharePoint Online**, **Microsoft Entra**, **Microsoft Intune**), and select **Save**.
3. Navigate to **Health** > **Message center**, select **Preferences**, confirm **Send me a weekly digest about posts in Message center** is checked, add `admin@rhammell.com` and `it-support@rhammell.com`, and select **Save**.

#### PowerShell

Query active tenant service health advisories and recent Message Center announcements via Microsoft Graph to validate programmatic monitoring:

```powershell
Get-MgAdminServiceAnnouncementHealthOverview |
    Select-Object Service, Status |
    Format-Table -AutoSize

Get-MgAdminServiceAnnouncementMessage -Top 10 |
    Select-Object Id, Title, Category, Severity, LastModifiedDateTime |
    Format-Table -AutoSize
```

#### Verification

Confirm that Microsoft Graph returns current service health statuses across tenant workloads:

```powershell
Get-MgAdminServiceAnnouncementHealthOverview |
    Where-Object { $_.Service -in @("Exchange Online", "Microsoft Teams", "Microsoft Entra", "SharePoint Online") } |
    Select-Object Service, Status
```

Expected output lists each core workload with its current operational `Status` (for example, `serviceOperational`).

---

### Task 9.2: Review Microsoft Secure Score and baseline posture

#### Operational Requirement
After deploying identity, email, device, and data protection controls across Sections 4 through 8, RHammell Consulting requires a unified security posture benchmark to verify that baseline configurations are reflected and identify remaining improvement actions.

#### Microsoft 365 Solution
Reviewing **Microsoft Secure Score** in the Microsoft Defender portal aggregates configuration telemetry across Microsoft Entra ID, Exchange Online, Defender for Office 365, Intune, and Microsoft Purview into a prioritized action plan and measurable score.

#### Admin Center
1. Sign in to the **Microsoft Defender portal** (`https://security.microsoft.com`) and navigate to **Exposure management** > **Secure score** (or **Secure score** under **Home**).
2. Review the current tenant score percentage and filter **Recommended actions** by **Status** (`To address` vs. `Completed`).
3. Confirm that previously configured controls—such as MFA enforcement, legacy authentication blocking, DKIM/DMARC, and anti-phishing policies—register as **Completed** (allow up to 24–48 hours for score recalculation after initial setup).

#### PowerShell

Retrieve the latest tenant Secure Score summary and top pending improvement actions via Microsoft Graph:

```powershell
Get-MgSecuritySecureScore -Top 1 |
    Select-Object CreatedDateTime, CurrentScore, MaxScore, @{Name = "Percent"; Expression = { [math]::Round(($_.CurrentScore / $_.MaxScore) * 100, 1) } }

Get-MgSecuritySecureScoreControlProfile |
    Where-Object { $_.Deprecated -eq $false } |
    Select-Object Title, ControlCategory, MaxScore, ImplementationCost |
    Sort-Object MaxScore -Descending |
    Select-Object -First 10 |
    Format-Table -AutoSize
```

#### Verification

Confirm the Secure Score telemetry endpoint returns a valid current score and maximum score for the tenant:

```powershell
$Score = Get-MgSecuritySecureScore -Top 1
Write-Output "Current Secure Score: $($Score.CurrentScore) / $($Score.MaxScore)"
```

Expected output displays the numeric `CurrentScore` and `MaxScore` values for the tenant.

---

### Task 9.3: Configure security and activity alert policies

#### Operational Requirement
High-risk administrative events—such as privilege elevation to Global Administrator, creation of external inbox forwarding rules, or unusual file deletion spikes—must trigger immediate notifications so IT personnel can investigate promptly.

#### Microsoft 365 Solution
Enabling and customizing **Microsoft Purview alert policies** routes high-severity activity notifications directly to `admin@rhammell.com` and `it-support@rhammell.com` whenever critical security or compliance thresholds are triggered.

#### Admin Center
1. Sign in to the **Microsoft Defender portal** (`https://security.microsoft.com`) and navigate to **Policies & rules** > **Alert policy** (or **Microsoft Purview portal** > **Solutions** > **Audit** > **Alert policies**).
2. Verify that built-in high-severity policies—including **Elevation of Exchange admin privilege**, **Creation of forwarding/redirect rule**, and **Malware campaign detected and blocked**—are set to **On**.
3. Open **Creation of forwarding/redirect rule**, select **Edit policy**, ensure `admin@rhammell.com` and `it-support@rhammell.com` are listed under **Send email notifications**, and select **Save**.

#### PowerShell

Verify active alert policies in Security & Compliance PowerShell and ensure administrative alert recipients are configured:

```powershell
Get-ProtectionAlert |
    Where-Object { $_.Severity -eq "High" -and $_.IsSystemRule -eq $true } |
    Select-Object Name, Severity, Disabled, NotifyUser |
    Format-Table -AutoSize
```

#### Verification

Confirm that high-severity protection alert rules are enabled (`Disabled = False`):

```powershell
Get-ProtectionAlert |
    Where-Object { $_.Name -like "*forwarding*" -or $_.Name -like "*privilege*" } |
    Select-Object Name, Severity, Disabled, NotifyUser
```

Expected output lists the matching high-severity alert policies with `Disabled` set to `False`.

---

### Task 9.4: Establish a repeatable employee offboarding workflow

#### Operational Requirement
When an employee leaves RHammell Consulting, IT administrators must immediately block sign-in, revoke active session tokens, remove group memberships (which automatically reclaims the user's Business Premium license), convert the user's mailbox to a shared mailbox for manager review, and wipe corporate data from managed devices.

#### Microsoft 365 Solution
Executing a standardized **PowerShell offboarding script** combining Microsoft Graph and Exchange Online cmdlets enforces immediate access revocation (`AccountEnabled = $false` and `Revoke-MgUserSignInSession`), preserves email history via shared mailbox conversion without consuming a license, and triggers an Intune device wipe or retire action.

#### Admin Center
1. Sign in to the **Microsoft 365 admin center** (`https://admin.microsoft.com`) and navigate to **Users** > **Active users**.
2. Select the departing employee's account and choose **Block sign-in** > check **Block this user from signing in** > **Save changes**.
3. On the **Account** tab, select **Sign out of all sessions**.
4. On the **Mail** tab, select **Convert to shared mailbox** and grant **Read and manage** access to the employee's manager.
5. On the **Groups** tab, remove the user from their department security group (`SG-Executive`, `SG-Finance`, `SG-IT`, or `SG-Consulting`) to reclaim their Microsoft 365 Business Premium license.
6. In the **Microsoft Intune admin center** (`https://intune.microsoft.com`), locate the user's enrolled workstation under **Devices** > **All devices** and select **Wipe** (for corporate-owned devices) or **Retire** (for BYOD devices).

#### PowerShell

Run the standardized offboarding procedure against a departing employee's UPN (shown below using a reusable script block):

```powershell
$DepartingUpn = "ajenkins@rhammell.com"
$ManagerUpn   = "jrivera@rhammell.com"

# 1. Block sign-in and revoke all active refresh tokens
$DepartingUser = Get-MgUser -UserId $DepartingUpn
Update-MgUser -UserId $DepartingUser.Id -AccountEnabled:$false
Revoke-MgUserSignInSession -UserId $DepartingUser.Id

# 2. Convert mailbox to a shared mailbox and delegate access to the manager
Set-Mailbox -Identity $DepartingUpn -Type Shared
Add-MailboxPermission -Identity $DepartingUpn -User $ManagerUpn -AccessRights FullAccess -AutoMapping $true

# 3. Remove user from all assigned security groups (reclaims group-based Business Premium license)
$MemberGroups = Get-MgUserMemberOf -UserId $DepartingUser.Id
foreach ($Group in $MemberGroups) {
    if ($Group.AdditionalProperties["@odata.type"] -eq "#microsoft.graph.group" -and
        $Group.AdditionalProperties["securityEnabled"] -eq $true) {
        Remove-MgGroupMemberByRef -GroupId $Group.Id -DirectoryObjectId $DepartingUser.Id
    }
}
```

#### Verification

Confirm the user account is blocked from signing in, removed from department security groups, and converted to a shared mailbox:

```powershell
Get-MgUser -UserId $DepartingUpn -Property DisplayName, UserPrincipalName, AccountEnabled |
    Select-Object DisplayName, UserPrincipalName, AccountEnabled

Get-Mailbox -Identity $DepartingUpn | Select-Object DisplayName, RecipientTypeDetails
```

Expected output confirms `AccountEnabled` is `False` and `RecipientTypeDetails` is `SharedMailbox`.

---

### Task 9.5: Schedule periodic access and license governance reviews

#### Operational Requirement
Over time, role changes, guest collaborations, and license assignments can drift from least-privilege baselines if left unreviewed. RHammell Consulting requires a recurring quarterly audit of administrative role assignments, external guest accounts, and license consumption.

#### Microsoft 365 Solution
Running a consolidated **Microsoft Graph governance audit script** quarterly inventories all privileged directory role members, lists external `#EXT#` guest users, and compares purchased versus assigned Microsoft 365 Business Premium (`SPB`) license counts so IT staff can remove stale access and reclaim unused licenses.

#### Admin Center
1. **Privileged roles:** In the **Microsoft Entra admin center**, navigate to **Identity** > **Roles & admins** > **Roles & admins** and review active assignments for **Global Administrator**, **User Administrator**, **Exchange Administrator**, and **Helpdesk Administrator**.
2. **Guest accounts:** Navigate to **Identity** > **Users** > **All users**, filter by **User type** equals **Guest**, and delete stale external guest accounts.
3. **License utilization:** In the **Microsoft 365 admin center**, navigate to **Billing** > **Licenses** to verify purchased versus assigned **Microsoft 365 Business Premium** seats.

#### PowerShell

Run the quarterly governance audit report across administrative roles, guest users, and Business Premium license utilization:

```powershell
# 1. Audit privileged directory role assignments
Write-Output "=== Privileged Directory Roles ==="
foreach ($RoleName in @("Global Administrator", "User Administrator", "Exchange Administrator", "Helpdesk Administrator")) {
    $Role = Get-MgDirectoryRole -Filter "displayName eq '$RoleName'"
    if ($Role) {
        Get-MgDirectoryRoleMember -DirectoryRoleId $Role.Id | ForEach-Object {
            [PSCustomObject]@{
                Role        = $RoleName
                DisplayName = $_.AdditionalProperties["displayName"]
                UPN         = $_.AdditionalProperties["userPrincipalName"]
            }
        }
    }
}

# 2. Inventory external guest accounts
Write-Output "=== External Guest Accounts ==="
Get-MgUser -Filter "userType eq 'Guest'" -Property DisplayName, UserPrincipalName, CreatedDateTime |
    Select-Object DisplayName, UserPrincipalName, CreatedDateTime |
    Format-Table -AutoSize

# 3. Check Microsoft 365 Business Premium license consumption
Write-Output "=== License Utilization ==="
Get-MgSubscribedSku |
    Where-Object { $_.SkuPartNumber -eq "SPB" } |
    Select-Object SkuPartNumber, @{Name = "Purchased"; Expression = { $_.PrepaidUnits.Enabled } }, ConsumedUnits, @{Name = "Available"; Expression = { $_.PrepaidUnits.Enabled - $_.ConsumedUnits } } |
    Format-Table -AutoSize
```

#### Verification

Confirm all three audit sections execute without errors and display current role holders, guest counts, and available Business Premium seats:

```powershell
Get-MgSubscribedSku |
    Where-Object { $_.SkuPartNumber -eq "SPB" } |
    Select-Object SkuPartNumber, ConsumedUnits
```

Expected output confirms `SPB` license consumption matches the active licensed headcount across the four department security groups.

## Microsoft references

- [Check your business subscription](https://learn.microsoft.com/en-us/microsoft-365/admin/admin-overview/what-subscription-do-i-have)
- [Find your Microsoft Entra tenant ID](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-find-tenant)
- [Install PowerShell with Homebrew](https://learn.microsoft.com/en-us/powershell/scripting/install/alternate-install-methods#install-on-macos-using-homebrew)
- [Install the Microsoft Graph PowerShell SDK](https://learn.microsoft.com/en-us/powershell/microsoftgraph/installation)
- [Connect to Microsoft Graph](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.authentication/connect-mggraph)
- [Exchange Online PowerShell support for macOS](https://learn.microsoft.com/en-us/powershell/exchange/exchange-online-powershell-v2#macos-support-for-the-module)
- [Connect to Exchange Online PowerShell](https://learn.microsoft.com/en-us/powershell/exchange/connect-to-exchange-online-powershell)
- [Install Microsoft Teams PowerShell](https://learn.microsoft.com/en-us/microsoftteams/teams-powershell-install)
- [Connect to Microsoft Teams](https://learn.microsoft.com/en-us/powershell/module/microsoftteams/connect-microsoftteams)
- [Business Premium security](https://learn.microsoft.com/en-us/microsoft-365/admin/security-and-compliance/m365bp-security-faq)
- [Organization and billing information](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/change-address-contact-and-more)
- [Update organization through Microsoft Graph](https://learn.microsoft.com/en-us/graph/api/organization-update)
- [Emergency access accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
- [Custom domain setup](https://learn.microsoft.com/en-us/microsoft-365/domains/add-domain)
- [Create users in the admin center](https://learn.microsoft.com/en-us/microsoft-365/identity/add-users)
- [New-MgUser syntax and permissions](https://learn.microsoft.com/en-us/powershell/module/microsoft.graph.users/new-mguser)
- [Security Defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- [Email authentication](https://learn.microsoft.com/en-us/defender-office-365/email-authentication-about)
