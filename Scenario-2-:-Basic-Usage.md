    - maya vsm-create ( creates a new vsm, provisioning one volume (1 longhorn controller and 1 replica ) 

- maya vsm-list ( list the running VSMs )
- maya vsm-list <name of the vsm> (list the vsm details)
- From a different machine, connect to the vsm using iscsiadm ( ip address, port, iqn were obtained using the maya vsm-list <vsm-name> )
- Start the IO on the client
- Shutdown the node (n1) running longhorn controller, show that IO from the client has not stopped (HA demo). At the point controller is running from (n2)
- Boot the previously shut node (n1), show that replica is added back ( Resilvering is kicked in, maya vsm-list vsm-name)
- Once the replica is in sync, shutdown the node (n2). IO should continue. (HA and Resilivering completed demo)




 


      