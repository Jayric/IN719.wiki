Windows Server 2012 R2 Standard

IP 10.25.1.54

###2/03/2016
Install Adds roll on server.

Configured with:

Install-ADDSForest `

-CreateDnsDelegation:$false `

-DatabasePath "C:\AD DS DATA\database" `

-DomainMode "Win2012R2" `

-DomainName "directory.micro-agents.net" `

-DomainNetbiosName "DIRECTORY" `

-ForestMode "Win2012R2" `

-InstallDns:$true `

-LogPath "C:\AD DS DATA\Logfiles" `

-NoRebootOnCompletion:$false `

-SysvolPath "C:\AD DS DATA\sysvol" `


Added 2 ADDS user accounts, Jay and Richard and added these users to Domain Admin group.

Created new Organisational unit called OwnCloud users. Added a domain user account to this named joe bloggs.

Added creation scrip to github repo, also save ad password to keepass.

Worked out command to shoe users in OwnCloud OU.
Get-ADUser -Filter * -SearchBase "ou=OwnCloud Users,dc=directory,dc=micro-agents,dc=net"
