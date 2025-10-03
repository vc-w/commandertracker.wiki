The database is a simple 4 table database.

Matches:
This table stores: MatchNumber which is a self incrementing integer.

Commanders:
This table stores: UUID, Name, CIdentity, Mana, and ScryfallURI
Data is entered into this database by inputting a Scryfall URL into a textbox. All the remaining fields are pulled via the Scryfall API.

UUID - Scryfall UUID for the card. This acts as the primary key.
Name - Scryfall name for the card.
Mana - The mana cost for the card. If a card is double faced it pulls the mana  value for the front face.
ScryfallURI - The input Scryfall URL.

Player:
This table stores: PlayerID and Name.
PlayerID - Self incrementing integer. This acts as the primary key.
Name - The name of the player.

This table is likely to be expanded to hold a URL link to peoples public decklists should they have one.

PlayerMatch:
This table stores: GameNumber, PlayerID, CommanderUUID, Place, Notes, HatedPlayerID.

GameNumber - This is a foreign key to the Matches table and GameNumber column.
PlayerID - This is a foreign key to the Player table and PlayerID column.
CommanderUUID - This is a foreign key to the Commanders table and UUID column.
Place - This is an integer used to store what place a player came in. Web app limits the place to the number of players in a match (1 though 8).
Notes - Text field to include notes of a match relative to the specific player on the match. Ex: Got mana screwed. 
HatedPlayerID - This field is an integer. It is entered by selecting a dropdown list of PlayerID's.


<img width="1315" height="360" alt="image" src="https://github.com/user-attachments/assets/707cca7d-32cc-42a5-8271-f15916880123" />