# Backup and Disaster Recovery 

**Project:** Skämt & Sido Transport AB\
**Windows Server:** DC01 (`192.168.50.100`)\
**Ubuntu backup server:** ubuntuserver1 (`192.168.50.50`)\
**Windows operating system:** Windows Server 2025 Datacenter Evaluation\
**Ubuntu operating system:** Ubuntu 26.04.1 LTS\
**Backup software:** Windows Server Backup\
**Backup storage:** Samba / SMB share\

## 1. Objective

The purpose of this was to establish a backup and disaster
recovery procedure for Skämt & Sido Transport. The objective is to
protect the company data and server configuration files against
accidental deletion, hardware failure, system errors, ransomware, or
other incidents.

The backup solution uses Windows Server Backup on the Windows Server and
an Ubuntu server with Samba as the remote backup storage location.


## 2. Server Environment

| Component | Configuration |
|---|---|
| Windows Server | DC01 |
| Windows Server IP | `192.168.50.100` |
| Operating system | Windows Server 2025 Datacenter Evaluation |
| Ubuntu backup server | ubuntuserver1 |
| Ubuntu IP | `192.168.50.50` |
| Operating system | Ubuntu 26.04.1 LTS |
| Backup software | Windows Server Backup |
| Backup protocol | SMB/Samba |
| Backup share | `\\192.168.50.50\Backups` |
| Samba account | `backupuser` |
| Backup source | `C:\CompanyData` |
| Ubuntu storage path | `/srv/samba/backups` |


## 3. Backup Storage and Samba Configuration

An Ubuntu machine was configured as a dedicated backup storage server.

Samba was installed and configured to provide a network share named
`Backups`. The share is located on Ubuntu at:

`/srv/samba/backups`

The share requires authentication using the Samba account `backupuser`.

The following Samba configuration is used:

``` ini
[Backups]
path = /srv/samba/backups
read only = No
valid users = backupuser
create mask = 0660
directory mask = 0770
```

This configuration restricts access to authorised users and allows the
backup account to write backup files.



### 3.1 Samba User Management

The Samba account `backupuser` was configured using the `smbpasswd`
utility.

The following command was used to add the account to the Samba password
database:

``` bash
sudo smbpasswd -a backupuser
```

The Samba password can also be changed using:

``` bash
sudo smbpasswd backupuser
```

The Linux account and Samba account are related but serve different
purposes. The Linux account controls access to Ubuntu files, while the
Samba password database handles authentication over the network.

### 3.2 Backup Directory Permissions and Inspection

The backup directory was inspected to verify its contents, ownership and
permissions.

The following commands were used:

``` bash
sudo su - backupuser
cd /srv/samba/backups
ls -al
cd WindowsImageBackup/
ls -al
```

Explanation:

-   `sudo su - backupuser` switches to the Linux backup account.
-   `cd /srv/samba/backups` opens the main backup storage directory.
-   `ls -al` displays files, directories, ownership and permissions.
-   `cd WindowsImageBackup/` opens the directory containing Windows
    Server Backup data.
-   `ls -al` displays the stored backup structure.

These checks were used to inspect the backup files stored on Ubuntu.

![Screenshot 2026-11-12 092142](Pictures/Screenshot%202026-11-12%20092142.png)



## 4. Backup Policy and Schedule

Windows Server Backup was installed on DC01.

The folder `C:\CompanyData` was selected as the backup source because it
contain company information.

![Screenshot 2026-11-12 133338](Pictures/Screenshot%202026-11-12%20133338.png)

A backup destination was configured using the Ubuntu Samba share:

`\\192.168.50.50\Backups`

A backup schedule was configured through the Windows Server Backup
Schedule Wizard.

The intended schedule is:

-   Frequency: Daily
-   Scheduled time: 21:00
-   Source: `C:\CompanyData`
-   Destination: Ubuntu Samba backup share

The backup schedule uses authenticated access to the remote share.

