Debian 3.2.65-1+deb7u1 x86_64

IP: 10.25.1.55


# For inital set up follow instructions found here : https://github.com/Jayric/IN719/wiki/Basic-Server-Config

### 18/3/2016
mysql installed via puppet module - module can be found here: https://github.com/Jayric/mgmtPuppet/tree/master/modules/mysql


###Install sql from scratch.

1. Install mysql on test server first to generate config files "my.cnf and debian-start". copy these files form /etc/mysql and store somwhere safe.

### On the mgmt server configure the puppet module

1. Create a standard module structure in the /etc/puppet/modules directory of your puppetmaster. 

https://github.com/Jayric/mgmtPuppet/tree/master/modules/mysql 

2. The mysql::install class includes the resources needed to install MySQL. Put the following in your install.pp file

https://github.com/Jayric/mgmtPuppet/blob/master/modules/mysql/manifests/install.pp

3. Place the following classes in your config.pp file.

https://github.com/Jayric/mgmtPuppet/blob/master/modules/mysql/manifests/config.pp

4. Mysql service File checks that the Mysql service is running and restarts if required.

https://github.com/Jayric/mgmtPuppet/blob/master/modules/mysql/manifests/service.pp

5. Combine classes in the init.pp file.

https://github.com/Jayric/mgmtPuppet/blob/master/modules/mysql/manifests/init.pp



6. Add module to be pushed out top the db server by editing the file /ect/puppet/manifest/nodes.pp

https://github.com/Jayric/mgmtPuppet/blob/master/manifests/nodes.pp


This insures the db server gets the default modules as well as the custom MySQL module.


7. On the DB server restart the puppet module and check the logs /var/log/syslog for installation activity of MySQL

###31/05/2016

###Set-Up the Database for ownCloud.

CREATE USER owncloud@'%' IDENTIFIED BY 'someReasonablyComplexPassword';

CREATE DATABASE owncloud;

GRANT ALL PRIVILEGES ON owncloud.* TO owncloud@'%';

***Also Make sure that you can connect to the database from the App machine.***

