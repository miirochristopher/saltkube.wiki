## Set Locale

vi ~/.bash_profile 
 
### Add these lines to the file to configure locale. 
```
export LANG=en_US.UTF-8
export LANGUAGE=en_US.UTF-8
export LC_COLLATE=C
export LC_CTYPE=en_US.UTF-8
```

### Save the file and exit then run: 
```
source ~/.bash_profile
```

### Update packages and install Vim text editor
```
# yum update
# yum install vim
```

### Use the SaltStack official YUM repo to install the latest salt-master:

```
# yum install https://repo.saltstack.com/yum/redhat/salt-repo-latest-2.el7.noarch.rpm
# yum clean expire-cache
# yum install salt-master -y
```

### After the installation finishes, modify the configuration file as below:

```
# vim /etc/salt/master

Find and replace master IP (uncomment it); Use IP address asisgned to the box in Vagrantfile

interface: 192.168.50.10
```

### Start and enable the salt-master service:

```
# systemctl start salt-master.service
# systemctl enable salt-master.service
```

### Modify firewall rules (optional)

```
# firewall-cmd --get-active-zones
```

### You will find out that the eth0 interface belongs to the “public” zone. Therefore, you need to allow traffic through the two ports in the “public” zone:

```
# firewall-cmd --permanent --zone=public --add-port=4505-4506/tcp
# firewall-cmd --reload
```

### Use the SaltStack official YUM repo to install the latest salt-minion:

```
# yum install https://repo.saltstack.com/yum/redhat/salt-repo-latest-2.el7.noarch.rpm
# yum clean expire-cache
# yum install salt-minion -y
```

### After the installation, modify the configuration file as below:

```
# vim /etc/salt/minion

Find and replace master IP (uncomment it)

master: 192.168.50.10
```

### From the Salt master, list its key fingerprint, and all Minions linked to it with their key fingerprints:

```
sudo salt-key --finger-all
```

### Add the Salt Master’s master.pub fingerprint to /etc/salt/minion, between the single quotes:

```
vim /etc/salt/minion

1 #Fingerprint of the master public key to validate the identity of your Salt master
2 #before the initial key exchange. The master fingerprint can be found by running
3 #"salt-key -f master.pub" on the Salt master.
4 master_finger: '4b:2a:81:79...'
```

### Start and Enable the salt-minion service:

```
# systemctl start salt-minion.service
# systemctl enable salt-minion.service
```

### List the Minion’s fingerprint hash and verify it with what’s reported by the Salt Master:

```
sudo salt-call key.finger --local
```

### Once each Minion ID has been verified, accept them all from the Salt Master:

```
sudo salt-key -A
```

### Once the minion service starts successfully, check all available minions using following command (Master Node).

```
# salt-key -L
```
### Verify the status of accepted minions. The command below should return the hostname or IP address of each Minion. 

```
sudo salt-run manage.up
```
### Test Master-Minion Connection Ping all Minions:

```
sudo salt '*' test.ping

The output should show **True** for each Minion.
```
