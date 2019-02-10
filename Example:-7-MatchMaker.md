Time to turn complexity up to 11! MatchMaking builds on all of the previous examples. This example does not provide support for things like ELO or multiple queues.  

First the player joins matchmaking:  

```cs
public void SendStartMatchMaking()
{
    client.Send((short)MsgId.StartMatchMaking, new StartMatchMaking() { PlayListName = "SuperAwesomeGame"});
}
```

That message adds the player to the queue on the MatchMaking server module:  

```cs
private void HandleStartMatchSearchMsg(InsightNetworkMessage netMsg)
{
    if (server.logNetworkMessages) { UnityEngine.Debug.Log("[MatchMaking] - Player joining MatchMaking."); }

    playerQueue.Add(authModule.GetUserByConnection(netMsg.connectionId));
}
```

The queue is checked at a specified poll rate:
```cs
private void UpdateQueue()
{
    if (playerQueue.Count < MinimumPlayersForGame)
    {
        if (server.logNetworkMessages) { UnityEngine.Debug.Log("[MatchMaking] - Minimum players in queue not reached."); }
        return;
    }

    if (masterSpawner.registeredSpawners.Count == 0)
    {
        if (server.logNetworkMessages) { UnityEngine.Debug.Log("[MatchMaking] - No spawners for players in queue."); }
        return;
    }

    CreateMatch();
}
```

Once enough players are in the queue a match is created:  

```cs
private void CreateMatch()
{
    //Used to track completion of requested spawn
    string uniqueID = Guid.NewGuid().ToString();

    //Specify the match details
    RequestSpawn requestSpawn = new RequestSpawn()
    {
        ProcessAlias = "managedgameserver",
        SceneName = "SuperAwesomeGame",
        UniqueID = uniqueID
    };

    List<UserContainer> matchUsers = new List<UserContainer>();

    //This should check to make sure that the max players is not higher than the number in queue
    //Add the players from the queue into this match:
    for(int i = playerQueue.Count -1; i >= 0; i--)
    {
        matchUsers.Add(playerQueue[i]);
        playerQueue.RemoveAt(i);
    }

    matchList.Add(new MatchContainer(this, requestSpawn, matchUsers));
}
```

This is where the GameRegistration and callbacks really come into play. Once we request the server and have clients waiting we need to know what the game we requested is ready for connections. The match object has its own Update() loop that will wait for the game. Once its ready it will tell the players to connect and load the correct scene.  