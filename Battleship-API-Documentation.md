This document provides all the necessary information for a frontend application to communicate with the Battleship game backend.

**Base URL**
All API endpoints are relative to the following base URL:
http://127.0.0.1:5001

**Core Concepts**
•	game_id: A unique 6-character string that identifies a single game match (e.g., Q13F9G). This ID is returned when a game is created and is required in the URL for all subsequent actions related to that game.
•	player_id: An integer representing a player within a game.
o	0: Always represents Player 1.
o	1: Always represents Player 2 or the Bot.

**API Endpoints**
**1. Create a New Game**
This endpoint creates a new game session (a match) and saves it to the database.
•	Endpoint: POST /game
•	Method: POST
•	Description: Initializes a new game with specified players, mode, and rules.

**Request Body (JSON)**

![image](https://github.com/user-attachments/assets/71e5dc3d-9357-4c50-9ece-e2631dcd590a)

![image](https://github.com/user-attachments/assets/def46f91-bb2a-4f1e-8616-8e19b3758d72)

**Example Request:**
{
    "player1_name": "Alvin",
    "mode": "vs_player",
    "player2_name": "Hannah",
    "placement": "manual",
    "number_of_games": 2
}

**Success Response (201 Created)**
Returns the details of the newly created game.

**Example Response:**
{
    "game_id": "TC16LB",
    "message": "Game created successfully!",
    "mode": "vs_player",
    "number_of_games": 2,
    "player1_name": "Alvin",
    "player2_name": "Hannah",
    "player_1_id": 0,
    "player_2_id": 1
}

**2. Get Game State**
Retrieves the current state of a specific game from a specific player's perspective.
•	Endpoint: GET /game/<game_id>
•	Method: GET
•	Description: Used to refresh the game board and get all current information.

**URL Parameters**

![image](https://github.com/user-attachments/assets/97a84b10-6880-4bd0-9b9f-421577ac1c76)

**Example Request**: http://127.0.0.1:5001/game/TC16LB?player_id=0

**Success Response (200 OK)**
Returns the full game state object. See the "Game State Object" section below for a detailed breakdown.

**3. Place a Ship**
Places one ship on the board for a specific player. This endpoint is only used if placement was set to "manual" during game creation.
•	Endpoint: POST /game/<game_id>/place
•	Method: POST

**Request Body (JSON)**

![image](https://github.com/user-attachments/assets/a0329e84-781b-4eb9-8f80-304ef9f7cc69)

**Example Request:**
{
    "player_id": 0,
    "ship_size": 4,
    "row": 3,
    "col": 5,
    "orientation": "horizontal"
}


**Success Response (200 OK)**
Returns a success message and the updated game state.

**4. Make an Attack**
Performs an attack on the opponent's board.
•	Endpoint: POST /game/<game_id>/attack
•	Method: POST
•	Description: This is the main action for playing a turn.

**Request Body (JSON)**

![image](https://github.com/user-attachments/assets/fbbe1633-60e1-41a7-99bb-36a01c3d9cfd)

**Example Request:**
{
    "player_id": 0,
    "row": 2,
    "col": 2
}

**Success Response (200 OK)**
Returns the full, updated game state. If the attack ends the round, the score will be updated and the board may be reset for the next round.

**The Game State Object**
This is the main JSON object returned by GET /game/<game_id> and after every /attack.

![image](https://github.com/user-attachments/assets/d3c7960d-b9c1-4e20-871d-ac38fb8095e5)
![image](https://github.com/user-attachments/assets/b4587b33-ac37-4bba-ba1d-baf8aa9912f9)