![Screenshot 2026-11-16 200358](Pictures/Screenshot%202026-11-16%20200358.png)

![Screenshot 2026-11-16 200657](Pictures/Screenshot%202026-11-16%20200657.png)

## 5. Backup Execution

A manual backup was also performed using Windows Server Backup
PowerShell commands.

``` powershell
$policy = New-WBPolicy
$fileSpec = New-WBFileSpec -FileSpec "C:\CompanyData"
Add-WBFileSpec -Policy $policy -FileSpec $fileSpec

$pw = Read-Host "Enter Ubuntu Samba password" -AsSecureString
$cred = New-Object System.Management.Automation.PSCredential("backupuser", $pw)

$target = New-WBBackupTarget -NetworkPath "\\192.168.50.50\Backups" -Credential $cred
Add-WBBackupTarget -Policy $policy -Target $target

Start-WBBackup -Policy $policy -Verbose
```

The backup operation completed successfully. Windows Server Backup
reported:

`The backup of volume (C:) completed successfully.`

![Screenshot 2026-11-16 121521](Pictures/Screenshot%202026-11-16%20121521.png)

The backup files were stored on the Ubuntu server in the
`WindowsImageBackup` directory.

The Ubuntu backup directory grew to approximately 80 MB after the backup
operation, confirming that backup data had been transferred and stored.

## 6. Backup Verification

The backup was verified using several checks:

1.  The Windows Server Backup operation reported successful completion.
2.  The Ubuntu server contained a `WindowsImageBackup` directory.
3.  The backup directory contained a DC01 backup folder and catalog
    information.
4.  The backup storage size increased to approximately 80 MB.
5.  Windows Server could access the Samba share using authenticated
    credentials.
6.  The backup directory contents were inspected using `ls -al /srv/samba/backups/` on Ubuntu.
7. 'sudo du -sh /srv/samba/backups/*'is used to display the size of every file and folder inside /srv/samba/backups/ in a human-readable format.

These checks confirm that the backup operation completed and that backup
files were written to the remote storage server. They do not, by
themselves, prove that a restore will succeed.

![Screenshot 2026-11-16 121623](Pictures/Screenshot%202026-11-16%20121623.png)

![Screenshot 2026-11-29 171703](Pictures/Screenshot%202026-11-29%20171703.png)

## 7. Disaster Recovery Procedure

A file-level recovery test was performed to verify that data could be
recovered from the backup.

### 7.1 Test scenario

A test text file was stored in the Windows backup source folder:

`C:\CompanyData`

The test simulated accidental data loss: the text file was deleted from
the `CompanyData` folder. The Windows Server Backup Recovery Wizard was
then used to recover the deleted file from the available backup.

### 7.2 Recovery procedure

The following steps were performed:

1.  Opened Windows Server Backup on DC01.

2.  Started the Recovery Wizard.

3.  Selected the remote backup location and the relevant backup version.

4.  Selected the file recovery option and the deleted test text file.

5.  Selected **Another location** as the recovery destination instead of
    restoring directly over the original location.

6.  Specified the alternate destination:

    `C:\CompanyData\restore data`

7.  Selected **Create copies so that you have both versions** to avoid
    overwriting any existing file at the recovery destination.

8.  Kept the option to restore access control list (ACL) permissions
    selected.

9.  Reviewed the recovery settings and started the recovery operation.

![Screenshot 2026-11-26 135724](Pictures/Screenshot%202026-11-26%20135724.png)

### 7.3 Recovery result

The Windows Server Backup console recorded the recovery operation as:

**File recovery --- Successful**

The console screenshot shows the successful file recovery event at
`2026-11-24 22:59`.

![Screenshot 2026-11-26 140150](Pictures/Screenshot%202026-11-26%20140150.png)


The recovery wizard was configured to restore the file to the alternate
folder `C:\CompanyData\restore data`, preserving the original location
and avoiding an unnecessary overwrite.

