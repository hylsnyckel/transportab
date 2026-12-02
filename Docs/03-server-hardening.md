# Server Hardening – Ubuntu Server , Windows Server

**Projekt:** Skämt & sido Transport  
**System:** Ubuntu Linux   Windows Server
**Område:** Server Security / Hardening  
**Säkerhetsreferens:** CIS Benchmark

## 1. Syfte

Syftet med server hardening är att minska serverns attackyta genom att begränsa onödiga funktioner, säkra fjärråtkomst och kontrollera nätverkstrafik.

Säkerhetsåtgärderna har genomförts med stöd av utvalda rekommendationer från CIS Benchmark och principen Least Privilege, med hänsyn till verksamhetens funktionella krav.

Ubuntu-servern används bland annat som backupdestination för Windows Server via Samba.
Windows Server används för centraliserad användarhantering, åtkomstkontroll och tillämpning av säkerhetspolicyer genom Active Directory och Group Policy.

## 2. Genomförda säkerhetsåtgärder- Ubuntu

### 2.1 CIS – Filsystemmoduler

**Syfte:** Minska attackytan genom att förhindra laddning av filsystemmoduler som inte behövs i servermiljön..

Med utgångspunkt för CIS Benchmark 1.1.1 och konfigurerade blockering av onödiga filsystem-moduler.
den genomfördes med :
```
/etc/modprobe.d/disable-filesystems.conf
```


Kontroll av laddade moduler:

```bash
lsmod
```

Visar vilka kernelmoduler som är laddade. Här kan man också se vilka moduler som är onödiga att ha på, som ytterligare attack-yta. Kolumnen Used by visar modulens referensräkning och eventuella beroende moduler. Moduler som används av systemet ska inte inaktiveras utan föregående kontroll av beroenden och funktion.



### 2.2 SSH Hardening

**Syfte:** Skydda servern mot obehörig fjärråtkomst  och begränsa autentiseringsförsök.

SSH installerades och konfigurerades via:

```bash
sudo nano /etc/ssh/sshd_config
```

Följande säkerhetsinställning behandlades:

```text
PermitRootLogin no
MaxAuthTries 3
```

- `PermitRootLogin no` – förhindrar direkt SSH-inloggning som root.
- `MaxAuthTries 3` – begränsar antalet autentiseringsförsök per anslutning.

Kontroll av SSH-tjänsten:

```bash
sudo systemctl status ssh.socket
```
kontroll av konfigurationens syntax:

```
sudo sshd -t
```

Kontroll av effektiva säkerhetsinställningar:

```
sudo sshd -T | grep -E 'permitrootlogin|maxauthtries|passwordauthentication'
```



**Verifiering:** SSH-tjänsten har kontrollerats som aktive/listening.

kontrollerar lyssnande portar: Kommandot används för att identifiera lyssnande TCP-portar och UDP-sockets samt vilka processer som använder dessa. Syftet är att identifiera onödiga nätverkstjänster och begränsa serverns attackyta.

```bash
sudo ss -tulpn
```

### 2.3 UFW – Brandvägg

**Syfte:** Begränsa inkommande trafik till nödvändiga tjänster.

SSH tilläts genom brandväggen:

```bash
sudo ufw allow 22/tcp
```

Kontroll av brandväggsregler:

```bash
sudo ufw status verbose
```
 Med standardpolicyn deny incoming blockeras trafiken, förutsatt att ingen annan regel tillåter den.



TCP-port 22 används för SSH-administration och TCP-port 80 används för HTTP-kommunikation med Nginx. Inkommande trafik till TCP-port 445 begränsas genom brandväggsregler till Windows-serverns IP-adress enligt principen Least Privilege.




![ufw brandvägg](Pictures/ufwstatusverbose.png)


Port 22 används för SSH. Serverns Samba-funktion kräver dessutom att relevant SMB-trafik fungerar.
port 445 lyssnar enbart på trafik från windows server, least privilige.

**Verifiering:** SSH-regeln har konfigurerats. Aktuell brandväggsstatus och övriga regler är kontrollerade.

## 3. Säkerhetsgranskning med Lynis

Lynis installerades för att granska serverns säkerhetskonfiguration.

```bash
sudo apt install lynis -y
sudo lynis audit system
```


