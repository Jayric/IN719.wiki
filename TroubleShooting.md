#Troubleshooting

###Example of installing an external NRPE plugin. 

1. The NRPE plugins  don't come with the "check_mem" package and need to install it manually.
2. Once finishing install check_mem plugin on the mgmt server, make sure that in the /etc/modules/nrpe/manifests/config.pp file have the following. https://github.com/Jayric/mgmtPuppet/blob/master/modules/nrpe/manifests/config.pp, for coping the package to the other server automatically.
3. Adding the command to the /etc/modules/nagios3/manifests/config.pp on the mgmt server. https://github.com/Jayric/mgmtPuppet/blob/master/modules/nagios3/manifests/config.pp
4. Adding the check_mem command to the /etc/modules/nrpe/templates/app_nrpeconfig.erb, db_nrpeconfig.erb and storage_nrpeconfig.erb file.
```
command[check_mem]=/usr/lib/nagios/plugins/check_mem -f -w 20 -c 10
```
Restart the puppet and nagios.

### Troubleshooting Puppet agents  

If you find you  need to re-authorise an agent with the master, eg authentication erros in the sys log of ether server do the following.

On the master first remove an agent that is giving trouble.
```
sudo puppet cert clean app.micro-agents.net
```
then stop all puppet services on the agent server.

```
sudo killall puppet
```

Next you need to clean the stored puppet master certificates off the agent sever that is giving trouble.
```
"rm -r $(puppet agent --configprint ssldir)
```
once the above steps are complete you can the frollow the instructions here to connect the agent with the master again. https://github.com/Jayric/IN719/wiki/Basic-Server-Config#connecting-agents-to-puppet-master

