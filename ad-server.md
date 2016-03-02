Windows Server 2012 R2 Standard

IP 10.25.1.54

###ADDS Setup script

#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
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
-Force:$true
