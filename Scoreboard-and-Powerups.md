   ## Scoreboard and Powerup
 
Branch: scoreboard
My files: scoreboard.py, powerup.py, tests/test_scoreboard.py, tests/test_powerups.py

What the brief asks for

<img width="354" height="179" alt="Screenshot 2026-12-03 at 23 07 31" src="https://github.com/user-attachments/assets/06f2190e-9d86-4fcb-bb8a-51c525541b87" />


   ## Requirements

| ID | Requirement | Status |
|---|---|---|
| FR-S1 | The score shall start at 0. | COMPLETED |
| FR-S2 | When an alien is shot, its points shall be added to the score. | COMPLETED |
| FR-S3 | Points that are 0 or negative shall be ignored, so the score can't go down by mistake. | COMPLETED |
| FR-S4 | The score shall be shown in white text (size 15) in the top left corner of the screen. | COMPLETED |
| FR-U1 | A power-up shall appear at the top of the screen at a random spot and fall downwards. | COMPLETED |
| FR-U2 | A power-up shall always appear fully on the screen, never cut off at the left or right edge. | COMPLETED |
| FR-U3 | A power-up shall be removed when it falls past the bottom of the screen. | COMPLETED |
| FR-U4 | When the player catches a power-up, the player shall gain 1 extra life. | COMPLETED |
| FR-U5 | A power-up shall be removed once it is caught, so it can't be collected twice. | COMPLETED |
| NFR-U1 | The power-up speed shall be in pixels per second (240), so it falls at the same speed on any computer. | COMPLETED |
| NFR-U2 | The scoreboard and power-up code shall be importable by tests without opening a game window. | COMPLETED |


   ## DESIGN



Part , What it stores , What it does

PowerUp(pygame.sprite.Sprite) , image, rect, y, SIZE, SPEED , update(elapsed, screen_rect) moves it down and calls kill() when it falls off the bottom. apply(player) gives the player an extra life and then calls kill()
main() , powerupsGroup, clock , A small demo loop that spawns power-ups at random, moves them and draws them

</div><p dir="ltr"><strong>Design decisions:</strong></p><ul dir="ltr"><li><code dir="ltr">PowerUp</code><span class="Apple-converted-space"> </span>is a sprite so it works with pygame's Groups and collision functions.<span class="Apple-converted-space"> </span><code dir="ltr">spritecollide</code><span class="Apple-converted-space"> </span>can check if the player has caught one, and<span class="Apple-converted-space"> </span><code dir="ltr">.kill()</code><span class="Apple-converted-space"> </span>takes it out of every group. This is the same idea as<span class="Apple-converted-space"> </span><code dir="ltr">Bullet</code>.</li><li>The picture (dark box, gold border, green up arrow) is drawn in the code when the power-up is made, so there are no image files to load and nothing can go wrong with a missing file.</li><li><code dir="ltr">SIZE</code><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><code dir="ltr">SPEED</code><span class="Apple-converted-space"> </span>are class constants so they're easy to change in one place, and my tests can read them without making a power-up.</li><li>It falls at 240 pixels per second and<span class="Apple-converted-space"> </span><code dir="ltr">update()</code><span class="Apple-converted-space"> </span>uses<span class="Apple-converted-space"> </span><code dir="ltr">elapsed</code><span class="Apple-converted-space"> </span>(the time since the last frame). This means it falls at the same speed on any computer, which matches how Kon's aliens and my bullets move.</li><li>The exact height is kept in<span class="Apple-converted-space"> </span><code dir="ltr">self.y</code><span class="Apple-converted-space"> </span>as a decimal, and<span class="Apple-converted-space"> </span><code dir="ltr">rect.y</code><span class="Apple-converted-space"> </span>is just the rounded version. A rect can only hold whole numbers, so on a slower or faster frame rate the small movements would get lost if I used the rect on its own.</li><li><code dir="ltr">apply(player)</code><span class="Apple-converted-space"> </span>is given the player instead of looking for it. That way my tests can pass in any fake object with a<span class="Apple-converted-space"> </span><code dir="ltr">lives</code>attribute instead of needing a real<span class="Apple-converted-space"> </span><code dir="ltr">Player</code>. It calls<span class="Apple-converted-space"> </span><code dir="ltr">kill()</code><span class="Apple-converted-space"> </span>too, so the same power-up can't be collected twice.</li><li>The x position is random between 0 and<span class="Apple-converted-space"> </span><code dir="ltr">WIDTH - SIZE</code>, so the box always spawns fully on screen. In<span class="Apple-converted-space"> </span><code dir="ltr">main()</code><span class="Apple-converted-space"> </span>there's a 0.5% chance each frame, which works out at about one power-up every 3 seconds at 60 FPS.</li></ul><p dir="ltr"><strong>Things I need to check before we join the code together:</strong></p><ul dir="ltr"><li><code dir="ltr">apply()</code><span class="Apple-converted-space"> </span>uses<span class="Apple-converted-space"> </span><code dir="ltr">player.lives</code>, but my Player design doesn't have a<span class="Apple-converted-space"> </span><code dir="ltr">lives</code><span class="Apple-converted-space"> </span>attribute yet. I need to add it or the game will crash when a power-up is caught.</li><li>The spawn chance is per frame, so it changes with the frame rate, unlike the movement. I could use<span class="Apple-converted-space"> </span><code dir="ltr">random.random() &lt; 0.3 * elapsed</code><span class="Apple-converted-space"> </span>to keep it about the same.</li><li>The x position is random inside<span class="Apple-converted-space"> </span><code dir="ltr">__init__</code>, so my tests can't know where a power-up will appear. I could add an optional<span class="Apple-converted-space"> </span><code dir="ltr">x=None</code><span class="Apple-converted-space"> </span>so the tests can place it exactly.</li></ul></div></div></div></div><div><div><span style="display: contents;"></span></div></div></div><div></div></div><span style="display: contents;"></span></article></div><div></div></div><div style="caret-color: auto; color: inherit; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"></div>


   ## How my code works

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

