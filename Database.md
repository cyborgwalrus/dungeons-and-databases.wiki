# Database 

## Overview
This section is a summary of relational database structure for the game application. The database consists of following entities: User, Character, Inventory, Item, ItemType, EnemyType and Encounter. 

The relationships between tables were defined using primary and foreign keys ensuring data consistency and clear connections between entities. The structure was designed to be simple and flexible supporting item management and combat encounters

The database was populated with example data such as character items and enemy encounters to demonstrate that the system works correctly in practice.

<img width="1128" height="636" alt="image" src="https://github.com/user-attachments/assets/e2d7d4e2-993c-43fb-886f-b8ed11778b8d" />

### User
The User table represents a player account. Each user has a unique username and password and can own multiple characters.

### Character
The Character table represents a playable character. Each character belongs to a user and contains basic attributes such as level, health, and damage.

### Inventory
The Inventory table stores the items owned by a character. Each character has exactly one inventory.

### ItemType
The ItemType table defines item templates, such as weapons or armor, including their stats like bonus health and bonus attack. These can be later used in slot restrictions or adding to character stats.

### EnemyType
This table consists the stats of the enemy like health, damage and descriptions. 

### Encounter
The Encounter table consists different kind of enemys like skeletons, goblins and even dragons. 



# Database design and implementation

## Database design

### User
The User table represents a player account. Each user has a unique username and password and can own multiple characters.

### Character
The Character table represents a playable character. Each character belongs to a user and contains basic attributes such as level, health, and damage.

### Inventory
The Inventory table stores the items owned by a character. Each character has exactly one inventory.

### ItemType
The ItemType table defines item templates, such as weapons or armor, including their stats like bonus health and bonus attack. These can be later used in slot restrictions or adding to character stats.

### EnemyType
This table consists the stats of the enemy like health, damage and descriptions. 

### Encounter
The Encounter table consists different kind of enemys like skeletons, goblins and even dragons. 

---

User | Type | Description | Relations
-- | -- | -- | --
id | int | User ID | PK
username | string | Username | unique
password | string | Password |  


Character | Type | Description | Relations
-- | -- | -- | --
id | int | Character ID | User_id
user_id | int | Owner user | character_id
name | string | Name |  
level | int | Level |  
hp | int | Health |  
damage | int | Damage |  

Inventory | Type | Description | Relations
-- | -- | -- | --
id | int | Inventory ID | PK
character_id | int | Owner character | inventory_id


ItemType | Type | Description | Relations
-- | -- | -- | --
id | int | Item type ID | Item_type_id
level | int | Item level | 
name | string | Item name |  
description | string | Description |  
bonus_health | int | HP bonus |  
bonus_attack | int | Attack bonus |  

Item | Type | Description | Relations
-- | -- | -- | --
id | int | Item ID |
item_type_id | int | Item type |  ItemType.id
inventory_id | int | Inventory owner | Inventory.id
quantity | int | Amount |  
is_equipped | boolean | Equipped state |  
is_loot | boolean | Loot state |  


Encounter | Type | Description | Relations
-- | -- | -- | --
id | int | Encounter ID |
character_id | int | Player character | Character.id
enemy_type_id | int | Enemy type | EnemyType.id
enemy_hp | int | Current HP |  
enemy_damage | int | Current damage |  


EnemyType | Type | Description | Relations
-- | -- | -- | --
id | int | Enemy type ID | Encounter.enemy_type_id
name | string | Name |  
description | string | Description |  
base_hp | int | Base HP |  
base_damage | int | Base damage |  

---

<img width="1128" height="636" alt="image" src="https://github.com/user-attachments/assets/e2d7d4e2-993c-43fb-886f-b8ed11778b8d" />


## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 