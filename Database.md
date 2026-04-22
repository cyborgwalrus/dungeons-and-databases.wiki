# Database

## Overview

The game backend's database consists of following entities: User, UserInventory, Character, Item, CharacterEquipment, Encounter and Combat.

The relationships between tables were defined using foreign keys in the database schema, and are extended with SQLAlchemy relationships to populate related objects in JSON responses.

## Schema Details

### User

The User table represents a player account. Each user has a unique username and password used for authentication. Each user can own multiple characters and one shared inventory.

User | Type | Description | Relations
-- | -- | -- | --
id | int | User ID | PK
username | string | Username | unique
password | string | Password | -

### UserInventory

Each user owns exactly one inventory. This inventory stores unequipped items that can be shared across all of the user's characters.

UserInventory | Type | Description | Relations
-- | -- | -- | --
id | int | Inventory ID | PK
user_id | int | Owning user | FK User.id (unique)
items | relationship | Items in this inventory | Item.inventory_id -> UserInventory.id

### Character

The Character table represents a playable character. Each character belongs to a user and contains basic attributes such as level, health, damage and experience.

Character | Type | Description | Relations
-- | -- | -- | --
id | int | Character ID | PK
user_id | int | Owning User's id | FK User.id
name | string | Character name | -
level | int | Level | -
experience | int | Experience | -
health | int | Health | -
damage | int | Damage | -

### Item

Each Item row represents an actual item instance owned by a player. Items are created from templates and include an item level that scales the base health and damage from the template. When a character is defeated during a dungeon run, all items marked with is_loot are deleted.

Item | Type | Description | Relations
-- | -- | -- | --
id | int | Item ID | PK
name | string | Item name | -
level | int | Item level | -
health | int | Health bonus | -
damage | int | Damage bonus | -
item_type_id | string | Template slug | -
inventory_id | int | Owning user's inventory | FK UserInventory.id
is_loot | boolean | Loot state | -

### CharacterEquipment

CharacterEquipment links an item to a character's equipment slot. Each character can equip one item per slot.

CharacterEquipment | Type | Description | Relations
-- | -- | -- | --
id | int | Equipment row ID | PK
character_id | int | Equipped character | FK Character.id
item_id | int | Equipped item | FK Item.id (unique)
slot | enum | Equipment slot | validated against the template data

### Encounter

An Encounter represents an active dungeon combat scenario. When a player enters the dungeon, an Encounter is created and linked to the character. An enemy template is randomly selected and its stats are scaled to the current enemy level.

Encounter | Type | Description | Relations
-- | -- | -- | --
id | int | Encounter ID | PK
character_id | int | Player character | FK Character.id (unique)
enemy_template_id | string | Enemy template slug | -
enemy_name | string | Enemy name | -
enemy_description | string | Enemy description | -
enemy_base_health | int | Base health | -
enemy_base_damage | int | Base damage | -
enemy_level | int | Enemy level | -

### Combat

Combat represents the mutable turn state for an encounter. A combat row is created together with the encounter and stores the character's live health plus the enemy's current health and attack values.

Combat | Type | Description | Relations
-- | -- | -- | --
id | int | Combat ID | PK
encounter_id | int | Parent encounter | FK Encounter.id (unique)
character_id | int | Player character | FK Character.id
character_health | int | Character health | -
enemy_current_health | int | Enemy health | -
enemy_max_health | int | Enemy max health | -
enemy_damage | int | Enemy damage | -

### EnemyType

The EnemyType table holds monster templates. Each EnemyType entry has an id, name, description, base_health and base_damage.

EnemyType | Type | Description | Relations
-- | -- | -- | --
id | int | Enemy type ID | PK
name | string | Name | -
description | string | Description | -
base_health | int | Base health | -
base_damage | int | Base damage | -

## Use of AI

ChatGPT 5.3 was used to help with dbdiagram.io code. Database table was based on the gameplay prototype from the previous section and additional ideas from Google Gemini fast.

## Resources Allocation

|**Task** | **Student**|**Estimated time**|
|:------:|:----------:|:----------------:|
| Prototype | Hla | 6h |
| Prototype | Matias | 10h |
| Database documentation | Hla | 6h |
| Database documentation | Matias | 4h |