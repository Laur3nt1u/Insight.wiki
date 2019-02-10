The GameManager adds well...game management. This module has a [Dependency](https://github.com/uweenukr/Insight/wiki/InsightModule) on the MasterServer from the previous example. That is because when the requested ManagedGameServer starts it will send a message to the MasterServer to register itself as an active game. There are many reasons for doing this that will become clear as we go.  

The process of getting the server started is identical to previous examples so I will not outline it here. The part piece to the puzzle are the following InsightModules.  

#### GameRegistration  

When the server starts we add an OnConnected listener:  

```cs
    insightTelepathyTransport.OnClientConnected.AddListener(SendGameRegistrationToGameManager);
```
and here is where the message to the MasterServer goes out:  

```cs
rivate void SendGameRegistrationToGameManager()
    {
        Debug.Log("[GameRegistration] - registering with master");
        client.Send((short)MsgId.RegisterGame, new RegisterGameMsg() { UniqueID = UniqueID, SceneName = GameScene , NetworkPort = NetworkPort, NetworkAddress = NetworkAddress});
    }
```

Once the message is received at the MasterServer its handled by the ServerGameManager Module:

```cs
    private void HandleRegisterGameMsg(InsightNetworkMessage netMsg)
    {
        RegisterGameMsg message = netMsg.ReadMessage<RegisterGameMsg>();

        if (server.logNetworkMessages) { Debug.Log("Received GameRegistration request"); }

        registeredGameServers.Add(new GameContainer() {
            connectionId = netMsg.connectionId,
            UniqueId = message.UniqueID,
            SceneName = message.SceneName,
            NetworkAddress = message.NetworkAddress,
            NetworkPort = message.NetworkPort});
    }
```

But wait where are we getting those pieces of data from? The ManagedGameServer also uses [InsightArgs](https://github.com/uweenukr/Insight/wiki/InsightArgs) to wire up variables passed from the ProcessSpawner. The UniqueID is set when the SpawnRequest is made, passed to the ProcessSpawner, loaded from InsightArgs, and then finally set in the GameRegistration module. This way we know the server actually started and is ready to receive players.  
