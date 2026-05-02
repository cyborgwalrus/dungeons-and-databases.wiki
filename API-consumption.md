# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description

### Overview

The client application is a HTML/JavaScript web application that consumes the RESTful API to provide a graphical user interface for the game. The client has screens for login, character selection, home and combat, with the corresponding functionalities for each screen. The client is designed avoid page reloads within a screen, instead using JavaScript to update the UI and make API calls to the backend.

The client is built using static files served by an Nginx proxy inside the frontend Docker container.

The backend supports hypermedia links in the API responses, but the functionality was added late in development and the client was not updated to use it. Instead, the client relies on hardcoded API endpoints and screen state transitions, which is reflected in the hypermedia state diagram above. 

The client was designed iteratively during development using GPT-5.4 mini agents, with the UI evolving with changing gameplay requirements and API changes.

---

### Functional requirements

#### Registration, login and authentication in the login screen

Provided by `POST /api/login/[signup,signin,signout]` resources, with additional `GET /api/login/me/` for getting the currently authenticated user and selected character. `POST /api/login/signin/` returns a JWT token that must be included in the `Authorization` header.

#### Character management in the character select screen

Getting a list of an user's characters, creating a new character and deleting an existing character are provided by `[GET,POST,DELETE] /api/users/<user:user>/characters` resource. (Deleting a character has no UI at the moment).

#### Inventory and equipment management in the home screen

Getting and deleting the inventory  of a character is provided by `[GET, DELETE] /api/characters/<character:character>/inventory`. In the UI, individual items can be deleted by dragging and dropping them into the sell area (triggering a `DELETE /api/items/<item:item>`), and the whole inventory by the "Sell all" button.

Getting the equipment of a character is provided by `GET /api/characters/<character:character>/equipment`.

Equipping and unequipping an item is provided by `[POST, DELETE] /api/characters/<character:character>/equipment/<item:item>`. In the UI, items can be equipped and unequipped by double-clicking or dragging and dropping them between the inventory and equipment areas.

#### Combat in the combat screen

Creating a new combat for the active user is provided by `POST /api/combats`. In the UI, combat is started by clicking the "Enter Dungeon" button in the home screen.

Getting the state of the current combat is provided by `GET /api/characters/<character:character>/combat`. Combat actions during a combat are provided by `GET /api/combats/<combat:combat>/[attack,run]` and between combats by `GET /api/combats/<combat:combat>/[next_combat,go_home]`. In the UI, combat actions are performed by clicking the corresponding buttons in the combat screen, with the available actions depending on the combat state.

## Client design

### GUI layout

The frontend GUI was not sketched before the implementation, instead it was designed iteratively during the implementation, evolving with changing gameplay requirements. The final screens of the client are shown in the screenshots below.

#### Login screen

![alt text](docs/login-screen.png)

#### Character selection screen

![alt text](docs/character-select-screen.png)

#### Home screen

![alt text](docs/home-screen.png)

#### Combat screen

![alt text](docs/combat-screen.png)

---

### Screen workflow

![alt text](docs/hypermedia-state.png)

UI state transitions are included in the hypermedia state diagram above.

---

## Auxiliary Service

Auxiliary service was not implemented for this project.

---

## Use of AI

Due to our team's limited experience with frontend development, GPT-5.4 mini agents were used to build client by building on the existing client prototype.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|wiki|Matias|2h| 
|implementation|Matias |20h| 
|implementation|Hla|20h|