Lynis kan identifiera bland annat möjliga förbättringar av 
 lösenordshantering
 tjänstekonfiguration
 paketunderhåll 
 nätverksprotokoll


**Observera:** Lynis är ett verktyg för säkerhetsgranskning. Resultatet innebär inte att servern är fullt CIS-kompatibel.



# 4. Filrättigheter

## 4.1 Samba – Åtkomstkontroll

Syfte: Begränsa obehörig åtkomst till serverns backupfiler.

Kontroll av ägarskap och filrättigheter:

```
ls -la /srv/samba/backups/
```

Backupfiler och kataloger har kontrollerats med avseende på ägarskap och tilldelade rättigheter.

Användaren backupuser används för backupfunktionen.

Ägarskap är en del av åtkomstkontrollen. Fullständig verifiering kräver även kontroll av Samba-konfigurationen och eventuella utökade ACL-behörigheter.


# 5. Genomförda säkerhetsåtgärder – Windows Server


tillämpade GPO:er och vilka grupper som de tillhör listade.

```
gpresult /r
```

lösenordspolicy kontrolleras för att se true, och att inställningar är tillämpade i  Default Domain Policy. 
Enligt CIS 

## 5.1 Active Directory och säkerhetsgrupper

Syfte: Centralisera användarhantering och tilldela behörigheter utifrån organisatorisk tillhörighet.

Säkerhetsgrupper har konfigurerats inom domänen ad.skamt.se.


|säkerhetsgrupp | Group scope | group category|
|:---           |:--:         |  --:          |
|IT             | GLOBAL   |      SECURITY |
|SALES           |GLOBAL   |      SECURITY |
|MANAGEMENT     | GLOBAL   |       SECURITY |
|LOGISTIK       | GLOBAL  |        SECURITY |
|GEMENSAM       | GLOBAL |         SECURITY |



Kontroll av säkerhetsgrupper:
```
Get-ADGroup -Filter * -SearchBase "OU=GBG,DC=ad,DC=skamt,DC=se" |
Select Name, GroupScope, GroupCategory
```

Kontroll av gruppmedlemskap:

Get-ADGroupMember -Identity "ITsecurity"
Get-ADGroupMember -Identity "Sales"


## 5.2 NTFS och Share Permissions

Syfte: Begränsa åtkomst till avdelningarnas filer enligt Least Privilege.

Den gemensamma nätverksdelningen finns på:
```
C:\shared
```

Share Permissions kontrollerades genom:
```
Get-SmbShareAccess -Name shared
```
Åtkomst till IT-avdelningens katalog begränsades genom NTFS-behörigheter på:

C:\shared\IT

Ärvda behörigheter från överordnade kataloger avaktiverades och breda användarbehörigheter avlägsnades.

Avsedd behörighetsstruktur:
| säkerhetsgrupp| ntfs behörighet |
| :-- | --: | 
| administrators | full kontroll |
| system | full kontroll |
| IT  | modify
|sales | ingen tilldelad behörighet |


Kontroll av NTFS-behörigheter:
```
icacls C:\shared\IT
```

Share Permissions och NTFS-behörigheter samverkar vid nätverksåtkomst. En tillåtande Share Permission innebär inte att användaren automatiskt får åtkomst till filer som begränsas genom NTFS.


## 5.3 Group Policy – Begränsning av CMD

Syfte: Begränsa tillgången till kommandotolken för användare inom Sales.

En GPO skapades med namnet:

GPO_Sales_Block_CMD

Policyn länkades till OU-strukturen:

GBG → Sales → Personal

Följande inställning aktiverades:

User Configuration
  Policies
    Administrative Templates
      System
        Prevent access to the command prompt

Inställningen konfigurerades som Enabled.

kontroll av windows defender, vad som är enable och vilka förbättringar som kan göras, kan även enkelt kontrollera att defender inte missat en scan etc.


kontroll av säkerhetsinställningarna för smb-servern och klienten i windows-servern:

```
Get-SmbServerConfiguration
```

```
Get-SmbClientConfiguration
```

tillämpade GPO:er och vilka grupper som de tillhör listade.

```
gpresult /r
```

## 5.4 Lösenordspolicy

Syfte: Säkerställa krav på lösenordskomplexitet, lösenordslängd och kontolåsning.

Med stöd av relevanta rekommendationer från CIS Benchmark kontrollerades domänens standardpolicy:

