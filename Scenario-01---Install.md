[TODO : Basic description and fill in the deployment diagram depicting - 1 maya server and 2 openebs nodes  ]

#Prerequisites
* VM or Server with Linux (say Ubuntu 16.04)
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

    curl -fsSL "http://get.openebs.io/maya-0.1.tar.gz" -o maya.tar.gz
    tar -xzf maya.tar.gz -C /usr/local
    maya version

(2) Setup the maya server 

    maya install [--serverip=172.18.0.1]


- Depends on Step 1
- The server IP is required when installing the maya server on a second node. 
- If no IP is specified, the current node will be treated as the master maya server. 

(3) Configure a server as an OpenEBS node. 

    maya install openebs [--serverip=172.18.0.1] [--store=/opt/openebs/store/]

- Depends on Step 1 and Step 2
- If serverip is not specified, assumes that maya server is locally installed.
- Will create the store directory as persistent store 
- The options like server-ip, store, cachedir, vsm-nw, vsm-interface can be specified via a configuration file. 

(4) List the installed maya servers and openebs nodes. 

    maya status
