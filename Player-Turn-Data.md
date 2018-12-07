The purpose of this document is to define the form and use of player turn data to make sure it covers all use cases and can be efficiently exchanged between clients and servers.

## Definition
The player turn data consists of 2 high-level data points:
1. Board state
2. Player actions
3. The identifier of the player playing the turn.

Board state is intended to include all the necessary data to populate a board with all the units at the start of a specific turn in a specific game.  It consists of a list of units and their coordinates, direction, team, type, and status.  Unit status includes modifiers to power, health, armor, or blocking or active status effects such as focusing, paralysis, and poison.

Player actions are intended to include all the necessary data to transition the board state at the start of a turn to the board state at the end of the turn, which is the same as the board state at the beginning of the next turn, if any.  The transition is accomplished by acting out the player's actions and playing the results.  Player actions include moving or attacking with a unit or changing its direction.  Attack actions include all unit health and status changes that result.  The final action in a turn is ending it, which results in adjusting one or more unit's recovery.

Note: Since player actions contain sufficient information to transition the board state from one turn to the next, storing board state for subsequent turns is redundant.  But, it is necessary so that a game can be easily resumed or replayed at any arbitrary point.

## Usage
Player turn data is used in the following contexts:

* The beginning of the first player's turn.  It consists of the initial board state and no player actions.
* When a player takes an action, the action is submitted to the server, if any.  The action is then pushed to all players and acted out.  Note, it is possible for actions to be retracted, but not for actions that lead up to and include an attack.  Retracted actions are not persistently stored.
* When a player ends a turn, this action is submitted to the server and stored as the final action of the turn with adjustments to unit recovery counts.  The next turn data is then initialized with the new board state and no actions and pushed to all players.
* In the future, it will be possible to play games where all participants do not have to be online at the same time.  This means it will be necessary to load a game that is already in-progress.  In this case, the player turn data for the most recent turn is loaded.  If any actions were made, then they are acted out.
* In the future, it will be possible to replay previous turns.  All turns in a game will be persistently stored and may be replayed for both active and completed games by the game's participants or any other person that has permission.  Playback may begin with any turn and will consist of loading the board state and acting out the actions taken in that turn.  If playback is continuous, then the board state of subsequent turns may be ignored since the player actions contain all the information required to transition board state to subsequent turns.

## Format
The data is represented in JSON format.  

The current player is indicated by the "player" team index.  The list of teams and the details about each including the team name and color can be found in the [[Game Data]].

The board state is contained within a 2-dimensional "units" array.  It is a list of units organized by team.  Every team must be represented even if it has zero units.  The order of teams is governed by the list of teams in the [[Game Data]].

Player actions are contained in the "actions" array.  Actions are classified by "type".  Both moving and attacking are performed upon a "tile".  If more than one tile was affected by an attack, the "tile" should be the tile that the user selected, but the "results" is expected to contain one result per unit affected by the asset.  After the attack has been acted out, the game will show the effect of the attack on each unit in the order that the results appear in "results".

## Example: First Turn
This example includes 2 teams using default formation.  No actions have been made yet.

```
{
  "player": 0,
  "units": [
    [
      {
        "type": "Cleric",
        "tile": [5, 0],
        "direction": "S"
      },
      {
        "type": "DarkMagicWitch",
        "tile": [2, 1],
        "direction": "S"
      },
      {
        "type": "Pyromancer",
        "tile": [3, 1],
        "direction": "S"
      },
      {
        "type": "Pyromancer",
        "tile": [7, 1],
        "direction": "S"
      },
      {
        "type": "Enchantress",
        "tile": [8, 1],
        "direction": "S"
      },
      {
        "type": "Assassin",
        "tile": [1, 2],
        "direction": "S"
      },
      {
        "type": "Knight",
        "tile": [4, 2],
        "direction": "S"
      },
      {
        "type": "Knight",
        "tile": [5, 2],
        "direction": "S"
      },
      {
        "type": "Knight",
        "tile": [6, 2],
        "direction": "S"
      },
      {
        "type": "Scout",
        "tile": [9, 2],
        "direction": "S"
      },
    ],
    [
      {
        "type": "Scout",
        "tile": [1, 8],
        "direction": "N"
      },
      {
        "type": "Knight",
        "tile": [4, 8],
        "direction": "N"
      },
      {
        "type": "Knight",
        "tile": [5, 8],
        "direction": "N"
      },
      {
        "type": "Knight",
        "tile": [6, 8],
        "direction": "N"
      },
      {
        "type": "Assassin",
        "tile": [9, 8],
        "direction": "N"
      },
      {
        "type": "Enchantress",
        "tile": [2, 9],
        "direction": "N"
      },
      {
        "type": "Pyromancer",
        "tile": [3, 9],
        "direction": "N"
      },
      {
        "type": "Pyromancer",
        "tile": [7, 9],
        "direction": "N"
      },
      {
        "type": "DarkMagicWitch",
        "tile": [8, 9],
        "direction": "N"
      },
      {
        "type": "Cleric",
        "tile": [5, 10],
        "direction": "N"
      },
    ]
  ],
  "actions": [
  ]
}
```
## Example: Complete Turn
Using the first example as a base, illustrate the scout moving up and attacking witch.  The "turn" action was implied when the turn was ended while facing the direction of the witch, but it is explicitly stored.

