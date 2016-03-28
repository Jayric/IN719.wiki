Debian 3.2.65-1+deb7u1 x86_64

IP: 10.25.1.52


###For inital set up follow instructions found here : https://github.com/Jayric/IN719/wiki/Basic-Server-Config as the Mgmtserver is also and agent of itself.

###9/3/2016 Congigure MGMT server as a Puppet master.

1. install Puppet master run "sudo apt-get puppetmaster"

2. open /etc/puppet.puppet.conf and add the following

[master]
certname=mgmt.micro-agents.net

3. create file .etc/puppet/manifests/site.pp - leave empty for now, this will be configured when we start pushing out configurations with puppet master.


##connecting agents to puppet master
1. install puppet by running "sudo apt-get install puppet"

2.  edit /etc/puppet/puppet.conf and add the following line under [main]

server=mgmt.micro-agents.net

run command "sudo puppet agent --test" to generate certs.

3. restart the  the agent  "sudo /ect.ini.d/puppet restart" on debian and "sudo service puppet restart" on ubuntu.

###Approve Agent certs on muppet master.

1. run "sudo puppet cert --list" to show agents awaiting approval.

2. to approve a agent run "puppet cert --sign ServerNameGoesHere"

3. do this for each server you want to approve.


### check puppet master and puppet are inteacting correctly

open a terminal on agent or master or both at same and run "sudo tail -f /var/log/syslog"
this is usful to follow log and of what is happeneing on both systems.


### Puppet manifests for agent software configuartions

manifests and modules can be found here: https://github.com/Jayric/mgmtPuppet

these contain configuration to get seftware on agents up to scratch if rebulding.
-before applying these  configurations you will been to set each server up with puppet and and connect to manament puppet master. Also configuring inital host file on each fille will be required. this configuation can be found on each server wiki page.


###4/03/2016

Created interactive_cowsay_package. this is located in our git hub repo.

Interactive_cowsay_package requires installing cowsay first buy running apt-get install cowsay

then install by running dpkg -i interactive-cowsay-1.0.deb
 