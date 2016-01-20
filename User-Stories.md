
Card: As a user I want a complete deck of cards  
Conversation: The game is dependant on 52 card deck and is needed.   
Confirmation: Tests if all and only one copy of the 52 cards are present in the deck.  

* Create deck of cards model 
 * array of cards
 * shuffler algorithm
 * make sure only one copy exist


Card: I want 4 piles to put my cards in  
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