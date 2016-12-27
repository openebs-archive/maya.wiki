## Setting up maya build/development environment

Since maya is installed both on the management servers and on the openebs hosts, the development environment comprises of server and client VMs. By default the vagrant file will launch a single server VM and two client VMs. The same repository is mounted on to both server and clients, allowing you to modify the code either on the host/VMs and allowing you to build and install. 

### Pre-requisites

- Linux Host ( say Ubuntu )
- Virtual Box 
- Vagrant
- Git
- Create a development folder ( say ~/github/openebs )

### Fire-up the VMs. 

In your linux host

```
mkdir -p ~/github/openebs
cd ~/github/openebs
git clone https://github.com/openebs/maya.git
cd maya
vagrant up
```
You will have the following VMs created for you:
- server-01
- client-01
- client-02

### Building and installing

#### OpenEBS Maya Master (omm)

```
vagrant ssh server-01
vagrant@server-01:~$ cd /opt/gopath/src/github.com/openebs/maya/
vagrant@server-01:/opt/gopath/src/github.com/openebs/maya$ make dev
vagrant@server-01:/opt/gopath/src/github.com/openebs/maya$ maya setup-omm
```

#### OpenEBS Host (host)

```
vagrant ssh server-01
vagrant@server-01:~$ cd /opt/gopath/src/github.com/openebs/maya/
vagrant@server-01:/opt/gopath/src/github.com/openebs/maya$ make dev
vagrant@server-01:/opt/gopath/src/github.com/openebs/maya$ maya setup-host -master-ips=172.28.128.3
```

### Create a VSM

```
vagrant ssh server-01
vagrant@server-01:~$ cd /opt/gopath/src/github.com/openebs/maya/
vagrant@server-01:~$ maya vsm-create ./demo/jobs/demo1-vsm1.hcl
# NOTE: 
# It may take a while, if the jiva-image used is not available on local client. 
# Use the next commands to check the allocation/running status.

vagrant@server-01:/opt/gopath/src/github.com/openebs/maya$ maya vsm-list
ID     Type     Priority  Status
demo1  service  50        running
vagrant@server-01:/opt/gopath/src/github.com/openebs/maya$ maya vsm-list demo1
ID          = demo1
Name        = demo1
Type        = service
Priority    = 50
Datacenters = dc1
Status      = running
Periodic    = false

Summary
Task Group   Queued  Starting  Running  Failed  Complete  Lost
vsm1-ctl     0       0         1        0       0         0
vsm1-store1  0       0         1        0       0         0

Allocations
ID        Eval ID   Node ID   Task Group   Desired  Status   Created At
32783a90  e5627638  f68fab0c  vsm1-ctl     run      running  12/27/16 12:05:53 UTC
4b40fc13  e5627638  f68fab0c  vsm1-store1  run      running  12/27/16 12:05:53 UTC
vagrant@server-01:/opt/gopath/src/github.com/openebs/maya$ 
```


