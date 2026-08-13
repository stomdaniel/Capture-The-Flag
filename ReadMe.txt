Unreal version 5.7

AI was programmed using unreal blueprints.
AI controllers use events to create state machine.
States are:
Wander.
Chase enemy.
Capture Flag.
Rescue.
Return Home.

The game uses nav zones and query filters to control the movement of the AI.
A nav zone is placed on the center line of the map, stopping AI from crossing until they are given a specific query filter allowing them to attack.
When AI are attacking, they are given a new query filter forcing them to evade enemies while they try to complete their objective.

A AI manager is used to communicate map wide logic between AI such as choosing a single attacker from each team.

AI will return home when the player crosses the border line, ensuring their will only be one attacker at a time.

The player plays for the red team.

The player will spawn as a spectator and can look at red AI and use left mouse button to possess them.

The player must go to the green zones when holding a flag, or when tagged by an enemy.

The player must run into enemies while in red territory to tag them, the enemies (blue team) will try to evade.


Assets taken from:
https://quaternius.com/packs/modulardungeon.html
https://freepbr.com/