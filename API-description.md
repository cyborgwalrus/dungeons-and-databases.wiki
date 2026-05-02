# RESTful API description

## Overview

The Dungeons and Databases API allows compatible game clients to play a simple dungeon-crawling role-playing game. The player uses their character enter a dungeon and fight monsters to grow stronger with every foe defeated, or be forced to return empty-handed if their health drops to zero.  

When they player's backpack is overflowing with powerful items, or their health has dropped dangerously low, they can attempt to run away. If the dice roll succeeds, they can keep their hard-earned loot and return to the home screen. If roll fails, they will take damage from the monster and have to roll again.

Back at the home screen, the player can press the `reforge all` button to combine items together to craft stronger +1 versions. Pressing the `Equip best items` button equips the best item from the inventory. With the new powerful items, the player can return into the dungeon, delving deeper to obtain even more powerful loot.

### Character

Each player has a single character that is stored in the client or imported from the backend database.

Characters gain experience and obtain loot by fighting enemies in the dungeon. Experience is used to level up, which increases the character's base stats. The looted items can be equipped on the character to add bonus stats or combined with other similar items to creates stronger versions. If the player escapes the dungeon safely, the looted items are stored in their character's inventory.

### Inventory

Inventory is used equip items to increase the player character's stats, store unequipped items and forge them together into stronger versions.

### Item

Players can increase their character's stats by equipping items. Each items has stats that will be applied to the character once the item is equipped into the right equipment slot (for example, weapons give damage and can only be equipped in the weapon slot).

### Forge

The player can use the forge to make their equipment stronger by combining three copies of an item into a stronger +1 version. To streamline gameplay, the forging is done automatically to the player's whole inventory.

### Dungeon

When the player enter the dungeon, they are locked into the run until they manage to escape safely or are defeated. While in the dungeon, the player is constantly attacked by monsters, and have to fight them one-by-one. They player can choose between rolling a die to to run away, or attack the monster. If they player attacks or fails to run away, the monster attacks them. If the players health drops to zero, they are defeated and lose all the loot they have obtained. If the monster is defeated, the player obtains loot and have a chance to level up, increasing their base stats.

### Encounter

Each dungeon is a series of back-to-back encounters. At the beginning of an encounter, a random monster is selected for the player to fight. If the player defeats the monster, the encounter ends. At the end of an encounter, the player character has a chance to level up, and obtains random loot. The player can then run away with their loot or start a new encounter.

### Monster

Monsters of different types live in the dungeon. Each monster type has unique base stats.

---

## Main concepts and relations

![entity diagram](docs/entity-diagram.png)

- Each player has a password and multiple named characters in the database. The player uses the password and character name to login to the character's home screen. Logging in to a character creates a JWT token which will be used to authenticate API endpoints.
- Each character has level, stats and an inventory.
- The inventory stores items obtained from dungeon. One item of each type can be equipped to apply their stats to the player character.
- The player can use the forge to make their items stronger. If the player chooses to reforge their items, the game loops over their equipped and unequipped items, replacing every three copies of an item into a stronger +1 version with twice the stats.
- Trash bin can be used to delete items from the inventory.
- Entering a dungeon forces the player into an encounter, where they have to fight monsters.
- For each encounter, a random monster type is picked and the monster's base stats are scaled to match the player's stats.

---

## API consumers

### Game client

Used to play the game. The player logs into a character's home screen using their password and the character's name. If the login is successful, a JWT token is created and the character is retrieved from the API. The character is stored in the client as a JSON object for displaying it's stats and inventory in the UI, while the authorative master copy is stored in the database. The client interacts with the API by calling API endpoints which modify database character and return an updated version to update the UI.

### Admin client

Admin panel for modifying entities in the backend database. Authenticated admins have access to endpoints forbidden to game clients that could be used for cheating or undermining game integrity. The admin can view metrics about the characters stored in the database; and  create, modify or delete characters, items and monsters.

## Related work

### <https://github.com/esack7/RESTful-API-Game>

Restful API for a text-based game where the player uses POSTMAN API client to login, create a game and move between rooms in a maze. The maze has a monster that will kill the player if the player steps into the same room with it. The player can move to run away from the monster, or kill it by throwing a fireball into the room. Moving and throwing fireballs is done by picking an adjacent room east, west, north or south of the current room.

### REST API

#### /api/signup/

- *POST* JSON object with username, password and email to login
  - Unauthenticated
  - Responds with API token for authenticating rest of the endpoints

#### /api/signin/

- *GET* new API token
  - HTTP basic authentication using username and password

#### /api/game/

- *POST* JSON object with mapName to create a new game
  - Responds with gameID and first line of game text

#### /api/game/<gameID>/move/<direction>

- *PUT* move character in game `gameID` to the next room in `direction`
  - Responds with updated game text

#### /api/game/<gameID>/attack/<direction>

- *PUT* throw fireball in game `gameID` into the adjacent room in `direction`

### Client

The game doesn't have a separate client. One way to play the game is to use API clients such as POSTMAN to send HTTP requests by hand. The player signs up and uses the received API token in HTTP request headers to authenticate. The game is played by manually writing JSON objects and sending them to the right API endpoint. The API responds with updated game text that is changes depending on distance from the monster and move directions available in the room.

---

## Use of AI

GPT-5 mini agents were used to create gameplay prototype of the game composed of a HTML+JS frontend and a Python Flask backend API. The prototype was used iterate on gameplay concepts will serve as a basis for the API design and implementation.

---

## Resources allocation

|**Task**|**Student**|**Estimated time**|
|:------:|:----------:|:----------------:|
|Prototype|Matias|5h|
|Prototype|Laki|5h|
|API description|Matias|2h|
|wiki|Matias|2h| 
