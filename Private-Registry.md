Steps to install a private registry. We can roll these steps into a script.

### Open a connection to the master
```
ssh {dnslabel}mgmt.{location}.cloudapp.azure.com -p 2200 -A -L 8080:master.mesos:80
```

### Install JQ
You can copy/paste these commands into the terminal window
```
sudo apt-get update
sudo apt-get -y install jq
```

### Create a self signed certificate
```
cp /usr/lib/ssl/openssl.cnf ./openssl.cnf

```

### Copy the certificate files to all the agent nodes in the cluster
```

```

### Restart docker daemons on all the nodes
```

```

### Deploy the registry
```

```
