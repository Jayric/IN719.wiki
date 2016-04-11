### Nagios Congib

All servers and services are monitored by nagios externally. Nagios is implemented and set up via puppet  the current configration can be found here: https://github.com/Jayric/mgmtPuppet/tree/master/modules/nagios3

NRPE is used to monitor Services and hardware from with in the server to give better coverage this also enables monitoring of hadrware load which cannot be done externally. NRPE installed are configured via puppet the current configuration can be found here: https://github.com/Jayric/mgmtPuppet/tree/master/modules/nrpe

How to confgirue nagios and NRPE.





