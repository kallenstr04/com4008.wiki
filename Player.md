Player (Issue #2) – Adrian

**Branch:** `player` · **Issue:** #2 · **Files:** `player.py`, `player_demo.py`, `tests/test_player.py`

**Brief requirement:** "The defender (player) should be able to shoot multiple bullets continuously. Implement collision detection so that invaders are destroyed when successfully shot by the player, and that the player loses a life and respawns (until run out of lives) when shot by an invader."

## Requirements

| ID | Requirement | Status |
|---|---|---|
| FR-P1 | The player shall move left and right while the Left/Right arrow or A/D key is held. | Done |
| FR-P2 | The player shall not move past the left or right edge of the screen. | Done |
| FR-P3 | Pressing Space shall fire a bullet upwards from the ship's nose. | Done |
| FR-P4 | More than one player bullet shall be able to exist on screen at the same time. | Done |
| FR-P5 | The player shall not be able to fire again until 400 ms after the last shot. | Done |
| FR-P6 | A bullet shall be removed when it leaves the screen. | Done |
| FR-P7 | A player bullet that hits an invader shall remove both the bullet and the invader. | Done |
| FR-P8 | The player shall start with 3 lives. | Done |
| FR-P9 | When hit by an alien bullet, the player shall lose 1 life and respawn in the centre. | Done |
| FR-P10 | After respawning, the player shall be invincible for 2 seconds and flash. | Done |
| FR-P11 | When lives reach 0, the game shall show a GAME OVER message. | Done|
| FR-P12 | Pressing R on the game over screen shall restart the game with 3 lives. | Done |
| NFR-P1 | Player and bullet speeds shall be in pixels per second, so the speed is the same on any computer. | Done |
| NFR-P2 | The player code shall be importable by tests without opening a game window. | Done |

## Design

**Classes and functions (in `player.py`):**

| Part | What it stores | What it does |
|---|---|---|
| `Bullet(pygame.sprite.Sprite)` | `image`, `rect`, `speed` | `update(elapsed, screen_rect)` moves it and calls `kill()` when it leaves the screen |
| `make_ship_image()` | – | draws my arrow ship once onto a see-through Surface |
| `Player(pygame.sprite.Sprite)` | `image`, `rect`, `speed`, `shot_delay`, `last_shot_time` | `move(direction, elapsed, screen_rect)`, `can_shoot(now)`, `shoot(now)` |

**Design decisions:**
- Bullet and Player are sprites so they work with pygame's Groups and collision functions. That means groupcollifde and spritecollide can detect hits, and Kallens barrier code can call .kill()
- The ship image is passed into Player so that my tests can use a blank picture instead of my real arrow ship 
- move() takes a direction (-1 for left and 0 for still 1 for right, instead of checking the keyboard istelf, so my tests can move the player without pressing any keys
- The shot delay is at 400ms because before the player could spam Space and it would shoot as many bullets as they would like.
- Speeds use elapsed which is the time since the last frame, so they are in pixels per second and this  makes the game run at the same speed on any computer and matches how my colleague Kon's aliens move, 

**How it joins with the team (in main.py):**
```python
hits = pygame.sprite.groupcollide(invaders, player_bullets, True, True)
if pygame.sprite.spritecollide(player, alien_bullets, True):
    ```
check_barrier_hits(player_bullets, obstacles)
```
<img width="800" height="628" alt="image" src="https://github.com/user-attachments/assets/b3d742c3-39b7-4bca-bba8-08d528966e5c" />


### Problems I ran into



## 1. 'Bullet' object has no attribute 'add_internal'
<img width="615" height="258" alt="AttributeError add_internal when Bullet was not a Sprite" src="https://github.com/user-attachments/assets/492dfb3d-38dd-43a6-b9fd-bbe54dfafde8" />

Got AttributeError: 'Bullet' object has no attribute 'add_internal'. A Group can only hold Sprites, and my file wasn't saved, so the old non-Sprite Bullet was used. I had to  saved the file 




## 2. Bullet appeared but did not move

<img width="790" height="620" alt="image" src="https://github.com/user-attachments/assets/87abe614-27a8-4ee2-a1d9-61d16edb2001" />
<img width="318" height="41" alt="image" src="https://github.com/user-attachments/assets/d2828c94-9ae1-4524-9782-b05f44258722" />


This is because in the line of code where it moves the bullet I have put '+-' instead of '+='

To fix it, i updated to code with the correct '+='

What i have learned is that some mistakes dont cause an error so i actually have to test the game in order to see whats wrong 


### 3. Typo that only crashes when you press R (`emtpy` instead of `empty`)

**What happened:** On line 36 of `player_demo.py` I typed `alien_bullets.emtpy()` instead of `alien_bullets.empty()`.

<img width="217" height="52" alt="image" src="https://github.com/user-attachments/assets/8eac9df7-82a0-47f7-9229-bdc27a8828f7" />


**Cause:** This line only runs when the game is over and the player presses R. Thing is, the game would start and play normally, and only crash with `AttributeError: 'Group' object has no attribute 'emtpy'` I tried to restart. Python only finds this kind of mistake when it actually runs that line.

**Fix:** I changed it to the correct `alien_bullets.empty()`, and then this removes all the alien bullets when the game restarts.

<img width="536" height="65" alt="image" src="https://github.com/user-attachments/assets/9274807c-da8c-4348-92a0-327d305f54fc" />


**What I learned:** A game starting without errors doesn't mean every line is correct. I need to test every feature, including restarting, and not just check that the game opens.





### 4. GAME OVER message never appeared

**What happened:** When I lost all 3 lives the game froze, but the "GAME OVER " message did not show on the screen. But there was no error.

<img width="1131" height="325" alt="image" src="https://github.com/user-attachments/assets/3db3572c-a2e6-4eaf-be43-2156702f05eb" />


**Cause:** I put the code that draws the message after `pygame.display.flip()`. Each frame goes in this order: fill the screen black, draw everything, then `flip()` shows the finished frame. My message was drawn after the frame had already been shown, and at the start of the next frame  painted over it before the next `flip()`. So it was drawn every frame but always wiped before anyone could see it.

**Fix:** I moved the three lines above `pygame.display.flip()`, so the message is drawn as part of the frame before it is shown.

<img width="800" height="628" alt="image" src="https://github.com/user-attachments/assets/22e0416f-4f53-46d3-b3bf-55c54863b7d0" />


**What I learned:** The order of the game loop matters: Anything drawn after `flip()` is never seen.



### 5. Shooting a target crashed the game 

**What happened:** When my bullet hit one of the grey test targets, the game crashed with `NameError: name 'invader' is not defined`.

<img width="921" height="272" alt="image" src="https://github.com/user-attachments/assets/58093449-5bbe-4ea9-ba2c-17730928446b" />


**Cause:** In the loop that adds up the points I wrote `for invaders in hits:` instead of `for invader in hits:`. This did two bad things:
- one of them being, the loop variable `invaders` replaced my whole group of targets with just the one target that was hit
- the next line used `invader.points`, but no variable called `invader` existed, so Python crashed

**Fix:** I changed the loop to `for invader in hits:`, so `invaders` stays as the group and `invader` is the one target being counted.
its a very sneaky mistake

<img width="244" height="48" alt="image" src="https://github.com/user-attachments/assets/832ccbd1-8f25-40ca-a3a7-562d81d63f7b" />


**What I learned:** Use a plural name for a group (`invaders`, `hits`) and a singular name for one item in a loop (`for invader in hits:`). One letter can change which variable you are using.



### 6. A test failed because the test itself was wrong (bracket in the wrong place)

**What happened:** When I ran `python -m pytest -v` for the first time, 3 tests passed but `test_bullet_kept_when_one_pixel_on_screen` failed with `TypeError: object of type 'bool' has no len()`.

<img width="1262" height="626" alt="image" src="https://github.com/user-attachments/assets/3e912c88-82ea-4032-a2db-d9bcf142d957" />


**Cause:** In the test I wrote `assert len(group == 1)` instead of `assert len(group) == 1`. Python works out the brackets first, so `group == 1` became `False`, and then `len(False)` is impossible, which caused the TypeError. The game code was fine – the mistake was in my test.

**Fix:** I moved the bracket: `assert len(group) == 1`. This counts the sprites in the group first and then checks the count is 1.

<img width="1389" height="390" alt="image" src="https://github.com/user-attachments/assets/946c2daf-c704-420f-8e6f-1cf6453352c3" />


**What I learned:** When a test fails, the problem is not always in the game code, the test can be wrong too . I have to read the error to find where the real mistake is.



### 7. One SyntaxError in the test file stopped every test from running

**What happened:** When I ran `python -m pytest -v`, no tests ran at all. pytest showed `ERROR tests/test_player.py`, `SyntaxError: invalid syntax` on line 87 and `Interrupted: 1 error during collection`.

<img width="1245" height="241" alt="image" src="https://github.com/user-attachments/assets/b88a5074-1c96-494b-8eb5-c77a47202f3c" />


**Cause:** While adding the new shooting tests I accidentally deleted the `30` at the end of an older test, so line 87 said `assert player.rect.x ==` with nothing after `==`. pytest has to read (collect) the whole file before it can run any test, so one broken line stopped all of them, even the tests that were already working. I also found a second typo, `plyer` instead of `player`, which would have made the 3 parametrize tests fail with a NameError.

**Fix:** I put the `30` back (`assert player.rect.x == 30`) and changed `plyer` to `player`.

**What I learned:** "Error during collection" means the file itself is broken, not one test. And editing near old code can break it by accident, so I should run all the tests again after every change, not just the new ones.




## Testing
Tests are in `tests/test_player.py` and run with `python -m pytest -v`.

| ID | Test | Requirement | Type | Expected | Result |
|---|---|---|---|---|---|
| T1 | Bullet moves up 40 px in 0.1 s | FR-P3 | Normal | bottom 300 → 260 | Pass |
| T2 | Enemy bullet moves down 30 px in 0.1 s | FR-P3 | Normal | bottom 100 → 130 | Pass |
| T3 | Bullet touching the top edge is removed | FR-P6 | Boundary | group empty | Pass |
| T4 | Bullet 1 pixel on screen is kept | FR-P6 | Boundary | group still has 1 | Pass |
| T5 | Player moves left 30 px in 0.1 s | FR-P1 | Normal | x 380 → 350 | Pass |
| T6 | Player moves right 30 px in 0.1 s | FR-P1 | Normal | x 380 → 410 | Pass |
| T7 | Player does not move with direction 0 | FR-P1 | Normal | x stays 380 | Pass |
| T8 | Player at left edge cannot go further left | FR-P2 | Boundary | left stays 0 | Pass |
| T9 | Player at right edge cannot go further right | FR-P2 | Boundary | right stays 800 | Pass |
| T10 | Player moves back straight away after pushing into the edge | FR-P2 | State | x = 30 after one step right | Pass |
| T11 | First shot is allowed straight away | FR-P5 | Normal | shoot(0) gives a bullet | Pass |
| T12 | Bullet starts at the ship's nose | FR-P3 | Normal | bullet midbottom = ship midtop | Pass |
| T13 | Second shot 100 ms later gives no bullet | FR-P5 | Failure | shoot(100) gives None | Pass |
| T14 | Shot 399 ms after the last one | FR-P5 | Boundary | can_shoot = False | Pass |
| T15 | Shot exactly 400 ms after the last one | FR-P5 | Boundary | can_shoot = True | Pass |
| T16 | Shot 1000 ms after the last one | FR-P5 | Normal | can_shoot = True | Pass |
| T17 | New player starts with 3 lives | FR-P8 | Normal | lives = 3 | Pass |
| T18 | Losing a life goes 3 → 2 and respawns at the centre | FR-P9 | Normal / State | lives = 2, centre = (400, 560) | Pass |
| T19 | Hit while protected does not take a life | FR-P10 | Failure | lose_life gives False, lives stay 2 | Pass |
| T20 | Hit exactly when protection ends (3000 ms) takes a life | FR-P10 | Boundary | lives = 1 | Pass |
| T21 | Three hits make the game over | FR-P11 | State | lives = 0, is_game_over() = True | Pass |
| T22 | Lives never go below 0 | FR-P11 | Failure | lose_life gives False, lives stay 0 | Pass |
<img width="1389" height="390" alt="image" src="https://github.com/user-attachments/assets/b6ea3add-1c42-4c9d-a1ef-37049d9193b9" />
<img width="1384" height="444" alt="image" src="https://github.com/user-attachments/assets/483c3a6c-98f1-450c-842e-8696044b964e" />
<img width="1271" height="599" alt="image" src="https://github.com/user-attachments/assets/3de9fd9b-c893-4c6b-990e-2e72055b88d2" />



## Use of AI
I used Claude (an AI assistant) as a tutor while building my part. It:
- read the module content and brief with me and summarised what the player requirement needed
- explained concepts step by step (Sprites and Groups, elapsed time, `clamp_ip`, `groupcollide`/`spritecollide`, pytest fixtures and parametrize)
- suggested the code structure and example code for each step, which I typed in myself, ran and tested
- checked my files and pointed out typos and bugs (for example `+-` instead of `+=`, two methods both called `can_shoot`, the GAME OVER text drawn after `flip()`), which I then fixed myself
- drafted the requirements table, the test cases and the structure of this Wiki page, which I checked and edited

I made all the commits myself, one step at a time, and I can explain every line of my code. The problems in the "Problems I ran into" section are real mistakes I made and fixed.


## Sources

**Module material **
- COM4008 CW1 Assignment Brief 2026-27 – the player requirement and marking criteria.
- Pygame Foundations and the Game Loop, and Building the Movement Prototype – game loop order (input, update, draw, flip), `clock.tick()` and elapsed time, `get_pressed()` for movement.
-Lecture 12, PyGame II – sprites and groups, `kill()`, `groupcollide` / `spritecollide`, lives and game state, testing game rules with pytest.
- Pages Defining Classes and  Inheritance – classes, `self`, `__init__`, `super().__init__()`.
- Pages  Discovering and Managing Requirements,Designing an Effective Test Strategy and Automated Testing – "shall" requirements with IDs, normal / boundary / failure tests, Arrange-Act-Assert, fixtures and parametrize.

**Pygame documentation**
- pygame.sprite (Sprite, Group, groupcollide, spritecollide): https://www.pygame.org/docs/ref/sprite.html
- pygame.Rect (get_rect, clamp_ip, colliderect): https://www.pygame.org/docs/ref/rect.html
- pygame.key (get_pressed): https://www.pygame.org/docs/ref/key.html
- pygame.time (Clock.tick, get_ticks): https://www.pygame.org/docs/ref/time.html
- pygame.font (Font, render): https://www.pygame.org/docs/ref/font.html
- pygame.draw (polygon, rect) and pygame.Surface (SRCALPHA): https://www.pygame.org/docs/ref/draw.html , https://www.pygame.org/docs/ref/surface.html

**pytest documentation**
- Fixtures: https://docs.pytest.org/en/stable/how-to/fixtures.html
- Parametrize: https://docs.pytest.org/en/stable/how-to/parametrize.html

**W3Schools** 
- Python Classes/Objects: https://www.w3schools.com/python/python_classes.asp
- Python Inheritance: https://www.w3schools.com/python/python_inheritance.asp


