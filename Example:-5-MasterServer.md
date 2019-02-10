What is Horizontal Scaling?  

The MasterServer ramps up the action and a bit of complexity over the previous Spawner example. This central point of connection/management opens up many features. With a MasterServer you could start condensing services into one server or using the MasterServer as a proxy to spread the load. As long as you wire up the message handling it can do anything you want!  

For this example we revisit the Spawner example. First you may ask how this is any different? With the MasterServer you can run multiple servers (Physical/Virtual) to run your games. Each of those servers would run its own Spawner that is managed by the Master. You can then spread the load of new games across those servers.  
-network_diagram_here-  

#### Required Builds:  
1. 