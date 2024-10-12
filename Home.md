Team #47 DYHTG Hackathon


Idea:

Tron 2d game using pygame




Features:

- Daft punk music, different loading and gameplay
- Life system (3 respawns)?
- Explosion on collision?
- Sound effects?
- Random spawning the locations

Extras:
- where users before they start can choose their skin
- Speed boost or powerups
- The wall shrinks after time (change music to be scarier)





Job Allocation:
- Arena Creation with Tiling
- Sprite creation
- Class creation (Bike,Arena,Walls?)
- Game Logic (crashing, have we hit a wall?, movement)


 Divide the Tasks Among the Group
With 5 members, you can split the responsibilities:

Player Movement and Logic (2 members):
Implement player controls (e.g., arrow keys for Player 1, WASD for Player 2).
Make sure the bikes leave a "trail" that becomes deadly if the opponent or the player touches it.
Handle player collision detection (with walls or the opponent's trail).





Arena and Home Screen Design (1-2 members):
Design the layout of the game arena.
Create a start screen and end-game screen (e.g., "Player 1 Wins").



Music and Sound Effects (1 member):
Find or create background music and sound effects.
Implement code to load and play music using Pygame's pygame.mixer module.


Game Integration (1-2 members):
Bring all the pieces together: integrate player logic, UI, and music into the game loop.
Set up the game flow (e.g., from the home screen to the actual gameplay and back to the results screen).



Current Problems:
- Multiple windows when clicking help on home_screen
- When someone dies the error is being thrown pygame.error: video system is not initialized