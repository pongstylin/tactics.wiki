## Status: Work In Progress

## Goals

Concise, readable, discrete

## Data Types

### GameData

Notes:
* If a game `type` is set, then additional constraints may be placed on teams.
* `teams` order dictates turn order.
* A game starts and `started` is assigned once all teams are not null.
* Once a game starts, an initial entry is added to the `turns` list.
* DateTime values are expressed in simplified extended ISO format (ISO-8601).
* `actions.type` values include: move, attack, turn, breakFocus, endTurn

```
{
  "type": GameType,                // optional
  "teams": [                       // Entries: 2-5
    TeamData | null
  ],
  "turns": [                       // Entries: 0+
    {
      "units": [                       // Entries: teams.length
        [
          {
            "id": Number,
            "type": UnitType,
            "assignment": TileID
          },
          ...
        ],
        ...
      ],
      "actions": [
        {
          "type": ActionType,
          "unit": UnitID,                // used by: type=move,attack,turn
          "assignment": TileID,          // used by: type=move
          "target": TileID,              // used by: type=attack
          "direction": SimpleDirection,  // used by: type=move,attack,turn
          "results": [                   // used by: type=attack,breakFocus,endTurn
            {
              "unit": UnitID,
              "changes": {
                "mHealth": Number,
                ...
              },
              "results": [               // optional
              ]
            }
          ]
        }
      ]
    }
  ],

  "created": DateTime,
  "started": DateTime,
  "ended": DateTime
}
```

### TeamData

Notes:
* `playerId` is not directly used in game-play, but is intended to reference an authenticated player.
* Normally, the `set.assignment` tiles must be north of board center.
* Team colors are dictated by the client, not the server.
* The default team name can be the name of the color assigned to the team by the client.

```
{
  "playerId": Number | String,     // optional
  "name": String,                  // optional
  "bot": Boolean,                  // optional; default: false
  "set": [                         // Entries: 1+
    {
      "type": UnitType,
      "assignment": TileID,
    }
  ]
}
```
