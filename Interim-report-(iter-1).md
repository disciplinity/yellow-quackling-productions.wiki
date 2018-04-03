database -> hibernate -> config file -> fetch user from database by account id
in-combat item system -> item slots -> items
game logic on the server side -> can send action requests in combat and receive responses from server



***
## User stories:
1. As a user, in combat, I want to see the items of currently chosen character.
2. As a user, when I hover over the item, I want to see its name and the stats that it gives.
3. As a user, I want to be able to register an accout that will be saved in a database.
4. As a user, I want my character and everything regarding it to be saved in a database.
5. As a user, I want to authorize and receive my personal user data from a database which I will use to play the game.
6. As a user, I want my characters to interact with other characters on the screen (heal, damage) 
7. As a user, I want to be a ballet dancer, but nobody cares, because nobody will read this user story.
8. As a user, I want my actions to be processed on the server side.

## Tasks
#### Veronika

1.1. Create a web page **[2]**<br>
1.2. Create a web server that controls the page **[4]**<br>
1.3. Adding registration form to the page **[2]**<br>
1.4. Persisting account information into the database **[3]**<br>
1.5. Authorization to the game **[3]**<br>

#### Artur

2.1. Connecting to our MySQL database via Hibernate **[6]**<br>
2.2. Fetch complex domain model with native SQL query **[8]**<br>
2.3. Process client combat action request **[6]**<br>
2.4. Construct a response for one action which will have everything that a client needs to display on the screen. **[6]**<br>

#### Jaroslav

3.1. Create MySQL database server and necessary tables **[3]**<br>
3.2. Create itemslots **[4]**<br>
3.3. Create items **[4]**<br>
3.4. Make at least one spell that can be used in combat **[5]**<br>
3.5. Create combat action request and send it to the server **[5]**<br>
3.6. Process server response that was received upon making combat action **[5]**<br> 