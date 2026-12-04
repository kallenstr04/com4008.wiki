I worked on the barriers.

My branch included the files: Barriers.py, test_barriers.py 

In the brief, I was asked to create barriers that protects the player from gunfire from aliens. My task was relatively straight forward, however I used some youtube tutorials, along with my own knowledge of classes and assigning variables, with additional help with AI 

Initial Problems:

when i first started coding, i created the sprite using 1s and zeros in a list and added code to color the blocks they were occupying to be yellow, this proved to be quite messy in my code but upon trying to import a png of a sprite, it didnt work as intended and did not break bit by bit as intended either, so i resorted to keeping the sprites as a grid format in the code.

<img width="400" height="400" alt="Screenshot 2026-12-04 055131" src="https://github.com/user-attachments/assets/3fd54654-997d-49d6-8160-aded6b4a7d0e" />

About my code:

This section sets up the basic values that the barriers are built from.
The first part gives the barriers shared settings which is the screen size and the size of a single brick.
It keeps them in one place so the window, the brik size and their spacing all use the same numbers so even i changed one of them they would still stay in line.

The block class just creates a single yellow brick to be integrated into the grid (snd knows where it is on screen) as its basically a pygame sprite which can be drawn and checked for collisions etc.

Linking back to one of my inital issues, using a png of a sprite would not make sense for chipping to work thats why i pieced multple tiny blocks together, for accuracy.

<img width="1108" height="388" alt="Screenshot 2026-12-04 060322" src="https://github.com/user-attachments/assets/cc8f0daf-40e5-472b-baee-12f1727d0271" />



Testing