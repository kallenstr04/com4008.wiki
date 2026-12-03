Scoreboard and Power-ups 

Branch: scoreboard
My files: scoreboard.py, powerup.py, tests/test_scoreboard.py, tests/test_powerups.py

1. What the brief asks for

<img width="354" height="179" alt="Screenshot 2026-12-03 at 23 07 31" src="https://github.com/user-attachments/assets/06f2190e-9d86-4fcb-bb8a-51c525541b87" />


2. My requirements

I split the brief into smaller "shall" statements so I could test each one

Score shows top left, starts at 0
Shooting an alien adds its points (no negative points)
Power-ups fall at a steady speed and vanish off the bottom
Grabbing a power-up gives +1 life
Acceptance criteria for the score going up

- Given: a new scoreboard with a score of 0
- When: a 30-point alien is shot
- Then: the score is 30

3. How my code works

Scoreboard class (scoreboard.py)

__init__ starts score at 0 and sets up the font.
alien_shot(points) adds points to the score. Takes points as an argument so one method covers all 3 alien types (30, 20, 10) instead of writing 3 separate ones. Ignores 0 or negative numbers.
draw(screen) turns score into text and draws it top left.

PowerUp class (powerup.py)

Sprite so a Group updates/draws it like other stuff.
Draws box + green arrow once in __init__ onto self.image (no need every frame). self.rect handles collisions.
update moves it down at 240 px/s x time (same speed at any fps) and calls self.kill() off the bottom.
self.y is a float so small moves don't get lost in int rects.
apply(player) adds 1 life and removes it so it can't be used twice.

4. Development log (problems I had)

Committed to main by accident, then moved it to my branch.
Test file was 0 bytes so pytest ran nothing. Checked with wc -c, saw VS Code hadn't saved it, saved it and checked again.
Had a merge conflict when merging my branch in because we both touched the same lines, so I picked the code we wanted, deleted the conflict markers, and finished the merge.
Some fixes were only on my laptop and not pushed yet, so I committed and pushed them up.
Negative points test failed first (score went 30 to 20), which was a real bug since aliens shouldn't lose points. Added if points > 0 and it passed.
Accidentally committed main.py, workspace file and 2 empty test files. Caught it before pushing, did git reset and recommitted one file at a time.

5. Tests

Starts at 0, normal, 0, pass
1 alien (30), normal, 30, pass
3 aliens, normal, 60, pass
0 pts, boundary, 0, pass
Neg pts, failure, unchanged, pass (after fix)
Falls down, normal, TO DO
Off bottom gone, boundary, TO DO
Apply +1 life, normal, TO DO

The failed test (only issue) :

<img width="652" height="188" alt="Screenshot 2026-12-03 at 22 09 41" src="https://github.com/user-attachments/assets/4df15d4a-dcf8-4f05-b7ba-4253601eae7b" />

<img width="1219" height="66" alt="Screenshot 2026-12-03 at 22 08 03" src="https://github.com/user-attachments/assets/f307bdd8-992a-4f6f-9a33-bde899ab0e2c" />

First pic is the fix: wrapping self.score += points in if points > 0: so negative or zero points can't drop the score

Second pic is the test failing (assert 20 == 30) because the test was written expecting 30 (like starting at 30 and adding -10 should stay 30, not go down to 20), just change the test to expect 30 instead of 20 and run pytest again.

Then the refined tests following up:


<img width="1219" height="201" alt="Screenshot 2026-12-03 at 22 10 30" src="https://github.com/user-attachments/assets/c7bfed09-fb93-4340-a35c-9e51ba0ab209" />

<img width="520" height="686" alt="Screenshot 2026-12-03 at 23 31 52" src="https://github.com/user-attachments/assets/98665e12-606e-4040-8c6c-1acc5721e4d4" />


<img width="1112" height="223" alt="Screenshot 2026-12-03 at 22 39 22" src="https://github.com/user-attachments/assets/7340ebb6-b7bb-47e3-b035-9229515d7cdb" />

<img width="474" height="498" alt="Screenshot 2026-12-03 at 23 32 13" src="https://github.com/user-attachments/assets/e57926ee-a66f-4d39-8b59-2d10a2d8d578" />


6. How my part fits with the team's code

When an alien gets shot, we just call scoreboard.alien_shot(invader.points) since Konstantin's alien class already has .points.

When you hit a power-up, pygame.sprite.spritecollide(player, powerups, True) catches it and apply(player) adds a life, just needs Adrian's Player class to have .lives.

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