```
Get-ADDefaultDomainPasswordPolicy
```

Fine-Grained Password Policies konfigurerades för att tillämpa olika lösenordskrav beroende på säkerhetsgrupp.

```
Get-ADFineGrainedPasswordPolicy -Filter *
```

| inställning | it| sales|
| :-- | :--: | --: |
|minsta lösenordslängd | 14 | 8 |
| complexity enabled |true| true|
|maximal lösenordslder |42 | 90|
|lockout treshhold | 3 |5|
|lockout duration| 30 | admin upplåsning |
|observation window| 30|30|


Separata lösenordspolicyer har konfigurerats för IT och Sales. IT omfattas av striktare krav på lösenordslängd och färre tillåtna misslyckade autentiseringsförsök. För Sales har andra gränsvärden valts utifrån verksamhetens behov och projektgruppens gemensamma riskavvägning.

Kontroll av den effektiva lösenordspolicyn för respektive användare kan genomföras med:

Get-ADUserResultantPasswordPolicy -Identity allanallan
Get-ADUserResultantPasswordPolicy -Identity natta

där reversibel kryptering är Disabled enligt CIS 1.1.7

## 5.5 Windows Defender

Syfte: Kontrollera serverns skydd mot skadlig kod.

Status för Windows Defender kontrollerades genom:


```
Get-MpComputerStatus
```
Kommandot används för att kontrollera bland annat realtidsskydd, antivirusstatus, signaturuppdateringar och genomförda säkerhetsskanningar.



## 5.6 SMB-säkerhet

Syfte: Granska säkerhetsinställningar för SMB-kommunikation.

Kontroll av SMB-serverns konfiguration:
```
Get-SmbServerConfiguration
```

Kontroll av SMB-klientens konfiguration:
```
Get-SmbClientConfiguration
```



Kontrollerna används för att granska bland annat protokollversioner, SMB-signering och tillgängliga säkerhetsfunktioner.

## 5.7 windows firewall 

Syfte: Begränsa obehörig nätverkstrafik och minska serverns attackyta.


![windows defender](Pictures/windefender.png)



Brandväggens status kontrollerades genom PowerShell:


Get-NetFirewallProfile |
Select Name, Enabled, DefaultInboundAction, DefaultOutboundAction

Verifiering: Windows-brandväggen är aktiverad för samtliga nätverksprofiler: Domain, Private och Public.

Standardåtgärderna för inkommande och utgående trafik rapporterades som NotConfigured.

Kontrollen genomfördes utan förändringar av projektgruppens gemensamma brandväggskonfiguration.

## 6. Slutsats

Grundläggande serverhärdning har genomförts i Ubuntu Server och säkerhetskontroller har utförts i Windows Server, med utgångspunkt i relevanta rekommendationer från CIS Benchmark.

Arbetet har fokuserat på att minska attackytan, begränsa nätverkstrafik, säkra fjärråtkomst och kontrollera åtkomsträttigheter enligt principen Least Privilege.

En kompletterande säkerhetsgranskning med Lynis resulterade i ett Hardening Index på 66 utan rapporterade varningar. Granskningen identifierade även möjliga förbättringsområden.

Funktionstest av Samba och Windows Server Backup visar att backupfunktionen fungerade vid testtillfället. Praktisk återställning av lokal Linux-backup har också genomförts.


**Slutstatus:** 

Grundläggande serverhärdning genomförd med stöd av utvalda CIS-rekommendationer. 
Begränsande.
Förbättringsområden och avgränsningar:

Serverhärdningen har genomförts enligt projektgruppens gemensamt beslutade konfigurationer för att säkerställa en enhetlig och fungerande servermiljö.

Säkerhetsgranskningen med Lynis identifierade ytterligare förbättringsmöjligheter. Dessa har inte implementerats eftersom förändringar av den gemensamma säkerhetskonfigurationen behöver förankras inom projektgruppen.

Vid fortsatt utveckling rekommenderas:

Ytterligare granskning av aktiva tjänster och portar.

Utökad verifiering mot CIS Benchmark.

Granskning av befintliga åtkomsträttigheter och brandväggsregler.

Regelbunden säkerhetsgranskning.

Eventuella förändringar bör föregås av riskbedömning, funktionstest och gemensamt beslut inom projektgruppen för att undvika konfigurationsavvikelser och driftstörningar.