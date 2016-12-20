[TODO : Fill description and deployment diagram depicting - 1 maya server and 2 openebs nodes  ]

#Prerequisites
* VM or Server with Linux (say Ubuntu 16.04)
* Install - unzip, wget utilities
* Minimum System Requirements (Maya Server):
  - 2 CPU / vCPU
  - 1GB RAM
  - 20GB Hard Disk
* Minimum System Requirements (OpenEBS Node):
  - 2 CPU / vCPU
  - 1GB RAM
  - 100GB Hard Disk
  
# User Steps
(1) Download and install maya

    wget https://github.com/openebs/maya/releases/download/0.0.2/maya-linux_amd64.zip
    unzip maya-linux_amd64.zip
    sudo cp mayactl /usr/bin
    mayactl version

(2) Setup management node 

    mayactl install [--join-ip=172.18.0.1]


- Depends on Step 1
- The join-ip is required when installing additional maya management nodes.
- If no IP is specified, the current node will be treated as the master maya management node. 
- Additional options like --listen-ip, --config, --db-store are also available for specifying the listening ip address, specifying the additional configuration in an yaml/hcl file, configuration store

(3) Setup storage node. 

    mayactl install storage-node [--join-ip=172.18.0.1] [--peristent-store=/opt/openebs/store/]

- Depends on Step 1 and Step 2
- If join-ip is not specified, assume that maya management node is locally installed.
- persistent-store is where the data will be stored by the VSMs. This store can be an an ZFS pool created from underlying disks. 
- The options like server-ip, store, cachedir, vsm-nw, vsm-interface can be specified via a configuration file. 

(4) List the installed maya management and storage nodes. 

    mayactl status
