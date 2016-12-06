#Prerequisites
* VM or Server with Linux (say Ubuntu 16.04)
* Minimum System Requirements:
  - 2 CPU / vCPU
  - 1GB RAM
  - 100GB Hard Disk
  
# Steps
(1) Download and install maya 
    ```
    curl -fsSL "http://get.openebs.io/maya-0.1.tar.gz" -o maya.tar.gz
    tar -xzf maya.tar.gz -C /usr/local
    maya version
    ```
(2) Setup the Maya Server 
    ```
    maya install [server]
    ```

(3) Setup OpenEBS Node
   ```
   maya install openebs --serverip=.. 
   ```
   - (default server ip is local ) (Installs/sets up the current node for running openebs VSMs) 

(4) Check the maya nodes status
    ```
    maya status
    ```