# What does Insight even do?

### Simple Messaging  
Allows you to send messages between a Client and Server so you dont have to handle byte arrays.  

### Runs with NetworkManager  
Since you cannot have two NetworkManagers running in the same scene. If you want a way to communicate/manage players as they connect/disconnect from servers you will needan always on connection to a MasterServer. Just tracking connectionId or even IP will not be enough. 
  
### ProcessSpawners to build/destroy GameSevers
You dont want to manually spawn and destroy games right? A process spawner will handle all of that. It can handle messages from players or other servers.
  
### MasterServer architecture  
Provides support for horizontal scaling. You can setup many virtual servers that all report back to a central authority. Can also be used to provide load balancing.  

