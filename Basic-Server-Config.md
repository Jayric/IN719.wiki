###Administrators Account
Each server has an administrator or root account that has full privileges over the machine. Details for this are stored in a KeePass database that is shared via one-drive.

###Users Accounts
Each user has their own account on each server with their first name as the username and a personal password. 

###Password Management
All passwords are stored in the KeePass database that each user has access to via One-drive, with an agreed upon password to access.

###Hostname file
Each server needs to know its Fully qualified hostname. eg for the db server its fully qualified name is db.micro-agents.net For each server add their equivalent name to /etc/hostname (remove any existing names that are already in /etc/hostname).

###Hosts file
Each server requires the hosts file to have the following entry added:

On a Debian server: ```"10.25.1.52 MGMT mgmt.micro-agents.net"```

On a Ubuntu or Windows server: ```"10.25.1.52 mgmt.micro-agents.net"```

### Install and configure puppet - once done the MGMT will configure all other requirements automatically.

##Connecting agents to puppet master
1. install puppet by running on each server ```"sudo apt-get install puppet"```

2. edit /etc/puppet/puppet.conf and add the following line under [main]
```
server=mgmt.micro-agents.net

run command "sudo puppet agent --test" to generate certs.
```
3. restart the  the agent ``` "sudo /ect/init.d/puppet restart" ```on debian and "sudo service puppet restart" on Ubuntu.

###Approve Agent certs on puppet master.

1. run ```"sudo puppet cert --list"``` to show agents awaiting approval.

2. to approve an agent run ```"puppet cert --sign ServerNameGoesHere"```

3. Do this for each server you want to approve.

### Check puppet master and puppet are interacting correctly

Open a terminal on an agent, master or both at same and run ```"sudo tail -f /var/log/syslog"```
This is useful to follow log and of what is happening on both systems.