Development log (problems I had)

Committed to main by accident, then moved it to my branch.
Test file was 0 bytes so pytest ran nothing. Checked with wc -c, saw VS Code hadn't saved it, saved it and checked again.
Had a merge conflict when merging my branch in because we both touched the same lines, so I picked the code we wanted, deleted the conflict markers, and finished the merge.
Some fixes were only on my laptop and not pushed yet, so I committed and pushed them up.
Negative points test failed first (score went 30 to 20), which was a real bug since aliens shouldn't lose points. Added if points > 0 and it passed.
Accidentally committed main.py, workspace file and 2 empty test files. Caught it before pushing, did git reset and recommitted one file at a time.

    ## Tests


 ID | Test | Requirement | Type | Expected | Result
 -- | -- | -- | -- | -- | --
 T1 | New scoreboard starts at 0 | FR-S1 | Normal | score = 0 | Pass
 T2 | Shooting an alien worth 10 points | FR-S2 | Normal | score 0 → 10 | Pass
 T3 | Shooting two aliens (10 then 20 points) | FR-S2 | State | score = 30 | Pass
 T4 | Shooting an alien worth 1 point (smallest allowed) | FR-S3 | Boundary | score = 1 | Pass
 T5 | Shooting an alien worth 0 points | FR-S3 | Boundary | score stays 10 | Pass
 T6 | Shooting an alien worth -5 points | FR-S3 | Failure | score stays 10 | Pass
 T7 | Score is drawn in the top left corner | FR-S4 | Normal | pixels near (10, 10) are not black | Pass
 T8 | Scoreboard works with only pygame.font.init() | NFR-U2 | Normal | no game window needed | Pass
 T9 | New power-up starts at the top of the screen | FR-U1 | Normal | rect.top = 0 | Pass
T10 | Power-up falls 24 px in 0.1 s | FR-U1 | Normal | rect.y 0 → 24 | Pass
T11 | 200 power-ups are created | FR-U2 | Normal | every one has left ≥ 0 and right ≤ 800 | Pass
T12 | Random x forced to the smallest value (0) | FR-U2 | Boundary | rect.left = 0 | Pass
T13 | Random x forced to the largest value (778) | FR-U2 | Boundary | rect.right = 800 | Pass
T14 | Power-up with its top exactly at 600 | FR-U3 | Boundary | group still has 1 | Pass
T15 | Power-up with its top at 601 | FR-U3 | Boundary | group empty | Pass
T16 | Player with 3 lives catches a power-up | FR-U4 | Normal | lives 3 → 4 | Pass
T17 | Power-up is caught, then the player tries to catch it again | FR-U5 | Failure | group empty, alive() = False, lives stay 4 | Pass
T18 | Two updates of 0.05 s compared with one of 0.1 s | NFR-U1 | Normal | rect.y = 24 both ways | Pass
T19 | Import powerup.py in a test | NFR-U2 | Normal | no game window opens | Pass



