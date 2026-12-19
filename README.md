# Windows Server Full Lab - FINAL.LOCAL

Final exam lab for the Windows Server course (MCSA). Every task below is documented step by step with screenshots.

## Lab environment

| Item | Value |
|---|---|
| Domain | `FINAL.LOCAL` |
| Primary domain controller | `PDC` - 192.168.1.2/24 |
| Additional domain controller (Server Core) | `ADC` - 192.168.1.3/24 |
| Gateway | 192.168.1.1 |
| Departments (OUs) | HR, Sales, Dev, IT |

## Contents

1. [Domain environment](#task-1---domain-environment)
2. [Organizational Units](#task-2---organizational-units)
3. [Users and groups](#task-3---users-and-groups)
4. [Password policy](#task-4---password-policy)
5. [Account lockout policy](#task-5---account-lockout-policy)
6. [Remote Desktop via Group Policy](#task-6---remote-desktop-via-group-policy)
7. [Remote Assistance](#task-7---remote-assistance)
8. [Restrictions: external storage, Task Manager, Control Panel](#task-8---restrictions-external-storage-task-manager-control-panel)
9. [DHCP scope](#task-9---dhcp-scope)
10. [DHCP failover and Additional Domain Controller (ADC)](#task-10---dhcp-failover-and-additional-domain-controller-adc)
11. [IIS web server on PDC and Core](#task-11---iis-web-server-on-pdc-and-core)
12. [DNS load balancing for www.final.local](#task-12---dns-load-balancing-for-wwwfinallocal)
13. [Shared folder for Dev and HR with file screening](#task-13---shared-folder-for-dev-and-hr-with-file-screening)
14. [Mapped network drive for Dev and HR](#task-14---mapped-network-drive-for-dev-and-hr)
15. [Public mapped drive with 2 GB quota](#task-15---public-mapped-drive-with-2-gb-quota)
16. [Printer with black and white and time restriction](#task-16---printer-with-black-and-white-and-time-restriction)
17. [Active Directory Recycle Bin](#task-17---active-directory-recycle-bin)
18. [Join a client machine to the domain](#task-18---join-a-client-machine-to-the-domain)
19. [Daily full server backup](#task-19---daily-full-server-backup)

---

## Task 1 - Domain environment

**Requirement:** Create a domain environment with the domain name `FINAL.LOCAL` on a server named `PDC`, with IP address 192.168.1.2/24 and gateway 192.168.1.1.

### Steps

1. **Create the VM** in VMware Workstation (Typical configuration) and name it `PDC`.
2. **Set the hardware:** 4 GB RAM, 2 processors, network adapter on Host-only, and the Windows Server 2025 ISO attached to the CD/DVD drive.

   ![VM hardware](images/task-01/01-vm-hardware.png)

3. **Install Windows Server 2025 Datacenter (Desktop Experience).** Choose *Install Windows Server*, select the image, set the Administrator password, then install VMware Tools (VM > Install VMware Tools).
4. **Rename the computer to `PDC`** and set the time zone to (UTC+01:00) Amsterdam, Berlin, Bern, Rome, Stockholm, Vienna.
5. **Set a static IP** on Ethernet0:

   | Setting | Value |
   |---|---|
   | IP address | 192.168.1.2 |
   | Subnet mask | 255.255.255.0 |
   | Default gateway | 192.168.1.1 |
   | Preferred DNS | 192.168.1.2 |

   ![Static IP](images/task-01/02-static-ip.png)

6. **Install the AD DS role:** Server Manager > Add roles and features > Active Directory Domain Services > Add Features > Install.
7. **Promote the server:** click *Promote this server to a domain controller*, choose *Add a new forest*, and enter the root domain name `FINAL.LOCAL`. Finish the wizard (set the DSRM password) and let the server restart.

   ![New forest FINAL.LOCAL](images/task-01/03-new-forest.png)

### Result

`PDC` is in the domain `FINAL.LOCAL` with IP 192.168.1.2.

![Result](images/task-01/04-result.png)

## Task 2 - Organizational Units

**Requirement:** Create a separate OU for each department: HR, Sales, Dev and IT.

### Steps

1. Open **Server Manager > Tools > Active Directory Users and Computers**.
2. Right-click the domain `FINAL.LOCAL` > **New > Organizational Unit**.

   ![New OU](images/task-02/01-new-ou.png)

3. Enter the name and click OK. Repeat for all four: `HR`, `Sales`, `Dev`, `IT`.

### Result

The four OUs `HR`, `Sales`, `Dev` and `IT` exist under `FINAL.LOCAL`.

![OUs](images/task-02/02-result.png)

## Task 3 - Users and groups

**Requirement:** Create users in each department, create a separate group for each department and add the users to their department group.

Users can be created one by one in the GUI (manual) or in bulk from a CSV file with PowerShell. Both methods are shown below.

### Method 1 - Manual (example: Sales OU)

1. Open **Server Manager > Tools > Active Directory Users and Computers**.
2. Right-click the `Sales` OU > **New > User**.
3. Enter the first name, last name and user logon name (`@FINAL.LOCAL`). Example shown: `max.mustermann`.

   ![New user in Sales OU](images/task-03/00-new-user-manual.png)

4. Click **Next**, set the password and finish the wizard.

### Method 2 - Bulk with PowerShell (example: IT OU)

1. **Prepare `users.csv`** with the columns `FirstName`, `LastName`, `FullName`, `UserLoginName`, `Password` (5 users: Lukas Mueller, Anna Schmidt, Maximilian Schneider, Julia Fischer, Jonas Weber). Copy it to the Desktop of `PDC`.
2. **Open PowerShell ISE as administrator** (Start > search *Windows PowerShell ISE* > Run as administrator).
3. **Run the script.** It reads the CSV and creates each user, enabled, inside the `IT` OU:

   ```powershell
   Import-Module ActiveDirectory

   $Users = Import-Csv -Path "C:\Users\Administrator\Desktop\users.csv"

   foreach ($User in $Users) {
       $SecurePassword = ConvertTo-SecureString $User.Password -AsPlainText -Force

       New-ADUser `
           -Name $User.FullName `
           -GivenName $User.FirstName `
           -Surname $User.LastName `
           -SamAccountName $User.UserLoginName `
           -UserPrincipalName "$($User.UserLoginName)@final.local" `
           -AccountPassword $SecurePassword `
           -Path "OU=IT,DC=Final,DC=local" `
           -Enabled $true `
           -ChangePasswordAtLogon $false
   }
   ```

4. **Check the users** in Active Directory Users and Computers > `IT` OU.

   ![Users in IT OU](images/task-03/01-users-in-it-ou.png)

### Groups (example: IT)

1. **Create the group:** right-click `FINAL.LOCAL` > New > Group. Name `IT-group`, scope **Global**, type **Security**.

   ![Create IT-group](images/task-03/02-create-group.png)

2. **Add the users:** open the `IT` OU, select all five users, right-click > **Add to a group...** and choose `IT-group`.

### Result

`IT-group` has all five IT users as members.

![IT-group members](images/task-03/03-group-members.png)

## Task 4 - Password policy

**Requirement:** Passwords must change every 60 days, have a minimum length of 6 characters, meet complexity requirements, and the last 3 passwords are remembered.

### Steps

1. Open **Server Manager > Tools > Group Policy Management**.
2. Expand **Forest: FINAL.LOCAL > Domains > FINAL.LOCAL**, right-click **Default Domain Policy** > **Edit**.

   ![Edit Default Domain Policy](images/task-04/01-edit-default-domain-policy.png)

3. Go to **Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy**.
4. Double-click each policy, tick *Define this policy setting*, set the value and click OK:

   | Policy | Value |
   |---|---|
   | Maximum password age | 60 days |
   | Minimum password length | 6 characters |
   | Password must meet complexity requirements | Enabled |
   | Enforce password history | 3 passwords remembered |

### Apply and verify on a client computer

Clients refresh Group Policy on their own about every 90 minutes. To apply it immediately, sign in on a domain-joined client and run `gpupdate /force` in Command Prompt or PowerShell, then check the effective policy with `net accounts /domain`.

### Result

![Password policy result](images/task-04/02-result.png)

## Task 5 - Account lockout policy

**Requirement:** Lock the account for 1 hour after 4 wrong password attempts.

### Steps

1. Open **Group Policy Management**, right-click **Default Domain Policy** (under `FINAL.LOCAL`) > **Edit**.
2. Go to **Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy**.
3. Double-click each policy, tick *Define this policy setting*, set the value and click OK:

   | Policy | Value |
   |---|---|
   | Account lockout duration | 60 minutes |
   | Account lockout threshold | 4 invalid logon attempts |

   ![Account lockout threshold](images/task-05/01-lockout-threshold.png)

   Windows also sets *Reset account lockout counter after* to 10 minutes and enables *Allow Administrator account lockout* once the threshold is defined.

### Apply and verify

Run `gpupdate /force` on a client, then `net accounts /domain` should show the lockout threshold (4) and duration (60 minutes).

### Result

![Account lockout result](images/task-05/02-result.png)

## Task 6 - Remote Desktop via Group Policy

**Requirement:** Enable Remote Desktop for all domain computers using Group Policy.

### Steps

1. Open **Group Policy Management**, right-click `FINAL.LOCAL` > **Create a GPO in this domain, and Link it here...** and name it `enable-remote-desktop`.
2. Right-click the new GPO > **Edit**.
3. Enable Remote Desktop connections:
   **Computer Configuration > Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections**.
   Open **Allow users to connect remotely by using Remote Desktop Services**, select **Enabled** and click OK.

   ![Allow remote connections](images/task-06/01-allow-remote-connections.png)

4. Open the firewall for Remote Desktop:
   **Computer Configuration > Policies > Windows Settings > Security Settings > Windows Defender Firewall with Advanced Security > Inbound Rules**.
   Right-click > **New Rule...** > **Predefined: Remote Desktop** > Next > allow the connection > Finish.

### Apply and verify

This is a computer policy: run `gpupdate /force` on the target computer (restart if it does not apply), then connect to it from another machine with `mstsc /v:<computer-name>`.

### Result

Three inbound rules are enabled and set to Allow: Remote Desktop User Mode (UDP-In), User Mode (TCP-In) and Shadow (TCP-In), on port 3389.

![Remote Desktop firewall rules](images/task-06/02-firewall-rules.png)

## Task 7 - Remote Assistance

**Requirement:** Allow Remote Assistance for all computers and assign the IT group as helpers.

### Steps

1. In **Group Policy Management**, right-click `FINAL.LOCAL` > **Create a GPO in this domain, and Link it here...**, name it `allow-remote-assistance`, then right-click it > **Edit**.
2. Go to **Computer Configuration > Policies > Administrative Templates > System > Remote Assistance**.
3. Open **Configure Offer Remote Assistance**:
   - Select **Enabled**.
   - Permit remote control: **Allow helpers to remotely control the computer**.
   - Click **Show...** next to Helpers and add `Final\IT-group`.
   - Click OK.

   ![Offer Remote Assistance with IT-group as helpers](images/task-07/01-offer-remote-assistance.png)

4. Open **Configure Solicited Remote Assistance**:
   - Select **Enabled**.
   - Permit remote control: **Allow helpers to remotely control the computer**.
   - Maximum ticket time: 1 hour, email method: Simple MAPI.
   - Click OK.

   ![Solicited Remote Assistance](images/task-07/02-solicited-remote-assistance.png)

5. Install the feature on the server: **Server Manager > Manage > Add Roles and Features** > **Features** > tick **Remote Assistance** > Next > Install.

   ![Install the Remote Assistance feature](images/task-07/03-install-feature.png)

6. Open the firewall for it. In the GPO go to **Computer Configuration > Policies > Windows Settings > Security Settings > Windows Defender Firewall with Advanced Security > Inbound Rules**, right-click > **New Rule...** > **Predefined: Remote Assistance** > Next > allow the connection > Finish.

### Apply and verify

After `gpupdate /force` on a client, **System Properties > Remote** shows Remote Assistance allowed, and an IT-group member can offer help with `msra /offerra`.

### Result

Both policies are enabled with `Final\IT-group` as helpers, the feature installed successfully on `PDC.FINAL.LOCAL`, and six Remote Assistance inbound rules are enabled and set to Allow (DCOM-In, SSDP UDP-In, PNRP-In, RA Server TCP-In, SSDP TCP-In, TCP-In).

![Remote Assistance firewall rules](images/task-07/04-firewall-rules.png)

## Task 8 - Restrictions: external storage, Task Manager, Control Panel

**Requirement:** Prohibit access to all external storage, Task Manager and Control Panel.

### Steps

Create three GPOs linked to `FINAL.LOCAL` (right-click `FINAL.LOCAL` > **Create a GPO in this domain, and Link it here...**): `disable-external-storage`, `disable-task-manager` and `disable-control-panel`. Right-click each one > **Edit** and set:

1. **External storage** (`disable-external-storage`): **Administrative Templates > System > Removable Storage Access** > **All Removable Storage classes: Deny all access** > **Enabled**.

   ![Deny all removable storage access](images/task-08/01-deny-removable-storage.png)

   Right-click the GPO in Group Policy Management and tick **Enforced** so the restriction is not overridden.

   ![Enforced](images/task-08/02-enforced.png)

2. **Task Manager** (`disable-task-manager`): **User Configuration > Policies > Administrative Templates > System > Ctrl+Alt+Del Options** > **Remove Task Manager** > **Enabled**.

   ![Remove Task Manager](images/task-08/03-remove-task-manager.png)

3. **Control Panel** (`disable-control-panel`): **User Configuration > Policies > Administrative Templates > Control Panel** > **Prohibit access to Control Panel and PC settings** > **Enabled**.

   ![Prohibit access to Control Panel](images/task-08/04-prohibit-control-panel.png)

### Apply and verify

On a domain-joined client, sign in as a domain user and run `gpupdate /force`; sign out and in again if the user settings do not show up. Then check that a USB drive cannot be opened, Task Manager shows a "disabled by your administrator" message, and Control Panel will not start.

### Result

All three policies are enabled and apply to domain users.

## Task 9 - DHCP scope

**Requirement:** Create a DHCP scope from 192.168.1.40 to 192.168.1.230, exclude 192.168.1.80 to 192.168.1.85, and set a 10-day lease.

### Steps

1. **Server Manager > Manage > Add Roles and Features** > **Server Roles** > tick **DHCP Server** > Add Features > Next until Install.

   ![Install the DHCP Server role](images/task-09/01-install-role.png)

2. When the installation finishes, click **Complete DHCP configuration** and finish the post-install wizard. It creates the DHCP security groups and authorizes the server in Active Directory.
3. Open **Tools > DHCP**, expand `pdc.final.local`, right-click **IPv4** > **New Scope...** and name it `final-scope`.
4. IP address range: start `192.168.1.40`, end `192.168.1.230`, subnet mask `255.255.255.0` (length 24).

   ![Scope address range](images/task-09/02-ip-range.png)

5. Exclusions: add the range `192.168.1.80` to `192.168.1.85`.

   ![Excluded range](images/task-09/03-exclusion.png)

6. Lease duration: **Days = 10**, Hours = 0, Minutes = 0.

   ![Lease duration](images/task-09/04-lease.png)

7. Configure DHCP options: router (default gateway) `192.168.1.1`, parent domain `FINAL.LOCAL`, DNS server `192.168.1.2`.
8. Activate the scope: **Yes, I want to activate this scope now** > Finish.

### Result

Under **Scope [192.168.1.0] final-scope > Address Pool**, the distribution range is 192.168.1.40 to 192.168.1.230 and 192.168.1.80 to 192.168.1.85 is shown as excluded.

![Address pool](images/task-09/05-result.png)

## Task 10 - DHCP failover and Additional Domain Controller (ADC)

**Requirement:** Configure DHCP failover on a Windows Server Core machine named `ADC` and make it an Additional Domain Controller with IP address 192.168.1.3.

### Steps

**1. Create the Server Core VM**

1. In VMware Workstation create a new VM for Windows Server 2025 and, in Setup, select **Windows Server 2025 Datacenter** (without "Desktop Experience") to get Server Core.

   ![Select the Core image](images/task-10/01-select-core-image.png)

2. After setup, set the Administrator password when prompted. `sconfig` starts automatically.

**2. Join the domain and rename (sconfig)**

1. Option **1** (Domain/workgroup) > **D** > domain `Final.local` > user `Administrator` > enter the password.
2. When asked to change the computer name, answer **Y** and enter `ADC`. Restart.

   ![Join domain and rename](images/task-10/02-join-domain.png)

**3. Set the network (sconfig)**

1. Option **8** (Network settings) > select the adapter > **1** Set network adapter address > **S** (static): IP `192.168.1.3`, mask `255.255.255.0`, gateway `192.168.1.1`.

   ![Static IP](images/task-10/03-static-ip.png)

2. Option **2** Set DNS servers: first DNS server `192.168.1.2` (the PDC).

**4. Manage ADC from the PDC**

1. On the PDC open **Server Manager > Manage > Add Servers** (or **Add other servers to manage**), search `ADC` in Active Directory and add it.
2. In **All Servers**, right-click `ADC` > **Add Roles and Features** to install roles remotely.

   ![Add roles on ADC](images/task-10/04-add-roles-remotely.png)

**5. Install DHCP on ADC**

1. Select the **DHCP Server** role for `ADC.FINAL.LOCAL` and install it.
2. Click **Complete DHCP configuration** and finish the wizard (creates the security groups and authorizes the server).

**6. Configure DHCP failover on the PDC**

1. Open **DHCP** on the PDC, right-click **Scope [192.168.1.0] final-scope** > **Configure Failover...** and select the scope.
2. Partner server: `adc.final.local` (192.168.1.3).
3. Create the relationship:
   - Relationship name: `PDC-ADC-Failover`
   - Maximum client lead time: 1 hour
   - Mode: **Hot standby**, partner role **Standby**, 5% of addresses reserved for the standby server
   - State switchover interval: 5 minutes
   - Enable message authentication with a shared secret

   ![Failover settings](images/task-10/05-failover-settings.png)

4. Finish. The log shows each step as successful.

   ![Failover successful](images/task-10/06-failover-success.png)

**7. Promote ADC to a domain controller**

1. From the PDC, **Add Roles and Features** on `ADC` > tick **Active Directory Domain Services** > Add Features > Install.
2. Click **Promote this server to a domain controller**.
3. Choose **Add a domain controller to an existing domain**, domain `FINAL.LOCAL`, and supply the domain Administrator credentials.

   ![Promote ADC](images/task-10/07-promote-adc.png)

4. Keep the default options (DNS server and Global Catalog), replicate from `PDC.FINAL.LOCAL`, finish the wizard and let the server restart.

### Result

**Active Directory Users and Computers > Domain Controllers** lists both `ADC` and `PDC` as domain controllers (Global Catalog) in `Default-First-Site-Name`.

![Domain controllers](images/task-10/08-result.png)

## Task 11 - IIS web server on PDC and Core

**Requirement:** Install the web server (IIS) on PDC and on the Core server, with the default IIS page.

### Steps

**On the PDC**

1. **Server Manager > Manage > Add Roles and Features**, destination server `PDC.FINAL.LOCAL`.
2. Tick **Web Server (IIS)** > **Add Features** (includes the IIS Management Console) > Next until **Install**.

   ![Web Server (IIS) role on PDC](images/task-11/01-iis-role-pdc.png)

**On the Core server (ADC)**

1. Run **Add Roles and Features** again from the PDC and, on **Server Selection**, choose `ADC.FINAL.LOCAL` (192.168.1.3) as the destination. Core has no GUI, so the role is installed remotely.

   ![Select ADC as destination](images/task-11/02-select-adc.png)

2. Tick **Web Server (IIS)**, accept the role services and click **Install**.

### Result

On the PDC, **IIS Manager** shows **Sites > Default Web Site** running, and browsing to it displays the default "Internet Information Services" welcome page.

![IIS on the PDC](images/task-11/03-result-pdc.png)

## Task 12 - DNS load balancing for www.final.local

**Requirement:** Using DNS, create load balancing for `www.final.local` across the two IP addresses 192.168.1.2 and 192.168.1.3.

### Steps

DNS round robin works by giving one name several A records. Both web servers from Task 11 (PDC and ADC) are used.

1. Open **Tools > DNS** on the PDC and expand **Forward Lookup Zones > FINAL.LOCAL**.
2. Right-click the zone > **New Host (A or AAAA)...**:
   - Name: `www`
   - IP address: `192.168.1.2` > **Add Host**.
3. Add a second record with the same name: Name `www`, IP address `192.168.1.3` > **Add Host** > **Done**.

   ![New host record](images/task-12/01-new-host.png)

### Verify

Run `nslookup www.final.local` on a client. Both addresses are returned, and their order rotates between queries (round robin is enabled by default in the DNS server properties, **Advanced** tab).

### Result

The zone `FINAL.LOCAL` contains two Host (A) records named `www`, pointing to 192.168.1.2 and 192.168.1.3.

![Two www records](images/task-12/02-result.png)

## Task 13 - Shared folder for Dev and HR with file screening

**Requirement:** Create a shared folder for Dev and HR where users can create and edit but cannot delete, and prevent users from adding audio, video and executable files.

### Steps

**1. Create and share the folder**

1. Create the folder `C:\Shared` on the PDC.
2. Right-click it > **Properties > Sharing > Advanced Sharing...** > tick **Share this folder**, share name `Shared`.
3. Click **Permissions > Add** and add `HR-group` and `Dev-group`.

   ![Share the folder](images/task-13/02-share.png)

**2. NTFS permissions: create and edit, no delete**

1. **Properties > Security > Advanced** > **Disable inheritance** > **Convert inherited permissions into explicit permissions on this object**.

   ![Disable inheritance](images/task-13/03-disable-inheritance.png)

2. **Add > Select a principal** > `IT-group` > Allow **Full control** on this folder, subfolders and files.
3. **Add > Select a principal** > `Dev-group` > Allow, applies to this folder, subfolders and files, **Show advanced permissions**: tick everything except **Delete**, **Delete subfolders and files**, **Change permissions** and **Take ownership**.

   ![Dev-group permissions without delete](images/task-13/04-dev-permissions.png)

4. Repeat step 3 for `HR-group`.

**3. Block audio, video and executable files (FSRM)**

1. **Server Manager > Manage > Add Roles and Features** > **File and Storage Services > File and iSCSI Services** > tick **File Server Resource Manager** > Add Features > Install.

   ![Install FSRM](images/task-13/01-install-fsrm.png)

2. **Tools > File Server Resource Manager > File Screening Management > File Screens > Create File Screen...**
3. File screen path: `C:\Shared`. Select **Define custom file screen properties** > **Custom Properties...**:
   - Screening type: **Active screening** (do not allow users to save unauthorized files)
   - File groups: **Audio and Video Files** and **Executable Files**
4. OK > **Create**.

   ![Create the file screen](images/task-13/05-file-screen.png)

### Result

`C:\Shared` shows an **Active** file screen that blocks Audio and Video Files and Executable Files.

![File screen result](images/task-13/06-result.png)

## Task 14 - Mapped network drive for Dev and HR

**Requirement:** Create a mapped network drive for the Dev and HR departments.

### Steps

1. In **Group Policy Management**, create a GPO named `shared-folder` and edit it.
2. Go to **User Configuration > Preferences > Windows Settings > Drive Maps**, right-click > **New > Mapped Drive**.
3. Set:
   - Action: **Update**
   - Location: `\\PDC\Shared`
   - Label as: `Shared`
   - Drive Letter: **Use** `S`

   ![New Drive Properties](images/task-14/01-drive-properties.png)

4. Click OK.
5. Apply it only to Dev and HR users: select the GPO in Group Policy Management > **Scope > Security Filtering**, remove **Authenticated Users** and add `Dev-group` and `HR-group`.

### Apply and verify

On a domain-joined client, sign in as a Dev or HR user and run `gpupdate /force` (sign out and in if needed). The drive appears in **This PC > Network locations**.

### Result

The client shows the network drive **Shared (S:)**.

![Mapped drive on the client](images/task-14/02-client-result.png)

## Task 15 - Public mapped drive with 2 GB quota

**Requirement:** Create a mapped network drive for a public folder where all domain users can edit, with a maximum quota of 2 GB.

### Steps

**1. Create and share the folder**

1. Create the folder `C:\Public` on the PDC.
2. Right-click it > **Properties > Sharing > Advanced Sharing...** > tick **Share this folder**, share name `Public`.
3. Click **Permissions**, add `Domain Users` and allow **Change** (and Read) so every domain user can create and edit files.

   ![Share the Public folder](images/task-15/01-share.png)

**2. Set the 2 GB quota (FSRM)**

1. **Tools > File Server Resource Manager > Quota Management > Quotas**, right-click > **Create Quota...**
2. Quota path: `C:\Public`, **Create quota on path**.
3. **Derive properties from this quota template**: `2 GB Limit` (hard limit, 2.00 GB). Click **Create**.

   ![Create the quota](images/task-15/02-create-quota.png)

**3. Map the drive with Group Policy**

1. In **Group Policy Management**, create a GPO linked to `FINAL.LOCAL` named `Public-folder-mapDrive` and edit it.
2. **User Configuration > Preferences > Windows Settings > Drive Maps** > right-click > **New > Mapped Drive**.
3. Action: **Update**, location `\\PDC\Public`, label `Public`, drive letter **Use** `P` > OK.

   ![Drive map](images/task-15/03-drive-map.png)

### Apply and verify

On a domain client run `gpupdate` (it runs as the signed-in user), then open **This PC**.

### Result

The client shows the network drive **Public (P:)** with a size of 2.00 GB, which is the quota limit.

![Public drive on the client](images/task-15/04-result.png)

## Task 16 - Printer with black and white and time restriction

**Requirement:** Add a printer for all domain users, with black and white printing only, available from 9:00 AM to 4:00 PM only.

### Steps

**1. Install the print server**

1. **Server Manager > Manage > Add Roles and Features** > tick **Print and Document Services** > Add Features > role service **Print Server** > Install.

   ![Install Print and Document Services](images/task-16/01-install-print-services.png)

**2. Add the printer**

1. **Tools > Print Management > Print Servers > PDC (local)**, right-click **Printers** > **Add Printer...**

   ![Add Printer](images/task-16/02-add-printer.png)

2. Create the printer with the name `BlackWhite-Printer` and share it.
3. Right-click the printer > **Printing Defaults...** and set the colour mode to **Black & White**.

**3. Limit the hours**

1. Right-click `BlackWhite-Printer` > **Properties > Advanced**.
2. Select **Available from** `9:00 AM` **To** `4:00 PM` > OK.

   ![Available 9 AM to 4 PM](images/task-16/03-availability.png)

**4. Deploy it to all users with Group Policy**

1. Right-click the printer > **Deploy with Group Policy...**
2. **Browse...** > select (or create) the GPO `enable-printer-to-all` > tick **The users that this GPO applies to (per user)** > **Add** > OK.

   ![Deploy with Group Policy](images/task-16/04-deploy-gpo.png)

### Apply and verify

Sign in on a client as a domain user and run `gpupdate /force`. The printer `\\PDC\BlackWhite-Printer` appears under **Printers & scanners**.

### Result

`BlackWhite-Printer` is shared from the PDC, available 9:00 AM to 4:00 PM, and deployed per user through `enable-printer-to-all`.

## Task 17 - Active Directory Recycle Bin

**Requirement:** Enable the Active Directory Recycle Bin.

### Steps

1. Open **Tools > Active Directory Administrative Center** on the PDC.
2. Select the domain `FINAL (local)` in the left pane.
3. In the **Tasks** pane click **Enable Recycle Bin...**

   ![Enable Recycle Bin](images/task-17/01-enable-recycle-bin.png)

4. Confirm the warning (enabling it cannot be undone) and click OK, then refresh the console.

### Result

The Recycle Bin is enabled for the forest. Deleted users, groups and OUs now go to the **Deleted Objects** container and can be restored from there.

## Task 18 - Join a client machine to the domain

**Requirement:** Join a client machine to the domain.

### Steps

The client is a Windows 11 Pro VM (`Win11`). It must resolve `final.local`, so its DNS server is the PDC (192.168.1.2), which the DHCP scope from Task 9 hands out.

1. On the client open **Settings > System > About > Domain or workgroup** (System Properties > **Computer Name** tab).
2. Click **Change...**
3. Under **Member of** select **Domain** and enter `FINAL.LOCAL`.

   ![Join the domain](images/task-18/01-join-domain.png)

4. Click OK, enter the credentials of a domain account allowed to join computers, and restart when asked.
5. Sign in with a domain account (`FINAL\username`).

### Result

The client is named `PC-11` with full name `PC-11.FINAL.LOCAL`, and its computer account appears in **Active Directory Users and Computers > FINAL.LOCAL > Computers**.

![Computer account in AD](images/task-18/02-computer-account.png)

## Task 19 - Daily full server backup

**Requirement:** Create a full server backup every day at 11:00 PM for the main server, with the backup destination on ADC.

### Steps

**1. Prepare the destination on ADC**

On the PDC open `\\ADC\c$` (Run) and create the folder `backup-from-pdc` on ADC's C: drive. It is the backup destination.

**2. Install Windows Server Backup on the PDC**

1. **Server Manager > Manage > Add Roles and Features** > **Features** > tick **Windows Server Backup** > Next > Install.

   ![Install Windows Server Backup](images/task-19/01-install-feature.png)

**3. Create the backup schedule**

1. **Tools > Windows Server Backup > Local Backup > Backup Schedule...**

   ![Backup Schedule](images/task-19/02-backup-schedule.png)

2. Select backup configuration: **Full server (recommended)**.

   ![Full server](images/task-19/03-full-server.png)

3. Specify backup time: **Once a day**, **11:00 PM**.

   ![Once a day at 11:00 PM](images/task-19/04-backup-time.png)

4. Destination type: **Back up to a shared network folder**.
5. Location: `\\adc\c$\backup-from-pdc`, access control **Inherit**.

   ![Remote shared folder on ADC](images/task-19/05-remote-folder.png)

6. Next > **Finish**.

### Result

The wizard reports that the backup schedule was created and the first backup will run at 11:00 PM.

![Backup schedule created](images/task-19/06-summary.png)