This test demonstrates that Windows Server Backup could locate the
backup and complete a file recovery operation. The recovered file should
also be opened and its contents checked as a final integrity check.

![Screenshot 2026-11-26 140912](Pictures/Screenshot%202026-11-26%20140912.png)


**Recovery test status:** A successful backup has been confirmed. A
complete recovery test must also demonstrate that backed-up files can be
restored and opened successfully. Record the actual restore date,
restored files, destination and result here after performing the test.

## 8. Backup Security

Security measures were implemented to protect the backup environment:

-   Samba authentication is required for access to the `Backups` share.
-   The Samba share is restricted to the `backupuser` account.
-   Ubuntu UFW firewall is enabled.
-   Incoming connections are denied by default.
-   SMB port 445 is allowed only from Windows Server IP address
    `192.168.50.100`.
-   SSH and other open ports are being reviewed as part of the Ubuntu
    server hardening process.
-   Backup configuration files are protected by restricted file
    permissions.

    ![Screenshot 2026-11-11 133425](Pictures/Screenshot%202026-11-11%20133425.png)

    ![screenshot](Pictures/screenshot.png)

    ![Screenshot 2026-11-11 133515](Pictures/Screenshot%202026-11-11%20133515.png)

## 9. Problems Encountered and Solutions

### Problem 1: Windows Server could not access the remote backup share

Windows initially blocked unauthenticated guest access.

**Solution:** Authenticated Samba credentials were configured and
tested.

### Problem 2: Windows Backup did not recognise the remote share username

Windows Backup initially reported that the username used to access the
remote share was not recognised by the local computer.

**Solution:** A Windows account named `backupuser` was created in Active
Directory, using the same username and password as the Samba account for
this lab setup. The Windows account and Samba account serve separate
purposes: the Windows account provides Windows backup privileges, while
the Samba account authenticates access to the Ubuntu share.

### Problem 3: Windows Backup reported that the user was not a member of the required security group

The backup schedule could not be registered because the Windows account
did not have the required backup privileges.

**Solution:** The Windows `backupuser` account was added to the **Backup
Operators** security group. This provided the required Windows backup
permissions to register the schedule. The account was not added to
Domain Admins.

### Problem 4: The initial backup schedule could not be created because the Windows user account and permissions were missing

During the initial configuration, the backup schedule could not be
created successfully because the required `backupuser` account had not
yet been created in Windows Server Active Directory.

**Solution:**

1.  Created a Windows Server Active Directory user named `backupuser`.
2.  Configured the account with the same password as the Samba
    `backupuser` account to simplify authentication in the lab
    environment.
3.  Added the Windows `backupuser` account to the **Backup Operators**
    security group.
4.  This provided the account with the necessary Windows backup
    privileges to register the scheduled backup.
5.  After configuring the account and permissions, the backup schedule
    was successfully created.

This troubleshooting process demonstrated the importance of configuring
both remote share authentication and Windows backup permissions. The
Windows account provides backup privileges, while the Samba account
provides access to the Ubuntu network share.

## 10. Conclusion
A backup solution was configured for Skämt & Sido Transport using
Windows Server Backup on DC01 and an Ubuntu Samba server as the remote
backup destination.

A manual backup completed successfully, and backup data was confirmed on
the Ubuntu server. A scheduled backup was also configured. The Samba
share was restricted to the `backupuser` account, and the Windows backup
account was given the required Backup Operators membership.

A file-level recovery test was performed after deleting a test text file
from `C:\CompanyData`. The Recovery Wizard restored the file to the
alternate location `C:\CompanyData\restore data`, and Windows Server
Backup reported **File recovery --- Successful**.

The recovery test provides evidence that the backup could be used to
recover a deleted file. The recovered file should be opened and its
contents checked to complete the integrity verification.

The current setup uses a separate backup server, but an additional
offline or offsite copy is recommended to improve resilience and meet
the 3-2-1 backup principle. For ex. We need to have A copy at different physical site and then as an example, Bob boss can have a copy at home.