<img width="652" height="188" alt="Screenshot 2026-12-03 at 22 09 41" src="https://github.com/user-attachments/assets/4df15d4a-dcf8-4f05-b7ba-4253601eae7b" />

<img width="1219" height="66" alt="Screenshot 2026-12-03 at 22 08 03" src="https://github.com/user-attachments/assets/f307bdd8-992a-4f6f-9a33-bde899ab0e2c" />

First pic is the fix: wrapping self.score += points in if points > 0: so negative or zero points can't drop the score

Second pic is the test failing (assert 20 == 30) because the test was written expecting 30 (like starting at 30 and adding -10 should stay 30, not go down to 20), just change the test to expect 30 instead of 20 and run pytest again.

Then the refined tests following up:


<img width="1219" height="201" alt="Screenshot 2026-12-03 at 22 10 30" src="https://github.com/user-attachments/assets/c7bfed09-fb93-4340-a35c-9e51ba0ab209" />

<img width="520" height="686" alt="Screenshot 2026-12-03 at 23 31 52" src="https://github.com/user-attachments/assets/98665e12-606e-4040-8c6c-1acc5721e4d4" />


<img width="1112" height="223" alt="Screenshot 2026-12-03 at 22 39 22" src="https://github.com/user-attachments/assets/7340ebb6-b7bb-47e3-b035-9229515d7cdb" />

<img width="474" height="498" alt="Screenshot 2026-12-03 at 23 32 13" src="https://github.com/user-attachments/assets/e57926ee-a66f-4d39-8b59-2d10a2d8d578" />

 
NOTES 

- T12 and T13 need random.randint to be replaced with a fixed value (for example with unittest.mock.patch), because the real x is random.
- T14 and T15 set powerup.y directly (600 and 601), then call update(0, screen_rect).
- T7 draws onto a plain pygame.Surface((800, 600)), so no window is needed.




<img width="1413" height="470" alt="Screenshot 2026-12-06 at 21 58 45" src="https://github.com/user-attachments/assets/e06e2aa3-56ab-4d51-85b6-a65ba8acb9af" />



NOTE

The test failed due to my code missing a crucial part (apply) which didn't allow the pieces of code to merge and therefore will be fixed 



This is where we merged the codes together and tested to see if it is fully functional (tests show 100%)

<img width="1101" height="647" alt="Screenshot 2026-12-06 at 21 58 01" src="https://github.com/user-attachments/assets/0499b319-b3af-4805-99bf-bba391a8c9a7" />



   ## How my part fits with the team's code

When an alien gets shot, we just call scoreboard.alien_shot(invader.points) since Konstantin's alien class already has .points.

When you hit a power-up, pygame.sprite.spritecollide(player, powerups, True) catches it and apply(player) adds a life, just needs Adrian's Player class to have .lives.

   ## Use of Ai 

Use of Claude

I used Claude AI to help me learn while I built the Scoreboard and Power-up parts of the game. We went through the brief together so I understood what each part needed to do: a score shown in the top left that goes up when an alien is shot, and a power-up that falls down the screen and gives the player an extra life when caught.


Claude explained new ideas to me one step at a time, such as classes, drawing text with render and blit, Sprites and Groups, super().__init__(), and using elapsed time so movement is the same at any frame rate. It also explained why kill() stops a power-up being used twice, and why I keep the height as a decimal in self.y and then turn it into a whole number for self.rect.y, so slow movement isn't lost.


It gave me ideas for how to lay out the code and some example code, but I typed everything in myself, then ran it and tested it using the small main() function in each file. Claude also looked over my files and told me about mistakes, like having the apply method written twice in PowerUp, and I fixed these myself. It gave me a first draft of this section and the Wiki page layout, which I read through and changed.


I made all of my commits myself, one small step at a time, and I understand every line of my code. For example, alien_shot ignores points that are zero or less, so a bad value can't lower the score, and apply adds 1 to player.lives and then removes the power-up.


    ## Links for websites I used to assist me with the python coding 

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


