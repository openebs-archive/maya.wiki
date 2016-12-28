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

Some sample VSM spec are present in the github.com/openebs/maya/demo/jobs/demo-vsm1.hcl. The IP address for the controller and replica's are used assuming the Vagrant static IPs are in the 172.28.128.0/24 subnet. The persistent store for replica's is created if not already present by maya. 

NOTE: 
It may take a while, if the jiva-image used is not available on local client. 
Use the next commands to check the allocation/running status.

```
vagrant ssh master-01

vagrant@master-01:/opt/gopath/src/github.com/openebs/maya$ maya vsm-create ./demo/jobs/demo-vsm1.hcl
==> Monitoring evaluation "9f3dc6e2"
    Evaluation triggered by job "demo-vsm1"
    Allocation "fede9316" created: node "bc395187", group "rep-store1"
    Allocation "3ccbc394" created: node "e5179251", group "demo-vsm1-ctl"
    Allocation "41786d86" created: node "e5179251", group "rep-store2"
    Evaluation status changed: "pending" -> "complete"
==> Evaluation "9f3dc6e2" finished with status "complete"

vagrant@master-01:/opt/gopath/src/github.com/openebs/maya$ maya vsm-list demo-vsm1
ID          = demo-vsm1
Name        = demo-vsm1
Type        = service
Priority    = 50
Datacenters = dc1
Status      = running
Periodic    = false

Summary
Task Group     Queued  Starting  Running  Failed  Complete  Lost
demo-vsm1-ctl  0       0         1        0       0         0
rep-store1     0       0         1        0       0         0
rep-store2     0       0         1        0       0         0

Allocations
ID        Eval ID   Node ID   Task Group     Desired  Status   Created At
3ccbc394  9f3dc6e2  e5179251  demo-vsm1-ctl  run      running  12/28/16 12:33:22 UTC
41786d86  9f3dc6e2  e5179251  rep-store2     run      running  12/28/16 12:33:22 UTC
fede9316  9f3dc6e2  bc395187  rep-store1     run      running  12/28/16 12:33:22 UTC
vagrant@master-01:/opt/gopath/src/github.com/openebs/maya$ 

```