```
{
  "player": 0,
  "units": [...],
  "actions": [
    {
      "type": "move",
      "unit": [9, 2],
      "tile": [8, 3],
    },
    {
      "type": "attack",
      "unit": [8, 3],
      "tile": [8, 9],
      "results": [
        {
          "unit": [8, 9],
          "mHealth": -18,
        }
      ],
    },
    {
      "type": "turn",
      "unit": [8, 3],
      "direction": "S",
    },
    {
      "type": "end",
      "results": [
        {
          "unit": [8, 3],
          "mRecovery": 2,
        }
      ]
    }
  ]
}
```
## Example: Paralysis
Using the first example as a base, the enchantress attacks without moving.  Again, the player does not explicitly turn the enchantress, but it is explicitly stored.

```
{
  "player": 0,
  "units": [...],
  "actions": [
    {
      "type": "attack",
      "unit": [8, 1],
      "tile": [8, 2],
      "results": [
        {
          "unit": [8, 1],
          "focusing": [[7, 1], [6, 2], [9, 2]],
        },
        {
          "unit": [7, 1],
          "paralyzed": [[8, 1]],
        },
        {
          "unit": [6, 2],
          "paralyzed": [[8, 1]],
        },
        {
          "unit": [9, 2],
          "paralyzed": [[8, 1]],
        }
      ],
    },
    {
      "type": "turn",
      "unit": [8, 1],
      "direction": "S",
    },
    {
      "type": "end",
      "results": [
        {
          "unit": [8, 1],
          "mRecovery": 2,
        }
      ]
    }
  ]
}
```

## Example: Counter (Chaos Seed)
The non-playable Chaos Seed unit is unique in that it has the ability to counter-attack when attacked.  There must be sufficient data to both replay the attack and counter-attack as well as show the results of both.  This is what it looks like when the green team attacks a green egg and it blocks, which results in a "counter-attack" that involves healing the attacker's teammate (in this case, fully healing it).

```
{
  "player": 3,
  "units": [
    [...],
    [...],
    [...],
    [
      {
        "type": "Knight",
        "tile": [5, 1],
        "direction": "S",
        "mHealth": -17,
      },
      {
        "type": "Knight",
        "tile": [5, 4],
        "direction": "S",
      }
    ]
  ],
  "actions": [
    {
      "type": "attack",
      "unit": [5, 4],
      "tile": [5, 5],
      "blocked": true,
      "countered": {
        "unit": [5, 5],
        "tile": [5, 1],
        "mHealth": 0,
      },
      "results": [
        {
          "unit": [8, 1],
          "focusing": [[7, 1], [6, 2], [9, 2]],
        },
        {
          "unit": [7, 1],
          "paralyzed": [[8, 1]],
        },
        {
          "unit": [6, 2],
          "paralyzed": [[8, 1]],
        },
        {
          "unit": [9, 2],
          "paralyzed": [[8, 1]],
        }
      ],
    },
    {
      "type": "turn",
      "unit": [8, 1],
      "direction": "S",
    },
    {
      "type": "end",
      "results": [
        {
          "unit": [8, 1],
          "mRecovery": 2,
        }
      ]
    }
  ]
}
```
