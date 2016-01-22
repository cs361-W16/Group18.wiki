# USER STORIES

## INVEST MODEL
"I" ndependent (of all others)
"N" egotiable (not a specific contract for features)
"V" aluable (or vertical)
"E" stimable (to a good approximation)
"S" mall (so as to fit within an iteration)
"T" estable (in principle, even if there isn't a test for it yet)

## Stories
Card: As a user I want a complete deck of cards and the ability to shuffle my cards
Conversation: The game is dependent on a 52 card deck.   
Confirmation: Tests if all and only one copy of the 52 cards are present in the deck.  

* Create deck of cards model 
 * array of cards
 * shuffler algorithm
 * make sure only one copy exist


Card: As a user, I want the game to follow the rules of the AcesUp game automatically.
Conversation: The piles should check if I have any duplicate suite and remove the lesser ones  
Confirmation:   

* Create the 4 "piles" logic
 * create remove top card method
 * check if pile is empty and which of the 3 other pile's top card should be moved to it

Card: As a player I want to play the game 
Conversation: The deck should deal and the piles should interact with me  
Confirmation:   

* Create game logic
 * Deal 4 random cards
 * Check top card function
 * Check if any same suited cards can be removed
 * Check if no cards can be removed go to first bullet point
 * if deck is empty, check for win condition, otherwise lose

-----------------------------------------------------------

Story 1: As a player, I want the ability to shuffle my deck before playing the game.  
	-Cards should come out randomly after the game starts  
	-confirm: it will come out randomly after the game starts  

story 2: As a player, I want to remove the lower card of the same suit manually.  
	-Card cannot be removed automatically, user needs to see what cards were removed  
	-Logic has to check that two of the same suits are on top, and the lower one is the one removed.  
	-Remove Button should ask which column to remove from.  
	-confirm: correct card is removed.  

Story 3: As a player, I want to move my card to an empty column if applicable.  
	-Allow user to choose which card to move to the column of their choice.  
	-Move button to pick column to move, and move to column. Should have two boxes to  
	-allow inputs of integers of 1-4  
	-confirm: if it works?  
	