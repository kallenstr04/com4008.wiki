# Kallen - Barriers

**Branch:** *Kallen - Barriers*
**Issue:** *#3*
**Files:** `Barriers.py`, `main.py`, `tests/test_barriers.py`

## Brief

**Module:** COM4008 Programming Concepts – CW1 Project
**Codebase:** Space Invaders (Python / Pygame)

My chosen requirement:

> "Requirement: The four green barriers should diminish every time they are shot by both the invaders and the defender/player."


## Requirements

| ID | Requirement | Status |
| --- | --- | --- |
| FR-B1 | The game shall display four barriers. | Done |
| FR-B2 | The barriers shall be green. | Done |
| FR-B3 | The barriers shall be evenly spaced across the screen, near the bottom, above the player. | Done |
| FR-B4 | A barrier shall diminish gradually, losing only the bricks a bullet touches, not the whole barrier at once. | Done |
| FR-B5 | A barrier shall be damaged when hit by a bullet fired by the defender (player). | Done with test lasers; joining with the team's player bullets still to do |
| FR-B6 | A barrier shall be damaged when hit by a bullet fired by an invader. | Done with test lasers; joining with the team's invader bullets still to do |
| FR-B7 | A bullet that hits a barrier shall be removed, so it cannot pass through. | Done |
| NFR-B1 | The barrier's shape, brick size and number of barriers shall be set in one place (grid, BLOCK_SIZE, NUM_BARRIERS), so they can be changed without rewriting code. | Done |
| NFR-B2 | The barrier code shall be kept in Barriers.py, separate from the game loop, so it can be tested on its own and joined to the team's code. | Done |

## Design

| Part | What it stores | What it does |
| --- | --- | --- |
|`Block | Its `image` (a small BLOCK_SIZE × BLOCK_SIZE coloured square) and its rect (position and size on screen) | One brick of a barrier. It's a pygame sprite, so it can be grouped, drawn, checked for collisions and removed. |
| Obstacle | blocks_group: a sprite Group holding all of that barrier's Block sprites | Reads grid and creates a Block wherever there is a 1, placing it at the barrier's x, y plus column/row × BLOCK_SIZE. Together the bricks make one barrier. |
| check_barrier_hits() | Nothing (it's a function). It takes a group of lasers and the list of obstacles. | Checks every laser against every barrier. spritecollide(..., True) deletes the bricks a laser touches, then laser.kill() removes the laser. |
| Barrier placement (main.py) | NUM_BARRIERS, barrier_y, gap and the obstacles list | Works out an equal gap from the screen width, creates 4 Obstacle`s at SCREEN_HEIGHT - 150, and stores them in a list so they can be drawn and checked each frame. |
| Laser (manual test only, main.py) | Its image (a 4 × 14 white bar), rect and speed | Moves by speed every frame (negative = up, positive = down) and removes itself when it leaves the screen. A stand-in for the team's real bullets during manual testing. |

**How it joins with the team**

```python
check_barrier_hits(player_bullets, obstacles)  
check_barrier_hits(alien_bullets, obstacles)
```
<img width="550" height="550" alt="Screenshot 2026-12-07 110738" src="https://github.com/user-attachments/assets/15e2b734-c48f-4895-88f7-f9951a788538" />



## Problems I ran into

### 1. Hard-coded 3 for block size and spacing
<img width="1255" height="403" alt="01-block-size" src="https://github.com/user-attachments/assets/4aecc372-b09c-41d7-ab83-79fbbf9c919e" />

**What happened:** The number 3 was typed in three places: the brick size in pygame.Surface((3,3)), and the spacing in column * 3 and row * 3. Nothing crashed, but changing the brick size meant finding and changing every 3 by hand.

**Cause:** I used a hard-coded number instead of a named constant. If one 3 was changed and the others weren't, the bricks would overlap or have gaps between them.

**Fix:** Added BLOCK_SIZE = 3 at the top of Barriers.py and used it for both the brick size and the spacing. I also made Block take its x, y position so each brick is placed when it's created.

**What I learned:*I learned that it was easier to make all of the barriers one 'entity'/value so they all moved in conjunction and improved organisation* 

### 2. Only one barrier, placed near the top-left
<img width="1398" height="346" alt="02-single-barrier" src="https://github.com/user-attachments/assets/350993b9-9436-4aa5-aaa3-86e90e82a86a" />

**What happened:** The original code only put one barrier in, at the top left of the screen.

**Cause:** main.py called Obstacle(100, 100) once, so only one barrier was made. y = 100 is near the top because in pygame y counts downwards from the top of the screen.

**Fix:** I used a loop to create NUM_BARRIERS = 4 barriers at barrier_y = SCREEN_HEIGHT - 150, with each x position worked out from an even gap calculated from the screen width.

**What I learned:** Pygame uses a 2D pixel coordinate system so 0,0 is at the topleft corner of the screen, the Y axis increases downwards rather than up. 


### 3. `screen_height` is not defined
<img width="1146" height="327" alt="03-name-error" src="https://github.com/user-attachments/assets/6b8dc97a-560d-4fde-b2f0-adced12d2240" />

