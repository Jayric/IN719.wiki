Debian 3.2.65-1+deb7u1 x86_64

IP: 10.25.1.52


###For initial set up follow instructions found here : https://github.com/Jayric/IN719/wiki/Basic-Server-Config as the Mgmtserver is also and agent of itself.

###9/3/2016 Configure MGMT server as a Puppet master.

1. install Puppet master run "sudo apt-get puppetmaster"

2. open /etc/puppet.puppet.conf and add the following

    [master]
    certname=mgmt.micro-agents.net

3. create file .etc/puppet/manifests/site.pp - leave empty for now, this will be configured when we start pushing out configurations with puppet master.


##Connecting agents to puppet master
1. install puppet by running "sudo apt-get install puppet"

2.  edit /etc/puppet/puppet.conf and add the following line under [main]

    server=mgmt.micro-agents.net

    run command "sudo puppet agent --test" to generate certs.

3. restart the  the agent  "sudo /ect.ini.d/puppet restart" on debian and "sudo service puppet restart" on ubuntu.

###Approve Agent certs on puppet master.

1. run "sudo puppet cert --list" to show agents awaiting approval.

2. to approve a agent run "puppet cert --sign ServerNameGoesHere"

3. do this for each server you want to approve.


### Check puppet master and puppet are interacting correctly

open a terminal on agent or master or both at same and run "sudo tail -f /var/log/syslog"
this is useful to follow log and of what is happening on both systems.


### Puppet manifests for agent software configurations

manifests and modules can be found here: https://github.com/Jayric/mgmtPuppet

these contain configuration to get software on agents up to scratch if rebuilding.
-before applying these  configurations you will been to set each server up with puppet and and connect to management puppet master. Also configuring initial host file on each file will be required. This configuration can be found on each server wiki page.

-Copy the manifest and module folder into /etc/puppet then restart the puppet service.
next follow the instructions below to get nagios working correctly.

### Configure and install nagios
-Puppet will and install nagios and the nrpe pluggin in all servers stated in the /etc/nagios3/manifestsnodes.pp file
- but it will not configure nagios correctly until all the file in the /etc/nagios3/con.d have there permission changed to '644 root root' manually. this is due to a bug in older version of nagios that when puppet creates a configuration file for nagios it sets the permissions to 600. 

### configure MySql monitoring
The sql monitirng configuration should come down from puppet apart from creating a dummy account in sql which is required for monitoring via nagios.  log on tothe db server run in an acocunt that can create user acoutns in mysql and create the following

### SQL monitoring via nagios.
The mySQL servive monitoring function from nagios with start working once a dummy account is set up. Once puppet and nagios are up and running, set up a dummy account in mysql for nagios to use.

-CREATE USER 'nagios'@'localhost' IDENTIFIED BY 'passwordinpasswordmanager'

Once this account has been created you will also need to manually add these details to the file /etc/nagios3/resources.cfg 

$USER3$=nagios
$USER4$=password from password manager.

### puppet nagios complete
once the above is complete you will need to restart the nagios and puppet service on all servers

debian mgmt 'sudo /etc/init.d/puppet restart && sudo /etc/init.d/nagios3 restart'
debian normal server 'sudo /etc/init.d/puppet restart && sudo /etc/init.d/nagios-nrpe-server restart'
ubuntu 'sudo service puppet restart && service nagios-nrpe-server restart'




###4/03/2016 


Created interactive_cowsay_package. this is located in our git hub repo.

Interactive_cowsay_package requires installing cowsay first buy running apt-get install cowsay

then install by running dpkg -i interactive-cowsay-1.0.deb
 