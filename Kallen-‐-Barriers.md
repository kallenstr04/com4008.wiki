I worked on the barriers.

My branch included the files: Barriers.py, test_barriers.py 

In the brief, I was asked to create barriers that protects the player from gunfire from aliens. My task was relatively straight forward, however I used some youtube tutorials, along with my own knowledge of classes and assigning variables, with additional help with AI 

Initial Problems:

when i first started coding, i created the sprite using 1s and zeros in a list and added code to colour the blocks they were occupying to be yellow, this proved to be quite messy in my code but upon trying to import a png of a sprite, it didn't work as intended and did not break bit by bit as intended either, so i resorted to keeping the sprites as a grid format in the code.

<img width="400" height="400" alt="Screenshot 2026-12-04 055131" src="https://github.com/user-attachments/assets/3fd54654-997d-49d6-8160-aded6b4a7d0e" />

About my code:

This section sets up the basic values that the barriers are built from.
The first part gives the barriers shared settings which is the screen size and the size of a single brick.
It keeps them in one place so the window, the brick size and their spacing all use the same numbers so even i changed one of them they would still stay in line.

The block class just creates a single yellow brick to be integrated into the grid (and knows where it is on screen) as its basically a pygame sprite which can be drawn and checked for collisions etc.

Linking back to one of my initial issues, using a png of a sprite would not make sense for chipping to work thats why i pieced multiple tiny blocks together, for accuracy.

<img width="400" height="250" alt="Screenshot 2026-12-04 060322" src="https://github.com/user-attachments/assets/cc8f0daf-40e5-472b-baee-12f1727d0271" />
---------------------------------------------------------------------------------------------------------

This section of code is meant to make the barriers chip when shot. It basically takes a group of lasers and the list of barriers and checks each laser against each barrier to see if its touching any part of the barrier.
<img width="400" height="400" alt="Screenshot 2026-12-04 151704" src="https://github.com/user-attachments/assets/9663a618-6d5e-412a-86e4-2a3d74be9fae" />

Development Log and testing - My main problems:

The main issue I faced was that some of my code did not work in conjunction with my team, so when ran with the other code it either failed to run or did not run correctly.
For my testing, i used an automated unit test with pytest and created a FakeBullet variable so the barrier logic could be tested without having to use other parts of the games assets using this script.
<img width="1338" height="1446" alt="Screenshot 2026-12-04 155629" src="https://github.com/user-attachments/assets/74031c9c-4da2-48ef-b974-328518b0bf5b" />


It tested it and it passed but an issue i had was it didnt bring up an actual UI to play test it myself so I had to add a section of code to allow me to do that