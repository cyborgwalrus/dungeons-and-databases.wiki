# Database 

## Overview
This section is a summary of relational database structure for the game application. The database consists of following entities: User, Character, Inventory, Item, ItemType, EnemyType and Encounter. 

The relationships between tables were defined using primary and foreign keys ensuring data consistency and clear connections between entities. The structure was designed to be simple and flexible supporting item management and combat encounters

The database was populated with example data such as character items and enemy encounters to demonstrate that the system works correctly in practice.

<img width="1128" height="636" alt="image" src="https://github.com/user-attachments/assets/e2d7d4e2-993c-43fb-886f-b8ed11778b8d" />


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

# Use of AI

---
ChatGPT 5.3 was used to help with dbdiagram code and database table 

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Prototype | Hla | 4h |
| Prototype | Matias | 4h |
| Database documentation | Hla | 4h | 