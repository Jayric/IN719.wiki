#Troubleshooting

###Example of installing an external NRPE plugin. 

1. The NRPE plugins  don't come with the "check_mem" package and need to install it manually.
2. Once finishing install check_mem plugin on the mgmt server, make sure that in the /etc/modules/nrpe/manifests/config.pp file have the following. https://github.com/Jayric/mgmtPuppet/blob/master/modules/nrpe/manifests/config.pp, for coping the package to the other server automatically.
3. Adding the command to the /etc/modules/nagios3/manifests/config.pp on the mgmt server. https://github.com/Jayric/mgmtPuppet/blob/master/modules/nagios3/manifests/config.pp
4. Adding the check_mem command to the /etc/modules/nrpe/templates/app_nrpeconfig.erb, db_nrpeconfig.erb and storage_nrpeconfig.erb file.
```
command[check_mem]=/usr/lib/nagios/plugins/check_mem -f -w 20 -c 10
```
5. Restart the puppet and nagios.

### Troubleshooting Puppet agents  --work in progress
sudo puppet clean app.micro-agents.net on the master. then killall puppet on app server. then clearing puppet certs on app server with "rm -r $(puppet agent --configprint ssldir) then connecting the app agent to the master again  "sudo puppet agent --server=mgmt.micro-agents.net --daemonize --verbose"

