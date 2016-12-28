## Overview

The following section describes a way of setting up the Maya development environment using Virtualbox and Vagrant. However, the build/install instructions are generic and can be applied to your preferred dev environment. 

## Development VMs 

We assume that you have already familiarized with the concepts of Maya. If not, please go through the quick overview. 
TODO: Link to the OpenEBS Maya overview. 

Maya comes with a CLI and runs in server and client model. OpenEBS Maya Master run the maya server, while the OpenEBS Storage hosts will run maya clients. The vagrant file will launch a single OpenEBS Maya Master VM and two OpenEBS Storage Host VMs. 

The Vagrant also mounts the same checked out maya code repository into all the spawned VMs. 

### Pre-requisites

- Linux Host ( say Ubuntu )
- Virtual Box 
- Vagrant
- Git
- Create a development folder ( say **openebs** )

### Fire-up the Development VMs. 

In your linux host

```
mkdir openebs
cd openebs && git clone https://github.com/openebs/maya.git
cd maya 
vagrant up
```
You will have the following VMs created for you:
- **master-01** will be installed and configured with maya server components - nomad server, consul server, etc,. 
- **host-01** and **host-02** will be installed with openebs storage components like docker for running VSMs, nomad and consul clients, etc., 
- **client-01** a test client to consume to iSCSI storage exposed via the OpenEBS VSMs, installed with open-iscsi, fio etc.,

### Building and installing

#### OpenEBS Maya Master (omm)

```
vagrant ssh master-01
vagrant@master-01:~$ cd /opt/gopath/src/github.com/openebs/maya/
vagrant@master-01:/opt/gopath/src/github.com/openebs/maya$ make dev
vagrant@master-01:/opt/gopath/src/github.com/openebs/maya$ maya setup-omm
```

#### OpenEBS Storage Host (osh)

Repeat the following for each of the host VMs.

```
vagrant ssh host-01
vagrant@host-01:~$ cd /opt/gopath/src/github.com/openebs/maya/
vagrant@host-01:/opt/gopath/src/github.com/openebs/maya$ make dev
vagrant@host-01:/opt/gopath/src/github.com/openebs/maya$ maya setup-osh -omm-ips=172.28.128.3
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


