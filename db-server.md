Debian 3.2.65-1+deb7u1 x86_64

IP: 10.25.1.55


# For inital set up follow instructions found here : https://github.com/Jayric/IN719/wiki/Basic-Server-Config

### 18/3/2016
mysql installed via puppet module - module can be found here: https://github.com/Jayric/mgmtPuppet/tree/master/modules/mysql


###Install sql from scratch.

1. Install mysql on test server first to generate config files "my.cnf and debian-start". copy these files form /etc/mysql and store somwhere safe.

### On the mgmt server configure the puppet module

1. Create a standard module structure in the /etc/puppet/modules directory of your puppetmaster. 

mysql

mysql/files/my.cnf -use the files we created earlier

mysql/files/debian-start -use the files we created earlier

mysql/manifests/init.pp

mysql/manifests/install.pp

mysql/manifests/config.pp

mysql/manifests/service.pp

mysql/templates

2. The mysql::install class includes the resources needed to install MySQL. Put the following in your install.pp file

class mysql::install {

package { "mysql-server" :

ensure => present,

require => User["mysql"],

}

user { "mysql":

ensure => present,

comment => "MySQL user",

gid => "mysql",

shell => "/bin/false",

require => Group["mysql"],

}

group { "mysql" :

ensure => present,

}

}

3. Place the following classes in your config.pp file.

class mysql::config {

file { "/etc/mysql/my.cnf":

ensure => present,

source => "puppet:///modules/mysql/my.cnf",

mode => 0444,

owner => "mysql",

group => "mysql",

require => Class["mysql::install"],

notify => Class["mysql::service"],

}

file { "/etc/mysql/debian-start":

ensure => present,

source => "puppet:///modules/mysql/debian-start",

owner => "root",

group => "root",

mode => 0555,

require => Class["mysql::install"],

notify => Class["mysql::service"],

}

}

4. mysql::service

The mysql::service class is brief. Place it in your service.pp file.

class mysql::service {

service { "mysql" :

ensure => running,

hasstatus => true,

hasrestart => true,

enable => true,

require => Class["mysql::config"],

}

}


5. combine classes in the init.pp file.

class mysql {

include mysql::install, mysql::config, mysql::service

}



6. add module to be pushed out top the db server by eding the file /ect/puppet/manifest/nodes.pp

eg:

node 'db.micro-agents.net' inherits default {

  include mysql

}


this insures the db server gets the default modules aswell as the custom mysql module.


7. On the DB server restart the puppet module and check ths loges for instaltion activity of mysql