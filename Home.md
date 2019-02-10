## What even is Insight?

### Simple Messaging  
Allows you to send messages between a Client and Server so you dont have to handle byte arrays.  

### Runs with NetworkManager  
Since you cannot have two NetworkManagers running in the same scene. If you want a way to communicate/manage players as they connect/disconnect from servers you will needan always on connection to a MasterServer. Just tracking connectionId or even IP will not be enough. 
  
### ProcessSpawners to build/destroy GameSevers
You dont want to manually spawn and destroy games right? A process spawner will handle all of that. It can handle messages from players or other servers.
  
### MasterServer architecture  
Provides support for horizontal scaling. You can setup many virtual servers that all report back to a central authority. Can also be used to provide load balancing.  

### Examples:
[1 SimpleConnection](https://github.com/uweenukr/Insight/wiki/Example:-1-SimpleConnection)  
[2 Chat](https://github.com/uweenukr/Insight/wiki/Example:-2-Chat)  
[3 Login](https://github.com/uweenukr/Insight/wiki/Example:-3-Login)  
[4 Spawner](https://github.com/uweenukr/Insight/wiki/Example:-4-Spawner)  
[5 MasterServer](https://github.com/uweenukr/Insight/wiki/Example:-6-GameManager)  
[6 GameManager](https://github.com/uweenukr/Insight/wiki/Example:-6-GameManager)  
[WIP 7 MatchMaking](https://github.com/uweenukr/Insight/wiki/Example:-WIP-7-MatchMaker)  

### Consolation:  
[Consolation](https://github.com/mminer/consolation) is attached for visual debugging. It can be activated by pressing the ` tilde key. It should be removed before you release your game as it does eat up some resources.

### Notes:
-Insight uses Telepathy by default for examples. All Mirror capable transports should* work.
-Insight will use Port 7000 and Mirror (NetworkManager) will use port 7777+ for examples.