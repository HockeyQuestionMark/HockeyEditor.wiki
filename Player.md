# Player

## Properties

|Property	|Returns|Description                                       	|Read Only?	|
|-----------|-------|---------------------------------------------------|-----------|
|InServer	|Boolean|Is the player in the server?                      	|Yes		|
|ID      	|Integer|The player's ID, used in the transformation struct	|Yes		|
|Team		|HQMTeam|The team that the player is on						|No			|
|Name  	  	|String |The player's name                                 	|Yes		|
|Role		|HQMRole|The role that the player is occupying				|No			|
|LockoutTime|Integer|The amount of time in hundredths of a second that before the player can change team again|Yes|
|Assists 	|Integer|The number of assists the player has got          	|
