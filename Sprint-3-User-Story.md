Card: As a daily player of battleships, I want ships to have a captains square, so that there is multiple strategies to win the game. 
Conversation: The current state of the game has only one method to achieve victory, a second one should be added to increase the variety in the game. The idea is a square that when hit twice would cost the entire ship to sink.
Confirmation: the unit test hitCaptainsQuarters() will return true when the ship is sunk.

Card: As a player of the game battleships, I want to use the power sonar pulse, so that I can find hidden ships without guessing.
Conversation: The only way to find ships in the current state of the game is to shoot randomly and hope that you hit something. The sonar pulse would allow you to see where the enemy ships are, and allow you to see what type, in this case this would help you decide to sink the ship normally or decide to whether or not to find the Captains Quarters.
Confirmation: the unit test checkSonarPulse() will return true if the section of the board changes color. 
