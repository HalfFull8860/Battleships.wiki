This document provides all the necessary information for a frontend application to communicate with the Battleship game backend.
## Base URL
All API endpoints are relative to the following base URL:
http://127.0.0.1:5001
## Core Concepts
•	game_id: A unique 6-character string that identifies a single game match (e.g., Q13F9G). This ID is returned when a game is created and is required in the URL for all subsequent actions related to that game.
•	player_id: An integer representing a player within a game.
o	0: Always represents Player 1.
o	1: Always represents Player 2 or the Bot.
## API Endpoints
### 1. Create a New Game
This endpoint creates a new game session (a match) and saves it to the database.
•	Endpoint: POST /game
•	Method: POST
•	Description: Initializes a new game with specified players, mode, and rules.
### Request Body (JSON)
![image](https://github.com/user-attachments/assets/71e5dc3d-9357-4c50-9ece-e2631dcd590a)
