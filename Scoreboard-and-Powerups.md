Scoreboard and Power-ups (Issue #4)

Branch: scoreboard
My files: scoreboard.py, powerup.py, tests/test_scoreboard.py, tests/test_powerups.py

1. What the brief asks for

<img width="354" height="179" alt="Screenshot 2026-12-03 at 23 07 31" src="https://github.com/user-attachments/assets/06f2190e-9d86-4fcb-bb8a-51c525541b87" />


2. My requirements

I split the brief into smaller "shall" statements so I could test each one.

- The game shall show the score in the top left corner of the screen.
- The score shall start at 0.
- The score shall go up by the alien's points when an alien is shot.
- The score shall ignore negative points.
- A power-up shall fall down the screen at the same speed each time.
- A power-up shall disappear when it goes off the bottom of the screen.
- When the player collects a power-up, they shall get one extra life.

Acceptance criteria for the score going up

- Given: a new scoreboard with a score of 0
- When: a 30-point alien is shot
- Then: the score is 30

3. How my code works

Scoreboard class (scoreboard.py)

- `__init__` sets the score to 0 and makes the font.
- `alien_shot(points)` adds the alien's points to the score. I made it take the points as an input so one method works for all three alien types (30, 20 and 10) and I don't need three different methods. If the points are 0 or negative it does nothing.
- `draw(screen)` turns the score into text and puts it in the top left corner.

PowerUp class (powerup.py)

- It is a Sprite (`pygame.sprite.Sprite`) so a Group can update and draw it for me, like the other objects in the game.
- In `__init__` I draw the box and the green arrow once onto a picture (`self.image`). I used to redraw it every frame, which was not needed. `self.rect` is made from the picture so pygame knows where it is for collisions.
- `update(elapsed, screen_rect)` moves the power-up down by speed x time. The speed is in pixels per second (240), so it falls at the same speed even if the frame rate changes. When it goes past the bottom of the screen it calls `self.kill()` to remove it.
- I keep `self.y` as a decimal number because a rect only stores whole numbers, and small movements could get lost.
- `apply(player)` adds 1 to `player.lives`, then removes the power-up so it can't be used twice.

4. Development log (problems I had)

- I committed straight to main by mistake, then moved my work onto my own branch.
- My test file was empty (0 bytes) and pytest said "no tests ran". I found out with `wc -c` that VS Code had not saved it. I fixed it by saving and checking the file size.
- I had a merge conflict: (your words: what happened and how you fixed it)
- Some of my fixes were only on my laptop and never uploaded: (your words: what you did about it)
- My negative-points test failed at first (the score went from 30 to 20). This showed a real bug, because shooting an alien should never take points away. I fixed `alien_shot` with `if points > 0`, and then the test passed.
- I accidentally committed main.py, the workspace file and two empty test files. I noticed before pushing, undid the commits with `git reset` and committed again one file at a time.

5. Tests

- Test: score starts at zero. Checks: the score starts at 0. Type: normal. Expected: score is 0. Result: Pass
- Test: shoot one alien (30). Checks: the score goes up by the alien's points. Type: normal. Expected: score is 30. Result: Pass
- Test: three aliens add up. Checks: the score goes up by the alien's points. Type: normal. Expected: score is 60. Result: Pass
- Test: zero points. Checks: the score goes up by the alien's points. Type: boundary. Expected: score stays 0. Result: Pass
- Test: negative points. Checks: the score ignores negative points. Type: failure. Expected: score stays the same. Result: Pass (after I fixed the code)
- Test: power-up moves down. Checks: the power-up falls at the same speed. Type: normal. Expected: TO DO. Result: TO DO
- Test: removed off the bottom. Checks: the power-up disappears off the bottom. Type: boundary. Expected: TO DO. Result: TO DO
- Test: apply adds one life. Checks: the player gets one extra life. Type: normal. Expected: TO DO. Result: TO DO



<img width="1219" height="201" alt="Screenshot 2026-12-03 at 22 10 30" src="https://github.com/user-attachments/assets/c7bfed09-fb93-4340-a35c-9e51ba0ab209" />

<img width="520" height="686" alt="Screenshot 2026-12-03 at 23 31 52" src="https://github.com/user-attachments/assets/98665e12-606e-4040-8c6c-1acc5721e4d4" />


<img width="1112" height="223" alt="Screenshot 2026-12-03 at 22 39 22" src="https://github.com/user-attachments/assets/7340ebb6-b7bb-47e3-b035-9229515d7cdb" />

<img width="474" height="498" alt="Screenshot 2026-12-03 at 23 32 13" src="https://github.com/user-attachments/assets/e57926ee-a66f-4d39-8b59-2d10a2d8d578" />


6. How my part fits with the team's code

- When an alien is shot, the game calls `scoreboard.alien_shot(invader.points)`. The alien class (Konstantin) already has `.points`.
- When the player touches a power-up, `pygame.sprite.spritecollide(player, powerups, True)` finds it, then `apply(player)` gives the player a life. This needs Adrian's Player class to have a `lives` number.


7. Use of Ai 
I used Claude to help with git, pytest and drafting the tests and Wiki. I typed the code, ran the tests and made the commits myself.

8. Links for websites I used to assist me with the python coding 

Official Python Tutorial — Classes
https://docs.python.org/3/tutorial/classes.html

Object-Oriented Programming in Python
https://realpython.com/python-classes/

Python Beginners Guide & Resources
https://wiki.python.org/moin/BeginnersGuide

Python Classes & Objects
https://w3schoolsua.github.io/python/python_classes_en.html

Space Invaders Scoring in Python
https://dev.to/munyite001/space-invaders-game-with-python-part-3-scoring--1f4n

Space Invaders Project Walkthrough
https://codingchallenges.fyi/challenges/challenge-space-invaders/


