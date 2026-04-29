# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

### Authentication

* `POST /api/login/signup` - create a user account.
* `POST /api/login/signin` - authenticate a user.
* `POST /api/login/signout` - clear the client token.
* `GET /api/login/me` - return the current authenticated user.

Authenticated requests must send `Authorization: Bearer <token>`. The `/login/me` response also includes the currently selected character.

### Users

* `GET /api/users/<user:user>` - fetch one user.
* `PUT /api/users/<user:user>` - update a user.
* `DELETE /api/users/<user:user>` - delete a user.

#### Characters list

* `GET /api/users/<user:user>/characters` - list characters for the specified user.
* `POST /api/users/<user:user>/characters` - create a new character for the specified user.

### Characters

#### Character

* `GET /api/characters/<character:character>` - fetch one character.
* `PUT /api/characters/<character:character>` - update a character's stats.
* `DELETE /api/characters/<character:character>` - delete a character.
* `POST /api/characters/<character:character>/select` - issue a token scoped to the selected character.

#### Equipment Slots

* `GET /api/characters/<character:character>/equipment` - list equipped items for a character.
* `POST /api/characters/<character:character>/equipment/<item:item>` - equip an item into a character equipment slot from the user's shared inventory.
* `DELETE /api/characters/<character:character>/equipment/<item:item>` - unequip an item from a character equipment slot and return it to the user's shared inventory.
* Equipment slot types: `weapon`, `shield`, `armor`, `helmet`, `ring`, and `necklace`. Items have a `slot_type` that determines which slot they can be equipped into.

### Inventory

* `GET /api/users/<user:user>/inventory` - list the shared inventory items for a user.
* `DELETE /api/users/<user:user>/inventory` - clear the shared inventory while preserving equipped items.

### Items

* `POST /api/items` - create one or more new items for the active character.
* `GET /api/items/<item:item>` - fetch one item.
* `DELETE /api/items/<item:item>` - remove an item.

### Combat

* `POST /api/combats` - start a new dungeon combat for the active character.
* `GET /api/combats/<combat:combat>` - fetch the current combat state.
* `GET /api/combats/<combat:combat>/attack` - attack the active combat.
* `GET /api/combats/<combat:combat>/next_combat` - move deeper after defeating the current enemy.
* `GET /api/combats/<combat:combat>/run` - attempt to flee the active combat.
* `GET /api/combats/<combat:combat>/go_home` - leave the dungeon after defeating the current enemy.

## Admin Tools

* `/admin/dashboard` - Flask Monitoring Dashboard. Flask plugin that provides performance metrics and monitoring for the API.
* `/admin/adminer` - Adminer dashboard for database management. Pre-built Docker container routed to the frontend using frontend container's Nginx proxy.

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing


The API has pytest unit tests for API endpoints and helper code, achieving 97% code coverage. The tests were generated using VScode Copilot running GPT-5.4 mini agents, which were prompted to generate tests for existing code. After the initial tests were created, the agents kept them up to date as more features were added and existing code was refactored.

The project repository has a github action that triggers for every commit pushed to the main branch, running the backend tests and publishing the code coverage metrics to Github Pages, available at <https://cyborgwalrus.github.io/dungeons-and-databases/index.html>

---

## REST conformance

### Addressability

All of the gameplay resources in the API are addressable using resource ids. For example, users can be accessed via `/api/users/<user:user>`, characters via `/api/characters/<character:character>`, and items via `/api/items/<item:item>`.

The API nests resources based on their relationships, and makes a distinction between collections and individual resources. For example, `/api/users` is a collection of users, `/api/users/<user:user>/characters` is a collection of characters belonging to a specific user, and `/api/characters/<character:character>/equipment/<item:item>` is an item equipped on a specific character.

### Uniform interface

The API adheres to the standard HTTP methods for a uniform interface:

- `GET` is used to retrieve resources and collections, for example `GET /api/characters/<character:character>` to fetch a character, or `GET /api/users/<user:user>/characters` to list a user's characters.
- `POST` is used to create new resources inside collections or trigger actions, for example `POST /api/users/<user:user>/characters` to create a new character for a user, or `POST /api/characters/<character:character>/select` to select a character for the current session.
- `PUT` is used to update existing resources, for example `PUT /api/characters/<character:character>` to update a character's stats.
- `DELETE` is used to remove resources, for example `DELETE /api/items/<item:item>` to delete an item, or `DELETE /api/characters/<character:character>/equipment/<item:item>` to unequip an item from a character.

### Statelessness

Despite being a stateful game, the API is designed to be stateless. Each request contains all the information needed to process it, and the server does not rely on any stored session state. Gameplay actions are triggered via GET and POST requests. The server updates the game state stored in the database and returns the new state in the response. For example, attacking in combat is done via `GET /api/combats/<combat:combat>/attack`, which processes the attack, updates the Combat resource in the database and returns the updated combat state.

Authentication is handled via bearer tokens, which required in the `Authorization` header of each request. This moves the authentication state from the server to the client, allowing the server to remain stateless.

### Connectedness

![alt text](docs/hypermedia-state.png)

The API supports hypermedia for transitions between resources and game states. Every resource representation includes links to related resources and available actions.

![item links](image-1.png)

