## Properties

| Property    | Returns                                                                    | Description                                                       | Read Only? |
|-------------|----------------------------------------------------------------------------|-------------------------------------------------------------------|------------|
| Players     | [Player](https://github.com/HockeyQuestionMark/HockeyEditor/wiki/Player)[] | An array of Player objects for every player in the server         | Yes        |
| EmptySlots  | [Player](https://github.com/HockeyQuestionMark/HockeyEditor/wiki/Player)[] | An array of empty Player slots in the server                      | Yes        |
| LocalPlayer | [Player](https://github.com/HockeyQuestionMark/HockeyEditor/wiki/Player)   | Refers to the player on your client (the player that you control) | Yes        |

## Methods

| Method            				| Returns                                                                  | Parameters                                        	| Description                       |
|-----------------------------------|--------------------------------------------------------------------------|----------------------------------------------------|-----------------------------------|
| GetPlayerFromName(string name)	| [Player](https://github.com/HockeyQuestionMark/HockeyEditor/wiki/Player) |string name: The name of the player to search for	| Attempts to find a player by name |