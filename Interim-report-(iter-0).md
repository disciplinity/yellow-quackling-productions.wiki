***
## User stories:
1.  As a user, I want to see main menu with start/play and exit buttons 
2. As a user, I want to see a lobby screen where I can choose characters for the battle as well as button to find an opponent
3. As a user, in the battle screen I want to see my and opponent characters as well as UI bar on the bottom
4. As a user, on the UI bar I want to see stats and skills of the currently chosen character
5. As a user, I want my characters to interact with other characters on the screen (heal, damage) 

## Tasks
#### Veronika

1.1. Create buttons with graphical editors <br>
1.2. Create main menu class and set up the buttons <br>
1.3. Make the buttons functional<br>

#### Artur

2.1. Make several buttons to choose different character setups for the battle<br>
2.2. Send through the Network opponent's setup<br>
2.3. Create virtual rooms for each player pair<br>

#### Jaroslav

3.1. Draw my and opponent predefined setup on the battle screen<br>
3.2. Draw the UI bar <br>

4.1. Add click-listeners to the characters on the screen, displaying stats (for both) and skills (only for friendly characters) <br>

#### Artur, Jaroslav

5.1. Create proper request for server to process <br>
5.2. Send request to the server to interact with battle environment <br>
5.3. Process the request on the server side<br>
5.4. Create a response on the server<br>
5.5. Send the response to the appropriate players<br>
5.6. Make changes on the screen according to response on the client side<br>  

## Deadline
The tasks that we've chosen for this iteration have all been given value of 3 (on a scale from 1- 10) and must be done till Wednesday 7th of March 2018 

## Raport
- Veronika<br>
has spent time learning about libGDX UI utilities (scene2d.ui)<br>
has made a prototype of menu screen<br>

- Artur<br>
has spent time learning about libGDX framework and Kryonet network framework<br>
has started writing code that connects two players<br>

- Jaroslav<br>
has implemented the early version of battle screen using libGDX, as well as spawning characters on the screen<br>

## Overview
We have setup Git repository for our project, prototyped the menu screen and the battle screen,
and spent a lot of time refactoring the current codebase (and we will keep doing that, because new ideas of architecture keep arising).

At first we had problems setting up the project (configuring gradle).
The problem we had is that clicks on the screen were registering in the wrong place (partially fixed).
We are still learning stuff about git and sometimes run into unpleasant merge conflicts.