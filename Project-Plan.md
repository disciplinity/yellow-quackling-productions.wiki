Description:

## Iterations
Application main functional parts:

•	Authentication. Each user has his/her own unique account.

•	Database. User has game characters attached to the account.

•	Gameplay. 

•	Networking. Client-server architecture. Client sends request to interact with another client thought server. Server process request and sends the result to both clients.

## Iteration 0
Create application skeleton:

•	Create mostly empty classes with dependencies to other classes. (Create gateways between network, UI, database requests etc.)

UI Mock-up:

•	Login menu

•	Main menu(lobby)

•	Fight window

•	Result window

•	Character window

Setup MVP:

•	UserID from constant
•	Only one character from local «database»

•	Working client-server architecture to connect two clients

•	Combat logic. Turned based, skills usage, health&damage.

	
### Iteration 1
Registration of a new user (unique username, email confirmation, strong password)
User authentication. (username&password check)

Character:

Character creation by user.

Character modification.

Add up to 3 characters for the fight.

Add 3 slots and 5+ skills for every character.

Level up system

Move all combat logic processing to a server. (To prevent cheating)

Updates by user to the database (keep everything up to date)

### Iteration 2
Realize user-friendly GUI. 

Better navigation (Add hints for registration, password recovery, gameplay hints etc.)

Additional features (these are always a lot in our minds)

