### Nagios Congib

All servers and services are monitored by nagios externally. Nagios is implemented and set up via puppet  the current configration can be found here: https://github.com/Jayric/mgmtPuppet/tree/master/modules/nagios3

NRPE is used to monitor Services and hardware from with in the server to give better coverage this also enables monitoring of hadrware load which cannot be done externally. NRPE installed are configured via puppet the current configuration can be found here: https://github.com/Jayric/mgmtPuppet/tree/master/modules/nrpe

### How to confgirue nagios and NRPE

1. Once puppet is configured  with configuration found here : https://github.com/Jayric/mgmtPuppet and servers are pulling configurations nrpe and plugins should be pushed out to servers. 
2. Once this has happend you will need to set up a admin password for Nagious so you can view monitoring information.
3. to the the nagios admin password: "sudo htpasswd -c /etc/nagios3/htpasswd.users nagiosadmin" and suppyl a password, make sure to note this int he password manager.