For example, retrieving a characters equipment with `GET /api/characters/<character:character>/equipment` returns a list item resources as JSON objects, one for each equipped item. Each item has a `_links` field that includes URLs and methods for every related resource and action, such as the item's own resource URL `/api/items/<item:item>` and the URL and method to unequip the item `DELETE /api/characters/<character:character>/equipment/<item:item>`.

Allowed state transitions are controlled by a state machine, stored in in a database field under each character resource. For example, when a character enters the dungeon, their state is changed from `HOME` to `DUNGEON_COMBAT`,  disabling item related actions and enabling combat actions.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

All of The API endpoint use Flask's URL converters defined in `backend/utils/url_converters.py` to convert resource ids in the URL into their corresponding database objects. For example, the `<user:user>` converter is used in user endpoints to convert the user id in the URL into a User object, which is passed as an argument to the methods in the UserResource class, a Flask-RESTful Resource that implements the user endpoints. This abstracts repetitive database lookup logic into one module, making the endpoint implementations cleaner and shorter.

The converters also handle error cases, such as returning an 404 error when the requested resource does not exist, or a 403 error when the user does not have permission to access it.

---

### Schema Validation

The API uses SQLModels to define and validate JSON schemas, defined in `backend/db/schemas.py`. SQLModel combines SQLAlchemy's database models with Pydantic's data validation, allowing the same model type to be used for validating JSON objects, defining database models and serializing them into JSON-compatible dictionaries.

```python
class CharacterResponse(ModelSchema):
    """Serialized character profile returned by the API."""

    id: int
    user_id: int
    name: str
    level: int
    experience: int
    experience_to_next_level: int
    max_health: int
    health: int
    damage: int
    state: CharacterState
    bonus_health: int
    bonus_damage: int
    links: dict[str, dict[str, list[str] | str]] | None = Field(default=None, alias='_links')
```

Every field in the JSON schema is defined as a python class attribute, restricting it to a specific type and other constraints defined using SQLModel's Field function. Once the model has been defined, it can be used to validate JSON data using SQLModel's built-in method `CharacterResponse.model_validate(data)`, which validates the JSON data and returns it as a CharacterResponse object. If the input JSON does not match the schema, the method throws a ValidationError detailing every field that failed validation what constraint was violated.

the SQLModel class is also used to define the database models in `backend/db/models.py` and serialize them into JSON using the built-in method `.model_dump()`, which returns the model data as a dictionary that is automatically serialized into JSON by the Flask-RESTful Resource methods.

---

### Caching

The API uses Flask-Caching's `@cache.memoize()` decorators over cache helper functions defined in `backend/utils/api_response_cache.py`. This allows the caching to implemented at the serialization level without tying it to individual endpoints,  improving performance by avoiding repeated database lookups and JSON serialization.

For example GET Character endpoint replaces a direct database lookup with `get_cached_character_data(character.id)`, which looks up the user data from the database and returns it as a dictionary using the `CharacterResponse` schema. The endpoint can then return the dictionary directly and the `@cache.memoize()` decorator will cache the returned dictionary for subsequent requests with the same character id.

The `memoize()` decorator caches the requests using the request path as the cache key, allowing the cache to be invalidated for individual resources without affecting the entire cache. The cache invalidation happens in the resource modification API endpoints. For example, When a new item is added into user 123's inventory, the cache for `GET /api/users/123/inventory` is cleared without affecting the cache for the inventory lists of other users.

Because the backend is deployed using Gunicorn workers, the cache is stored in a Redis Docker container which allows the cache to be shared across all workers.

the following resources are cached:

- User data
- Character data
- Character equipment
- User Inventory list

---

### Authentication

The API uses bearer token authentication. The user can create an account with `POST /api/login/signup` and authenticate with `POST /api/login/signin`, which returns an encrypted token. The token must be included in the `Authorization` header of every subsequent request to access protected resources. The token stores the user id and the currently selected character id, used by the URL converters to determine the user and character for each request. The id's are also used for resource access control by the URL converters, which return a 403 error if the user tries to access a resource that does not belong to the user or character in the token.

---

### New database schema

During the implementation of the API, the database schema underwent changes from the initial design to better serve new API, the biggest being removing Encounters and replacing them with Combats. Combats hold the entire combat state and every field that is modified during and between combats, allowing other resources to be cached without having to invalidate the cache after every combat action.

![alt text](docs/database-schema-final.png)

---

# Use of AI

Due to time constraints and our third team member quitting their studies halfway through the course, The API was implemented using VSCode Copilot running GPT-5.4 mini agents (free for students within a generous monthly request allowance, the whole project taking only 80% of a single user's monthly quota). The agents were used to rapidly iterate on gameplay features and API design, allowing for complex architecture level changes to be implemented in a reasonable timeframe while keeping documentation and tests up to date. The agents were prompted to generate code one feature at a time, which was then reviewed and edited by hand. The new features were tested manually and the test results were used to inform the next iteration cycle.

To compensate for use of AI agents, we set high goals for our project, trying to iterate the API, frontend, gameplay and code quality as high as we could achieve. 

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| API design | Matias | 10 hours |
|API implementation|Matias|40 hours| 
|API implementation|Hla|20 hours| 
|Testing|Matias|10 hours| 
|Testing|Hla|30 hours| 
