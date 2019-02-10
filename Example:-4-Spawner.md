Now to the good stuff! The Spawner example is the first time we will need to use the [Build scripts](). This example is a StandaloneSpawner that does not use a MasterServer. It can be used to simply spawn additional BaseGameServers on demand.  

#### Required Builds:  
1. StandaloneSpawner  
2. PlayerClient  
3. BasicGameServer  

Once built the start order would be StandaloneSpawner first then PlayerClient. You can run either of those two from the Editor or the previously built applications. You will not need to manually start the BasicGameServer as it will be started by the Spawner after a SpawnRequest message is received from the PlayerClient.  

The player registers a handler for when it connects to the TelepathyTransport:  

```cs
    transport.OnClientConnected.AddListener(ClientOnConnectedEventHandler);
```

Once connected a SpawnRequest message is sent with a callback so we can act based on the result:  

```cs
//The spawn is requested once the Player connects to the server for simplicity.
    private void ClientOnConnectedEventHandler()
    {
        Debug.Log("[ClientSpawnRequest] - Player requesting a new game spawn");
        
        client.Send((short)MsgId.RequestSpawn, new RequestSpawn() { SceneName = GameSceneName, ProcessAlias = "managedgameserver" }, (callbackStatus, reader) =>
        {
            if (callbackStatus == CallbackStatus.Ok)
            {
                Debug.Log("[ClientSpawnRequest] - Spawn request sucessful for game: '" + GameSceneName + "'", this);
                return;
            }
            if(callbackStatus == CallbackStatus.Timeout)
            {
                Debug.LogError("[ClientSpawnRequest] - Request Timed Out,");
                return;
            }
            if(callbackStatus == CallbackStatus.Error)
            {
                Debug.LogError("[ClientSpawnRequest] - Failed to spawn game: '" + GameSceneName + "'.", this);
                return;
            }
        });
    }
```