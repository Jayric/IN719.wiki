Debian 3.2.65-1+deb7u1 x86_64

IP: 10.25.1.52

###9/3/2016 Congigure MGMT server as a Puppet master.

1. install Puppet master run "sudo apt-get puppetmaster"

2. open /etc/puppet.puppet.conf and add the following

[master]
certname=mgmt.micro-agents.net

3. create file .etc/puppet/manifests/site.pp - leave empty for now, this will be configured when we start pushing out configurations with puppet master.


##connecting agents to puppet master
1. install puppet by running "sudo apt-get install puppet"

2.  


###4/03/2016

Created interactive_cowsay_package. this is located in our git hub repo.

Interactive_cowsay_package requires installing cowsay first buy running apt-get install cowsay

then install by running dpkg -i interactive-cowsay-1.0.deb
 