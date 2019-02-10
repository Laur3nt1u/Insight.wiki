The BuildScript helps automate the horizontal scaling process needed to setup a MasterServer architecture. While developing with a single click it can generate all of the requires helper applications along with your normal client and server applications. Last when its time to release the same BuildScript can be integrated with your CI pipeline.  

![ToolsMenu](https://i.imgur.com/Rpfi6sP.png)  

#### Example GameServers:  

BasicGameServer - GameServer that does not connect to MasterServer.  
ManagedGameServer - GameServer that registers to MasterServer on start.  

#### Example Spawners:  

RemoteSpawner - ProcessSpawner that connects to a MasterServer.

#### Example MasterServers:  

MasterServer - Basic MasterServer that only handles spawns processes.  
MatchMaker - Full featured MasterServer.  

#### Example PlayerClients:  

MatchMakingClient - Used with MatchMaker. Full featured GUI.  
