This page will go into detail on the data model for a game that is handled by the Chupacabra service.

## Game Basics

Chupacabra envisions a game as essentially a state machine. A game is defined by the current game state and a set of allowed transitions from the current state to the next. This is a fairly generic model of a game that can represent a pretty wide variety of games. In particular, classes of games such as board games and card games will generally be representable with this structure.

## The Game State

A game's full state requires a number of different types of information. These include:

### Game Status

The game status gives an overall picture of what is going on. This can be as simple as just a label of "ongoing" or "finished." The game state also includes player scores, which may be changing throughout the game as it is played.

### Current Game Mode

Many games have different modes in which different sets of moves are allowed to be made. For example, even in a game like chess, you can imagine multiple modes. At most times, the current player can move a piece. However, when a pawn reaches the far side of the board, the game then enters a special mode where the player is asked to replace the pawn with another piece type.

In another example, consider poker. There is the basic "play" mode and a "bet" mode that precedes play.

### Game Board(s)

The most important piece of the game state is the game board (or if relevant, boards). This is an abstraction of a board that extends the definition to a generic "field of play" and not just a physical board that you would see from a typical board game. A player's hand of cards is also a "board" here, as is a pile of cards, a pile of pieces to pick up, a set of dice to roll, etc. Because of the amount of customization, the frontend for each game is potentially going to be required to be unique.

A game board has some metadata (such as name and type) that would help out building a frontend, and then a list of pieces. Game pieces are another abstraction that covers things such as cards, pieces on a board game, dice, etc. Game pieces should have unique ids and also names and may also be attached to a particular player. Finally, they also have positions. A position is simply a set of coordinates, where a coordinate has a name and a value. So, for example, a piece on the lower-left corner a 2-dimensional board might have coordinates that look like (in JSON format):

```
{
  "name": "position",
  "values": [
    {"name": "x", "value": 0},
    {"name": "y", "value": 1}
  ]
}
```

This abstraction looks quite wordy but it is very flexible. Think of how difficult it might be to implement something like Ticket to Ride if you only passed tuples of Euclidean coordinates.

Internally, the system must save the full game state, but the abstractions here also allow the server to only expose a portion of the state to each user. Anonymous game pieces (i.e. hidden cards) can be passed and whole game boards (such as an opponents hand) can be hidden. All of this should be done on the server side so that an enterprising user can't just write their own client to see the hidden information.

### Timeouts

Since the game is potentially being played by multiple people at different locations and the state is held on centralized servers, we don't want games to last forever. The API allows for timeouts to be set on both the current move and on the overall game length. Once either of these runs out, the game is over. It will be up to the game implementation to determine what the result of a timeout is (tie, current player loses, etc).

## Game Moves

A move represents a transition from one state to another.

## Limitations

While this model can work for a wide variety of games, there are always going to be some that it either cannot represent or can but might have trouble in practice.

This model is generally geared toward turn-based games. At present, the endpoints require passing the full visible game state to the user with every call. This potentially includes quite a lot of information, so a real-time game may have trouble keeping up when new data is constantly being requested. Additionally, many real-time games allow a number of users to simultaneously (or at least what appears to users to be simultaneously) make actions. This may turn out to be very tricky in practice. The implementation of Tic Tac Toe provided uses Redis to hold game state but would definitely have trouble with simultaneous actions. In order to make sure that the state always remains valid, a move needs to lock the state to prevent any other moves from preempting it. In that design, the game is always effectively turn-based even if it may not appear so to users.

One way to mitigate this would be to change the abstraction to show changes in game state given the previous state that the user knew about. This complicates the logic significantly (history would need to be available in some form) but would reduce the size of the payload significantly. For open-ended games, figuring out how to save the history would require a lot of care. In this project, I'm sacrificing having nice compact data types in order to have better flexibility.