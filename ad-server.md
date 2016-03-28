Windows Server 2012 R2 Standard

IP 10.25.1.54

###23/03/2016
Windows puppet installation

1. Download puppet for windows msi version 2.7.23 (version cannot be higher than puppet master version).
 copy file to AD server, by mappting ot  //20.25.1.54/c$ create a folder and copy in msi.

2. RDP onto server, run msi, follow prompts and enter mgmt.micro-agents.net as puppet master. complete instalation.

3. install .net framwork 3.5(irequired to run puppet cmd promt and putty factor)

4. open addroles and features, select add roll, find .net 3.5 select  and click next. this will take some time to install. once complete restart server.

5. On the puppet master sign new key from this server, make sure the computer names match, if they dont refonfigure host files to match.





###2/03/2016 - Set up domain controller
configuration file can be found here: https://github.com/Jayric/IN719/blob/master/addsUnatendedinstallScript.txt

Set up steps:
1. Open server manager.

2. Click on the top right menu Manage and select Add Roles and Features.

3. Follow the wizard, and perform a Role-based or Feature-based Installation on the current server.

4. Once you reach the point Server Roles, select Active Directory Domain Services and confirm the
selection all the way through the wizard to start the installation.

5. Once the installation is complete, click the little yellow alert triangle (on the top right) and click
Promote this server to a domain controller". Another conguration wizard will start.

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

Creat new Organisational unit called OwnCloud users. Added a domain user account to this named joe bloggs.

Added creation scrip to github repo, also save ad password to keepass.

 command to show users in OwnCloud OU.
Get-ADUser -Filter * -SearchBase "ou=OwnCloud Users,dc=directory,dc=micro-agents,dc=net"
