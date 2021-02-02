```
User {
   id,
   email,
   password
}

GameType {
    gameTypeNumber,
    name,
    image,
    rule
}

Game room {
    gameType {
        gameTypeNumber,
        name,
        image,
        rule
    }
    id,
    title,
    isPublic,
    timeLimit,
    playerList : [
        player {
            isMaster,
            playerNumber, // 순서
            id,
            team
        },
        ...
    ],
    recordList : [
        record {
            order,
            playerId,
            position,
        }
        ...
    ]
    
}
```