**What happened:** The game crashed with an error saying screen_height is not defined.

**Cause:** The code used a screen height variable that had never been created. Python names are also case-sensitive, so screen_height and SCREEN_HEIGHT count as different names.

**Fix:** Defined SCREEN_WIDTH = 800 and SCREEN_HEIGHT = 600 at the top of Barriers.py, imported them into main.py, and used them in set_mode so the window and barriers use the same numbers.

### 4. TypeError: adding a number to a list (`gap + []`)
<img width="1770" height="213" alt="04-type-error" src="https://github.com/user-attachments/assets/0ca42c4a-673d-47d2-b58d-241fe8756dd1" />

**What happened:** The game crashed with a TypeError on the line obstacles = gap + [].

**Cause:** gap is a number and [] is an empty list. Python can't add a number and a list together.

**Fix:** Changed the line to obstacles = [], which just creates an empty list ready to be filled.

### 5. Barrier list emptied straight after being filled
<img width="1094" height="232" alt="05-list-wiped" src="https://github.com/user-attachments/assets/94f1f531-72bc-4e30-b49b-16c5315dad4e" />

**What happened:** The game ran without crashing, but no barriers appeared on screen.

**Cause:** obstacles = []` was placed after the loop, so it replaced the list of barriers the loop had just built with a new empty list.

**Fix:** Moved obstacles = [] to before the loop, so the list is created first and then filled.

### 6. Duplicate hard-coded barrier list
<img width="1466" height="270" alt="06-duplicate-barriers" src="https://github.com/user-attachments/assets/5b24601e-767c-49e6-aa53-6d555d8d1a73" />


**What happened:**
**Cause:**
**Fix:**
**What I learned:**

### 7. Game loop put inside Barriers.py
<img width="1092" height="327" alt="07-loop-in-wrong-file" src="https://github.com/user-attachments/assets/49ed62d4-1eba-4541-8143-28d5d598fce1" />


**What happened:**
**Cause:**
**Fix:**
**What I learned:**

### 8. Only one barrier drawn each frame

<img width="908" height="232" alt="08-draw-all" src="https://github.com/user-attachments/assets/17462a84-4c9a-46f2-b22f-402bd758624b" />

**What happened:**
**Cause:**
**Fix:**
**What I learned:**

### 9. Tests wouldn't run: pytest not installed and `python` not recognised
*[Screenshot: the ModuleNotFoundError and "Python was not found" messages, then the fixed run.]*

**What happened:**
**Cause:**
**Fix:**
**What I learned:**

### 10. No way to try the barriers by hand
*[Screenshot: main.py only showing barriers, then barriers with holes after adding the test lasers.]*

**What happened:**
**Cause:**
**Fix:**
**What I learned:**

## Testing

I tested the barriers in two ways: automated unit tests with pytest (using a `FakeBullet` so the barrier code could be tested without the rest of the game), and manual testing by running `main.py` and firing test lasers at the barriers from below (Space) and above (A).

| ID | Test | Requirement | Type | Expected | Result |
| --- | --- | --- | --- | --- | --- |
| T1 | `test_barrier_has_one_block_for_every_1_in_the_grid` | FR-B4, NFR-B1 | Normal | Number of bricks = number of 1s in `grid` | Pass |
| T2 | `test_bullet_hitting_barrier_removes_blocks_and_bullet` | FR-B4, FR-B7 | Normal | Fewer bricks than before; bullet removed | Pass |
| T3 | `test_bullet_that_misses_changes_nothing` | FR-B4 | Boundary | Brick count unchanged; bullet still exists | Pass |
| T4 | `test_no_bullets_does_not_crash` | FR-B4 | Failure | No crash with an empty bullet group | Pass |
| M1 | Manual: press Space under a barrier | FR-B5, FR-B7 | Normal | Hole appears from the bottom; laser disappears | [Pass/Fail after you try it] |
| M2 | Manual: press A above a barrier | FR-B6, FR-B7 | Normal | Hole appears from the top; laser disappears | [Pass/Fail after you try it] |
| M3 | Manual: fire into the gap between barriers | FR-B3, FR-B4 | Boundary | Laser passes through; no bricks removed | [Pass/Fail after you try it] |

*[Screenshot: `py -m pytest -v` output with every test PASSED.]*
<img width="1300" height="500" alt="image" src="https://github.com/user-attachments/assets/f65b3210-3509-46ad-aa8e-7acbc8bcffb2" />

Screenshots of us testing the merged code:

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/b040d99d-d687-4e46-8bba-f1ba8088a713" />


*[Screenshots: barriers chipped from below and from above in manual testing.]*

## Use of AI

I used AI to help me create the layout of my wiki so I could organise it in a more readable way, also to help me further understand the code i was using to create the game.

## Links that helped me with the code:

- https://www.youtube.com/watch?v=PFMoo_dvhyw&t=3591s
- https://www.pygame.org/docs/ref/sprite.html
- https://www.w3schools.com/python/python_classes.asp
- https://docs.pytest.org/en/stable/getting-started.html
- https://www.pygame.org/docs/

