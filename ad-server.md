Windows Server 2012 R2 Standard

IP 10.25.1.54

### Baclua install and config
 1. Get the instaltion files for bacula from "I:\COURSES\EAD\AITEIT3\BITY3\IN719 Systems Administration\Software\bacula-enterprise-win64-6.0.6.exe"

2. Run the installer and select "Automatic" Instalation type.

3. On the next screen select "Client", leave the defaults settings and click next.

4. A screen will appear requesting Storage server details, these can be found here: https://github.com/Jayric/mgmtPuppet/blob/master/modules/bacula-storage/files/bacula-sd.conf

Configure the firewall to allow Bacular director to connect

1. Open "Windows firewall with advanced security"

2. Click on "Inbound Rules" on the left hand side.

3. Then click "New Rule" from the right hand side.

4. Select the radio button "port".

5. On the next screnen select TCP and enter port number 9102.

6. On the next screen slecet allow the connection, click next.

7. Set the rule to apply to Domain networks only.

8. Give the rule a meaningful name and click finish.


### Windows puppet installation

1. Download puppet for windows msi version 2.7.23 (version cannot be higher than puppet master version).
 copy file to AD server, by mapping to  //10.25.1.54/c$ create a folder and copy in msi.

2. RDP onto server, run msi, follow prompts and enter mgmt.micro-agents.net as puppet master. complete installation.

3. install .net framework 3.5(required to run puppet cmd prompt and putty factor)

4. open add roles and features, select add roll, find .net 3.5 select  and click next. this will take some time to install. once complete restart server.

5. On the puppet master sign new key from this server, make sure the computer names match, if they don't reconfigure host files to match.





### Set up domain controller
configuration file can be found here: https://github.com/Jayric/IN719/blob/master/addsUnatendedinstallScript.txt

Set up steps:
1. Open server manager.

2. Click on the top right menu Manage and select Add Roles and Features.

3. Follow the wizard, and perform a Role-based or Feature-based Installation on the current server.

4. Once you reach the point Server Roles, select Active Directory Domain Services and confirm the
selection all the way through the wizard to start the installation.

5. Once the installation is complete, click the little yellow alert triangle (on the top right) and click
Promote this server to a domain controller". Another configuration wizard will start.

6. Choose to add a new forest. Use directory.micro-agents.net as domain name. Click next.

7. Set your functional levels to Windows Server 2012 R2. 

8. Select the DNS server option.

9. Choose and note your restore password.- Saved in password database

10. Don't worry about the DNS delegation.

11. Leave Default netbios as it is.

12. Set default paths for AD DS Data to: -DatabasePath "C:\AD DS DATA\database"  -DomainName "directory.micro-agents.net" -LogPath "C:\AD DS DATA\Logfiles" -SysvolPath "C:\AD DS DATA\sysvol" 

13. Use the View Script option to save a script that can be used for an unattended install if you need to
restore your domain. can be found here https://github.com/Jayric/IN719/blob/master/addsUnatendedinstallScript.txt

14. Run the prerequisites check, you'll see some messages but your setup should pass. The click install and reboot.

Add 2 ADDS user accounts, Jay and Richard and added these users to Domain Admin group.

Crate new Organisational unit called Own Cloud users. Added a domain user account to this named Joe bloggs.

Added creation scrip to github repo, also save ad password to keepass.

 command to show users in Own Cloud OU.
Get-ADUser -Filter * -SearchBase "ou=OwnCloud Users,dc=directory,dc=micro-agents,dc=net"
